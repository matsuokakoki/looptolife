# Loop2Life website

## 紹介動画

https://github.com/user-attachments/assets/fe49f429-975d-4403-9842-cfcbb2355b85

A static website presenting Loop2Life, a student initiative in Laos that aims to reuse plastic waste in ecobricks and school furniture while supporting environmental education. The site communicates the project and its goals; figures shown are targets, not verified outcomes.
Loop2Lifeは、ラオスでプラスチック廃棄物をエコブリックと学校用家具に活かし、環境教育へつなげる学生企画です。このrepoは企画を英語で伝える**静的Webサイト**の実装です。

**Status:** Webサイトは公開中。サイトの数値は**目標**であり、現地ワークショップや家具製作の達成実績を示しません（2026-09-23時点）。  
**Stack:** HTML, CSS, JavaScript。ビルド処理・バックエンドはありません。
**Demo:** https://matsuokakoki.github.io/looptolife/

## Purpose and contribution

プラスチックの課題、学習活動、エコブリックの作り方、計画と目標を一つのページで説明します。このrepoで確認できる制作物は`index.html`と`style.css`によるサイトです。企画・文章・写真・画像の共同制作における個人の担当範囲は、本人と関係者の確認が必要なため、現時点で単独制作とは主張しません。

## View locally

`index.html`をブラウザで開きます。HTML/CSSと同じフォルダに3枚の画像が必要です。公開ページのリンクは上記を参照してください。自動テスト・CIは現在ありません。

## Structure

- `index.html`: 企画説明、エコブリック手順、目標、予定、SNSリンク。
- `style.css`: レイアウトとレスポンシブスタイル。
- `box.jpg`, `logo.jpg`, `howtomakeecobrick.png`: ページで使う画像。

## Status and limitations

ページには35人以上の研修、120–150個のエコブリック、20 kg以上のプラスチック回収等が**目標**として載っています。2026年後半以降のタイムラインは計画です。実施実績として引用する場合は、日付・実測・関係者の確認後に更新してください。建築用途での安全性や耐久性をこのWebサイトは検証していません。

## Eco Activity Box

`eco-activities/` に、ラオス語を初期表示とする英語切替対応の活動ページを追加しています。8種類の活動、10件のTikTok投稿（動画9件・写真1件）、準備・制作チェック、完了スタンプ、QRコード、印刷用ポスターがあります。詳細と更新方法は [`eco-activities/README.md`](eco-activities/README.md) を参照してください。
