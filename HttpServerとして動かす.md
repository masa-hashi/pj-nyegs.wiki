## HttpServerとして動かす

docker起動でhttpServerとしてhttpServer.goが実行されているため、

以下のコマンドでアクセス可能な状態となる。

実行コマンド
```
curl http://127.0.0.1:8080/hello
```

出力結果
```
Hello, World! from hello.
```

実行コマンド
```
curl http://127.0.0.1:8080/ping
```

出力結果
```
Hello, World! from ping.
```