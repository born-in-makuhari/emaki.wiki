
ここではデータ構造について記載します。  
現在ドラフト版です。


## データの保存先

1. slidesディレクトリ
1. データベース

### slidesディレクトリ

slidesディレクトリは階層構造です。  
ユーザー、ディレクトリの順に入れ子になります。  
ディレクトリ名には**スラグ**を使います。  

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
以下は、「開発環境」のユーザー「its-me」のユーザー名を取得するキーです。

```bash
emaki:development:user:its-me:name
```

redisを効率的に使うために、  
redis-objects と redis-namespace を使います。  
各データの詳細なキーを知るには、以下のデータ構造をご覧ください。

## データ構造

以下にキーの「構造」を記載します。  
上位から下位の目的のキーまでをコロンでつなげて表現します。

```
    emaki:             -
       development:    -
       test:           -
       production:     -
```

```bash
    emaki:[env]:user:          -
            [slag]:            -
                name:          String *
                slide:         -  (以下に続きます)
```


```bash
    emaki:[env]:user:[slag]:slide:
           [slag]:               -
               name:             String *
               description:      String
               pageNumber:       Number
```

*は必須の項目です。  
userやslideが存在する場合、何らかの文字列が入ります。  
これは、EXISTS クエリによって存在確認を行うためにも使います。  

[slug]には何らかの文字列が入ります。  
英字と「-」「_」で構成される、一意に識別するための**スラグ**です。
スラグは主にURLに使います。  

例：ユーザー「its-me」のスライド「good-slide」を閲覧する  
`http://example.com/its-me/good-slide`

#### emaki:

emaki:ではじまるキーは、emaki用のデータベースです。  
環境ごとにキーを使い分けてください。  
ただ、手入力する機会はありません。  
gem「redis-namespace」はキーの先頭に自動でネームスペースを付加します。

#### emaki:[env]:user:

user:で始まるキーには、以下のデータを保存します。  

- ユーザー情報
- スライド情報(画像以外)

ユーザースラグ「whereisshe」から  
ユーザーが存在するかを探す場合は、以下のようにします。  

```
EXISTS emaki:production:user:whereisshe:name
```

このユーザーが投稿したスライドをすべて知りたいですか？  
KEYSを使いましょう。  

```
KEYS emaki:production:user:whereisshe:slide:*:name
     => [
            "emaki:production:user:whereisshe:slide:good-slide:name",
            "emaki:production:user:whereisshe:slide:better-slide:name",
            "emaki:production:user:whereisshe:slide:best-slide:name"
        ]
```

投稿は３つでした。  
スライド表示名を取得するには、以下のようにします。

```
GET emaki:production:user:whereisshe:slide:good-slide:name
     => "いけてるスライド"
```

