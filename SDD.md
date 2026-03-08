### 仕様駆動開発に向けたSetup

* Geminiのインストール・アップデート
```
sudo npm install -g @google/gemini-cli@latest
```
* SpecKitのインストール
```
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
specify init --here
```

* CC-SDDのインストール

```
npx cc-sdd@latest
```

* GEMINIの設定

GEMEINI.mdは以下の通り

```
# 私の開発環境設定

## 共通コーディング規約
- ドキュメントは日本語で記述すること
- 予約語は英語のままでよい
- すべてのコードに詳細なコメントを含める
- 関数名はキャメルケースを使用
- JavaScriptはECMAScriptの記述を優先する
- エラー処理はtry-catchブロックを使用
- パスは絶対パスではなく、相対パスで記述すること
```