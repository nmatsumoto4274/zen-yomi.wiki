# インフラ仕様書
本ドキュメントは、ニュース要約webアプリ「ぜんよみ！」のインフラ周りに関する事項をまとめる。
## 必要ミドルウェア一覧
必要なミドルウェアの一覧は以下の通り。
* NginX
* Postgresql9.6
* Python3.6
* Cron
## デプロイ先サービス
Amazon EC2
### 参考
* [【20分でデプロイ】AWS EC2にDjango+PostgreSQL+Nginx環境を構築してササッと公開](https://qiita.com/tachibanayu24/items/b8d73cdfd4cbd42c5b1d)
* [AWSでEC2インスタンスを安全に使うための３つの注意点](https://public-cloud-pci-dss.jp/aws/418/)
* [CentOSでcronを動かす手順のまとめ](https://qiita.com/masarufuruya/items/52a2567d74a66db913dc)