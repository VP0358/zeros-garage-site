# ZEROS GARAGE — 中古車買取・販売サイト

栃木県小山市・岩手県矢巾町の中古車買取・販売店「**ZEROS GARAGE**」のコーポレートサイト。

## 📁 ファイル構成

```
/
├─ index.html          … トップページ
├─ privacy.html        … プライバシーポリシー
├─ thanks.html         … 問い合わせ送信完了ページ
├─ assets/
│   └─ hero-car.jpg    … ヒーロービジュアル
├─ CNAME               … 独自ドメイン設定(zeros-garage.jp)
└─ README.md
```

## 🏢 運営

- **CLAIRホールディングス株式会社** / 中古車買取・販売部門
- 〒323-0812 栃木県小山市大字土塔247-64 大和ビルパート4-101号室
- 支店/販売店: 岩手県紫波郡矢巾町大字西徳田6-145-2
- TEL: 0285-37-8603
- Email: zeros@c-p.link

## 🌐 公開設定

- **公開先**: GitHub Pages
- **独自ドメイン**: `zeros-garage.jp`

### 独自ドメインのDNS設定(ドメイン取得業者側で設定)

以下の**Aレコード**を`zeros-garage.jp`に設定してください:

| タイプ | 名前 | 値 |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | vp0358.github.io |

DNS反映後、GitHubリポジトリの `Settings → Pages → Custom domain` に `zeros-garage.jp` を入力してください。

## 📮 問い合わせフォーム(Formsubmit)

`index.html` の `<form action>` に **Formsubmit** を使用しています。
- 送信先: `zeros@c-p.link`
- **初回のみ**: フォームから一度テスト送信 → 届いた確認メール内のリンクをクリックして有効化してください
- 有効化以降、フォーム送信がすべて `zeros@c-p.link` に自動転送されます

## 📊 Google Analytics 4

`index.html` の下記プレースホルダーを**実測定ID**に置き換えてください:

```html
G-XXXXXXXXXX  ← 2箇所
```

GA4管理画面から「測定ID」(G-で始まる文字列)を取得できます。

## 🖼 OGP画像

`assets/hero-car.jpg` を OGP画像として設定済み。差し替える場合は同じパスに上書きしてください。
