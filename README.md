# Smart PPT Generator Pro v2

Versi 1-file untuk iPad dan Vercel.

## File yang perlu diupload

Cukup upload:
- index.html
- README.md

## Cara memasukkan API key

Buka `index.html`, cari baris:

```js
const GEMINI_API_KEY = "PASTE_YOUR_GEMINI_API_KEY_HERE";
```

Ganti menjadi:

```js
const GEMINI_API_KEY = "API_KEY_KAMU";
```

Jangan kirim API key ke ChatGPT.

## Deploy ke Vercel

Upload ke GitHub, lalu import repository di Vercel seperti sebelumnya.

## Catatan keamanan

Versi ini cocok untuk demo tugas. API key berada di kode HTML, jadi jangan gunakan untuk aplikasi publik jangka panjang.
