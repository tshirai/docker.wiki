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

