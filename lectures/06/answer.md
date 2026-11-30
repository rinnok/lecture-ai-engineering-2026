# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->
- 取り組んだレベル：基礎

- やったこと：
  - app/mcp_server.py に `server.tool()(tools.get_lecture_summary)` を1行追加した
  - 途中で app/tools.py の説明文を誤って書き換えたことに git status で気づき、元に戻した
  - --list-tools、--trace、git status、pytest で確認した

- 結果：
  - モデルに見えるツールが1個から2個になり、glossary_get_lecture_summary が増えた（エージェント側は変更なし）
  - 「第2回では何を学びますか？」で `[tool call] glossary_get_lecture_summary({'lecture': 2})` が呼ばれた
  - モデル応答は2回、入力 1,274 tokens、出力 197 tokens
  - 変更ファイルは app/mcp_server.py のみ
  - pytest は 22 passed

- 気づき・疑問：
  - エージェントは起動してサーバーにつないだときに、サーバーからツールの一覧を見せてもらう。そのため、エージェント側を変えなくてもツールが増えた。
  - app/tools.py の get_lecture_summary の説明文を、誤って1行書き換えていた（「第3回では何を学ぶ？」の文を「get_lecture_summary」にしてしまい、git status で気づいた）。同じ質問を戻す前後で実行すると、入力は 1,246 tokens から 1,274 tokens に増えた。どちらも同じツールが同じ引数で呼ばれた。増えたのは、ツールの説明文が長くなり、その説明文もモデルに読み込まれるからだと考えた。