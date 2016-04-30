Windows
----

### インストール

* VirtualBox
* DockerToolbox

### 起動

* QuickstartTerminal
 * Windowsのコマンドプロンプトベースなので弱い
* dockerのホストにログイン
 * bashだけどWindowsよりまし

```
ssh docker@192.168.99.100
password: tcuser
```

* puttyの設定

```
-load docker -l docker -pw tcuser
```

### 確認

* Hello World!

```
docker run hello-world
```

### Tips


Linux
----

CentoOS6で実行したらカーネルパニックになった。

