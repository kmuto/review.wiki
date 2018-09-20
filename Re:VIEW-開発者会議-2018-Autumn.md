# Re:VIEW 開発者会議 2018 Autumn (開催前)

- https://connpass.com/event/100084/

* 日時: 9/20 19:00-
* 場所: インプレス会議室
* 参加者: suzuki, kmuto, vvakame, munepi,kdmsnr, kuboaki, takahashim, yyamane

k0miya,mhidaka

## 重点アジェンダ

- Re:VIEW 3.0リリースに向けて
    - スケジュール
    - 実装・修正すべき機能
- Re:VIEW 3.0に関係するTeXスタイルまわり
- post 3.0

- やまねさん相談ごと

## リリースについて
- スケジュール
  - ベータ #1107
  - リリース 10月末？ 11頭? 12月冬コミはあまり気にしなくてよいがあまりひっぱりたくもない

- 実装すべき機能
  - TeX: geometryにrevertかLayoutか #1090 #912 , PR #1076
    jsbook+geometryでもいいじゃんという気がする。magを使うオプションを使うほうが悪い
    Layout for jsbook自体はいいのではという感じだけどノド指定がないのでそれは入れてほしい
    (派生クラスファイルを作る？？)
  - review-init: ネットワーク取り込み #1102 #812 , PR #1105
  - ファイルのライセンス #1093
  - TeX: 全面表紙の実装 #1064
  - TeX: デフォルトを印刷向きに #1032

- 修正可能?
  - TeX: 印刷所名による奥付デザイン崩れ #963
  - imgmathのドキュメント記載 #875
  - imgmath生成ロジックの改良 #868
  - bibpaperの見た目 #838
  - label/hrefの挙動違い #835
  - 縦書き時の著者欄 #695
  - href内の単一%の処理 #304
  - column内のtableが出ない #222 これまだあるっけかな
  - texstyleにオプション付けられるようにする? #1109

- 済み?
  - TeX: ユーザカスタマイズ用のスタイルファイル #917
  - TeX: titlepageとcoverfileを独立に #848 #839

## TeXスタイル

- review-jsbook: LuaLaTeX向けに zw,zh置き換え? #451
- review-jlreq: ちと時間ない。まだダメなところ多い
- review-techbooster: 3.0化。@mhidaka への技術支援が必要か
- samples/syntax-bookなどのテスト用ドキュメント

## post 3.0

- 節単位での管理方法 #1108
- PEG #235
- ブロックタグのputs/printを文字列返し #741
- TeX: 表セル改行ってもうちょっとなんとかならないか
- HTML: CSSフォルダはいる？ #631
- HTML: id一意性 #46 #551 いちおうreview-epub2htmlでは内部で無理矢理置換して実装済み
- 番号箇条書き #347
- 表の表現手法 #110 #341 #195
- dt/dd途中の#@#による断絶 #151
- 箇条書き付随段落・リストの表現 #109
- ブロックの入れ子 #108