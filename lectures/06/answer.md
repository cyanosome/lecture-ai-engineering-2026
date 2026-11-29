# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws\_\_\_search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：`app/mcp_servers.json` に `command`（stdio）や `url`（Streamable HTTP）を書き足すだけで、エージェント本体のコードを変えずにツールを増やせることが分かった。ツール名に `<サーバー名>_` が付くことでサーバー間の名前衝突を防いでいる一方、ツール数と説明文が増えると入力トークン数（STEP 2: 709 → STEP 3: 2,224 → STEP 4: 6,347 tokens）も増加する点に注意が必要だと感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：MCPサーバ側で新しいツールを実装した
- 結果：uv run python -m app.mcp_agent --trace "第2回では何を学びますか？" と実行したことで､第2回では**「ファインチューニングとLoRA」**を学びます との回答を得ることができた｡また､ツールが実行されていることを確認した｡
- 気づき・疑問：実用においてMCP, bashなどを人間側で判定するのではなく､学習的にそれを実装する方法が存在しないのかなと感じた｡また､LLMでの実装においては､最新データの上で作業させることが難しいため､MCPツールなどのクラウドやバージョン､引数などを厳密に指定する必要のある実装では､人間が正確に実装を行う必要があるだろうと感じた｡
