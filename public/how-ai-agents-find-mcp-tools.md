---
title: "MCPのツール発見: AIエージェントは新しいツールをどう見つけるのか"
tags: [MCP, AI, agent, tool, LLM]
private: false
---
本記事は System Design Simple の英語記事の日本語版です。原文: https://systemdesignsimple.com/how-ai-agents-find-mcp-tools/

MCPでAIエージェントが新しいツールを見つけるとき、クライアントは<code>tools/list</code>を送ります。サーバーはツール1件ごとに項目を返します。必須なのは<code>name</code>と<code>inputSchema</code>の2つだけです。<code>description</code>は任意ですが、仕様書はモデルへの「ヒント」だと書いています。私たちのラボで説明文をあいまいにしたら、キーワード照合の正解は20問中17問から8問に落ちました。ただし、その照合は言語モデルではありません。数字の読み方には注意が必要です。


## MCPのツール発見はどう動くのか
MCPはクライアント・ホスト・サーバーの構成です。ホストはあなたが使うAIアプリで、サーバーごとにクライアントを1つ作ります。各クライアントはサーバーと1つのセッションを持ちます。サーバーはツールを提供し、実行する側です。

セッションができたら、クライアントはサーバーに何があるか尋ねます。Toolsのページによれば、クライアントは<code>tools/list</code>を送ってツールを発見し、この操作はページネーションに対応しています。返信に<code>nextCursor</code>が入っていれば、まだツールが残っています。カーソルを付けて<code>tools/list</code>をもう一度送ります。

完全なハンドシェイク（<code>initialize</code>、初期化の通知、<code>tools/list</code>）は、[MCPのツール発見: 新しいアプリ3つ、クライアントの変更は0](https://systemdesignsimple.com/how-ai-learns-new-apps-tool-discovery/)でなぞりました。

## ツールに必須の項目は何か
スキーマは<code>Tool</code>をTypeScriptのインターフェースで定義しています。<code>?</code>のないメンバーが必須です。2つだけです。<code>name</code>と<code>inputSchema</code>です。

![MCP Schema ReferenceのToolインターフェース: nameとinputSchemaにクエスチョンマークがなく、title、description、outputSchemaには付いている](https://systemdesignsimple.com/img/posts/how-ai-agents-find-mcp-tools-tool-interface.png)

MCP Schema ReferenceのToolインターフェース、バージョン2025-06-18。2026年11月15日にキャプチャ（UTC）。出典は[modelcontextprotocol.io](https://modelcontextprotocol.io/specification/2025-06-18/schema#tool)。

| 項目 | 必須か | 何を運ぶか |
|---|---|---|
| <code>name</code> | はい | クライアントがツールを呼ぶときに使う識別子 |
| <code>inputSchema</code> | はい | 引数のJSON Schemaオブジェクト（<code>type: "object"</code>） |
| <code>title</code> | いいえ | 人向けの表示名 |
| <code>description</code> | いいえ | ツールについての人が読む説明文 |
| <code>outputSchema</code> | いいえ | 構造化された結果のJSON Schema |
| <code>annotations</code> | いいえ | ツールの振る舞いを表す任意のプロパティ |
| <code>_meta</code> | いいえ | 追加のメタデータ（仕様書のGeneral fieldsを参照） |

項目はツールの説明だけで、動くコードはサーバーに残ります。クライアントはあとで<code>tools/call</code>で名前と引数を渡して呼びます。

Toolsのページには信頼のルールも1つあります。クライアントは、信頼できるサーバーからのものでないかぎり、<code>annotations</code>を信用してはいけません。項目のどの欄も、サーバーが選んで送ったテキストです。

## 説明文は何を足すのか
<code>description</code>について、スキーマはこう書いています。クライアントはこれを使って、モデルがツールを理解するのを助けることができる。「モデルのヒントと考えていい」という書き方です。

例を1つ。サーバーが必須の項目だけを送るとします。

```json
{
  "tools": [
    {
      "name": "get_wx",
      "inputSchema": {
        "type": "object",
        "properties": { "city": { "type": "string" } },
        "required": ["city"]
      }
    }
  ]
}
```

これで有効な項目です。でもモデルが受け取るのは、短い名前と<code>city</code>という文字列1つだけです。<code>wx</code>は天気かもしれないし、都市を取る別の何かかもしれません。名前とスキーマの説明がはっきりしていれば意味は伝わります。任意の<code>title</code>と<code>description</code>が、さらに1文を足します。

```json
{
  "tools": [
    {
      "name": "get_wx",
      "title": "Weather today",
      "description": "Gets today's weather for one city. Use when the user asks about weather.",
      "inputSchema": {
        "type": "object",
        "properties": {
          "city": { "type": "string", "description": "City name, for example Kathmandu" }
        },
        "required": ["city"]
      }
    }
  ]
}
```

説明文は、新しいチームメイトに渡すつもりで書きます。何をするツールか、いつ使うか、各入力が何を意味するかです。

私たちのラボの数字もここに置きます。AI 13のシミュレーションで、1つのアプリの説明文をあいまいな文言に置き換えたら、キーワード照合の正解は20問中17問から8問に落ちました。ただし、この照合は言語モデルではありません。実際のモデルが各項目にどれだけ頼るかは、この数字からは分かりません。

説明文は、モデルが読んで従うかもしれないテキストでもあります。だからこそ、[隠れた1行がAIを動かした話](https://systemdesignsimple.com/why-the-ai-obeyed-a-hidden-line/)のように、信頼できない出どころの文言には注意が必要です。

## 誰がツールを呼ぶと決めるのか
Toolsのページによれば、ツールは「モデルが制御する」設計です。モデルは文脈とユーザーのプロンプトから、ツールを発見し、呼びます。同じ段落で、実装はどんなインターフェースでツールを出してもいいとも書いてあります。特定のユーザー操作をプロトコルは求めません。

つまり、ホストはツールのリストをモデルに渡し、モデルが1つを選んで呼ぶことができます。やり方はホストが決めます。安全のために、仕様書はこう求めています。ツール呼び出しを拒否できる人が常に輪の中にいること。どのツールが公開されていて、いつ動くかがはっきり見えることです。確認の手順がなぜ大事かは、[AIエージェントの権限](https://systemdesignsimple.com/would-an-ai-agent-delete-my-files/)に書きました。

## ツール以外にもリストがある
サーバーが出せるものは3種類あります。ツールだけが全部ではありません。残りの2つにも自分のリスト呼び出しがあり、どちらもページネーションに対応しています。

| 機能 | 発見のリクエスト | 制御するのは誰か |
|---|---|---|
| ツール | <code>tools/list</code> | モデル（モデル制御） |
| リソース | <code>resources/list</code> | アプリケーション（アプリ主導） |
| プロンプト | <code>prompts/list</code> | ユーザー（ユーザー制御） |

リソースは、ファイルやデータベースのスキーマのような文脈で、URIで識別します。ホストアプリが使い方を決めます。プロンプトは、ユーザーがスラッシュコマンドなどでわざと選ぶテンプレートです。<code>tools/list</code>だけを呼ぶクライアントは、残りの2つを見ることはありません。

## ツールが後から増えたらどうなるか
クライアントが持つツールのリストは、最後の<code>tools/list</code>の時点のスナップショットです。サーバーがあとでツールを追加しても、能力と通知がなければ、クライアントは古いリストを持ったままです。

ツールに対応するサーバーは<code>tools</code>能力を宣言しなければなりません。その中の<code>listChanged</code>が、変更の通知を送るかどうかを示します。

```json
{ "capabilities": { "tools": { "listChanged": true } } }
```

リストが変わると、<code>listChanged</code>を宣言したサーバーは<code>notifications/tools/list_changed</code>を送るべき（SHOULD）とされています。

![MCP Toolsページの3.3節「List Changed Notification」: listChanged能力を宣言したサーバーは通知を送るべきと書かれている](https://systemdesignsimple.com/img/posts/how-ai-agents-find-mcp-tools-list-changed.png)

MCP Toolsページの3.3節、バージョン2025-06-18。2026年11月15日にキャプチャ（UTC）。出典は[modelcontextprotocol.io](https://modelcontextprotocol.io/specification/2025-06-18/server/tools#list-changed-notification)。

SHOULDは推奨で、MUSTのような必須ではありません。宣言したサーバーにだけ当てはまります。通知自体にツールのリストは入っていません。変わったことを知らせるだけで、クライアントは<code>tools/list</code>をもう一度送ります。リソースとプロンプトにも、それぞれ同じ通知があります。

サーバーが<code>listChanged: false</code>を宣言したか、そもそも書かなかった場合、通知をあてにしてはいけません。いつリストを取り直すかは、クライアント自身が決めます。

## 私たちのラボ: tools/listを1往復する
私たちのリポジトリには、Node 22で何も入れずに動く小さな代役があります。<code>node labs/ai-35/measure-tiny-mcp-server-discovery.mjs</code>です。手書きのサーバー代役が、stdioではなくメモリ内のパイプ越しに、台本どおりのクライアントと話します。公式SDKではありません。モデルも結果を読みません。ページネーションとリスト変更の通知は省いてあります。2026年11月16日にNode 22.13.1で走らせ、すべてのチェックが通りました。

通信では、発見は1つのJSON-RPCリクエストと、それに合う返信です。ライフサイクルのチェックのあと、シミュレーションのクライアントはid 5で<code>tools/list</code>を送ります。

```json
{ "jsonrpc": "2.0", "id": 5, "method": "tools/list", "params": {} }
```

サーバーは同じidで答え、ツールのリストは<code>result</code>の中に入ります。

```json
{
  "jsonrpc": "2.0",
  "id": 5,
  "result": {
    "tools": [
      {
        "name": "word_count",
        "description": "Count the words in a piece of text.",
        "inputSchema": {
          "type": "object",
          "properties": {
            "text": { "type": "string", "description": "The text to count" }
          },
          "required": ["text"]
        }
      }
    ]
  }
}
```

ツールの項目には必須の2つに説明文が付いています。処理をする側はサーバーに残ります。これはメッセージの形を示した図であって、実際のクライアントやSDK、モデルのテストではありません。

## 私たちの見解
プロトコルが求めるのは、ほんの少しです。名前と入力スキーマだけです。ツールが何のためかをモデルに伝えるテキスト、説明文とタイトルは任意です。だから、説明文を埋めるのはサーバーの作者の仕事で、ツールが変わったときにリストを取り直すのはクライアントの作者の仕事です。そもそもMCPが要るかどうか迷うなら、[MCPとAPI](https://systemdesignsimple.com/mcp-vs-api-when-ai-needs-mcp/)が同じタスクで比べています。

この記事は、2026年11月16日に確認したModel Context Protocolの仕様書、バージョン2025-06-18の要約です。天気ツールは概念の例です。載せたペイロードは私たち自身のプロセス内シミュレーションのもので、公式SDKや何かのAI製品のものではありません。
