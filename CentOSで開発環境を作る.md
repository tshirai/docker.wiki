情報
----

* Docker + CentOS + sshd
 * http://qiita.com/comutt/items/1251cc19885947cd6d3d

構成案
----

いろいろ考えたが、開発環境を捨てたいか？

* ~/tmp/にお試しのコードがたくさんそろっている
* ~/localにいろいろそろっている
* nginxサービスを外に出したとして、どうやってアプリを置くの？面倒くさくないか？
 * nginx.confの実験でしか使わないのでは？

すると、nginxを使うためにCentOSの自分用のDockerFileをひとつ置いておけばいいのでは。

* 開発環境相当のDockerFileを作ってもよいが、githubを使うために秘密鍵を仕込むのは嫌だな。
* githubを使えないとプライベートリポジトリへのアクセスが非常につらい


### いままでに近い

* 開発環境はVirtualBoxの中のCentOS
* MySQLなどのサービスを外に出す

CentOS7でdockerを使う
----

### 参考

* http://qiita.com/Gin/items/60db45d0e83a6420c86c
 * ディスクスペースを別に用意した方がいいらしいが、とりあえずループバックデバイスを使う

### インストール

* インストール

```
sudo yum install -y docker
sudo systemctl enable docker
sudo systemctl start docker
```

* 確認

```
sudo docker run centos:6 /bin/echo 'Hello World'
Usage of loopback devices is strongly discouraged for production use. Either use `--storage-opt dm.thinpooldev` or use `--storage-opt dm.no_warn_on_loop_devices=true` to suppress this warning.
Hello World
```

* ループバックデバイスを使うことの警告を表示しない
 * sudo vi /etc/sysconfig/docker-storage
 * sudo systemctl restart docker


```
DOCKER_STORAGE_OPTIONS="--storage-opt dm.no_warn_on_loop_devices=true"
```
