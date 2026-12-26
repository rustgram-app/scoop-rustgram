# Rustgram bucket for Scoop

[Rustgram](https://github.com/murmaider227/rustgram) is an unofficial Telegram desktop client written in Rust,
ported from Telegram Desktop. It is pre-release software.

```powershell
scoop bucket add rustgram https://github.com/rustgram-app/scoop-rustgram
scoop install rustgram/rustgram
```

The manifest points at the portable zip of the newest release and checks its SHA-256. Your profile is kept in
`%APPDATA%\Rustgram`, so updates and `scoop uninstall` do not touch it.

Rustgram is licensed under GPL-3.0-or-later with the OpenSSL exception. It is not affiliated with Telegram.
