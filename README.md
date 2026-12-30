# WRAITH-AC Updater

![C++](https://img.shields.io/badge/C%2B%2B-Win32%20%2F%20WinHTTP-00599C?logo=cplusplus&logoColor=white)
![PHP](https://img.shields.io/badge/Backend-PHP-777BB4?logo=php&logoColor=white)
![Companion](https://img.shields.io/badge/Companion-WRAITH--AC-18181B)
![Game](https://img.shields.io/badge/Game-GTA%3ASA%20%2F%20SA--MP-F59E0B)

Lightweight Windows C++ auto-updater client and token-authenticated PHP distribution backend for **[WRAITH-AC](https://github.com/destiezk/WRAITH-AC)** (client-side anti-cheat for GTA:SA-MP).

---

## How It Works

```text
┌────────────────────────┐  1. Read HKCU\Software\SAMP\gta_sa_exe
│     Wraith Updater     │ ────────────────────────────────────► Windows Registry
│     (updater.exe)      │                                       (locate GTA:SA dir)
└──┬──────────────────┬──┘
   │                  │
   │ 2. GET           │ 3. GET /wraith_update.php?token=<tok>
   │ /get_token.php   │    and ?token=<tok>&file=dll
   │ (X-Wraith-Client)│
   ▼                  ▼
┌────────────────┐  ┌─────────────────────┐  4. Write binaries  ┌─────────────────────────────┐
│ get_token.php  │  │  wraith_update.php  │ ──────────────────► │        GTA:SA Folder        │
│ 32-hex token   │  │ validates token, IP │                     │ WRAITH-AC.asi               │
│ (600s TTL, IP) │  │ & X-Wraith-Client   │                     │ onnxruntime.dll             │
└────────────────┘  └─────────────────────┘                     └─────────────────────────────┘
```

- **Automatic GTA:SA detection:** Resolves the game directory directly from `HKEY_CURRENT_USER\Software\SAMP` (`gta_sa_exe`) — no manual path selection needed.
- **Zero external client dependencies:** Uses native Windows `WinHTTP` over HTTPS (`WinHttpOpen` / `WINHTTP_FLAG_SECURE`) and compile-time string obfuscation (`xorstr.hpp`).
- **Token-gated distribution:** Every download requires a freshly generated 128-bit (`32`-char hex) token from `get_token.php` validated against a 10-minute TTL (`600s`), the requesting client IP, and the `X-Wraith-Client: 1` header.
- **Complete payload sync:** Downloads both `WRAITH-AC.asi` and its ONNX inference dependency `onnxruntime.dll` directly into the GTA:SA directory.

---

## Setup

### 1. Deploy the PHP Backend (`backend/`)

1. Upload [`backend/get_token.php`](backend/get_token.php) and [`backend/wraith_update.php`](backend/wraith_update.php) to an HTTPS-enabled PHP host.
2. Place your latest `WRAITH-AC.asi` and `onnxruntime.dll` binaries in a private, non-publicly-indexed folder (or outside the web root) and update `$acFile` and `$runtimeFile` in [`backend/wraith_update.php`](backend/wraith_update.php).
3. Ensure the `tokens/` directory is writable by PHP and blocked from direct web access (e.g., via Nginx `deny all;` or `.htaccess`).

> [!TIP]
> Before going live, disable `display_errors` and remove the `token_debug.log` file writes in `backend/get_token.php` so request headers and tokens are never logged to a web-accessible file.

### 2. Configure & Build the C++ Client (`updater/`)

1. Open [`updater.sln`](updater.sln) in Visual Studio.
2. Set your domain in [`updater/updater.cpp`](updater/updater.cpp):
   ```cpp
   const std::string hostStr = xorstr_("anticheat.your-domain.com");
   const std::string tokenPathStr = xorstr_("/get_token.php");
   const std::string baseUpdatePathStr = xorstr_("/wraith_update.php?token=");
   ```
3. Build in **Release** mode (`winhttp.lib` and `advapi32.lib` are linked via `#pragma comment`).

---

## Client Exit Codes

| Code | Meaning |
|---|---|
| `0` | `WRAITH-AC.asi` and `onnxruntime.dll` downloaded successfully |
| `1` | Could not locate GTA:SA via `HKCU\Software\SAMP\gta_sa_exe` |
| `2` | Failed to reach `/get_token.php` |
| `3` | Update server returned an empty token |
| `4` | Failed to download `WRAITH-AC.asi` |
| `5` | Failed to download `onnxruntime.dll` |

---

## Project Structure

| Path | Description |
|---|---|
| [`updater.sln`](updater.sln) | Visual Studio solution for the Windows updater |
| [`updater/updater.cpp`](updater/updater.cpp) | Win32 `WinMain` client: registry lookup, WinHTTP token fetch, and binary downloader |
| [`updater/include/xorstr.hpp`](updater/include/xorstr.hpp) | Compile-time XOR string obfuscation header |
| [`backend/get_token.php`](backend/get_token.php) | Issues 10-minute IP-bound download tokens (`32`-char hex) |
| [`backend/wraith_update.php`](backend/wraith_update.php) | Validates tokens and streams `WRAITH-AC.asi` (`?file=asi`) or `onnxruntime.dll` (`?file=dll`) |

---

## Related Project

- **[WRAITH-AC](https://github.com/destiezk/WRAITH-AC)** — Real-time C++17 & ONNX client-side anti-cheat for GTA:SA-MP.
