# URI設計
## URI一覧
アカウント機能は優先度低。まずはニュース取得から。
|Nest1  |Nest2  |Nest3  |概要  |
|---|---|---|---|
|zen-yomi  |news  |  |ニュース情報一覧取得  |
|  |news  |<id: news_id>  |ニュース情報取得  |
## ニュース情報一覧取得
### パラメータ
無し。(ユーザ認証も利用せず、単純にニュースのリストを取得するだけであれば、不要。)
### レスポンス
|Key  |型  |サイズ  |必須  |値の説明  |
|---|---|---|---|---|
|news  |List  |50  |○  |ニュース情報のリスト。(下段news欄参照。) |

#### news
|Key  |型  |サイズ  |必須  |値の説明  |
|---|---|---|---|---|
|id  |int  |-  |○  |id |
|title  |string  |30  |○  |ニュースの見出しタイトル。 |
|category  |string  |15  |○  |ニュースのカテゴリ名。 |
|image  |string  |-  |  |ニュースのイメージ画像|
|nega/posi  |boolean  |-  |○  |ニュースのネガポジフラグ。True = ポジ、False = ネガ |
|content  |string  |100  |○  |要約されたニュースの本文 |
|create_datetime  |datetime  |-  |○  |ニュース作成日 |

### レスポンスイメージ
{  
    "news": [  
        {  
            "id": 1,  
            "title": "わずか1日で「方針変更」　ネット批判にいらだつ官邸",  
            "category": "政治",  
            "image": "http://zen-yomi/news/img/1.img(リソースへのパス)",  
            "nega/posi": "false",  
            "content": "コロナウィルスで、70代男性患者1人が今も人工呼吸器が必要な重症となっている。",  
            "create_datetime": "2020-02-27 17:28:54.157777+09"  
        },  
        {  
            "id": 2,  
            "title": "同じ10番、W杯大活躍の兄を追う　田村熙、狙うは代表",  
            "category": "スポーツ",  
            "image": "http://zen-yomi/news/img/2.img(リソースへのパス)",  
            "nega/posi": "True",  
            "content": "トップリーグのサントリーでプレーする田村熙（ひかる）（26）が日本代表入りを狙っている。",  
            "create_datetime": "2020-02-27 17:28:54.157777+09"   
        }  
    ]  
}  