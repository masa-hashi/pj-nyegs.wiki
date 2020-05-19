
docker環境起動後に、以下のコマンドを実行するとTESTが走行する。

```
docker-compose exec app go test -v ./hello
```
以下、実施結果(OK:2 NG:1の例)
```
=== RUN   TestHelloJapanease
    TestHelloJapanease: hello_test.go:14: TestHello End.
--- PASS: TestHelloJapanease (0.00s)
=== RUN   TestHelloEnglish
    TestHelloEnglish: hello_test.go:24: TestHello End.
--- PASS: TestHelloEnglish (0.00s)
=== RUN   TestHello
    TestHello: hello_test.go:31: 
        actual：   Hello, World! 
        expected：  Hello! Hello, World!
    TestHello: hello_test.go:34: TestHello End.
--- FAIL: TestHello (0.00s)
FAIL
FAIL    work/hello      0.004s
FAIL
```