## 環境
* Ubuntu14.04
* bind9
* bind9utils

### 書籍
* [DNS & BIND 第5版](http://www.oreilly.co.jp/books/9784873113906/): オライリーの書籍以外正直信用できなかったりする。設定とかは言うまでもないが、13章のBINDデバッグ出力の読み方とかも参考になる。  
* [DNS & BIND on IPv6――次世代インターネットのDNS](http://www.oreilly.co.jp/books/9784873115627/): これはipv6対応のやつ、読んだこと無いが、6対応する時には一読しようと思う

## DNSのセッティング時
問題なく、内引き、外引きを設定するようにするが、ネットワーク自体を落としちゃったり、ネットワークの起動のデバイスを元から変更するとネットワーク設定がおかしくなったりする。

### 文法チェック
```.sh
named-checkconf /etc/bind/named.conf.options
named-checkzone hoge.develop.server hoge.develop.server
named-checkzone hoge.develop.server hoge.develop.server.rev
```

### 名前解決の確認
* loopbakから行う
* 同ネットワーク上から行う
* 別ネットワーク上から行う  
```.sh
# digで内引き、外引きの設定確認
dig @127.0.0.1 hogehoge.develop.server
# dns問い合わせ
nslookup hogehoge.develop.server
```

### 80で確認
* nginxでavailableの設定だけ済ませる
* loopbakからcurl & 80リクエスト
* 同ネットワークからcurl & 80リクエスト
* 別ネットワークからcurl & 80リクエスト

### 443で確認
* sslオレオレ証明書作成
* loopbakから443リクエスト
* 同ネットワークから443リクエスト
* 別ネットワークから443リクエスト