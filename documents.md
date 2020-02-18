# ぜんよみ！仕様書
本ドキュメントは、ニュース要約webアプリ「ぜんよみ！」の仕様書である。
## 要件定義
本項では主に以下について記述する。
* 要件概要
* 実現方法
* バックログ細分化
### 要件概要
本アプリの要件概要は以下の通り。
|概要  |詳細  |
|---|---|
|ニュース取得機能  |世界のニュースを取得。  |
|ネガポジ判定機能  |世界のニュースを良いニュース・悪いニュースで選別。  |
|3行要約機能  |ニュースを３行で要約。  |
|ストック機能  |気になったニュースをストックしておく。  |
|Tweet機能  |気になったニュースをTwitterでつぶやく。  |
### 実現方法
前項の要件を実現するための方法は以下の通り
#### ニュース取得機能
楽天 News APIで取得可能。
一日500件リクエストまで無料のため、30分に一回取得しても十分耐えうる。
##### 参考
* [世界中のニュースを検索・収集できる「News API」で情報収集アプリを作ってみた！]( https://blog.api.rakuten.net/api-tutorial-news-api-jp/)
* [News APIのサービスを利用してRNでNews一覧を作る](https://qiita.com/zaburo/items/a0c38de976ef4ea31cae)
#### ネガポジ判定機能
Pythonライブラリ「oseti」で実現可能。
また、osetiに渡す際にはMecabで形態素解析を行った上でコーパス抽出が必要な可能性有り。
##### 参考
* [日本語評価極性辞書を利用したPython用Sentiment Analysisライブラリ oseti を公開しました](https://qiita.com/yukinoi/items/46aa016d83bb0e64f598)
* [[Python][MeCab] Mac に oseti をインストールする](https://qiita.com/QUANON/items/6da4d83b0fd25ddc20ef)
#### ３行要約機能
Pythonライブラリ「summypy」で実現可能。
こちらもネガポジ判定機能と同様に入力文章に対して前処理が必要な可能性が大きい。
##### 参考
* [自動要約API「summpy」を使ってPostgreSQLに文章の要約機能を追加する](http://pgsqldeepdive.blogspot.com/2015/11/pgsummpy.html)
* [自動要約APIを作ったので公開します](https://recruit-tech.co.jp/blog/2015/10/30/summpy-released/)
#### Tweet機能
フロントまわりのJavaScriptで実現することになりそう？
カードのレイアウト等は後で要検討。
##### 参考
* [twitterのツイートボタンを設置する方法](http://webnonotes.com/web/twitter/)
### バックログ細分化
本項では、前項までまとめた内容を実現するためのおおまかなタスク分けを行う。
- 画面設計
    - 画面イメージ絵 作成
    - 画面遷移図 作成
    - 画面Mock 作成
- インフラ設計
    - デプロイ先サービス 選定
    - インストール予定ミドルウェア 洗い出し
- 機能設計
    - テーブル設計
- 環境構築
    - Githubリポジトリ 作成
    - st環境構築
- 開発準備
    - osetiのお試し実装
    - summypyのお試し実装
    - PythonからWebAPI呼び出すお試し実装
    - Webサービス立ち上げ時に気を付ける事 調査
- 開発
    - ニュース取得機能
    - ネガポジ判定機能
    - 3行要約機能
    - ストック機能
    - Tweet機能



