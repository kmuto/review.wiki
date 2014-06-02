これまでは ``CHAPS`` / ``PREDEF`` / ``POSTDEF`` / ``PART`` というファイルを使ってきましたが、1.3.0 から ``catalog.yml`` が使えるようになります。これまでの内容をYaml形式に変更しただけですので、詳しい説明は不要かと思います。

以下、サンプルです。

```
PREDEF:
  - intro.re

CHAPS:
  - ch01.re
  - ch02.re

POSTDEF:
  - appendix.re
```

大きな変更点は「部（PART）」の扱いです。 ``config.yml`` で「部」を使用する場合は、「CHAPS」の項目にハッシュを追加してください。キーが「部」で、バリューの配列が「その部に含まれる章」になります。

以下、サンプルです。

```
CHAPS:
  - ch01.re
  - 第1部:
    - ch02.re
    - ch03.re
```

部を re ファイルにすることもできます。

```
CHAPS:
  - ch01.re
  - part1.re:
    - ch02.re
    - ch03.re
```