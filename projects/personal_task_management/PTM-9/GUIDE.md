# PTM-9: Hardening Vivaldi for Privacy on Linux

Prepared 2026-12-19. Menu names can change between Vivaldi versions; confirm
against the sources listed at the end.

## 1. VPN: system-wide Proton VPN app instead of the browser extension

A browser extension only protects Vivaldi traffic. The official Proton VPN
Linux app protects all traffic from the machine and adds a kill switch,
DNS and IPv6 leak protection, and NetShield.

- Officially supported on Debian, Ubuntu and Fedora (GNOME); Arch via AUR;
  Snap and Flatpak packages also exist.
- Debian/Ubuntu installation:

  ```bash
  wget https://repo.protonvpn.com/debian/dists/stable/main/binary-all/protonvpn-stable-release_1.0.10_all.deb
  echo "c8a9fffb4ebdd63db08ce7f11c9b0ac394064ae6a210feb9ab63a0f7d8d060a7 protonvpn-stable-release_1.0.10_all.deb" | sha256sum --check -
  sudo dpkg -i ./protonvpn-stable-release_1.0.10_all.deb && sudo apt update
  sudo apt install proton-vpn-gnome-desktop
  sudo apt install gnome-shell-extension-appindicator gnome-shell-extension-prefs
  ```

  The repository package version changes over time; confirm the current
  filename on the Proton installation page.

- In the app settings, enable the kill switch (advanced kill switch blocks
  all traffic if the tunnel drops), NetShield, and always-on VPN.
- Remove the browser extension once the system app is active. Vivaldi's
  built-in Proton VPN integration is also browser-only and adds nothing
  over the system app.

## 2. Vivaldi settings (Settings > Privacy and Security)

- Ad and Tracker Blocker: set the default level to Strong or Aggressive;
  override per site with the shield icon in the address bar. Higher levels
  can break some sites.
- Tracking Prevention: enable "Ask Websites Not to Track Me" (a polite
  signal; many sites ignore it).
- Enable "Block Hyperlink Audit Tracking" (may break some sites).
- WebRTC IP Handling: disable "Broadcast IP for Best WebRTC Performance"
  so websites cannot learn your real IP over the VPN.
- Google services: optionally disable Phishing and Malware Protection
  (Safe Browsing shares hashed URL prefixes and your IP with Google; the
  tradeoff is weaker malware protection), disable navigation-error
  resolution via Google DNS, and disable Form Autofill Assist.
- Disable automatic crash reports.
- Cookies: block third-party cookies globally, or delete site data when
  all windows are closed.
- Browsing history: set retention to Session Only.
- Downloads: do not save files to the default location without asking.
- Passwords: do not store passwords in the browser; use a password
  manager such as Proton Pass.
- Website permissions: set global defaults for camera, microphone,
  location, notifications and sensors to Block; grant per site only when
  required.

## 3. Search and DNS

- Keep search suggestions disabled in both the address field and the
  search field; partial keystrokes are otherwise sent to the engine.
- Settings > Network: configure DNS over HTTPS with a privacy-focused
  provider. With the Proton VPN system app active, DNS already travels
  through the VPN tunnel, so this is a second layer.

## 4. Search engine: Qwant

Qwant is suitable: French company, EU hosting, GDPR data controller, no
profiling, no cross-site tracking, contextual keyword-based ads only.
Caveats:

- Each query still processes your search terms and IP address (to respond
  and prevent abuse); the commitment is that this is not retained into a
  profile.
- The CNIL formally reminded Qwant of its GDPR obligations after 2019
  controls found truncated IPs and identifiers were transmitted to
  Microsoft (Bing) while described as anonymous; Qwant amended its policy
  in 2020.
- Qwant still supplements some results and image search with Bing. If
  index independence matters more than EU jurisdiction, use Brave Search
  or Mojeek instead.

Add Qwant without an extension: Settings > Search > Search Engines, add an
engine with URL `https://www.qwant.com/?q=%s&t=web`, set it as default,
then empty its Suggest URL field.

## 5. Extensions

Keep extensions minimal; each can read the pages you visit. The built-in
blocker covers network-level blocking. Optional additions: ClearURLs
(strip tracking parameters), Privacy Badger (behavioural trackers),
LocalCDN (local CDN libraries), and a password manager. Do not install
HTTPS Everywhere (retired); enable "Always Use Secure Connections"
instead. The original Manifest V2 uBlock Origin was removed from the
Chrome Web Store in 2026; Chromium browsers use Manifest V3 alternatives.

## 6. Verification

- DNS leak test (dnsleaktest.com) with the VPN connected.
- browserleaks.com, WebRTC section, to confirm no real IP exposure.
- EFF Cover Your Tracks for fingerprinting resistance.
- Vivaldi Privacy Report (shield icon) for blocked tracking attempts.
- PrivacyTests.org results are misleading for Vivaldi because its
  list-based blocking differs from what that test assumes.

## Sources

- https://help.vivaldi.com/desktop/privacy/privacy-settings/
- https://help.vivaldi.com/desktop/privacy/tracking-and-ad-blocking/
- https://help.vivaldi.com/desktop/privacy/cookies/
- https://help.vivaldi.com/desktop/privacy/security-faq/
- https://help.vivaldi.com/desktop/tools/search/
- https://vivaldi.com/blog/tips/tip-365/
- https://protonvpn.com/support/linux-vpn-setup
- https://protonvpn.com/support/linux-vpn-debian-ubuntu
- https://help.vivaldi.com/desktop/privacy/proton-vpn-for-vivaldi/
- https://help.qwant.com/hc/en-us/articles/48074932370321-Qwant-and-Your-Privacy
- https://help.qwant.com/hc/en-us/articles/48080396480273-What-data-does-Qwant-collect-when-I-perform-a-search
- https://www.cnil.fr/fr/qwant-cnil-traitement-des-donnees-personnelles-rappel-obligations-legales
