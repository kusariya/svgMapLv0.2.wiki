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