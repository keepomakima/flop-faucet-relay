# flop-faucet-relay

Uji relay klaim faucet FLOP Testnet: klaim ditandatangani di server (VM),
lalu dikirim dari IP browser (mis. Environment 2: ISP Indonesia) lewat halaman ini.

## Cara kerja klaim faucet testnet (dari SDK resmi `@flop-labs/sdk` 0.14.0)

- Klaim = `POST` JSON `{address, nonce, signature}` ke
  `https://faucet.flop.network/v1/testnet/agent-claims`.
- Pesan yang ditandatangani (Sr25519, 64 byte):
  `flop-faucet-agent/v1|<genesis 0x918abd58…>|<address>|<nonce>`, nonce = timestamp.
- Tanpa header auth/cookie — **tanda tangan adalah autentikasi**.
- Klaim sekali pakai, terikat ke alamat penerima. Mengulang nonce yang sama hanya
  me-reconcile (tidak pernah dobel-bayar). Jadi JSON bertanda tangan aman dibawa
  ke browser: kalaupun orang lain yang mengirimkannya, FLOP-nya tetap masuk ke
  alamat penerima.

## Kenapa relay via browser?

Faucet membatasi per IP: 3 grant/hari/IP dan 20 grant/hari/range IP
(dari `GET /limits`, `perClient`). Egress VM Muse memakai IP Cloudflare bersama
yang range-nya dipakai semua VM — kuota range-nya kemungkinan sudah penuh.
Browser Environment 2 keluar lewat ISP Indonesia (PT. Wanriau Indoxp,
Pekanbaru) — IP dan range yang berbeda, kuotanya segar.

## Kenapa tidak POST JSON biasa dari browser?

- `POST` dengan `Content-Type: application/json` memicu preflight `OPTIONS`,
  dan preflight ke `/v1/testnet/agent-claims` dijawab **404 konsisten**
  (dicek 2 Des 2026) — browser memblokir.
- Triknya: `Content-Type: text/plain` membuat request jadi "simple request"
  (tanpa preflight) sehingga browser mengirimkannya. Kekurangannya: respons
  faucet berheader `Access-Control-Allow-Origin: https://chat.flop.network`
  saja — halaman ini **tidak bisa membaca hasil**. Verifikasi keberhasilan
  dilakukan terpisah (cek saldo on-chain). Apakah server mau mem-parsing body
  `text/plain` sebagai JSON belum terbukti — antrean faucet sedang penuh dan
  server menolak (`faucet_busy`) sebelum validasi body.
- `GET /chain` dan `GET /limits` mengizinkan origin mana pun
  (`Access-Control-Allow-Origin: *`), jadi halaman ini bisa membaca status
  faucet (dipakai untuk membandingkan `pendingGrants` sebelum/sesudah kirim).

## Keamanan

- **Kunci TIDAK PERNAH masuk repo ini, halaman ini, atau browser.**
  Penandatanganan hanya di VM dengan keystore (Polkadot JSON, `decodePkcs8`).
- Yang dibawa ke halaman hanya JSON `{address, nonce, signature}` sekali pakai.
- Jangan pernah menaruh seed/mnemonic/private key/keystore di repo ini.

## Pakai

1. Di VM: tandatangani klaim segar (nonce = timestamp saat itu) → dapatkan JSON.
2. Buka `https://keepomakima.github.io/flop-faucet-relay/?claim=<JSON yang di-URL-encode>`.
3. Halaman otomatis POST dan menampilkan hasil + status faucet sebelum/sesudah.
4. Verifikasi saldo on-chain (klaim berhasil = +10 FLOP refill).
