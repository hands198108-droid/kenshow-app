# 懸賞応募アプリ（kenshow-app）

> 完全無料で懸賞応募を自動化するノーコードアプリ
> Glide × Google Sheets × Make.com × Google Gemini

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-Active-brightgreen.svg)]()

## 📱 アプリの特徴

- ✅ **完全無料** - プログラミング知識不要
- ✅ **自動収集** - 懸賞サイトから最新情報を自動取得
- ✅ **AI自動コメント** - Google Geminiが応募コメントを自動生成
- ✅ **ワンクリック応募** - 「応募する」ボタンで直接応募ページへ
- ✅ **スマホ対応** - PWA化でスマートフォンにインストール可能
- ✅ **リアルタイム更新** - Make.comで自動的に最新情報を反映

---

## 🚀 今すぐ使う

### スマホでアプリをインストール

**QRコードをスキャンするか、リンクをタップしてください！**

```
🔗 https://kenshow-app.glide.me
```

![QR Code for kenshow-app](https://api.qrserver.com/v1/create-qr-code/?size=400x400&data=https://kenshow-app.glide.me)

**↑ このQRコードをスマホのカメラで撮影してください！**

### 📱 iOS / iPadOS の場合

```
1️⃣ 上記のQRコードをスマホのカメラで撮影
   （または直接リンクをタップ: https://kenshow-app.glide.me）

2️⃣ Safari ブラウザで kenshow-app.glide.me が開く

3️⃣ 下部の「共有」ボタンをタップ
   （四角から矢印が出ているアイコン）

4️⃣ メニューから「ホーム画面に追加」を選択

5️⃣ アプリ名を確認して「追加」をタップ

6️⃣ 完了！ホーム画面にアプリアイコンが表示されます
   ⟹ 次からはワンタップでアプリが起動します
```

### 🤖 Android / Chrome の場合

```
1️⃣ 上記のQRコードをスマホのカメラで撮影
   （または直接リンクをタップ: https://kenshow-app.glide.me）

2️⃣ Chrome ブラウザで kenshow-app.glide.me が開く

3️⃣ 右上のメニュー（⋮ 3点）をタップ

4️⃣ 「アプリをインストール」または「インストール」を選択
   ※機種によって表示が異なります

5️⃣ インストール画面で「インストール」をタップ

6️⃣ 完了！ホーム画面にアプリアイコンが表示されます
   ⟹ 次からはワンタップでアプリが起動します
```

### 💻 PC/Web の場合

```
ブラウザで直接アクセス:
🔗 https://kenshow-app.glide.me
```

---

## 🎯 アプリの機能

```
┌─────────────────────────────────┐
│    懸賞応募アプリ                │
├─────────────────────────────────┤
│ 📋 懸賞一覧                     │
│  ├─ Amazonギフト券5000円        │
│  ├─ iPhoneプレゼント            │
│  └─ 旅行券キャンペーン          │
│                                 │
│ 💬 AIコメント自動生成            │
│  └─ 「新商品ぜひ体験したい！」  │
│                                 │
│ 🔗 「応募する」ボタン            │
│  └─ クリックで応募ページへ      │
│                                 │
│ 📱 スマホアプリ化               │
│  └─ ホーム画面に追加可能        │
└─────────────────────────────────┘
```

## 🛠️ 使用ツール

| ツール | 用途 | 費用 |
|--------|------|------|
| **Glide** | ノーコードアプリ開発 | 無料 |
| **Google Sheets** | データ管理・保存 | 無料 |
| **Make.com** | 自動化ワークフロー | 無料 |
| **Google Gemini** | AI自動コメント生成 | 無料 |

## 📚 詳細ドキュメント

- **[セットアップガイド](docs/01-setup-guide.md)** - 初心者向け詳細手順（画面キャプチャ付き）
- **[Make.com完全設定](docs/02-make-config.md)** - 自動化シナリオのコピペ設定
- **[RSSフィード一覧](docs/03-rss-feeds.md)** - 対応する懸賞サイト
- **[よくある質問](docs/04-faq.md)** - トラブルシューティング

## 🔌 APIキー取得

### Google Gemini APIキー
1. [Google AI Studio](https://aistudio.google.com/app/apikey) にアクセス
2. 「API キーを作成」をクリック
3. 「新しいプロジェクト」→「API キーを作成」
4. キーをコピーして安全に保管

### Make.comアカウント
1. [Make.com](https://www.make.com) にアクセス
2. 「無料で始める」をクリック
3. Googleアカウントでログイン

## 📊 データ構造

Google Sheetsのカラム構成：

| A | B | C | D | E | F |
|---|---|---|---|---|---|
| タイトル | URL | 締切 | カテゴリ | AIコメント | 応募 |
| Amazonギフト券 | https://... | 2026/06/01 | ギフト券 | 新商品ぜひ... | 応募する |

## 🤖 AIコメント生成プロンプト

```
あなたは懸賞応募の達人です。

以下の商品に対して
当たりやすそうな自然なコメントを
30文字以内で作成してください。

商品名：
{{タイトル}}
```

## 💡 カスタマイズ例

### 自動収集対象を追加
- `docs/03-rss-feeds.md` でRSSフィードURLを確認
- Make.comで新しいRSSトリガーを追加

### AIプロンプトを変更
- Make.comの「Google Gemini」モジュールを編集
- プロンプトをカスタマイズ

### カテゴリを追加
- Google Sheetsに新しいカテゴリを追加
- Glideが自動的にフィルター機能を生成

## 🎓 学習パス

```
初心者向け
├─ Google Sheets基本
├─ Glide基本操作
└─ 懸賞アプリ作成

中級者向け
├─ Make.comの自動化
├─ Google Gemini API
└─ RSS自動収集

上級者向け
├─ カスタムコード追加
├─ データベース連携
└─ Slack通知機能
```

## 📈 拡張機能（将来版）

- [ ] Claude API連携（より高度なコメント生成）
- [ ] Playwright連携（ブラウザ自動操作）
- [ ] 応募履歴管理
- [ ] 当選通知機能
- [ ] Slack/Line通知
- [ ] モバイルアプリ化（iOS/Android）

## 🤝 貢献

改善提案やバグ報告は、Issuesでお知らせください！

```bash
# リポジトリをフォーク
git clone https://github.com/hands198108-droid/kenshow-app.git

# 新しいブランチを作成
git checkout -b feature/your-feature

# コミット
git commit -am 'Add new feature'

# プッシュ
git push origin feature/your-feature
```

## 📝 ライセンス

MIT License - 詳細は [LICENSE](LICENSE) を参照してください

## 🔗 関連リンク

- [Glide公式](https://www.glideapps.com/)
- [Make.com公式](https://www.make.com/)
- [Google AI Studio](https://aistudio.google.com/)
- [Google Sheets](https://sheets.google.com/)

## 📧 サポート

質問や問題がある場合は、Issues を作成してください。

---

**作成日**: 2026-05-11  
**バージョン**: 1.0.0  
**ステータス**: 活発に開発中 ✨

---

**[🚀 今すぐアプリを開く →](https://kenshow-app.glide.me)**