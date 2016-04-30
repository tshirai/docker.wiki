Windows
----

### 参考

* インストール～基本的なコマンドまで
 * http://qiita.com/rubytomato@github/items/6c3921c1828288001fb1
* 公式。左のリンク集がいろいろわかりやすい
 * http://docs.docker.jp/engine/installation/windows.html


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

### コンテナを操作する

* 起動してシェルで操作
 * exitするとホストに戻る

```
docker run -it centos /bin/bash
```

* コンテナの状況

```
$ docker ps -a
docker@default:~$ docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                         PORTS               NAMES
312205342d12        centos              "/bin/bash"              22 minutes ago      Exited (0) 11 seconds ago                          cocky_brahmagupta
db92e1a1025c        centos              "/bin/bash"              59 minutes ago      Up 59 minutes                                      jovial_perlman
ab2a6bf35592        hello-world         "/hello"                 59 minutes ago      Exited (0) 59 minutes ago                          furious_pasteur
```

* 開始してattach
 * やり直す前にtouch hogeしたファイルは残っていた。/tmp/hogeはなくなっていた
 * 

```
$ docker start 312205342d12
$ docker attach 312205342d12
```

* stopせずに出る
 * ctrl-pがこれに奪われているのでシェルで履歴を戻るためにctrl-ppが必要・・・

```
Ctrl-pq
```



### 情報

* dockerホストのイメージファイルのパス
 * /c/Users/shirai/.docker/machine/machines/default

* dockerホストのディスクの状態
 * コンテナをひとつ起動した状態

```
docker@default:~$ df -h
Filesystem                Size      Used Available Use% Mounted on
tmpfs                   896.3M    164.6M    731.7M  18% /
tmpfs                   497.9M     48.0K    497.9M   0% /dev/shm
/dev/sda1                17.9G      1.0G     15.9G   6% /mnt/sda1
cgroup                  497.9M         0    497.9M   0% /sys/fs/cgroup
c/Users                 931.0G    808.3G    122.7G  87% /c/Users
/dev/sda1                17.9G      1.0G     15.9G   6% /mnt/sda1/var/lib/docker/aufs
df: /mnt/sda1/var/lib/docker/aufs/mnt/ebff59f6b173193a965b41e7621aaa0d4b49ae7362774bade4254d419b9212e3: Permission denied
df: /mnt/sda1/var/lib/docker/containers/db92e1a1025cce2b3f3e93a55a2078305be60d0f37c0ef17aa1a35b20fc68428/shm: Permission denied
df: /var/run/docker/netns/c9b762cb8d51: Permission denied
```

```
docker@default:~$ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
db92e1a1025c        centos              "/bin/bash"         43 minutes ago      Up 43 minutes                           jovial_perlman
```

Linux
----

CentoOS6で実行したらカーネルパニックになった。

Dockerfile
----