# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：設定ファイルに追加するだけでMCPサーバを簡単に追加できるようになったが、内部的にどのツールを呼び出すのが適切なのかをどうやって判断しているかは疑問に思った

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：演習で使った用語集の MCP サーバーに、ツールをもう 1 つ公開するため、`app/mcp_server.py` に `get_lecture_summary` を登録した
- 結果：`uv run python -m app.mcp_agent --list-tools` を実行すると、モデルに見えているツールが 8 個になり、その中に `glossary_get_lecture_summary` が表示された。さらに、「第2回では何を学びますか？」と問い、引数 `lecture: 2` で `glossary_get_lecture_summary` が呼ばれ、第2回の要点を含む回答が返ることを確認した
- 気づき・疑問：MCP サーバーのツールを公開すると、エージェント側を変更せずともツール一覧と説明がモデルに渡り、質問に応じて適切なツールが選ばれることを確認できた。ツール名と説明だけでなく、引数の型や説明も選択に影響していると考えられるが、どの程度までモデルが判断に使っているのかが気になる。また、複数のツールに似た説明がある場合、誤ったツールが選ばれることを防ぐには、説明文をどこまで具体的に分けるべきか疑問に思った
