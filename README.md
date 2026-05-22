# 美容室楼蘭 静的ホームページ

長野市三輪の美容室「美容室楼蘭 / Hair Salon Loulan」の静的HTMLサイトです。
Netlify、Vercel、GitHub Pages のいずれでも公開できます。

## 公開用ファイル構成

```text
.
├── index.html
├── styles.css
├── README.md
└── assets/
    ├── loulan-logo-small.png
    └── salon-hero.jpg
```

`index.html` からのローカル参照はすべて相対パスです。

- CSS: `styles.css`
- ヒーロー画像: `assets/salon-hero.jpg`
- ロゴ画像: `assets/loulan-logo-small.png`

## Netlifyでドラッグ&ドロップ公開

1. このフォルダを開きます。
2. `index.html`、`styles.css`、`assets/`、`README.md` が同じ階層にあることを確認します。
3. Netlifyの管理画面で `Add new site` から `Deploy manually` を選びます。
4. このフォルダ全体をドラッグ&ドロップします。
5. 発行されたURLでトップページが表示されることを確認します。

## Vercelで公開

1. このフォルダをGitHubなどのリポジトリに配置します。
2. Vercelで `Add New Project` から対象リポジトリを選びます。
3. Framework Preset は `Other` のままで公開できます。
4. Build Command は空、Output Directory も空または `.` のままで問題ありません。

## GitHub Pagesで公開

1. このフォルダ内容をリポジトリのルートに置きます。
2. GitHubの `Settings` から `Pages` を開きます。
3. Source を `Deploy from a branch` にします。
4. Branch は `main`、Folder は `/root` を選びます。
5. 公開URLで `index.html` が表示されることを確認します。

## 公開後チェックリスト

- トップページが表示される
- 店内写真 `assets/salon-hero.jpg` が表示される
- ロゴ `assets/loulan-logo-small.png` が表示される
- Instagramリンクが `https://www.instagram.com/loulan_nagano/` に遷移する
- 電話ボタンがスマホで `026-235-6155` に発信できる
- スマホ幅でCTAボタンが押しやすい大きさになっている
- 住所が `〒380-0803 長野県長野市三輪4-3-11 2階` になっている
- ページタイトルが `美容室楼蘭 | 長野市三輪のヘアサロン` と表示される
- ブラウザの開発者ツールで404になっている画像やCSSがない
- LighthouseでSEO、Accessibility、Performanceに重大な赤色エラーがない

## メモ

構造化データとOG画像は公開先URLが未確定でも壊れにくいよう、公式Wix上のロゴ画像URLを使用しています。
