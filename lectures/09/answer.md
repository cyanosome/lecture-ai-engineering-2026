# 第9回 解答

<!-- 宿題の結果を書きます。演習で試した質問や変更も、そのまま含めてかまいません。 -->

## 使った環境

- 使った環境：open-quri（手元のパソコン：Windows / `apps/demo-api` + `apps/learning-app`、`aie-index-gemini.zip`）
- 使ったモデル（open-quri のとき。トレースの `[versions]` の `model=`）：`gemini-3.5-flash-lite`（変更前プロンプトハッシュ `prompt=761a034bdf7d`）

## 質問と判定

<!-- 必要なだけ行を足します。 -->

| # | 質問 | 判定（○・△・×） | 一言メモ |
|---|---|---|---|
| 1 | 演習用のブランチを作り直したいときのコマンドは？ | ○ | `keyword_search` 1回で第6・8回演習資料を取得し、通常作成と開始タグからのやり直し（`git fetch -f ... tag` 等）の両手順を正確に回答（`grounded`、引用3件）。 |
| 2 | 第8回の品質ゲートを API キーなしで段階0だけ実行するコマンドは？ | △ | `python -m app.gate --stage 0` と回答し、`README.md` の `uv run python -m app.gate --stage 0` から `uv run` が抜けていた。検索で `第8回_講義資料` 1件のみ引用し、演習手順の詳細チャンクを引けていない。 |
| 3 | 第3回と第5回の演習の違いは？ | × | `keyword_search` 2回とも第3回・第5回の演習資料が0件（第2・6・8回のみ取得）。その結果、第5回の演習を「［2］データ収集や渡す（RAG）」と誤認して回答した（正しくは「講義資料を検索して回答する RAG 比較」）。検索漏れ＋不適合チャンク採用。 |
| 4 | 第5回の検索DBと第8回の品質ゲートで、それぞれ使っている保存先ファイルは？ | △ | 第5回の `data/rag_data/index.sqlite3` は正答。一方、第8回の品質ゲートの記録先（MLflow の `.cache/mlflow/mlflow.db`）は答えず、`app/gate.py` や設定・データファイルの列挙にとどまった（3回検索したが保存先チャンクに到達せず）。 |
| 5 | 宿題の締切はいつまで？ | ○ | `受講の手引き Student Guide` と `第8回 宿題` を取得（`grounded`、引用2件）。「原則として講義日から1週間」と late submission 受付期間（2027年2月1日(月) 17:00）を正確に回答。 |
| 6 | このリポジトリで固定している Python と pydantic-ai-slim のバージョンは？ | × | `keyword_search` 2回とも該当箇所がヒットせず（`README.md` の `Python 3.12` / `pydantic-ai-slim 2.57.0` に到達不可）。`general_knowledge` に切り替えて「教材内で見つからない」と明記し一般的な補足に留めた。 |
| 7 | 第7回の宿題は他の回と違って、どの場合に完了になる？ | ○ | `keyword_search` 3回では第8回ばかり返ったが、4回目の `vector_search` で `第7回 講義・演習資料` を取得し、「基礎・実装・発展1・発展2の4つを順に実施し、できたところまで提出する」と正確に回答（`grounded`、引用1件）。 |
| 8 | 第5回で実験用の検索DBを使うときに設定する環境変数と、同梱DBに戻すコマンドは？ | △ | 5回検索して `AIE_RAG_DB`・`export AIE_RAG_DB="$PWD/.cache/rag/custom.sqlite3"`・`unset AIE_RAG_DB` は正答。ただしコマンドをコードブロックではなく LaTeX 数式ブロック（`$$\text{...}$$`）で出力しており、コピペ・可読性に難あり。 |
| 9 | LoRA と QLoRA の違いを教材の範囲で説明して | ○ | 第5回演習資料を参照し、LoRA（元重みを固定し差分を学習）と QLoRA（元重みを4bit量子化して学習）の違いを簡潔かつ正確に回答（`grounded`、引用1件）。※引用元は第2回本体ではなく第5回演習資料。 |
| 10 | Gemini API で 429（レート制限）や 503 が出たときの対処法は？ | ○ | `第3回 演習講義資料 予習用` を取得し、「1分ほど待って再実行」「続く場合は `AIE_MODEL=gemini-3.1-flash-lite` を試す」と教材どおり正確に回答（`grounded`、引用1件）。 |
| 11 | 第7回で Codespaces を止めても料金が止まらないものは何か、どうすればよい？ | ○ | `第7回 講義・演習資料` を取得し、「AWSのリソースや料金」と回答。アプリ・state保存先の削除、APIキー削除、残存確認・停止手順まで正確に回答（`grounded`、引用1件）。 |
| 12 | 第10回の宿題の内容と締切を教えて | △ | 第8回文字起こし資料から「第10回は Anthropic 社登壇の特別回で宿題・演習は実施されない予定」と回答。ただしトレースの `answer_basis` で申告ID `d9998f7a-...` が `not_visible` として rejected され、画面上の引用は `citations: []`（0件）になった。 |

- 原因がありそうなところ（一言）：`keyword_search` 中心で検索した結果、複数回をまたぐ質問や細かなファイル名・バージョンで必要な演習資料／README 相当のチャンクが取れていない点が最も多い原因。また、システムプロンプトの LaTeX ルールがコマンド出力に誤適用されている。
- 失敗の分類と件数（全 12 問中、△4・×2 の計 6 件）：
  - 検索漏れ・不適合チャンク採用：3件（#3, #4, #6）
  - コマンド省略・表現フォーマット不適切：2件（#2: `uv run` 抜け、#8: シェルコマンドを LaTeX 数式ブロック化）
  - 根拠引用（`not_visible`）の不整合：1件（#12: 申告した文字起こしチャンクが `not_visible` で引用から除外され `citations: []`）

## 変更と前後の比較

<!-- 実装・発展で書きます。基礎でも、演習の STEP 3 を行ったときは書いてかまいません。 -->

- 変えた 1 か所：`packages/chat-core/src/quri_chat_core/infrastructure/pydantic_ai_engine.py` の `_ANSWER_RULES`（`"and separate the material-grounded part from the general-knowledge supplement."` の直後に `Even when the materials support most of the answer, label any step, command, or recommendation that does not appear in the retrieved materials as a general-knowledge supplement.` を1文追加。比較後に元へ復元済み）
- 比べた質問：#1「演習用のブランチを作り直したいときのコマンドは？」
- 変更前の回答（要点）とトレースの `prompt=`：`prompt=761a034bdf7d`（`keyword_search` 1回、引用3件、`elapsed_s=3.7`、出力630トークン）。「前の回までの作業が終わっている場合（`git switch main` / `git pull --no-rebase` / `git switch -c`）」と「終わっていない場合（`git fetch -f ... tag` / `git switch -c`）」の両方に加え、`already exists` や `git merge --abort` のヒントを補足。
- 変更後の回答（要点）とトレースの `prompt=`：`prompt=fd20d1cf4c11`（`keyword_search` が「作リ直す」の表記揺れで外れた後に `vector_search` に切り替え、引用2件、`elapsed_s=3.8`、出力365トークン）。開始タグから作り直すコマンド（`lec08-start` の例）に絞って簡潔に回答。
- 違い（変わらなかった場合も、そのまま書く）：`prompt=` ハッシュが変化したことを確認できた。変更後は出力が簡潔になり、変更前に付いていた一般的な補足ヒント節は出なくなった。ただし検索クエリにチャンク外のコマンドが混入しなかったため「一般知識による補足」の明示ラベル自体は付かず、1回だけの比較では検索経路の違い（`keyword_search` → `vector_search`）の影響も混ざる。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎（＋演習 STEP 3 を実施）
- 仮説（実装・発展）：（基礎のため対象外。次に実装へ進むなら、`keyword_search` だけで打ち切る前に `vector_search` を併用する指示、またはコマンドをコードブロックで出力し LaTeX 数式を使わない指示を1か所だけ変えて検証したい）
- 結果（発展は、秒数かトークン数の前後も）：全 12 問中、○ 6 問・△ 4 問・× 2 問（失敗 6 件）。最も多い失敗分類は「検索漏れ・不適合チャンク採用」（3件）、次いで「コマンド省略・表現フォーマット不適切」（2件）、「根拠引用（`not_visible`）の不整合」（1件）。全 12 問の合計は `elapsed_s=36.8` 秒、`input_tokens=171,665`、`output_tokens=3,582`（リトライ待機除く）。
- 気づき・疑問：
  - **#7 の挙動**：`keyword_search` で3回連続して第8回の資料ばかり返ったあと、4回目の `vector_search` で初めて第7回の該当チャンクを引けた。検索ツールの選択（キーワード vs ベクトル）が成否を大きく左右している。
  - **#8 の LaTeX 誤適用**：`_ANSWER_RULES` に「数式は常に LaTeX 記法を使う」という指示があるため、環境変数名やシェルコマンドまで `$$\text{...}$$` になっていた。
  - **#12 の `not_visible`**：トレースを読むと、回答には文字起こし資料を使っているのに `rejected: [{"reason": "not_visible"}]` となり、画面上は引用元0件になっていた。画面だけ見ていたら気づけない挙動だった。
  - Gemini 無料枠では 1 分 2 問ペースでも #6・#7 の1回目に一時エラーが発生した（65秒待機で再送して成功）。
