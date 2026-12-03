# Privacy Policy — 影匣 (Yingxia)

Last Updated: 2026-12-03

影匣 (Yingxia) is a local-first HarmonyOS media player. We do not operate a backend server that collects, stores, sells, or shares your personal data or viewing history.

## 1. Local & User-Configured Media Data
- Media server credentials (such as Emby or WebDAV accounts) and playback history are stored locally on your device.
- Sensitive credentials are protected using HarmonyOS hardware-backed secure storage (HUKS).
- Optional backup and restore features transfer data directly between your device and the WebDAV server you configure.

## 2. Trakt Integration (Optional)
Connecting a Trakt account is completely optional:
- **Authentication**: 影匣 uses Trakt OAuth 2.0 (Authorization Code with PKCE or Device Code flow). Your Trakt username, access token, and refresh token are stored exclusively in encrypted local secure storage on your device and are never sent to our servers.
- **Data Sent to Trakt**: Automatic playback scrobbling is disabled by default. Only after you explicitly enable it—and only for media sources with playback history enabled—does 影匣 send matched playback events (start, pause, stop, progress) and manual watched/watchlist actions directly to Trakt (`api.trakt.tv`).
- **Local Caching**: To support cross-device resume, watched indicators, watchlists, and offline retry, 影匣 caches a local copy of your Trakt sync state and pending scrobble queue on your device.
- **Disconnecting & Deletion**: You can disable automatic scrobbling or disconnect your Trakt account at any time in **Settings → Trakt**. Disconnecting immediately deletes your local Trakt tokens, local sync cache, and pending queue, and requests token revocation from Trakt (`/oauth/revoke`). You may also revoke access anytime in your Trakt account's Connected Apps settings.

## 3. Third-Party Services
When you use optional features such as TMDB metadata lookup, Trakt sync, or your own Emby/WebDAV/IPTV servers, your device communicates directly with those services subject to their respective privacy policies.

## 4. Attribution
影匣 uses Trakt but is not endorsed or certified by Trakt.

## 5. Contact
If you have any questions about this Privacy Policy, please contact the developer via the support channel listed in the app's About section.
