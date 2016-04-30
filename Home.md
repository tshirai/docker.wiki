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
 * パスワードはtcuser
 * 秘密鍵 /c/Users/shirai/.docker/machine/machines/default/id_rsa

```
ssh docker@192.168.99.100
```

* puttyの設定
 * 上記の設定でセッションを保存する
 * ユーザー名+秘密鍵の利用を推奨？
 * パスワードを使う場合は以下の起動オプションで起動(CraftLaunchに登録)

```
-load docker -l docker -pw tcuser
```

### 確認

* Hello World!

```
docker run hello-world
```

ということはdocker-terminalはsshでdockerホストに入ってdockerコマンドを実行しているのかな。

### 情報

* boot2dockerの場所
 * /c/Users/shirai/.docker/machine/machines/default


Linux
----

CentoOS6で実行したらカーネルパニックになった。

