# Aibex

**Aibex** is a macOS app for working with AI coding agents across several projects at once: each
project gets its own tab, the agent's replies and diffs are easy to read, and every change is
reviewed before it lands. Learn more on the product page:
[zaseeta.com/aibex](https://zaseeta.com/aibex/) (English:
[zaseeta.com/aibex/index-en.html](https://zaseeta.com/aibex/index-en.html)).
How to use it, from opening a folder to troubleshooting, is in the
[User Guide](https://zaseeta.com/aibex/user-manual-en.html).

日本語は[下](#aibex-日本語)にあります。

## What this repository is

This repository **does not contain the source code**. Aibex's source is not public.
It exists for two things only:

- [Releases](https://github.com/object-zaseeta/Aibex/releases) — the downloads: the DMG for new
  installs, and the signed update archive that the app itself fetches.
- [Issues](https://github.com/object-zaseeta/Aibex/issues) — questions, bug reports and feedback,
  in English or Japanese.

## Download and requirements

- Get the latest `Aibex_<version>_aarch64.dmg` from
  [Releases](https://github.com/object-zaseeta/Aibex/releases/latest), open it and drag Aibex to
  Applications.
- **Apple Silicon Macs only**, **macOS 26 or later**. The app is signed with a Developer ID and
  notarized by Apple.
- Aibex drives the AI through tools you bring yourself: `node`, `pnpm` and the `claude` command-line
  tool must be installed and on your `PATH`. On first launch, Aibex downloads the agent runtime
  it needs after asking you.

## Price and trial

- Every feature is free for **7 days**, once per Mac, counted from the day you first start Aibex.
  After that, Aibex asks for a license key.
- A license key is a **one-time purchase of $19.99** (¥3,000 in Japan, tax included). Buy it from
  **Buy** in the app; the key arrives by email.
- One key works on **up to three Macs**. To use it on another Mac, press **Deactivate This Mac**
  under **License** in the settings.
- **Every 1.x update is free**; a 2.0 would be sold separately. We will not switch off the 1.x you
  have, but if a change on Claude's side stops an old version from working, we may ask you to
  update to a newer 1.x instead of fixing the old one.
- If you used the beta, your 7-day trial starts on the day you update to 1.0.0.

## Updates and network

- Aibex checks GitHub for a newer version when it starts and once a day, downloads it in the
  background, and offers a one-click restart.
- Aibex itself connects to two places: GitHub, for that update check against this repository's
  Releases, and Polar, to activate and check your license key (once you have entered a key, at
  each launch). Everything else — the agent's traffic — goes through the tools you brought.
- Third-party notices are inside the app: **About Aibex** in the menu bar.

---

# Aibex（日本語）

**Aibex** は、複数のプロジェクトで AI のコーディングエージェントを同時に使うための macOS アプリです。
プロジェクトごとにタブを持ち、エージェントの返答と差分を読みやすく出し、変更は取り込む前に必ず確かめます。
くわしくは製品ページ [zaseeta.com/aibex](https://zaseeta.com/aibex/) をご覧ください。
フォルダを開くところから困ったときまでの使い方は、[Aibex の使い方](https://zaseeta.com/aibex/user-manual.html)にまとめています。

## このリポジトリについて

このリポジトリに**ソースコードは置いていません**（Aibex のソースは公開していません）。
置いているのは Releases と Issues の 2 つだけです。

- [Releases](https://github.com/object-zaseeta/Aibex/releases) — ダウンロード。新しく入れる人のための DMG と、
  アプリが自分で取りに来る署名つきの更新の書庫。
- [Issues](https://github.com/object-zaseeta/Aibex/issues) — 質問・不具合の報告・ご意見。日本語でも英語でも。

## ダウンロードと動作の前提

- [Releases](https://github.com/object-zaseeta/Aibex/releases/latest) から最新の `Aibex_<version>_aarch64.dmg` を取り、
  開いて Aibex を Applications に入れてください。
- **Apple Silicon の Mac のみ**、**macOS 26 以降**。アプリは Developer ID で署名し、Apple の公証を受けています。
- AI は持ち込みの道具で動かします。`node`・`pnpm`・`claude` のコマンドラインツールを入れて、`PATH` から
  使える状態にしておいてください。初回の起動で、必要なエージェントのランタイムを確かめてから取得します。

## 価格と試用

- **7 日間**は無料で、すべての機能を試せます。
  試用は Mac ごとに 1 回で、Aibex を初めて起動した日から数えます。
  そのあとはライセンスキーが要ります。
- ライセンスキーは **$19.99（日本は ¥3,000 税込み）の買い切り**です。
  アプリの［購入する］から買えて、キーはメールで届きます。
- 1 つのキーで **Mac 3 台まで**使えます。
  別の Mac で使うときは、設定の「ライセンス」で［この Mac の有効化を外す］を押してください。
- **1.x の更新は無料**です。
  2.0 を出すときは別売りにします。
  お持ちの 1.x を、こちらから使えなくすることはしません。
  ただし、Claude の側が変わって古い版が動かなくなったときは、その版を直さず、新しい 1.x への更新をお願いすることがあります。
- ベータ版をお使いの方は、1.0.0 に更新した日から 7 日間の試用が始まります。

## 更新と通信

- Aibex は起動時と 1 日 1 回、新しい版があるかを確かめ、裏でダウンロードしてから「再起動して更新」を出します。
- Aibex 自身がつなぐ先は 2 つです。
  更新の確かめでは、この Releases を見に GitHub につなぎます。
  ライセンスキーの有効化と確認では Polar につなぎます（キーを入れたあと、起動のたびに確かめます）。
  それ以外の通信（エージェントのやり取り）は、持ち込んだ道具のものです。
- 権利表記はアプリの中にあります（メニューバーの **About Aibex**）。
