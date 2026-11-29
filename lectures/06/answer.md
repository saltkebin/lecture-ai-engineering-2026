# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：MCP サーバーは設定ファイルへの追加だけでエージェントにツールとして公開され、ツール名はサーバー名とツール名を組み合わせて衝突を避けていることが確認できました。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - `app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加した。
  - エージェント側の設定とコードは変更せず、ツール一覧と第2回の要点の呼び出しを確認した。
- 結果：
  - `--list-tools` に `glossary_get_lecture_summary` が表示された。
  - 「第2回では何を学びますか？」の実行で、`glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、`[tool return]` に第2回の要点が返った。
  - `uv run pytest -q` は `21 passed` を確認した。
- 気づき・疑問：
  - MCP サーバー側でツールを公開すると、エージェント側を変更しなくても起動時に一覧へ反映されることを確認できた。
