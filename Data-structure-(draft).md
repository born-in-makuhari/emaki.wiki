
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

## データ構造

#### users:
```bash
    users:                 -
        [userid]:          -
            name:          String
            slides:        List
```

#### slides:
```bash
    slides:              -
        [slideid]:       Integer
            title:       String
            description: String
            pageNumber:  Number
```
