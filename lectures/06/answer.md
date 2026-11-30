# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning S3 developer guide'})
- 気づき・疑問：MCPサーバーを設定に追加すると、用語検索・Webページ取得などのツールを同じエージェントから使えた。質問に応じてツールが選ばれており、AWS検索では関連語を2回検索していた。サーバーごとの説明や設定が、ツール選択にどう影響するのか気になった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py`で既存の`tools.get_lecture_summary`をMCPツールとして登録し、`--list-tools`と「第1回の講義の要点を教えて」と質問した。
- 結果：一覧に`glossary_get_lecture_summary`が追加され、質問時に`glossary_get_lecture_summary({'lecture': 1})`が呼ばれて第1回の要点が返ってきた。
- 気づき・疑問：サーバー側でツールを公開するだけで、エージェント側の登録や設定を変えずに利用することができるとわかった。ツールの説明文が、質問に応じた呼び分けにどう影響するのか気になった。
