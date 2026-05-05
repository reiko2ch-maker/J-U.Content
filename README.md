# J&U.Content Website

GitHub Pagesでそのまま公開できる、J&U.Content向けの静的ホームページです。

今回の最新版では、生成したロゴをサイト内に反映し、実態に合わせて「安全なAI活用」「GPTs設計」「販売活動支援ツール」「業務効率化ツール」「デジタル教材・テンプレート制作」の表現へ調整しています。

## ファイル構成

```text
ju_content_latest_with_logo/
├── index.html                       # トップページ
├── tokushoho.html                   # 特定商取引法に基づく表記
├── privacy.html                     # プライバシーポリシー
├── 404.html                         # 404ページ
├── robots.txt                       # クローラー向け設定
├── sitemap.xml                      # サイトマップ。公開URLに差し替え推奨
├── .nojekyll                        # GitHub Pages用
└── assets/
    ├── css/style.css                # デザイン
    ├── js/main.js                   # メニュー・アニメーション
    └── img/
        ├── ju-logo-main.png         # ヒーロー表示用ロゴ
        ├── ju-logo-mark.png         # ヘッダー/フッター用ロゴマーク
        ├── ju-logo-original-whitebg.png # 元ロゴ画像
        ├── favicon.png              # ファビコン
        ├── ogp.png                  # SNS共有用画像
        ├── logo.svg                 # 旧ロゴ素材
        ├── favicon.svg              # 旧ファビコン素材
        └── ogp.svg                  # 旧OGP素材
```

## まず差し替える箇所

以下の文字列を検索して、実際の情報に変更してください。

```text
contact@example.com
【運営責任者名を記載】
【契約手続き完了後、事業用住所を記載】
【事業用電話番号を記載】
【公開後のURLを記載】
https://example.com/
```

`index.html` 内の構造化データにも `https://example.com/` が入っています。独自ドメインまたはGitHub PagesのURLに差し替えてください。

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

- 事業内容は「安全なAI活用」「GPTs設計」「販売活動支援ツール」「業務効率化ツール」「デジタル教材・テンプレート制作」に寄せています。
- 実態とズレないように、販売活動支援・補助ツール・テンプレート制作の表現も入れています。
- 「誰でも稼げる」「成果保証」「案件獲得保証」「高収益保証」などの表現は入れていません。
- 特商法ページには仮の項目があります。バーチャルオフィス契約後、正式な所在地・電話番号・メールアドレスへ差し替えてください。
- 返金・キャンセル条件は、実際の販売ページ・決済前確認画面にも同じ内容を明記してください。

## ロゴの差し替え

トップページのヒーロー部分は `assets/img/ju-logo-main.png` を使用しています。
ヘッダーとフッターは `assets/img/ju-logo-mark.png` を使用しています。

別ロゴに変更する場合は、同じファイル名で上書きすればHTMLを変更せずに反映できます。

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

`mailto:contact@example.com` と `contact@example.com` を検索して差し替えてください。

### 料金目安を変える場合

`index.html` の `Pricing` セクションを編集してください。

---

© J&U.Content. All rights reserved.
