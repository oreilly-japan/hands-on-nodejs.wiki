### `await`利用時に、`Uncaught SyntaxError: await is only valid in async function`のエラーが出る

本書記載のサンプルコードをREPLで実行した際にこのエラーが出た場合は、REPL起動時に`--experimental-repl-await`フラグを指定しているか確認してください。

```sh
$ node --experimental-repl-await
> await Promise.resolve('foo')
'foo'
```

`--experimental-repl-await`フラグについては、本書P.100のコラムを参照してください。