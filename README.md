# 稼働記録（Windows版）

作業の開始と終了を記録して、稼働時間を残す小さなWindowsアプリです。アカウント登録やネット接続は不要で、記録はお使いのPCの中だけに保存されます。

紹介ページ：https://iid.systems/ja/worklog/

## ダウンロード

[Releases](https://github.com/kotaroyamame/worklog-windows/releases/latest) から `WorkLog-Setup-<バージョン>.exe` をダウンロードしてください。

- 対応：Windows 10 / 11（64ビット）
- 画面は日本語です。

## インストール時の表示について

電子署名をしていないため、「WindowsによってPCが保護されました」と表示されることがあります。「詳細情報」を押し、「実行」で進めてください。管理者権限は不要です。

## 記録の保存先

```
%APPDATA%\WorkLog\records.json          現在の記録
%APPDATA%\WorkLog\records.backup.json   直前の保存内容
```

記録はPCの外へ送信しません。アンインストールしても記録のファイルは残ります。

## お問い合わせ

IID.systems　info@iid.systems

このリポジトリは配布用です。ソースコードは含みません。

---

# WorkLog for Windows

A small Windows app that records when you start and stop work and keeps your working time. No account or internet connection is needed; records stay on your PC. The user interface is in Japanese.

Download the installer from [Releases](https://github.com/kotaroyamame/worklog-windows/releases/latest). Windows 10 / 11 (64-bit). The installer is not code-signed, so Windows SmartScreen may show a warning: choose "More info", then "Run anyway".

Publisher: IID.systems (info@iid.systems)
