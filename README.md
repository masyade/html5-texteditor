# 書々 KakiKaki — HTML5 Text & Markdown Editor

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![GitHub Pages](https://img.shields.io/badge/Demo-Open%20Editor-brightgreen)](https://masyade.github.io/html5-texteditor/texteditor.html)

**English** | [日本語](#日本語)

A standalone, single-file HTML5 text and Markdown editor that runs completely in your browser with zero external runtime dependencies.

- **Launch Editor:** [**Open 書々 KakiKaki (`texteditor.html`)**](https://masyade.github.io/html5-texteditor/texteditor.html)
- **Repository:** [masyade/html5-texteditor](https://github.com/masyade/html5-texteditor)

## Features

- **Single-file & Zero Telemetry:** No external fonts, CDNs, or analytics. All editing stays on your device.
- **Offline / Online Preview Guard:** HTML preview blocks external resources by default via Content Security Policy (`Offline` mode). You can toggle `Online` mode when needed.
- **Bilingual UI (JA / EN):** Automatically detects your browser language, with a manual toggle button in the top bar.
- **File Handling:** Open/save local files via File System Access API (with download fallback), drag & drop, multi-tab editing, and auto-detect UTF-8 / Shift-JIS.
- **Editing Essentials:** Syntax highlighting (Markdown, JSON, JS, Python, etc.), regex find & replace, minimap, line numbers, word wrap, undo/redo, and dark (`Ink`) / light (`Paper`) themes.

> **Note:** Use one window at a time. A second window does not cache its edits (in browsers with Web Locks); without that support, windows can overwrite each other.

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl / Cmd + S` | Save to file |
| `Ctrl / Cmd + Shift + S` | Save As / Relink file |
| `Ctrl / Cmd + F` | Find & Replace |
| `Ctrl / Cmd + G` | Go to Line |
| `Tab` / `Shift + Tab` | Indent / Outdent |

## Disclaimer & AI-Generated Notice

This application was built with the assistance of AI (Large Language Models).  
It is provided **"AS IS" without warranty of any kind**, express or implied. The author assumes **no liability or responsibility** for any data loss, errors, or damages arising from its use. Please keep backups of important files.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).

## Author

- **Masaki Hatada** — [@masyade](https://github.com/masyade)

---

## 日本語

ブラウザ単体で動作する、外部依存ゼロの単一ファイル HTML5 テキスト／Markdown エディタ **「書々 KakiKaki」** です。

- **エディタを開く:** [**書々 KakiKaki を起動 (`texteditor.html`)**](https://masyade.github.io/html5-texteditor/texteditor.html)
- **リポジトリ:** [masyade/html5-texteditor](https://github.com/masyade/html5-texteditor)

### 主な特徴

- **単一ファイル＆外部通信ゼロ:** 外部 CDN・Web フォント・解析タグを一切含みません。編集データはブラウザ内（ローカルキャッシュ）とローカルファイルのみで扱います。
- **プレビューのオフライン保護:** HTML プレビューは初期状態で **オフライン（CSP により外部画像・通信を遮断）** になっており、必要に応じてオンラインへ切り替えできます。
- **日本語 / English 両対応:** ブラウザの言語設定から自動判定し、右上のボタンでいつでも切り替え可能です。
- **ローカルファイル操作:** File System Access API による上書き保存（非対応ブラウザはダウンロード）、ドラッグ＆ドロップ読込、複数タブ、UTF-8 / Shift-JIS 自動判定に対応しています。
- **編集機能:** シンタックスハイライト、正規表現検索＆置換、ミニマップ、行番号、折り返し、Undo / Redo、ダーク（墨）/ ライト（紙）テーマ切替を備えています。

> **注意:** ウィンドウは1つで使ってください。2つ目のウィンドウの編集はキャッシュされません（Web Locks 非対応のブラウザでは、互いに上書きする可能性があります）。

### 免責事項・AI生成に関する表記

本アプリは **AI（大規模言語モデル）を活用して作成** されています。  
ソフトウェアは **現状のまま（AS IS）無保証** で提供されます。本アプリの使用によって生じたいかなるデータ損失・不具合・損害についても、作者は一切の責任を負いません。重要なファイルは必ず別途バックアップを取ってください。

### ライセンス

[Apache License, Version 2.0](LICENSE) の下で公開されています。

### 作者

- **Masaki Hatada** — [@masyade](https://github.com/masyade)
