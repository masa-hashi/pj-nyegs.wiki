## HttpServerとして動かす

docker起動でhttpServerとしてhttpServer.goが実行されているため、

以下のコマンドでアクセス可能な状態となる。

```
curl localhost:8080/hello
```

出力結果
```
<h1>Hello, World</h1>
```