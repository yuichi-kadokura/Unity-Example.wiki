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

```
unity mcp configure cline
unity mcp configure --list
```

- Clineのチャット欄
```
Unity MCPに接続できているか確認してください。
Unity Editorの接続状態を確認し、利用可能なUnityの操作ツールを一覧表示してください。
まだシーンやスクリプトの変更は実行しないでください。
結果を日本語で説明してください。
```
