# 貢献ガイドライン

> kenshow-app プロジェクトへの貢献方法

## 🤝 貢献の種類

### 🐛 バグ報告

```
1. GitHub Issues を開く
2. 「New Issue」→「Bug report」
3. 以下を記入：
   - 問題の説明
   - 再現手順
   - 期待される動作
   - 実際の動作
   - 環境情報（OS、ブラウザ等）
```

### 💡 機能リクエスト

```
1. GitHub Issues を開く
2. 「New Issue」→「Feature request"
3. 以下を記入：
   - 機能の説明
   - ユースケース
   - 実装方法の提案（あれば）
```

### 📝 ドキュメント改善

```
1. リポジトリをフォーク
2. docs/ フォルダの該当ファイルを編集
3. Push
4. Pull Request を作成
```

### 🔧 コード改善

```
1. リポジトリをフォーク
2. 新しいブランチを作成
   git checkout -b feature/your-feature
3. コミット
   git commit -am 'Add feature'
4. Push
   git push origin feature/your-feature
5. Pull Request を作成
```

## 📋 Pull Request 手順

### ステップ 1: フォーク

```bash
git clone https://github.com/your-username/kenshow-app.git
cd kenshow-app
```

### ステップ 2: ブランチ作成

```bash
git checkout -b feature/your-feature-name
```

### ステップ 3: コミット

```bash
git add .
git commit -m "Add your feature description"
```

### ステップ 4: Push

```bash
git push origin feature/your-feature-name
```

### ステップ 5: Pull Request

1. GitHub で「Compare & pull request」をクリック
2. タイトルと説明を記入
3. 「Create pull request」をクリック

## ✅ コミットメッセージガイドライン

```
形式:
[type]: description

type の種類:
- feat: 新機能
- fix: バグ修正
- docs: ドキュメント追加/変更
- style: コード整形
- refactor: コード整理
- perf: パフォーマンス改善
- test: テスト追加/変更

例:
feat: Add RSS auto-collection for prize sites
fix: Fix API key validation error in Make.com
docs: Update Make.com setup guide
```

## 🎯 コントリビューターの行動規範

- ✅ 尊重のある態度で参加してください
- ✅ 建設的なフィードバックをしてください
- ✅ 他のコントリビューターを尊重してください
- ❌ ハラスメント、差別は禁止です
- ❌ 他人の成果をパクることは禁止です
- ❌ 商業目的の無断改変は禁止です

## 📚 ドキュメント貢献

### docs/ フォルダ構成

```
docs/
├── 01-setup-guide.md       # セットアップ
├── 02-make-config.md       # Make.com 設定
├── 03-rss-feeds.md         # RSS フィード
└── 04-faq.md               # よくある質問
```

### Markdown ガイドライン

- H1 見出しは 1 回のみ使用
- H2/H3 見出しで階層化
- コード例は ``` 言語 で囲む
- リンクは [テキスト](URL) 形式

## 🎓 開発環境セットアップ

### 推奨環境
- Git
- エディタ（VS Code 推奨）
- ブラウザ

## 🏆 謝辞

貢献していただき、ありがとうございます！

あなたの名前は以下に記載されます：
- README.md の Contributors セクション
- GitHub の Contributors ページ

---

**ご質問があるなら、GitHub Discussions でお知らせください！**