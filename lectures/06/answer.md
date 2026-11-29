# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：MCP サーバー（app/mcp_servers.json）
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング', 'topics': ['general']})
- 気づき・疑問：プログラムに数行足すだけでMCPサーバーが利用可能

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：
`app/mcp_server.py` を開き、`TODO` の行の下に、次の最後の 1 行を書き足して保存します

   ```python
   server.tool()(tools.search_glossary)

   # TODO(宿題・基礎): get_lecture_summary も公開しよう
   server.tool()(tools.get_lecture_summary)
- 結果：
[tool call] でglossary_get_lecture_summary({'lecture': 2})が呼ばれ、講義の要点を以下のように返した。
## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…

- 気づき・疑問：
エージェント側を変えずにツールを追加できることが分かった。
