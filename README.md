# Discord Nuke Bot

Discord上で参加しているサーバーに対して壊滅的な被害を与えるBotを動かすための
Pythonコード群です。

# 環境の準備
* Python3
* Discord Bot
が必要です

# 使い方

```bash
pip3 install -r Requirements
```

* 慣習的なrequirements.txtではない部分は許してください
* PEP668関連のエラーが出たらvenvを作るか--break-system-packagesをつけるかどうにかしてください

Discord.py、Keyboard（最終確認の入力用）が導入されます。

```bash
touch Tokens
```

Tokensというファイルが作られるので、そこにDiscord BotのTokenを入力してください
Tokenの取得方法は調べたら出てきます。

書き方の例（実際はTokenに置き換えてください）：
```Text
1234567890AAABBBCCCDDDEEEFFF
1234567890AAABBBCCCDDDEEEFFF
1234567890AAABBBCCCDDDEEEFFF
```

```bash
python3 main.py
```

```bash
Botの個数 bots ready
Press Enter to start bots...
```

と出た後、Enterキーを押すと破壊活動が始まります。

```bash
python3 clear.py
```

clear.pyを実行することで、破壊活動をした後のクリーンアップが行われます（チャンネルの全削除）

# カスタマイズ
```python
TokenFile = "Tokens"
ChannelNameMessage = "Raid"
ChannelCreateCount = 100
MessageContent = "@everyone Raid"
MessageCount = 10
```

TokenFileはTokenを格納しているファイルの名前、
ChannelNameMessageは生成されるチャンネルの名前（実際は末尾に番号が付きます）、
ChannelCreateCountは生成するチャンネルの数、
MessageContentは生成したチャンネルに送信されるメッセージの内容、
MessageCountは生成されたチャンネルに送信されるメッセージの回数です。

これらの変数を変更することで自由にカスタマイズを行うことができます。

# ライセンス
This project is licensed under the WTFPL - see the [LICENSE](LICENSE) file for details.
 * DO WHAT THE FUCK YOU WANT