
ここではデータ構造について記載します。  
現在ドラフト版です。

# 2015/08/19

削除予定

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
    emaki:[env]:users:[user-slag]:       Hash
    emaki:[env]:slides:[user-slag]:[slide-slag]      Hash
```

[slug]にはキーとなる文字列が入ります。  
英字と「-」「_」で構成される、一意に識別するための**スラグ**です。
スラグは主にURLに使います。  

例：ユーザー「its-me」のスライド「good-slide」を閲覧する  
`http://example.com/its-me/good-slide`

#### emaki:

emaki:ではじまるキーは、emaki用のデータベースです。  
環境ごとにキーを使い分けてください。  
ただ、手入力する機会はありません。  

#### emaki:[env]:users:[user_slug]

users:* には、ユーザー情報を**ハッシュ**で格納します。

ユーザースラグ「whereisshe」から  
ユーザーが存在するかを探す場合は、以下のようにします。  

```
EXISTS emaki:production:user:whereisshe
```

このユーザーが投稿したスライドをすべて知りたいですか？  
KEYSを使いましょう。  

```
KEYS emaki:production:slide:whereisshe:*
     => [
            "emaki:production:slide:whereisshe:good-slide",
            "emaki:production:slide:whereisshe:better-slide",
            "emaki:production:slide:whereisshe:best-slide"
        ]
```

投稿は３つでした。  
スライド表示名を取得するには、以下のようにします。

```
GETHASH emaki:production:slide:whereisshe:good-slide name
     => "いけてるスライド"
```

