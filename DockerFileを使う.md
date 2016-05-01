基本
----

### 情報

* 基本的な使い方
 * http://www.infoscoop.org/blogjp/2014/12/20/create-docker-image-by-dockerfile/

### ファイルの場所

* ディレクトリの中に含める
 * DockerFileの他にコピーしたいファイルも置くとよい


### 実行

```
docker build .
```

記法とTips
----


### RUN

以下のようにつなげる。途中でエラーになったら？ログをどこに保存する？

```
RUN cmd1 \
  && cmd2
  && cmd3
```

### CentOS7の環境変数

RUNでprintenvした。PATHはまともふつう。SHELLがない。

```
HOSTNAME=9bedafc83c11
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
PWD=/
SHLVL=1
HOME=/root
_=/usr/bin/printenv
```