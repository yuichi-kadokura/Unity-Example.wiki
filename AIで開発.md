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
```
### 1. Unity Editorとの接続状態
- __接続ステータス__: __接続成功・正常稼働中（Ready）__
---
### 2. 現在開いているUnityプロジェクトの情報
- __プロジェクト名__: `Balls2`
---
### 利用可能なUnity MCPツールの一覧
Unity MCPサーバー（`unity.exe mcp --tool-groups`）を介して、現在以下のツールグループ（コマンド群）が利用可能となっています：
1. __`gameobject`__: GameObjectの生成、検索、変形（Position/Rotation/Scale）、階層移動、削除
2. __`component`__: GameObjectへのコンポーネント追加・プロパティ取得/設定・削除
3. __`scene`__: シーンの新規作成、保存、オープン、アクティブシーン情報の取得
4. __`asset`__: アセット（マテリアル・プレハブ・テクスチャ等）の作成・検索・インポート・リロード
5. __`editor` / `editor_playmode`__: PlayMode（再生/一時停止/コマ送り）の制御、ダイアログ応答
6. __`console`__: コンソールログ、警告、エラーメッセージの検索・取得
7. __`script`__: C#コードの即時評価（eval）、再読み込み、コンパイルエラーのチェック
8. __`prefab`__: プレハブのインスタンス化、アセットの適用・解除・編集
9. __`material`__: マテリアルのプロパティ・シェーダーの変更
10. __`test`__: EditMode / PlayMode のユニットテスト実行および結果報告
11. __`build` / `build_target`__: プロジェクトビルドの実行・ターゲット設定
12. __`animation` / `animation_animator`__: Animator Controller・ステート・遷移の編集
13. __`settings`__: プロジェクト設定（Physics, Quality, Audio, Graphics, Input等）の取得・変更
```

## Cline を plan モードにする

## ゲームの現状調査と開発計画

```
あなたはUnity 2Dゲーム開発の専門家です。
現在のUnityプロジェクトを調査してください。
このゲームは「重力ボール」という2D物理ゲームです。
今後、以下の機能を実装したいと考えています。

【開発目標】
1. ステージの自動生成
2. 重力を操作するゲームシステム
3. ボールが床や壁に正しく衝突する物理処理
4. ステージの難易度を段階的に上げる仕組み
5. ゲームクリア・ゲームオーバー機能

【今回の作業】
1. 現在のゲームの構成を調査する
2. 既存のスクリプトを確認する
3. 未実装の機能を整理する
4. 自動ステージ生成の実装方法を提案する
5. 実装する順番を提案する

重要：
- 今回は調査と計画だけにする
- ファイルを変更しない
- ファイルを削除しない
- コマンドを実行しない
- 初心者にも分かるように日本語で説明する

最後に、次に実装すべき機能を1つ提案してください。
```