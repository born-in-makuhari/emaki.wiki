開発環境で動かすまでのガイドです。
必要なものが増えたらここに書きます。

## 必要なもの

- インターネット
- Ruby (2.0.0～)
- emakiのリポジトリ

## 準備

Rubyをインストールします。  
https://www.ruby-lang.org/ja/documentation/installation/
  
windowsにはインストーラがあります。  

```
# Debian, Ubuntu
sudo apt-get install ruby

# RHEL, CentOS, Fedora
sudo yum install ruby

# OSX
brew install ruby
```

gem「bundler」をインストールします。
```
gem install bundler
```

emakiのリポジトリをcloneします。
格納場所に移動してからはじめてください。
```
git clone https://github.com/born-in-makuhari/emaki.git
cd emaki
```

gem「rmagick」を使用するため、  
imagemagickとghostscriptを導入します。  
ghostscriptをいれないと、エラーを吐かないままPNGへの変換に失敗します。（1敗）  
(ghostscriptがないとPDF扱えない、が正しい？未検証)  

```
# Debian, Ubuntu
sudo aptitude install imagemagick libimagemagick libmagickcore libmagickcore-dev libmagickwand-dev
sudo apt-get install libgs-dev
sudo apt-get install ghostscript

# RHEL, CentOS, Fedora
sudo yum -y install ImageMagick
sudo yum -y install ImageMagick-devel
sudo yum -y install ghostscript

# OSX
brew install imagemagick
brew install pkg-config
brew install ghostscript # ※
```
※ サーバ503だったので .tar おとして make install しました。

必要なgemをインストールします。
```
bundle install
```

bootstrapのファイルはgit管理外です。  
compassを使って落とします

```
compass create . -r bootstrap-sass --using bootstrap
compass compile
```

テストながします。
```
rspec
```

サーバを起動します。
```
ruby emaki.rb
```

ブラウザで http://localhost:4567 を開いて確認してください。

------

## 読まなくていい解説

いろいろファイルがあって不安になると思いますので  
以下解説です。  

- emaki.rb
    - サーバ起動です。
    - まだこのファイルしかありません。
- views
    - slimで書いたビューが入ってます。
    - gem「slim」を使えば、HTMLをslimに変換することもできます。（知らなかった）
- slides
    - スライドを保管するためのディレクトリです。
    - /newにて送信すると作成されます。
    - slides/username/slidename/1.png...という感じで
    - スライドの各ページが保存されます。
    - git管理下ではないです。
- specs
    - rspecで書いたテストが入ってます。
- .rspec
    - rspecが使ってます。
    - ここに設定書くと暗黙的に適用してくれます。
    - documantation形式の出力が好きなのでgit管理下にいれてます。
- Gemfile
    - 必要なgemが増えたらここに書きます。
    - bundlerが使います。
- Gemfile.lock
    - bundle install で生成されます。
    - Gemfileを元に依存関係を記載したファイルです。
    - .gitignoreにいれてるので、気にしなくてＯＫです
- .bundle
    - bundlerが使ってます。
    - bundlerで何かすると、前回を記憶して同じようにやってくれます。
    - 例：パスを指定してインストール、使うときにbundle exec
    - .gitignoreにいれてるので、気にしなくてＯＫです
- .git
    - gitが使ってます。
    - remoteの設定とか、オブジェクトファイルが入ってます
    - いじらないほうがいいです
- .gitignore
    - gitが使ってます
    - ここに記載したファイル・ディレクトリは、git管理外になります
    - 無視したいファイルが発覚したらここに書きます。
    - .gitignore自体はgit管理対象です。
- README.md
    - おなじみREADME、ただのテキストです
    - https://github.com/born-in-makuhari/emaki ←ここに表示されてるやつです

----