
ここではデータ構造について記載します。  
現在ドラフト版です。


## データの保存先

1. slidesディレクトリ
1. データベース

### slidesディレクトリ

slidesディレクトリは階層構造です。  
ユーザー、ディレクトリの順に入れ子になります。  
ディレクトリ名には**スラグ***を使います。  

slidesディレクトリのデフォルト位置は`emaki/slides/`です。  

```bash
slides/
    user-slag/
        slide-slag/
            0.png
            1.png
            2.png
            ...
```

たとえば、`my-name`ユーザーの`my-slide`スライドの、  
１ページ目の画像は以下に格納されます。  
`emaki/slides/my-name/my-slide/0.png`  
ページ番号は0から始まります。

### データベース

データベースにはredisを使用しています。  
キーは「：」区切りで表現します。
以下は、「開発環境」のID「9」のユーザーのユーザー名を取得するキーです。

```bash
emaki:development:users:9:name
```
各データの詳細なキーを知るには、以下のデータ構造をご覧ください。

## データ構造

ハイフンには整数値0が入ります。  
これは、EXISTS クエリによって存在確認を行うためです。  

#### globals:

IDが必要なとき、払い出しを行います。    
インクリメントを行い結果を返す「INCR」を使いましょう。
つまり、各整数は**総数**を現します。  

最初のユーザーにIDを払いだすときは、以下のようになるはずです。

```
INCR emaki:production:globals:userindex
     => 1
```

```bash
    globals:               -
        userindex:         Integer
        slideindex:        Integer
```

#### users:

users:で始まるキーには、以下のデータを保存します。  

- ユーザー情報
- スライド情報(画像以外)

ユーザースラグ「whereisshe」から  
ユーザーが存在するかを探す場合は、以下のようにします。  

```
KEYS emaki:production:users:*:whereisshe
    => "emaki:production:users:123:whereisshe"
```

このユーザーが投稿したスライドをすべて知りたいですか？  
KEYSを使いましょう。  

```
KEYS emaki:production:users:123:whereisshe:slides:*:*
     => [
            "emaki:production:users:123:whereisshe:356:good-slide",
            "emaki:production:users:123:whereisshe:702:better-slide",
            "emaki:production:users:123:whereisshe:921:best-slide"
        ]
```

投稿は３つでした。
スライド表示名を取得するには、以下のようにします。

```
GET emaki:production:users:123:whereisshe:356:good-slide
     => "いけてるスライド"
```

```bash
    users:                     -
        [userid]:              -
            [slag]:            -
                name:          String
                slides:        -  (以下に続きます)
```


```bash
    users:[userid]:[slag]:slides: -
        [slideid]:                -
            [slag]:                 String
                title:            String
                description:      String
                pageNumber:       Number
```
