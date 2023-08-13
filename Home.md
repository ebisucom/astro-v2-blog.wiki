『Astro v2とTinaCMSでシンプルに作るブログサイト』のサポートwiki です。
変更等があれば追加していきます。

## plaiceholder のバージョン [2023年8月13日]
書籍 p.72 でインストールしている plaiceholder ですが、最新の plaiceholder@3.0 で仕様が変更され、まったくの別物になっています（ファイルの取り回しの部分が削られ、変換機能だけになっています）。

本書で解説した使い方をしたい場合には、「plaiceholder@3.0 を使う必要はない」と公式の [Upgrading to 3.0](https://plaiceholder.co/docs/upgrading-to-3) にもありますので、

```sh
# npm
$ npm install plaiceholder@2

# yarn
$ yarn add plaiceholder@2

# pnpm
$ pnpm add plaiceholder@2
```

としてインストールしてください。2.x.x の最新バージョンがインストールされ、書籍で解説している機能が使えます（確認した時点では、2.5.0がインストールされます）。
