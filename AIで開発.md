# AIで開発
## いったん無料
- VSCode
- Cline
- Gemini API
- Unity CLI
```
winget install Unity.CLI
unity --version
```
バージョンアップしよう
```
PS C:\Users\yuich> unity --version
1.0.1

A new version of the Unity CLI is available: 1.0.1 → 1.3.0
Run unity self-update to update. Disable this check with unity config update-check off.
```

## Unity CLIとClineをUnity MCPで接続する作業
- ログインしてpipelineをインストール
```
cd "C:\UnityProjects\GravityBall"
unity auth login
unity pipeline install
unity pipeline editors
```

```
unity mcp configure cline
unity mcp configure --list
```

## Clineでモデルを変更する
1. VS CodeでClineを開く。
2. 歯車アイコンからAPI設定を開く。
3. Model の選択欄を開く。
4. gemini-4-neon から gemini-3.8-flash に変更する。
5. 保存する。

## 確認

- Clineのチャット欄
```
Unity MCPに接続できているか確認してください。
Unity Editorの接続状態を確認し、利用可能なUnityの操作ツールを一覧表示してください。
まだシーンやスクリプトの変更は実行しないでください。
結果を日本語で説明してください。
```
