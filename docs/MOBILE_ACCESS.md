# Mobile Access (HTTPS + QR) & Windows Tray

[← Back to README](../README.md)

---

## 1. Three Connection Modes
Access Fakturnik from your smartphone or tablet while the app runs on your Windows PC:

1. **Cloudflare Quick Tunnel (HTTPS):** Zero-config encrypted `https://*.trycloudflare.com` tunnel (auto-downloads `cloudflared.exe` on first use).
2. **Tailscale VPN:** Direct encrypted access over your private Tailscale network.
3. **LAN Wi-Fi:** Fast local-network access when both devices share the same Wi-Fi.

---

## 2. Security Model
- **One-Time QR Ticket:** QR pairing tokens expire after **5 minutes** and can only be redeemed once.
- **6-Digit PIN + Rate Limiting:** Protected by `5 attempts / 60s` rate limiting and `HttpOnly` session cookies.
- **Session Isolation:** Mobile sessions cannot modify sensitive desktop security settings.

---

## 3. Windows System Tray
By default (**Minimize to Tray**), closing the desktop window keeps Fakturnik running quietly in the Windows System Tray so your mobile session and background UPO polling continue uninterrupted.
