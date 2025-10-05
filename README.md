# cagentでのコマンドヘルパーエージェント
cagentで実行できるコマンドヘルパーエージェントです。

## cagentのインストール

### インストール方法

```bash
# Homebrewを使用してインストール
$ brew install cagent
# インストールされているか確認
$ cagent --version
```

## API keyの設定

使用するAPI keyを環境変数として追加してください。

```
export OPENAI_API_KEY={OpenAI API key}
export ANTHROPIC_API_KEY={Anthropic API key}
export GOOGLE_API_KEY={Google API key}
```
※ OpenAI以外のAPI keyを使用する場合、command_helper.yamlの6行目のモデル「openai/gpt-4o」の箇所は使用するモデルに変更してください。

## MCPサーバ「DuckDuckGo」の追加

1. バージョンが4.42以上のDocker Desktopをインストールしてください。
2. Docker Desktopのダッシュボードの「MCP toolkit」から「DuckDuckGo」を検索し、＋ボタンを押して追加してください。

![DuckDuckGo MCP設定](duckduckgo.png)

## 機能

- **コマンド検索**: よく使うコマンドをリストから検索して提示
- **コマンド説明**: 各コマンドの用途を説明
- **コマンド実行**: 必要に応じてコマンドを実行
- **Web検索**: リストにない情報はDuckDuckGoで検索

## 使い方

1. エージェントを実行:
   ```bash
   cagent run command_helper.yaml
   ```

2. インタラクティブモードで質問:
   ```bash
   # 例: 「bashrcを編集したい」
   # 例: 「claude設定を開きたい」
   ```

## 登録済みコマンド

- `vi ~/.bashrc` - bashrcを開く
- `vi ~/.bash_profile` - bash_profileを開く
- `vi ~/mise.toml` - mise.tomlを開く
- `vi ~/.claude/settings.json` - Claude設定ファイルを開く

## 設定

`command_helper.yaml`の`instruction`セクションにコマンドを追加することで、カスタマイズ可能です。

```yaml
## コマンドリスト
- `コマンド` - 説明
```

## 使用しているツール

- **think**: 思考プロセスの整理
- **shell**: コマンドの実行
- **mcp**: DuckDuckGo検索機能
