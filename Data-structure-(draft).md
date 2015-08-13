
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
以下は、「開発環境」のID「9」のユーザー「its-me」のユーザー名を取得するキーです。

```bash
emaki:development:users:9:its-me:name
```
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
    emaki:[env]:globals:   -
        userindex:         Integer
        slideindex:        Integer
```

```bash
    emaki:[env]:users:         -
        [userid]:              -
            [slag]:            -
                name:          String
                slides:        -  (以下に続きます)
```


```bash
    emaki:[env]:users:[userid]:[slag]:slides:
        [slideid]:                -
            [slag]:               String
                title:            String
                description:      String
                pageNumber:       Number
```

ハイフンには "e" が入ります。(emakiの頭文字です。)  
これは、EXISTS クエリによって存在確認を行うためです。  
よりサイズの小さい整数としない理由は、  
INCR、DECRによる誤動作を防ぐためです。

[aaa]には何らかの文字列が入ります。  
たいていは一意に識別する**スラグ**です。
スラグは主にURLのために設定します。  
あなたのブラウザのURLを見てください、  
`https://github.com/1/2/wiki/`よりも  
`https://github.com/born-in-makuhari/emaki/wiki` のほうが  
すてきだと思いませんか？ :sunglasses: 

#### emaki:

emaki:ではじまるキーは、emaki用のデータベースです。  
環境ごとにキーを使い分けてください。  
ただ、手入力する機会はありません。  
gem「redis-namespace」はキーの先頭に自動でネームスペースを付加します。

#### emaki:[env]:globals:

IDが必要なとき、払い出しを行います。    
インクリメントを行い結果を返す「INCR」を使いましょう。  
つまり、各整数は**総数**を現します。  

最初のユーザーにIDを払いだすときは、以下のようになるはずです。

```
INCR emaki:production:globals:userindex
     => 1
```



#### emaki:[env]:users:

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
GET emaki:production:users:123:whereisshe:slides:356:good-slide:title
     => "いけてるスライド"
```

