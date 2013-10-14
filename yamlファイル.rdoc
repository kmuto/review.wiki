= yamlファイルの検討
review-epubmaker-ngのepubmaker化に向けてYAMLを整理。

== 型
* bool: 論理値trueかnil
* int: 整数
* str: 単一文字列
* sarray: 文字列配列


== パラメータ
* bookname (str): ePUBファイルの名前になる
* booktitle (str): 書名
* aut (sarray): 著者名
* prt (sarray): 出版社
* asn (sarray): Associated name
* ant (sarray): Bibliographic antecedent
* clb (sarray): 貢献者
* edt (sarray): 編集者
* dsr (sarray): デザイナ
* ill (sarray): イラストレータ
* pht (sarray): 撮影者
* trl (sarray): 翻訳者
* date (str): 刊行日
* rights (sarray): 権利表記
* description (str): ブックの説明
* coverfile (str): カバーページのbody要素内に挿入する内容を記述したファイル名
* coverimage (str): カバー用画像。画像ディレクトリ内に置いてもディレクトリ名は不要(例: cover.jpg)
* urnid (str): 固有IDに使用するドメイン。指定しない場合には、時刻に基づくランダムUUIDが入る
* stylesheet (sarray): スタイルシート
* texstyle (str): LaTeXスタイルファイル
* texdocumentclass (sarray): LaTeXドキュメントクラス
* toclevel (int): 目次抽出レベル
* secnolevel (int): 本文（CHAPS）の見出し採番レベル
* epubversion (int): ePUBバージョン（2 or 3）
* htmlversion (int): HTMLバージョン (4 or 5)
* titlepage (bool): 表紙を出力するか
* toc (bool): 目次を出力するか
* mytoc (bool): ePUBデフォルト以外の独自目次を作成するか
* colophon (bool & str): 奥付を出力するか。trueの場合はテンプレートから生成。ファイル名の場合はそれを使用
* cover_linear (bool): カバーイメージをspineリニアに含めるか
* params (str): review-compileに渡すパラメータ--stylesheet=sample.css
* debug (bool): デバッグフラグ

== 廃止パラメータ
* posthook (str): XHTML変換後に実行されるスクリプト。hook_*に移行。
