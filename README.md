# Flypix Agent

Flypix Agent connects cameras and watched export folders on Windows or macOS to
Flypix Cloud. Configure and monitor the computer from:

```text
https://www.flypix.app/dashboard/agents
```

## Download

| Platform | Download | Requirements |
|---|---|---|
| Windows 10/11 x64 | [Download Windows installer](https://github.com/Flypix-app/flypix-agent/releases/latest/download/Flypix-Agent-Windows-x64.exe) | 64-bit Windows |
| macOS Apple Silicon | [Download macOS package](https://github.com/Flypix-app/flypix-agent/releases/latest/download/Flypix-Agent-macOS-arm64.pkg) | Apple M1 or newer |

All published installers are available on the
[Releases page](https://github.com/Flypix-app/flypix-agent/releases).

## Installation

### Windows

1. Download and run `Flypix-Agent-Windows-x64.exe`.
2. Flypix Agent starts automatically.
3. Your browser opens the Flypix pairing page.
4. Sign in and approve the displayed computer.

### macOS

1. Download and open `Flypix-Agent-macOS-arm64.pkg`.
2. Complete the Installer steps.
3. Flypix Agent starts automatically after login.
4. Sign in to Flypix and approve the displayed computer.

## Automatic updates

Flypix Agent checks this repository for stable releases at startup and every six
hours. Before installing an update, it verifies:

- the Ed25519 signature of the update manifest;
- the SHA-256 checksum of the installer;
- the requested operating system and CPU architecture.

Windows applies verified updates silently. macOS opens the verified package and
asks the user to approve installation.

## Security

- Flypix Agent initiates outbound HTTPS connections to `api.flypix.app`.
- It does not expose a remote shell.
- Each computer receives its own revocable device credential.
- Update signing keys and source code are not stored in this distribution
  repository.

For support, visit [flypix.app](https://www.flypix.app).

---

## ภาษาไทย

Flypix Agent ใช้เชื่อมกล้องและโฟลเดอร์ส่งออกภาพบน Windows หรือ macOS เข้ากับ
Flypix Cloud หลังติดตั้ง ระบบจะเปิด Browser เพื่อเชื่อมเครื่องกับบัญชี Flypix
และสามารถตั้งค่าจากหน้า
[Flypix Agents](https://www.flypix.app/dashboard/agents) ได้โดยตรง

Repository นี้ใช้สำหรับเผยแพร่ไฟล์ติดตั้งและระบบ Auto Update เท่านั้น
ไม่มี Source Code ของ Flypix Agent

