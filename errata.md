# 『ハンズオンNode.js』の正誤表

下記の誤りがありました。お詫びして訂正いたします。

本ページに掲載されていない誤植など間違いを見つけた方は、[japan＠oreilly.co.jp](<mailto:japan＠oreilly.co.jp>)までお知らせください。

### 第1刷

|頁                    |誤                         |正  |
|:--                   |:--                        |:-- |
|目次（P.xviii）、9章（P.343, P.344, P.347, P.350） |Dokcer |Docker |
|1章 P.31 21行目       |オブエクト                 |オブジェクト |
|1章 P.36 10行目       |これららには               |これらには |
|5章 P.177 1行目       |終了しまってもかまいません |終了してしまってもかまいません |
|7章 P.278 19行目      |`fetchAll()`では`db.createReadStream()`を使い、`todo:`から`todo;`までの範囲のキーを持つデータを取得して返します。 |`fetchAll()`では`db.createValueStream()`を使い、`todo:`から`todo;`までの範囲のキーを持つデータを取得して返します。`db.createReadStream()`がキーと値をそれぞれ`key`、`value`プロパティとして含むオブジェクトのストリームを返すのに対し、`db.createValueStream()`は値だけのストリームを返します。 |
|7章 P.278 下から3行目  |`db.createReadStream()`で |`db.createValueStream()`で |
|11章 P.437 5行目      |`exports const bar = v` |`export const bar = v` |
|付録 A P.459 13行目   |`C:\>npm list` |`C:\>nvm list` |
