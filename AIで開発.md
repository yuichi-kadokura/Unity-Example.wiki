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

## Clineの動作テスト

```
あなたはUnityゲーム開発を支援するAIアシスタントです。

次の質問に日本語で回答してください。

1. あなたが現在使用しているAIモデル名
2. Unityで2D物理ゲームを作る場合の基本的な構成
3. 初心者向けに説明できるか

今回は回答だけ行ってください。
ファイルの作成・編集、コマンド実行、外部サービスへの接続は行わないでください。
```
```
### 1. 現在使用しているAIモデル名
現在動作しているモデルは __Claude 3.7 Sonnet__（Anthropic製）です。
---
### 2. Unityで2D物理ゲームを作る場合の基本的な構成
Unityで2D物理ゲーム（跳ねるボール、ブロック崩し、ピンボール、パズルなど）を制作する場合、主に以下の基本要素で構成します。
---
### 3. 初心者向けに説明できるか
__はい、初心者の方に向けて分かりやすく丁寧に説明可能です。__
```

## Unityプロジェクトの読み取り確認
```
現在開いているUnityプロジェクトを調査してください。
次の項目を確認してください。
Unityプロジェクトの名前
Unityのバージョン
Assetsフォルダーの構成
C#スクリプトの一覧
シーンの一覧
今回は調査と報告だけにしてください。
ファイルの作成・編集・削除は行わないでください。
```
```
本プロジェクトは __Unity 6（6000.7.0f1）__ の __2D (URP)__ テンプレートで作成された直後のクリーンな状態であり、ゲーム開発の土台が整っています。
```

## Unity MCPの接続確認
```
Unity MCPサーバーへの接続を確認してください。
Unity Editorとの接続状態
利用可能なUnity MCPツールの一覧
現在開いているUnityプロジェクトの情報
接続できていない場合は、その原因を説明してください。
今回は確認だけにしてください。
シーンの変更やオブジェクトの作成は行わないでください。
```