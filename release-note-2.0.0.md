# Version 2.0.0

## New Features
* Load `./config.yml` if exists ([#477])
* Add webmaker ([#498])
* config.yml: Add ``review_version`` ([#276], [#539], [#545])
   * Raise error when configuration file has no review_version property.
   * Allow review_version to be nil, which means that I don't care about the version ([#592])
* Add experimental vertical orientation writing support ([#563])
    * tcy trial. TeX needs more modifications
    * Add experimental support for vertical writing
    * Add tcy style sample
* Support `[notoc]` and `[nodisp]` in header ([#506], [#555])
* LATEXBuilder: add option `image_scale2width` ([#543])
    * when image_scale2width is enable, scale option like `scale=0.5` is converted into `width=0.5\maxwidth`.
    * default value of image_scale2width is true, but the value in test is false
* Support ebpaj format. ([#251], [#429])
* Enable `inline_column` to refer other's column. ([#333])
* Refer to column in another chapter with `@<ref>`. ([#476])
* Migrate platex to uplatex ([#541])
* Add ReVIEW::YAMLLoader ([#518])
* Add direction in default setting ([#508])
* Allow pronounciation of booktitle ([#507])
* review-preproc: allow monkeypatch in review-preproc ([#494])
* Add command `//imgtable` ([#499])
* Disable hyperlink with `@<href>` with epubmaker/externallink: `false` in config.yml ([#509])
    * Support epubmaker/externallink option.
    * set epubmaker/externallink's default in Configure.
* Allow to use shortcut key of config ([#540])
    * enable to use `@config["foo"]` instead of `@config["epubmaker"]["foo"]` when using epubmaker
* Update epubversion and htmlversion ([#542])
* Support named parameters in EPUBmaker/PDFmaker ([#534])
* `externallink` option is available in all makers/builders ([#544])
    * `externallink` is defined in root of config.yml
    * enable to override `externallink` in EPUBMaker
* YAMLLoader: support Array for inherit ([#528])
* Add custom prefix and `<meta>` element in OPF ([#513])
* Add format for number ([#520])
    * %pAW (double-width uppercase latin),
    * %paW (double-width lowercase latin),
    * %pRW (double-width roman number),
    * %pJ (Kanji number),
    * %pdW (like %d arabic number, but 0-9 is double-width),
    * %pDW (double-width arabic number) in i18n number format.
* Accept multiple YAML configurations using inherit parameter. ([#511])
* PDFMaker: support history instead of pubhistory in config ([#566])
* review-compile: use config.yml as default. ([#479])

## Breaking Changes
* Delete backward compatibility of 'prt'.  ([#593])
* Delete backward compatibility of 'param'. ([#594])
* config:yml: 'pygments:' is obsoleted. ([#604])
* Remove obsolete inaobuilder. (upstream changed their mind to use modified Markdown) ([#573])
* Remove backward compatibility ([#560])
    * layout.erb -> layout.html.erb
    * locale.yaml -> locale.yml
    * PageMetric.a5 -> PageMetric::A5
    * raise error when using locale.yaml and layout.erb
    * `prt` is printer(`印刷所`), not publisher(`発行所`)  ([#562])
    * `発行所` is `pbl`.
* Obsolete `appendix_format` ([#609])
* Remove `-a/--all` option from review-compile ([#481])
* Remove obsolete legacy epubmaker

## Bug Fixes
* Escape html correctly. ([#589], [#591])
* review-epubmaker: fix error of not copying all images. ([#224])
* Fix several bugs around ``[nonum]``. ([#301], [#436], [#506], [#550], [#554], [#555])
* IDGXMLBuilder: fix wrong calcuration between pt and mm for table cell width on IDGXML. ([#558])

## Refactorings
* Remove global variables. ([#240])
* Set warning to false in test. ([#597])
* Avoid warnings (avoid circular require, unused variable, redefining methods, too many args) ([#601])
* Make `rake` run test and rubocop. ([#587])
* MakerHelper: class -> module ([#582])
* review-init: generate config.yml from doc/config.yml.sample. ([#580])
* Unify template engine ReVIEW::Template  ([#576])
  * HTMLBuilder: remove HTMLLayout
  * LATEXBuilder: use instance variable in templates ([#598])
  * LATEXBuilder: move lib/review/layout.tex.erb to templates/latex/ ([#572])
* Update config.yml.sample ([#579])
    * Add `history`, `language`
    * Fix `rights` and `date` to generate review-init
    * `htmlext` in epubmaker is xhtml, in global is html
    * `colophon` in pdfmaker is true
    * Fix some default values
* Remove code for 1.8 in test (for Travis) ([#577])
* Remove 1.9.3 from travis test. ([#557])
* Fix LaTeX templates ([#575])
    * Use instance variables instead of `values`
        * `@config` for Configure
        * `@documentclass` and `@documentclassoption` for \documentclass
        * `@coverimageoption` for \includegraphics of cover
        * `@input_files` to including CHAPS, PREDEF, ...
    * Remove newline and/or spaces (cosmetic changes)
    * Use `ReVIEW::Template` instead of ERB directly
    * Fix tests
* Use read BOM|utf-8 flag for opening files, instead of string replacing ([#574])
    * use read BOM|utf-8 flag for opening files, instead of string replacing
    * use :mode
* review-preproc: set default_external encoding UTF-8. ([#486])
* Fix pdf and epub build_path on debug ([#564], [#556])
    * use tmpdir and ensure removing for pdfmaker.
* Avoid cycle requires. ([#599])
* Escaping and i18ning. ([#533])
     - use i18n'd names_splitter string for splitting names (such as
       authors or contributors) in titlepage and colophon.
     - escape HTML tag of toctitle in toc file.
     - escape HTML tag of colophontitle and rights string in colophon file.
     - escape HTML tag of title in cover and titlepage.
     - use kind_of instead of instance_of.
     - use 'unless X' instead of 'if X.nil?' of one liner.
     - use deep_merge to merge epubmaker's default preset.
     - escape HTML tag of i18n'd part name.
     - add tests for HTML escaping.
* Use SecureRandom.uuid instead of ruby-uuid ([#497])
* Use ReVIEW::Converter instead of system() ([#493])
    * ReVIEW::Configure: add some default values
    * ReVIEW::EPUBMaker, ReVIEW::PDFMaker: basedir should be same as yamlfile
    * ReVIEW::EPUBMaker: stop building when error occured in compile *.re files.
* Remove zip command and use PureRuby Zip library ([#487])
* review-index: refine TOCParser and TOCPrinter ([#486])
* Remove deprecated parameters, change default value of some parameters. ([#547])
    unify config parameters to ReVIEW::Configure.values.
    remove 'hdnumberingmode' parameter. use --level option.
    remove 'deprecated-blocklines' parameter.
    change IDGXML 'nolf' parameter from 'false' to 'true'.
* sample config.yml should be config.yml.* ([#538])
* Add Hash#deep_merge ([#523])
* LATEXBuilder: use `\reviewunderline` instead of `\Underline`  ([#408])
* HTMLBuilder: use `class` instead of `width` for `//image[scale=XXX]`  ([#482], [#372])
* Add `name_of` and `names_of` method into Configure class to take 'name' attribute value. ([#534])
* EPUBMaker: reflected colophon_order. ([#460])
* TOCParser: ([67014a65411e3a3e5e2c57c57e01bee1ad18efc6])
    * remove unused method display_label
    * remove TOCRoot
    * refactor signiture of Chapter.new and Paragraph.new
* TOCPrinter: remove IDGTOCPrinter. ([#486])
* Add new methods: Book#catalog=(catalog) and Catalog.new(obj) ([93691d0e2601eeb5715714b4fb92840bb3b3ff8b])
* Chapter and Part: do not use lazy loading. ([#491])
    * Chapter.new and Part.new: read file and set @content immediately
    * Compilable#title: use @content instead of self.open
    * Compilable#size: use @content instead of load file.
    * Compilable#open: do not use File.open
    * TOCParser.parse: use Chapter#content instead of Chapter#open
* change prefix -> opf_prefix. ([2bbedaa2be03692cba5c4985b561ee2553bf1521])

## Docs
* README: rdoc -> md ([#610])
* Fix document in EN ([#588])
* Add note about writing vertical document
* Update quickstart.ja

## Code contributors
* [@arikui1911](https://github.com/arikui1911)

[#224]: https://github.com/kmuto/review/issues/224
[#240]: https://github.com/kmuto/review/issues/240
[#251]: https://github.com/kmuto/review/issues/251
[#276]: https://github.com/kmuto/review/issues/276
[#301]: https://github.com/kmuto/review/issues/301
[#333]: https://github.com/kmuto/review/issues/333
[#372]: https://github.com/kmuto/review/issues/372
[#408]: https://github.com/kmuto/review/issues/408
[#429]: https://github.com/kmuto/review/issues/429
[#436]: https://github.com/kmuto/review/issues/436
[#460]: https://github.com/kmuto/review/issues/460
[#479]: https://github.com/kmuto/review/issues/479
[#481]: https://github.com/kmuto/review/issues/481
[#482]: https://github.com/kmuto/review/issues/482
[#486]: https://github.com/kmuto/review/issues/486
[#487]: https://github.com/kmuto/review/issues/487
[#491]: https://github.com/kmuto/review/issues/491
[#493]: https://github.com/kmuto/review/issues/493
[#494]: https://github.com/kmuto/review/issues/494
[#497]: https://github.com/kmuto/review/issues/497
[#498]: https://github.com/kmuto/review/issues/498
[#499]: https://github.com/kmuto/review/issues/499
[#506]: https://github.com/kmuto/review/issues/506
[#507]: https://github.com/kmuto/review/issues/507
[#508]: https://github.com/kmuto/review/issues/508
[#509]: https://github.com/kmuto/review/issues/509
[#511]: https://github.com/kmuto/review/issues/511
[#513]: https://github.com/kmuto/review/issues/513
[#518]: https://github.com/kmuto/review/issues/518
[#520]: https://github.com/kmuto/review/issues/520
[#523]: https://github.com/kmuto/review/issues/523
[#528]: https://github.com/kmuto/review/issues/528
[#533]: https://github.com/kmuto/review/issues/533
[#534]: https://github.com/kmuto/review/issues/534
[#538]: https://github.com/kmuto/review/issues/538
[#539]: https://github.com/kmuto/review/issues/539
[#540]: https://github.com/kmuto/review/issues/540
[#541]: https://github.com/kmuto/review/issues/541
[#542]: https://github.com/kmuto/review/issues/542
[#543]: https://github.com/kmuto/review/issues/543
[#544]: https://github.com/kmuto/review/issues/544
[#545]: https://github.com/kmuto/review/issues/545
[#547]: https://github.com/kmuto/review/issues/547
[#550]: https://github.com/kmuto/review/issues/550
[#554]: https://github.com/kmuto/review/issues/554
[#555]: https://github.com/kmuto/review/issues/555
[#556]: https://github.com/kmuto/review/issues/556
[#557]: https://github.com/kmuto/review/issues/557
[#558]: https://github.com/kmuto/review/issues/558
[#560]: https://github.com/kmuto/review/issues/560
[#562]: https://github.com/kmuto/review/issues/562
[#563]: https://github.com/kmuto/review/issues/563
[#564]: https://github.com/kmuto/review/issues/564
[#566]: https://github.com/kmuto/review/issues/566
[#572]: https://github.com/kmuto/review/issues/572
[#573]: https://github.com/kmuto/review/issues/573
[#574]: https://github.com/kmuto/review/issues/574
[#575]: https://github.com/kmuto/review/issues/575
[#576]: https://github.com/kmuto/review/issues/576
[#577]: https://github.com/kmuto/review/issues/577
[#579]: https://github.com/kmuto/review/issues/579
[#580]: https://github.com/kmuto/review/issues/580
[#582]: https://github.com/kmuto/review/issues/582
[#587]: https://github.com/kmuto/review/issues/587
[#588]: https://github.com/kmuto/review/issues/588
[#589]: https://github.com/kmuto/review/issues/589
[#591]: https://github.com/kmuto/review/issues/591
[#592]: https://github.com/kmuto/review/issues/592
[#593]: https://github.com/kmuto/review/issues/593
[#594]: https://github.com/kmuto/review/issues/594
[#597]: https://github.com/kmuto/review/issues/597
[#598]: https://github.com/kmuto/review/issues/598
[#599]: https://github.com/kmuto/review/issues/599
[#601]: https://github.com/kmuto/review/issues/601
[#604]: https://github.com/kmuto/review/issues/604
[#609]: https://github.com/kmuto/review/issues/609
[#610]: https://github.com/kmuto/review/issues/610
[93691d0e2601eeb5715714b4fb92840bb3b3ff8b]: https://github.com/kmuto/review/commit/93691d0e2601eeb5715714b4fb92840bb3b3ff8b
[2bbedaa2be03692cba5c4985b561ee2553bf1521]: https://github.com/kmuto/review/commit/2bbedaa2be03692cba5c4985b561ee2553bf1521
[67014a65411e3a3e5e2c57c57e01bee1ad18efc6]: https://github.com/kmuto/review/commit/67014a65411e3a3e5e2c57c57e01bee1ad18efc6
