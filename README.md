# TeechPlus VPN — OpenVPN Android build

This project builds a real Android OpenVPN client by building the upstream **OpenVPN for Android (ics-openvpn)** source, with the launcher label changed to **TeechPlus VPN**. It uses the upstream VPNService/OpenVPN engine; it is not a mock UI and it does not depend on a second VPN app.

## Important, honest scope

- The APK is built from the upstream OpenVPN for Android app and contains its real OpenVPN engine.
- The six supplied VPNGate `.ovpn` profiles are included in this repository under `profiles/` as separate files. The initial build does **not** silently auto-import them into the app's private profile database. Import a profile in TeechPlus VPN using the app's Import Profile action, then connect and approve Android's VPN permission.
- The upstream app UI is retained in this first engine-enabled build. A custom TeechPlus server-picker screen and live dashboard are a later UI-development stage; this package must not be described as already having that custom screen.
- A successful APK build does not prove that a third-party free server is online. Server uptime, speed, and privacy are controlled by the operators.
- The supplied files include CA certificate material. Keep this repository **Private** unless you have checked that you are allowed to publish the profiles.

## Build with GitHub Actions

1. Create a **Private** GitHub repository named `TeechPlusVPN`.
2. Extract this ZIP and upload the *contents* of this folder to the repository root (including the hidden `.github` folder).
3. Open **Actions** and run **Build TeechPlus VPN**.
4. When the workflow finishes, open the run's **Artifacts** section.
5. Download `TeechPlusVPN-APK` for the installable APK and `TeechPlusVPN-Profiles` for the six `.ovpn` files.
6. Install the APK on your Android phone. In TeechPlus VPN, import one `.ovpn` profile from the phone's Downloads folder, save it, then tap it to connect.

## Included profiles (exact source filenames)

- `vpngate_vpn435819101.opengw.net_udp_1588.ovpn` — UDP / 1588
- `vpngate_vpn435819101.opengw.net_tcp_1845.ovpn` — TCP / 1845
- `vpngate_vpn194891947.opengw.net_udp_1204.ovpn` — UDP / 1204
- `vpngate_vpn194891947.opengw.net_tcp_1301.ovpn` — TCP / 1301
- `vpngate_125.3.239.35_udp_1204.ovpn` — UDP / 1204
- `vpngate_125.3.239.35_tcp_1301.ovpn` — TCP / 1301

The labels above preserve the original host/protocol/port identity. They are not verified as currently online.

## Licensing

This build uses the upstream `schwabe/ics-openvpn` project. Its source is GPL-licensed (with additional terms described upstream). If you distribute this modified application, you must comply with the applicable GPL source-distribution and notice requirements. This repository's workflow fetches upstream source at build time; keep the corresponding upstream source and your modifications available when distributing binaries. Review upstream `doc/LICENSE.txt` and `doc/README.txt` before public release.

Upstream: https://github.com/schwabe/ics-openvpn
Release pinned by this workflow: `v0.7.69`
