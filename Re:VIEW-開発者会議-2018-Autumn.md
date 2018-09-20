# Re:VIEW 開発者会議 2018 Autumn (開催前)

- https://connpass.com/event/100084/

* 日時: 9/20 19:00-21:20
* 場所: インプレス会議室
* 参加者: suzuki, kmuto, vvakame, munepi,kdmsnr, kuboaki, takahashim, yyamane, k0miya, mhidaka

## 重点アジェンダ

- Re:VIEW 3.0リリースに向けて
    - スケジュール
    - 実装・修正すべき機能
- Re:VIEW 3.0に関係するTeXスタイルまわり
- post 3.0

- やまねさん相談ごと

## リリースについて
- スケジュール
  - ベータ #1107 技術書典がおわるまではきびしい。preview3で終わったら出す？ できればリリース1週間前くらいにRCandidate
  - リリース 10月末・11頭。たぶん10/29末

- 実装すべき機能
  - TeX: geometryにrevertかLayoutか #1090 #912 , PR #1076
    (これもいらなくなる) jsbook+geometryでもいいじゃんという気がする。magを使うオプションを使うほうが悪い
    geometryのお作法に合わせる必要が出てしまうが
    jlreq+geometryで文字の本文サイズがおかしくなるかも？ geometry->サイズ変更をするとハマる。サイズ変更→geometryにすればよいが
    (これはいらなくなる？) Layout for jsbook自体はいいのではという感じだけどノド指定がないのでそれは入れてほしい
    ◎派生クラスファイルを作る？ review-jsbook.cls 版面計算をこっちでやる。左右天地指定。ベースQ数指定。この場合はgeometryは排除。ドキュメントオプションで指定する。Q,W,L,H フォント名指定も？ トンボまでやる？
    紙面の大きさ(A5,B5,A4)、文字の大きさ(8pt〜1?pt)、行間を詰め気味にする、余白（上下左右）→munepiさん

  - review-init: ネットワーク取り込み #1102 #812 , PR #1105→コードレビュー(takahashim)　リダイレクトに対応してないけどまぁいいか
  - ファイルのライセンス #1093 RakefileとかはMITでいいのでは docはMIT。Sphinxだとcopyrightがファイル名に書いてある？そうでもない
  - TeX: 全面表紙の実装 #1064 ←塗り足し付きのマクロも必要そう includefullgraphics? review-jsbook.clsでやる？(jlreqのほうがちゃんとできるが…) PDFのオブジェクトをえいやっと置いてしまう手も。TikZでもできるがトリッキー。塗り足し前提でいいのでは(塗り足しがあるかどうかは判断できない)。用紙中央に原寸で貼ってしまえばいい（graphicxとマクロで実装するのがよさそう）。PNGを貼ったときの解像度誤認とか
  - TeX: デフォルトを印刷向きに #1032 →デフォルトでトンボをつければ気づくのでは？ 何もしないと入稿用に
　　　　　pdfmaker側に印刷・電子のオプション持たせる？ →documentoptionで与えるほうがいいのでは?

- 修正可能?
  - TeX: 印刷所名による奥付デザイン崩れ #963 →生のlatexのサンプルでもうちょっと検証。セルの改行送りと外の送りが違うのかも
  - imgmathのドキュメント記載 #875 →まだ隠し機能？
  - imgmath生成ロジックの改良 #868 →コンパイルログが大量に。日本語が通らない。スケール指定。大幅リライト？(post3.0)
  - bibpaperの見た目 #838 →使ってる人多い？ HTMLのをTeXの見た目に寄せる？ 箇条書きに任せたほうがいいのでは? →もうちょっと考える。見た目を変えちゃってもいいかも？
  - label/hrefの挙動違い #835 →LaTeXをHTMLのほうに寄せちゃおう
  - 縦書き時の著者欄 #695 → TeXの制約できつい。縦の奥付をがんばる必要ある？ yokoを使う？ フル貼りで奥付画像を貼ったほうがいいのでは
  - href内の単一%の処理 #304 → これは保留でもいいかな
  - column内のtableが出ない #222 これまだあるっけかな→そもそも H をデフォルトにしたので問題なさそう
  - texstyleにオプション付けられるようにする? #1109 →子スタイルに渡していくのがごちゃごちゃするのでやめよう

- 済み?
  - TeX: ユーザカスタマイズ用のスタイルファイル #917 →3.0での分割でOKっぽいのと、review-initダウンロードで対処
  - TeX: titlepageとcoverfileを独立に #848 #839 →3.0で分けたのでclose

## TeXスタイル

- review-jsbook(sty/ベースマクロ、装飾、とか): LuaLaTeX向けに zw,zh置き換え? #451 エラーが出ないくらいまで。review-jsbookのほうでは対応しない \zw,\zhを定義すればいいのでは(\relaxを忘れずに。see jlreq,plistings,ltjsbook)
- review-jlreq: ちと時間ない。まだダメなところ多い munepiさんコードを見ると派生のパラメータ渡しがわかるかなと
- review-techbooster: 3.0化。 @mhidaka への技術支援が必要か。takahashimさんがPR済み。自前の定義をどう書く？ まだ汎用的ではないがベストプラクティスではない。review-customに書く / reviewmacroに書く？ →config.ymlも上書きする前提でtexstyleパラメータで指定する
  review-custom.sty
  reviewmacro.sty
  texstyle:
  review-base,review-styleの更新をしやすくする。review-base.sty Re:VIEWからマクロ化する（必須）、style.sty 見た目。なくてもよい
- samples/syntax-bookなどのテスト用ドキュメント スタイルのサードパーティにはこれで試していってほしい

## post 3.0

- 節単位での管理方法 #1108 節単位じゃないとatomで重くなる？ 節単位で執筆者もある。mapfileとpreprocでとりあえず？ 素敵なPR待ち
- PEG #235 ASTほしい！ 参照や表の中にあるとまずい？ ブロックタグのpreとparaの分岐がbuilderでがんばってるのが辛い。インラインもちょっと怪しい
- ブロックタグのputs/printを文字列返し #741 →気合い入れてやらないと…
- TeX: 表セル改行ってもうちょっとなんとかならないか
- HTML: CSSフォルダはいる？ #631 →入れる？
- HTML: id一意性 #46 #551 いちおうreview-epub2htmlでは内部で無理矢理置換して実装済み
- 番号箇条書き #347
- 表の表現手法 #110 #341 #195 Markdownの表がたのしい！ SphinxにはExcel読み込みが
- dt/dd途中の#@#による断絶 #151
- 箇条書き付随段落・リストの表現 #109
- ブロックの入れ子 #108

- 質問：教材
-- ppt(8、３００p) | asciidoctor->HTML,PDF
-- HTMLがプレゼン資料(ベース), PDFを教材(詰めてドキュメントとして読めるように)
-- 同じ教材のリソースから作成
-- ブロック要素用意してbeamerで吐くとか
-- コンテンツは1つにまとめたい
-- KeynoteのXMLから吐き出せばいけたり？ ppt2review?

- 投げ銭？
-- ThinkITでRe:VIEWを使用
-- IssueHunt。Issueに投げ銭。PRを送った人にキャッシュバック
-- OSSの持続性
-- PayPalでいける。引き出しで所得税がかかる
-- PR送り手8割、プロジェクト2割
-- バウンティソースとか
-- 今のところはいいかな