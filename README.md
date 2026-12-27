# offline-totp-2fa

Zero-dependency, browser-local **TOTP (RFC 6238) 2FA authenticator** written in plain HTML/JavaScript using the browser's native **WebCrypto API** (`HMAC-SHA1`).

纯前端、零依赖的本地离线 **2FA 两步验证码生成器**，基于浏览器原生 WebCrypto 计算，无需联网、密钥绝不离开本机。

## Features

- **100% Client-Side & Offline**: Uses `crypto.subtle` directly in the browser with zero external requests or third-party scripts.
- **Flexible Input Parsing**: Accepts standard Base32 secrets (e.g. `JBSWY3DPEHPK3PXP`), `otpauth://totp/...` URIs, or delimited lines (`email----password----2fa`) and automatically extracts the Base32 key.
- **Single-File Distribution**: Everything lives in [`index.html`](./index.html) (~6 KB) so you can audit the code in seconds and open it offline on any device.

## Quick Start

```bash
git clone https://github.com/wushan8889-droid/offline-totp-2fa.git
cd offline-totp-2fa
# Open index.html in any modern browser (Chrome, Edge, Firefox, Safari)
```

## Live Demos & Companion Utilities

- **GitHub Pages**: https://wushan8889-droid.github.io/offline-totp-2fa/
- **Hosted Web Tool (with local saved-key vault)**: https://faith6.online/tools/2fa
- **Companion Gmail Status Checker (no password required)**: https://faith6.online/tools/google-check
- **2FA Setup & Troubleshooting Notes**: https://faith6.online/blog/2fa-guide

## How It Works

1. Normalizes and decodes the Base32 secret (`RFC 4648`) into raw key bytes.
2. Computes the 30-second time counter `floor(unix_timestamp / 30)` as an 8-byte big-endian unsigned integer.
3. Signs the counter with `HMAC-SHA1` via `window.crypto.subtle`.
4. Applies dynamic truncation (`RFC 4226`) and outputs a zero-padded 6-digit OTP code.

> Note: TOTP relies on accurate system time. If generated codes fail to verify, ensure automatic NTP clock sync is enabled in your OS settings.

## License

[MIT](./LICENSE)
