# 第6回 解答

## 演習

- STEP 1 のツールの名前：`search_materials`。MCP エージェントでは `glossary_search_glossary` と `glossary_get_lecture_summary` を確認した。
- STEP 2 の [tool call]：`[tool call]   glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：`[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets overview'})`
- 気づき・疑問：MCP サーバーを設定すると、従来のエージェントの直接登録と比べて、ツール名はサーバー名付きになり、説明文と引数のスキーマはサーバーが公開した内容がそのままモデルに渡されることを確認した。

## 宿題

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` の TODO を解消し、既存の `get_lecture_summary` を MCP サーバーのツールとして公開した。
- 結果：MCP エージェントの一覧に `glossary_get_lecture_summary` が増え、`「第6回では何を学びますか？」` のトレースで `glossary_get_lecture_summary({'lecture': 6})` が呼ばれることを確認した。
- 気づき・疑問：サーバー側で関数を1行登録するだけでエージェント側の変更なしにツール一覧が更新される点が工夫に関係します。難しかったのは、MCPの登録方法と既存関数を混同しないことでした。`server.tool()(tools.get_lecture_summary)` の形を使い、通常の関数ではなくMCPツールとして公開できると理解できました。説明文や引数の型がモデルに渡る仕組みも確認でき、宿題を試行しながら各ツール名の役割を区別できました。
