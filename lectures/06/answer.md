# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング'})
- 気づき・疑問：複数ツールがあるときに、質問に合わせてモデルがどのように利用するツールを選んでいるのか疑問に思った。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：server.tool()(tools.search_glossary)に倣ってserver.tool()(tools.get_lecture_summary)とすることでget_lecture_summaryをMCPサーバーで公開した。
- 結果：新しくget_lecture_summaryツールが登録され、”第2回の講義についてまとめて”という質問をしたところ、呼ばれたツールはglossary_get_lecture_summary({'lecture': 2})で回答も第2回講義をまとめた内容になっていた。
- 気づき・疑問：LLMがしっかり,　ツールの説明文を理解して質問に合わせて適切なるツールをこちらが指示しなくても選ぶことができていた。
