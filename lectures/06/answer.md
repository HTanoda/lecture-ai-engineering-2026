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
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を1行追加した。回答を記入する前に、`git status --short` で変更がこのファイルだけであることを確認した。
- 結果：
  - ローカルで `uv run python -m app.mcp_agent --list-tools` を実行した。変更前は `glossary_search_glossary` の1件で、変更後は `glossary_get_lecture_summary` が加わり2件になった。
  - 同じサーバーコードを使った Codespace で `uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"` を実行した。Gemini のトレースには次の呼び出しと戻り値が表示された（戻り値は先頭行を抜粋）。

    ```text
    [tool call]   glossary_get_lecture_summary({'lecture': 2})
    [tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA
    ```

    最終回答には、事前学習とファインチューニングの違いと、LoRAで小さなモデルを追加学習する演習が含まれていた。
  - ローカルで `uv run pytest -q` を実行し、全21件が成功した（`21 passed in 3.39s`）。
- 気づき・疑問：エージェント本体と接続設定は同じままでも、次に起動すると新しいツールが一覧に現れた。トレースを見ると、質問の「第2回」が整数の引数 `lecture: 2` として渡され、サーバーが返した講義内容が回答に反映されるところまで確認できた。
