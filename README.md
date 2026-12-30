# fun-map

[![CI](https://github.com/funmary-app/fun-map/actions/workflows/ci.yml/badge.svg)](https://github.com/funmary-app/fun-map/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-CC%20BY%204.0-blue)](#ライセンス)

公立はこだて未来大学の本部棟 (1 階から 5 階) と研究棟 (1 階と 2 階) の学内マップです。テキストで地図を書く形式 [Layia](https://github.com/funmary-app/layia) のデータと、それを描いた SVG があります。[Funmary](https://github.com/funmary-app/funmary) の学内マップに使っています。

> [!IMPORTANT]
> 大学とは関係のない、非公式の地図です。部屋の並びを読み取り、升目の上に描いたもので、測量した図面ではありません。位置と大きさはおおよそなので、避難や工事など、正確さが必要な用途には使わないでください。

![本部棟 3 階の地図](images/main-3.svg)

## 地図

| 建物   | データ                                 | 図                                                                                                                                   |
| ------ | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 本部棟 | [main.layia](maps/main.layia)         | [1 階](images/main-1.svg)、[2 階](images/main-2.svg)、[3 階](images/main-3.svg)、[4 階](images/main-4.svg)、[5 階](images/main-5.svg) |
| 研究棟 | [research.layia](maps/research.layia) | [1 階](images/research-1.svg)、[2 階](images/research-2.svg)                                                                         |

図だけが要るときは、`images/` の SVG をそのまま使えます。プログラムで部屋の名前や位置を読むときは、[`layia`](https://www.npmjs.com/package/layia) などの Layia のツールで `maps/` を読み込んでください。

```js
import { readFileSync } from 'node:fs';
import { parse } from 'layia';

const building = parse(readFileSync('maps/main.layia', 'utf8'));
for (const floor of building.floors) {
  const classrooms = floor.rooms.filter((room) => room.kinds.includes('classroom'));
  console.log(floor.name, classrooms.map((room) => room.name));
}
```

位置と大きさは升目の数で、実際の長さではありません。右が東、上が北です。本部棟と研究棟は、升目と向きをそろえています。

## 部屋の種類

色は [kinds.css](maps/kinds.css) で決めています。

| 種類         | 意味                             |
| ------------ | -------------------------------- |
| `.classroom` | 授業で使う教室                   |
| `.facility`  | 食堂や体育館などの施設           |
| `.office`    | 番号の付いた部屋 (研究室など)    |
| `.stairs`    | 階段                             |
| `.elevator`  | エレベーター                     |
| `.restroom`  | トイレ                           |
| `.space`     | 通路の中の、名前のある場所       |
| `.other`     | そのほかの場所                   |
| `.entrance`  | 出入口などの目印 (大きさがない)  |

体育館と講堂は 2 つの階に出てくるので、片方の階だけを `.classroom`、もう片方を `.facility` にしています。教室を数えるときに重ならないようにするためです。

時間割で別の名前が使われている部屋には、`alias` にその名前を書いています。

使っているのは Layia の標準の書き方だけで、特定のアプリのための項目はありません。

## 地図を直す

間違いを見つけたら、[Issue](https://github.com/funmary-app/fun-map/issues) か PR で知らせてください。直すときは、[Node.js](https://nodejs.org) と [pnpm](https://pnpm.io) を入れて次のコマンドを使います。

```sh
pnpm install
pnpm format # 書き方をそろえる
pnpm check  # 書き間違いや部屋の重なりを調べる
pnpm draw   # images/ の図を描き直す
```

名前は横書きで、言葉の切れ目で折り返すようにします。長い名前には切れ目に `{wrap}` を書き、図で縦になる細長い部屋には `name at` で名前の場所を決めてください。

ほかの地図のデータや図面は写さないでください。PR で送られた変更も、下のライセンスで公開します。

## ライセンス

Copyright (c) 2026, otoneko. a.k.a. marron., oto-lab, and Funmary (funmary-app)

[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE) で公開しています。次のように出典を書けば、改変も商用での利用もできます。地図を変えたときは、変えたことも書いてください。

> [fun-map](https://github.com/funmary-app/fun-map) by otoneko. a.k.a. marron., oto-lab, and Funmary (funmary-app) is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

```md
[fun-map](https://github.com/funmary-app/fun-map) by otoneko. a.k.a. marron., oto-lab, and Funmary (funmary-app) is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
```
