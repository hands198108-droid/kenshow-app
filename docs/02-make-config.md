# Make.com完全設定ガイド - AI自動コメント生成

> Google Gemini でAI コメントを自動生成し、Google Sheets に保存

## 🎯 このセクションでできる事

```
RSS フィード
    ↓
Google Gemini（AI 処理）
    ↓
Google Sheets（自動保存）
```

---

## STEP 1: Google Gemini API キー取得（3分）

### 1-1. Google AI Studio にアクセス

1. ブラウザで [Google AI Studio](https://aistudio.google.com/app/apikey) を開く
2. Google アカウントでログイン

### 1-2. API キー作成

1. 「API キーを作成」をクリック
2. 「新しいプロジェクト」を選択
3. 「API キーを作成」をクリック

### 1-3. キーをコピー

```
AI***************************（この形式）
```

**重要：このキーを安全に保管してください！**

---

## STEP 2: Make.com 登録（2分）

### 2-1. Make.com にアクセス

1. ブラウザで [Make.com](https://www.make.com/) を開く
2. 「無料で始める」をクリック

### 2-2. Google でログイン

1. 「Google で続ける」をクリック
2. Google アカウント選択
3. アクセス許可

### 2-3. プロフィール設定

1. 名前・メールアドレス入力
2. 「Continue」をクリック

---

## STEP 3: シナリオ作成（5分）

### 3-1. 新規シナリオ作成

1. ダッシュボードで「Create a new scenario」をクリック
2. 「Blank scenario」を選択

### 3-2. 最初のモジュール（RSS）

1. 画面中央の「+」をクリック
2. 「RSS」を検索
3. 「Watch RSS feed items」を選択

### 3-3. RSS 設定

1. 「Add」をクリック
2. 以下のいずれかを「URL」に入力：

```
https://www.ken-kaku.com/RSS/index_new.xml
or
https://www.ken-kaku.com/RSS/index_adv.xml
```

3. 「OK」をクリック

### 3-4. 次のモジュール（Google Gemini）

1. RSS モジュールの右側の「+」をクリック
2. 「Google Gemini」を検索
3. 「Generate content」を選択

### 3-5. Gemini 接続設定

1. 「Add」をクリック
2. 「Create a new connection」をクリック
3. STEP 1 で取得した API キーを入力
4. 「Save」をクリック

### 3-6. プロンプト設定

**Prompt 欄に以下をコピペ：**

```
あなたは懸賞応募の達人です。

以下の商品に対して
当たりやすそうな自然なコメントを
30文字以内で作成してください。

商品名：
{{title}}

カテゴリ：
{{category}}
```

5. 「OK」をクリック

### 3-7. 最後のモジュール（Google Sheets）

1. Gemini モジュールの右側の「+」をクリック
2. 「Google Sheets」を検索
3. 「Add a row」を選択

### 3-8. Google Sheets 設定

1. 「Add」をクリック
2. 「Create a new connection」をクリック
3. Google アカウント許可
4. スプレッドシート選択：「懸賞アプリDB」
5. シート選択：「Sheet1」

### 3-9. 列のマッピング

以下の設定をしてください：

| Google Sheets 列 | 入力元 |
|-----------------|-------|
| A（タイトル） | RSS → title |
| B（URL） | RSS → link |
| C（締切） | - |
| D（カテゴリ） | RSS → category |
| E（AI コメント） | Gemini → text |
| F（応募） | 応募する（固定値） |

10. 「OK」をクリック

---

## STEP 4: シナリオテスト（2分）

### 4-1. テスト実行

1. 左下の「Run once」をクリック
2. RSS から 1 件取得して処理します

### 4-2. 結果確認

1. Google Sheets を開く
2. 新しい行が追加されているか確認
3. AI コメントが生成されているか確認

**成功！** 自動化が動作しています。

---

## STEP 5: 定期実行設定（1分）

### 5-1. スケジュール設定

1. シナリオの「Scheduling」をクリック
2. 「Activated」を選択
3. 実行間隔を設定：
   - **推奨：1 時間ごと** - バランス型
   - 30 分ごと - 頻繁に確認したい場合
   - 6 時間ごと - ライト使用

4. 「Save」をクリック

**完成！** これで 1 時間ごとに自動で懸賞情報が取得・生成されます。

---

## 📊 Make.com の無料枠

```
月間実行回数：1000 回
例：1 時間ごと = 24 回/日 = 720 回/月 ✅

ストレージ：無制限
モジュール：10 個まで無料
```

---

## 🔧 トラブルシューティング

### API キーが無効と表示される

**解決方法：**
1. Google AI Studio でキーを再度確認
2. コピー時にスペースが入っていないか確認
3. キーを削除して新規作成
4. Make.com で完全に削除 → 再入力

### Google Sheets への保存に失敗

**解決方法：**
1. Make.com → Google Sheets 接続確認
2. 「Allow」で許可
3. スプレッドシート名が「懸賞アプリDB」か確認
4. シート名が「Sheet1」か確認
5. 列名がヘッダーと完全一致しているか確認

### RSS フィードが反応しない

**解決方法：**
1. RSS フィード URL がブラウザで開けるか確認
   ```
   https://www.ken-kaku.com/RSS/index_new.xml
   → XML が表示される ✅
   ```
2. Make.com で「Run once」で強制実行
3. キャッシュクリア：シナリオ停止 → 10 分待機 → 再開

---

## 💡 カスタマイズ例

### プロンプトをもっと短くしたい場合

```
現在：30 文字以内

変更先：
Make.com → Google Gemini モジュール
↓
Prompt 欄を編集

例：
「20 文字以内で作成してください。」
```

### 複数の RSS フィードから取得

1. 別の RSS トリガーを追加
2. 異なるURL を設定
3. 同じ Gemini → Google Sheets フロー使用

### カテゴリを自動分類

```
プロンプト追加例：

「この懸賞のカテゴリは
商品/ギフト券/体験/その他
のいずれですか？」

→ Google Sheets の「カテゴリ」列に保存
```

---

## 📈 次のステップ

- **[RSS フィード一覧](03-rss-feeds.md)** - 他の懸賞サイトを追加
- **[よくある質問](04-faq.md)** - その他の疑問を解決

---

**作成日**: 2026-05-11