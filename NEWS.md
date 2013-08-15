# version 1.1

## in general

* add inaobuilder
* use bundler instead of jeweler
* add review-init command
* fix many escape bug (enable escape ``\[`` in ``[...]``, etc.)
* many bugs are fixed

## review-compile

* add --structuredxml option(idgxml)
* add --toclevel option
* add --tabwidth option
* add --output-file option

## review-epubmaker and review-pdfmaker

* support ``foo.re`` filename in PART file
* rename tempolary dir name (bookname + "-pdf" and bookname + "-epub")

## review-epubmaker

* support epubversion and htmlversion option in YAML configuration file (EPUB3 support is experimental)
* support cover_linear option in YAML file

## review-pdfmaker

* separate tex template file from source code (see review.tex.erb)

## review-compile

* add command ``//centering``
* add command ``//olnum``
* fix arguments of ``//comment`` (1 -> 0..1)
* fix arguments of ``//source`` (1 -> 0..1)

## htmlbuilder
* use ``<code>`` instead of ``<tt>`` in HTML5
* support ``@<bou>`` (you should use CSS3)
* support highlight with pygments


***
(in Japanese)

# Version 1.1の変更点

## 全般

* inaobuilder追加
* jewelerからbundlerに変更
* review-initコマンドを追加
* エスケープされるべきところでされないバグを修正(``[...]``内で「``]``」がエスケープできない等)
* その他多数のバグ修正

## review-compile

* --structuredxmlオプション追加(idgxml)
* --toclevelオプション追加
* --tabwidthオプション追加
* --output-fileオプション追加
* --footnotetextオプション追加

## review-epubmakerとreview-pdfmaker共通

* PARTファイルの中にfoo.reといったファイル名を書けるよう修正
* 一時ファイルのファイル名を変更(文書名+"-pdf" or 文書名+"-epub")

## review-epubmaker
* epubversion、htmlversion追加(EPUB3は実験的サポート)
* YAMLファイルにcover_linearオプション追加

## review-pdfmaker
* review.tex.erbファイル追加

## review-compile

* ``//centering``記法追加
* ``//olnum``記法追加
* ``//comment``の引数を0..1に変更
* ``//source``の引数を0..1に変更

== htmlbuilder

* HTML5では``<tt>``を``<code>``に変更
* ``@<bou>``を追加
* pygmentsによるhighlightをサポート
