# J&U.Content Website

GitHub Pagesでそのまま公開できる、J&U.Content向けの静的ホームページです。

## ファイル構成

```text
ju_content_pro_site/
├── index.html              # トップページ
├── tokushoho.html          # 特定商取引法に基づく表記
├── privacy.html            # プライバシーポリシー
├── 404.html                # 404ページ
├── robots.txt              # クローラー向け設定
├── sitemap.xml             # サイトマップ。公開URLに差し替え推奨
├── .nojekyll               # GitHub Pages用
└── assets/
    ├── css/style.css       # デザイン
    ├── js/main.js          # メニュー・アニメーション
    └── img/                # ロゴ・OGP画像
```

## 反映済みの情報

以下の情報を反映済みです。

```text
運営責任者：西本 晃樹
メールアドレス：pumajdj@gmail.com
公開URL：https://reiko2ch-maker.github.io/J-U.Content/
```

所在地と電話番号は、バーチャルオフィス・事業用電話番号の取得後に差し替える前提の自然な表記にしています。

## GitHub Pagesで公開する手順

1. GitHubで新しいリポジトリを作成
   - 例：`ju-content-site`
2. このフォルダ内のファイルをすべてアップロード
3. GitHubのリポジトリで `Settings` → `Pages` を開く
4. `Build and deployment` の `Source` を `Deploy from a branch` に設定
5. `Branch` を `main`、フォルダを `/root` にして保存
6. 数分後に公開URLが発行されます

## 独自ドメインを使う場合

独自ドメインを取得後、GitHub Pagesの `Custom domain` に入力します。

例：

```text
ju-content.com
www.ju-content.com
```

ドメインを使う場合は、必要に応じて `CNAME` ファイルを追加してください。まだドメインが決まっていない場合は、このままで問題ありません。

## 審査用に使う場合の注意

- 事業内容は「安全なAI活用」「GPTs設計」「自動化システム開発」「業務支援・販売活動支援ツール制作」に寄せた表現にしています。
- 「誰でも稼げる」「成果保証」「高収益保証」などの表現は入れていません。
- 特商法ページの所在地・電話番号は、バーチャルオフィス契約および事業用電話番号取得後に正式情報へ差し替えてください。
- 返金・キャンセル条件は、実際の販売ページ・決済前確認画面にも同じ内容を明記してください。

## カスタマイズ

### 色を変えたい場合

`assets/css/style.css` の先頭にある `:root` を編集します。

```css
:root {
  --primary: #2563eb;
  --accent: #06b6d4;
  --navy: #0f172a;
}
```

### 問い合わせ先を変える場合

問い合わせ先は `pumajdj@gmail.com` を反映済みです。変更する場合は `mailto:pumajdj@gmail.com` と `pumajdj@gmail.com` を検索して差し替えてください。

### 料金目安を変える場合

`index.html` の `Pricing` セクションを編集してください。

---

© J&U.Content. All rights reserved.


## 最新ロゴ反映版について

このZIPでは、生成したJ&U.Contentのプロ仕様ロゴを `assets/img/logo-pro-full.png` として追加し、ヘッダー、ヒーローエリア、フッター、OGP画像に反映しています。

追加された主な画像ファイル：

```text
assets/img/logo-pro-full.png              透過背景のメインロゴ
assets/img/logo-pro-full-white.png        白背景互換のメインロゴ
assets/img/logo-pro-icon.png              アイコン単体
assets/img/logo-pro-generated-source.png  生成元ロゴ画像
assets/img/ogp.png                        SNS共有用画像
```

ロゴを差し替える場合は、同じファイル名で上書きすればサイト全体に反映されます。
