---
name: immagin-client
description: Use @immagin/client for image uploads, signed URLs, transformations, and management. Covers server-side setup, browser upload flow, and all available image operations.
---

# @immagin/client — Image Processing SDK

Zero-dependency Node.js/browser client for the Immagin image CDN. Version: `^1.0.3`.

## Setup

```ts
import { Immagin } from '@immagin/client'

const client = new Immagin({ apiKey: 'imk_...' })
```

Singleton pattern (recommended for server apps):

```ts
import { Immagin } from '@immagin/client'

let client: Immagin | null = null

export function getImmagin() {
  if (!client) {
    client = new Immagin({ apiKey: process.env.IMMAGIN_API_KEY! })
  }
  return client
}
```

## Core API — `client.images`

### `url(key, edits?, output?)` — Generate signed image URL (server-only)

Returns a signed CDN URL. Signature locks transformation params to prevent tampering. Uses `node:crypto` internally — **server-side only**.

```ts
// Original image
const url = await client.images.url('photo.jpg')

// Single transformation (object shorthand)
const thumb = await client.images.url('photo.jpg', { resize: { width: 800 } })

// Multiple transformations (array, applied in order)
const processed = await client.images.url('photo.jpg', [
  { resize: { width: 800, height: 600 } },
  { text: { text: '© My Company', position: 'bottom-right', opacity: 0.5 } },
])

// Custom output format (default: WebP quality 90)
const jpeg = await client.images.url(
  'photo.jpg',
  [{ resize: { width: 800 } }],
  { format: 'jpeg', quality: 85 },
)
```

**Signature:**
```ts
url(key: string, edits?: ImageOperation | ImageOperation[], output?: OutputOptions): Promise<string>
```

### `signUrl(key)` — Get signed upload URL

Returns a CloudFront signed URL for direct browser upload (expires in 5 minutes). Infrastructure is not exposed to the client.

```ts
const { uploadUrl, key } = await client.images.signUrl('photos/hero.jpg')
// Return uploadUrl to browser, then PUT the file to it
```

### `upload(file, key)` — Upload (Node.js convenience)

Gets a signed URL and uploads in one call. Auto-detects MIME type from magic bytes.

```ts
import { readFileSync } from 'node:fs'
await client.images.upload(readFileSync('photo.jpg'), 'uploads/photo.jpg')
```

**Accepts:** `Blob | Buffer | ReadableStream`

### `list(options?)` — List images

```ts
const result = await client.images.list()
// { images: [{ key, size, lastModified }], nextCursor? }

const page = await client.images.list({
  prefix: 'uploads/',
  limit: 50,
  cursor: result.nextCursor,
})
```

### `delete(key)` — Delete image

```ts
await client.images.delete('uploads/photo.jpg')
```

### `metadata(key)` — Image metadata (server-only)

```ts
const meta = await client.images.metadata('photo.jpg')
// { width, height, format, space, channels, hasAlpha, density, isProgressive, size }
```

## Image Transformations

Pass as `ImageOperation` (single object) or `ImageOperation[]` (pipeline) to `url()`:

| Operation | Example | Notes |
|-----------|---------|-------|
| `resize` | `{ resize: { width: 800, height: 600 } }` | `fit`: cover/contain/fill/inside/outside. `position`: top/center/attention/entropy. `kernel`: lanczos3 (default). `upscale`/`downscale` booleans. |
| `crop` | `{ crop: { left: 100, top: 50, width: 400, height: 300 } }` | Absolute pixel crop region |
| `rotate` | `{ rotate: { angle: 90 } }` | Optional `background` color |
| `flip` | `{ flip: true }` | Vertical flip |
| `flop` | `{ flop: true }` | Horizontal flip |
| `blur` | `{ blur: 3 }` | Gaussian blur sigma |
| `sharpen` | `{ sharpen: 2 }` | Sharpening amount |
| `grayscale` | `{ grayscale: true }` | Convert to grayscale |
| `modulate` | `{ modulate: { brightness: 1.2, saturation: 0.8 } }` | Also `hue`, `lightness` |
| `text` | `{ text: { text: '©', position: 'bottom-right', opacity: 0.5 } }` | Watermark overlay. `fontSize`, `color`, `padding` |
| `extend` | `{ extend: { top: 10, bottom: 10, background: '#fff' } }` | Add padding/border |
| `flatten` | `{ flatten: { background: '#fff' } }` | Flatten alpha onto background |
| `tint` | `{ tint: { r: 255, g: 0, b: 0 } }` | Color tint |
| `invert` | `{ invert: true }` | Invert colors |
| `normalize` | `{ normalize: { lower: 1, upper: 99 } }` | Stretch contrast |
| `trim` | `{ trim: { threshold: 10 } }` | Auto-trim borders |
| `autoOrient` | `{ autoOrient: false }` | Enabled by default. Disable to keep EXIF orientation. |

### Output Options

```ts
interface OutputOptions {
  format?: 'webp' | 'jpeg' | 'png' | 'gif' | 'jp2' | 'tiff' | 'avif' | 'heif'
  quality?: number
  progressive?: boolean
  lossless?: boolean
}
```

Default output: **WebP, quality 90**.

## API Keys — `client.keys`

```ts
const result = await client.keys.create({ name: 'Production' })
// { key: 'imk_...', prefix: 'imk_abcd', name: 'Production' }

const keys = await client.keys.list()
// [{ id, name, keyPrefix, createdAt, lastUsedAt }]

await client.keys.revoke(keyId)
```

## Error Handling

```ts
import { ImmaginError } from '@immagin/client'

try {
  await client.images.delete('missing.jpg')
} catch (err) {
  if (err instanceof ImmaginError) {
    console.log(err.status)  // 404
    console.log(err.message) // "Not found"
  }
}
```

## Browser Upload Pattern

The standard flow for browser-based uploads:

1. **Server:** Create a server function that calls `signUrl()` with a key
2. **Browser:** Call the server function, then `PUT` the file directly to the returned URL
3. **Server:** Store the `key` in the database for later retrieval via `url()`

```ts
// Server function (e.g., in a .fns.ts file)
export const getSignedUploadUrlFn = createServerFn({ method: 'POST' })
  .inputValidator((data: unknown) => z.object({
    filename: z.string().min(1),
  }).parse(data))
  .handler(async ({ data }) => {
    const immagin = getImmagin()
    const key = `uploads/${Date.now()}-${data.filename}`
    const { uploadUrl } = await immagin.images.signUrl(key)
    return { uploadUrl, key }
  })
```

```tsx
// Browser upload handler
async function handleUpload(file: File) {
  const { uploadUrl, key } = await getSignedUploadUrlFn({ data: { filename: file.name } })
  await fetch(uploadUrl, { method: 'PUT', body: file })
  // `key` is now the permanent reference — store it in your DB
}
```

## Displaying Images

Always generate URLs server-side (in loaders or server functions), never in client components:

```ts
// In a server function or route loader
const immagin = getImmagin()
const imageUrl = await immagin.images.url(record.imageKey, {
  resize: { width: 400, height: 300 },
})
```

## Configuration

```ts
const client = new Immagin({
  apiKey: 'imk_...',                    // Required
  baseUrl: 'https://...',              // Optional, defaults to https://gateway.immag.in
})
```

## Key Rules

- `url()` and `metadata()` use `node:crypto` — **server-side only**
- `signUrl()` is server-side, but the returned URL is used client-side for `PUT` uploads
- Signed upload URLs expire in **5 minutes**
- `edits` param accepts a single `ImageOperation` object OR an array — both work
- Default output format is **WebP at quality 90**
- Tenant credentials are auto-fetched and cached on first `url()` call
