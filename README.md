<p align="center">
  <img src="res/128x128.png" width="96" alt="Nullpoint icon">
</p>

<h1 align="center">Nullpoint</h1>

<p align="center">
  A personalized remote desktop app based on <a href="https://github.com/rustdesk/rustdesk">RustDesk</a>.<br>
  <b>English</b> · <a href="README.pt-BR.md">Português</a> · <a href="README.es.md">Español</a>
</p>

---

## About

Nullpoint is a fork of RustDesk 1.5.5 with its own look, set up and tested for unattended access on Linux with Wayland. It keeps the RustDesk protocol, so it connects to and from regular RustDesk clients.

> Nullpoint is an independent project. It is not affiliated with or endorsed by RustDesk or Purslane Tech Pte. Ltd.

## What's different from RustDesk

- **Visual identity:** new icon and logo, a purple palette for the dark theme, a soft lilac light theme and purple notice cards.
- **Nullpoint name across the interface:** window title, tray, About page and every translation. Texts that refer to the real RustDesk (its public network, RustDesk Server Pro, the credits) keep the original name.
- **Unattended access on Wayland:** uses RustDesk's DRM/KMS screen capture (libdrmtap), so the computer can be reached with nobody in front of it: with the session open, with the screen locked, and at the login screen after a reboot.
- **No upstream update notices:** Nullpoint has no update channel of its own yet, so RustDesk update checks are turned off.
- **Credits on the About page:** "Based on RustDesk", the license and a link to this source code.

Technical identifiers (package name, binary, config folder, system service) stay as `rustdesk` on purpose. Changing them would break compatibility and make it harder to follow RustDesk updates.

## Tested on

- Ubuntu 26.04 LTS (GNOME, Wayland session)
- AMD Radeon 610M with Mesa 26.2, libdrmtap 0.6.1
- Connections from RustDesk 1.4.9 on Android

## Building

Nullpoint builds the same way as RustDesk. First install the dependencies from the [RustDesk build guide](https://rustdesk.com/docs/en/dev/build/), plus `meson` and `ninja` for libdrmtap, and `flutter_rust_bridge_codegen` 1.80.1 with `cargo-expand` (the exact versions are in `.github/workflows/bridge.yml`). Then:

```bash
git clone --recurse-submodules https://github.com/KawaDavid/nullpoint.git
cd nullpoint

# The project expects Flutter 3.24.5
export PATH="/path/to/flutter-3.24.5/bin:$PATH"
# Needed with GCC 15
export CXXFLAGS="-include cstdint"

# Generate the Rust <-> Flutter bridge (also needed after every RustDesk sync)
(cd flutter && flutter pub get)
flutter_rust_bridge_codegen --rust-input ./src/flutter_ffi.rs \
  --dart-output ./flutter/lib/generated_bridge.dart \
  --c-output ./flutter/macos/Runner/bridge_generated.h

python3 build.py --flutter
```

This creates `rustdesk-1.5.5.deb`. DRM capture is built in by default; `--no-drm` builds without it.

## Installing

```bash
sudo apt install ./rustdesk-1.5.5.deb
```

The package replaces a regular `rustdesk` install and the older `rustdesk-unattended-wayland` package. The app shows up as Nullpoint in the app menu. If the dock shows a generic icon right after installing, log out and back in.

## Setting up unattended access

1. Install the package above. The system service starts on its own.
2. On the home screen, click **Enable** on the Wayland notice to turn on DRM screen capture. The notice disappears once it is on.
3. Go to **Settings → Security**, unlock the security settings, set a strong permanent password (12 characters or more) and choose to accept sessions via password.
4. Turn on two-factor authentication.
5. Check that the service is running:

   ```bash
   systemctl is-active rustdesk    # should print "active"
   systemctl is-enabled rustdesk   # should print "enabled"
   ```

## Known behavior

- **Login screen:** when you connect at the login screen after a reboot, the connection drops once the user logs in ("Connection reset by peer"). Reconnect and it works normally.
- **Stopping the service:** the Stop button in Settings and the stop option in the tray turn the service off and disable it, which ends unattended access. The app saves this choice in its config as `stop-service = 'Y'`, and the service keeps turning itself off while it is there, even after reinstalling the package. Start it again in **Settings → General → Service**. If the service stays disabled, close the app and fix the option by hand:

   ```bash
   pkill -u "$USER" -x rustdesk
   sudo sed -i "s/^stop-service = 'Y'/stop-service = 'N'/" /root/.config/rustdesk/RustDesk2.toml ~/.config/rustdesk/RustDesk2.toml
   sudo systemctl enable --now rustdesk
   ```

## Security

Anyone with your ID and password can control your computer, so use a strong password and two-factor authentication, and never share screenshots that show both.

Nullpoint is based on RustDesk 1.5.5 and does not receive RustDesk security fixes automatically. They are brought in by syncing this fork with the original project.

## License and credits

Nullpoint is licensed under the [GNU AGPL-3.0](LICENCE), the same license as RustDesk. The original code is copyright of Purslane Tech Pte. Ltd. and the RustDesk contributors. The RustDesk name belongs to its owners and is used here only to credit the original project.
