# MonkCI: Signed URL Download — Old vs New

---

## Old Method: Proxy URL

The server returns a URL pointing **back to itself**. The client downloads from the server, and the server proxies bytes from GCS.

```go
// What the server does
func (h *Handlers) generateSignedDownloadURL(entry *CacheEntry) string {
    return fmt.Sprintf("%s/blob/%s", h.baseURL, entry.BlobID)
    // Returns: "https://results-receiver.actions.githubusercontent.com/blob/3fa795b3..."
}
```

```json
{
  "ok": true,
  "signed_download_url": "https://results-receiver.actions.githubusercontent.com/blob/3fa795b3...",
  "matched_key": "venv-Linux-py3.12-..."
}
```

This URL is **not signed** — it's a plain path. No token, no expiry. The "signed" in the field name is just what the client expects.

**What happens on download:**
```
Client ──GET──► Cache Server ──NewReader()──► GCS
Client ◄─264MB── Cache Server ◄──264MB──────── GCS
                 ^^^^^^^^^^^^
                 Every byte proxied through server memory
```

---

## New Method: GCS Cloud Storage V4 Signed URL

The server generates a **cryptographically signed GCS URL** and returns it. The client downloads **directly from GCS**. The server never touches the data.

```go
// What the server does
func (h *Handlers) generateSignedDownloadURL(entry *CacheEntry) string {
    gcsPath := h.indexManager.BlobGCSPath(entry.Scope, entry.BlobID)

    opts := &storage.SignedURLOptions{
        Scheme:         storage.SigningSchemeV4,
        Method:         "GET",
        Expires:        time.Now().Add(1 * time.Hour),
        GoogleAccessID: h.config.HMACAccessID,
        SignBytes: func(b []byte) ([]byte, error) {
            hm := hmac.New(sha256.New, []byte(h.config.HMACSecret))
            hm.Write(b)
            return hm.Sum(nil), nil
        },
    }

    signedURL, _ := h.gcsClient.Bucket(h.config.Bucket).SignedURL(gcsPath, opts)
    return signedURL
    // Returns: "https://storage.googleapis.com/temp-db-buck/orgs/.../cache/3fa795b3...tar.zst
    //           ?X-Goog-Algorithm=GOOG4-HMAC-SHA256
    //           &X-Goog-Credential=GOOGTS7C7FUP3...
    //           &X-Goog-Date=20260415T190000Z
    //           &X-Goog-Expires=3600
    //           &X-Goog-Signature=a8b3c9f..."
}
```

```json
{
  "ok": true,
  "signed_download_url": "https://storage.googleapis.com/temp-db-buck/orgs/.../cache/3fa795b3...tar.zst?X-Goog-Algorithm=GOOG4-HMAC-SHA256&X-Goog-Credential=...&X-Goog-Expires=3600&X-Goog-Signature=...",
  "matched_key": "venv-Linux-py3.12-..."
}
```

**What happens on download:**
```
Client ──GET──► GCS (directly, no server involved)
Client ◄─264MB── GCS

Server: does nothing during download. Zero bytes. Zero CPU.
```

---

## Why V4 Signed URL Is Better

| | Old (Proxy) | New (Signed URL) |
|---|---|---|
| Data through server | 264MB (every byte) | 0 bytes |
| Server CPU during download | High (io.Copy) | Zero |
| Server memory during download | ~264MB buffered | Zero |
| Network hops | 2 (GCS→server→client) | 1 (GCS→client) |
| 50 VMs downloading simultaneously | Server on each VM busy proxying | Servers idle, GCS handles all |
| Server crash during download | Download fails | Download continues (URL is self-contained) |
| Security | URL has no expiry, no auth | URL expires in 1 hour, cryptographically signed |

---

## How GitHub's Client Handles the Signed URL

The client treats `signed_download_url` as an **opaque string**. It doesn't parse it, validate the host, or care where it points. It just does an HTTP GET.

```typescript
// cacheTwirpClient.ts — client calls GetCacheEntryDownloadURL
const response = await twirpClient.GetCacheEntryDownloadURL({
    key: "venv-Linux-py3.12-...",
    version: "25e65b70d167...",
    restore_keys: ["venv-Linux-py3.12-"]
})

// response.signed_download_url is now the GCS signed URL string
// The client just passes it to the download function:

// cacheHttpClient.ts — downloadCache()
await downloadCacheHttpClient(response.signed_download_url, archivePath)

// downloadUtils.ts — downloadCacheHttpClient()
// This function just does an HTTP GET to whatever URL it receives:
async function downloadCacheHttpClient(archiveLocation: string, archivePath: string) {
    const httpClient = new HttpClient('actions/cache')
    const downloadResponse = await httpClient.get(archiveLocation)
    //                                             ^^^^^^^^^^^^^^^
    //                                             Just a GET to the URL.
    //                                             Old: GET https://results-receiver.../blob/3fa795b3...
    //                                             New: GET https://storage.googleapis.com/bucket/path?sig=...
    //                                             Both work identically.
    await pipeResponseToStream(downloadResponse, writeStream)
}
```

**Example walkthrough:**

```
Step 1: Client POSTs to cache server (via /etc/hosts → 127.0.0.1)
        POST https://results-receiver.actions.githubusercontent.com/twirp/.../GetCacheEntryDownloadURL

Step 2: Server looks up index, generates signed URL, returns it
        { "signed_download_url": "https://storage.googleapis.com/temp-db-buck/...?X-Goog-Signature=..." }

Step 3: Client does GET to that URL (normal DNS → Google's servers)
        GET https://storage.googleapis.com/temp-db-buck/...?X-Goog-Signature=...
        
        storage.googleapis.com is NOT in /etc/hosts.
        It resolves to Google's IP via normal DNS.
        GCS verifies the signature, checks expiry, serves the file.

Step 4: Client writes bytes to disk. Server is not involved at all.
```

---

## Permissions Required

**No IAM changes needed.** HMAC signing happens locally in the server process — no Google API call, no `signBlob` permission.

**One-time setup** (works for all VMs forever):

```bash
# 1. Get your service account email
SA_EMAIL=$(gcloud iam service-accounts list \
    --filter="displayName:Compute Engine" \
    --format='value(email)')

# 2. Create an HMAC key pair (do this ONCE)
gcloud storage hmac create "$SA_EMAIL"
# Output:
#   accessId: access_id_xxxx
#   secret: fsdhfsiuh_temp_fsdnfsj
```

**Per-VM** (add to your VM provisioning script alongside existing env vars):

```bash
export CACHE_HMAC_ACCESS_ID="access_id_xxxx"
export CACHE_HMAC_SECRET="fsdhfsiuh_temp_fsdnfsj"
```

That's it. The HMAC key is tied to the **service account**, not the VM. Any VM that has these two strings can sign URLs. VMs are created and deleted freely — no per-VM setup needed.

**What the service account already needs** (you likely have this already since uploads/downloads work):
- `roles/storage.objectAdmin` on the bucket (read + write objects)

**What it does NOT need** (this is the whole point of HMAC):
- ~~`iam.serviceAccounts.signBlob`~~ — not needed
- ~~JSON key file~~ — not needed
- ~~`gcloud auth application-default login`~~ — not needed
