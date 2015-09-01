開発環境で動かすまでのガイドです。
必要なものが増えたらここに書きます。

![](https://github.com/born-in-makuhari/emaki/wiki/images/stack.002.png)

## 必要なもの

手で入れるものの名前だけ。

- git
- ruby
- ruby-devel
- bundler(gem)
- ImageMagick, pkg-config...(などrmagickが使うもの)
- rmagick(gem)
- qt5
- libxml2, libconv... (などnokogiriが使うもの)
- nokogiri(gem)
- redis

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
brew update
brew install imagemagick
brew install pkg-config
brew install ghostscript
```
画面テストのためqt5を入れてください  
https://github.com/thoughtbot/capybara-webkit/wiki/Installing-Qt-and-compiling-capybara-webkit  
OSX なら
```
brew install qt5
brew link --force qt5
```

画面テストのためNokogiri(gem)をいれてください。
OSXは以下を参考に
http://qiita.com/mist_dev/items/be2efa5913fa0fc861af


redisをインストールします
```
# CentOS
sudo yum --enablerepo=epel -y install redis
# Ubuntu
sudo apt-get install redis-server
# OSX
brew install redis
```

別の端末でredisを起動しておきます。
```
# CentOS
sudo redis start
# Ubuntu, OSX
redis-server
```

必要なgemをインストールします。
```
bundle install
```
rmagickでエラーが出るかもしれない
http://www.pistolfly.com/weblog/2011/11/cant-install-rmagick-2131-cant.html


bootstrapのファイルはgit管理外なので、  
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

# ここから下は２重管理なのでそろそろ消します
## ファイル
### Our logics(git target)

- README.md
    - おなじみREADME、ただのテキストです
    - https://github.com/born-in-makuhari/emaki ←ここに表示されてるやつです
- emaki.rb
    - サーバ起動です。
- lib
    - 各種ロジック。
    - emaki.rbが読み込みます
- views
    - slimで書いたビューが入ってます。
- spec
    - rspecで書いたテストが入ってます。
- sass
    - SCSSのスタイルシートが入ってます
- public
    - 静的に提供するファイル。
    - sinatraはデフォルトで　'/*' -> '/public/*' です


### Configures

- Gemfile
    - 必要なgemが増えたらここに書きます。
    - bundlerが使います。
- .rspec
    - rspecが使ってます。
    - ここに設定書くと暗黙的に適用してくれます。
    - documantation形式の出力が好きなのでgit管理下にいれてます。
- config.rb
    - compassが使います。
    - 例：「scssをcssにコンパイルする時、bootstrap-sassを使って、ここに出力してね」
- .gitignore
    - gitが使ってます
    - ここに記載したファイル・ディレクトリは、git管理外になります
    - 無視したいファイルが発覚したらここに書きます。
    - .gitignore自体はgit管理対象です。

### Auto generated or Implicit

- Gemfile.lock
    - bundle install で生成されます。
    - Gemfileを元に依存関係を記載したファイルです。
    - .gitignoreにいれてるので、気にしなくてＯＫです
- .bundle
    - bundlerが使ってます。
    - bundlerで何かすると、前回を記憶して同じようにやってくれます。
    - 例：パスを指定してインストール、使うときにbundle exec
    - .gitignoreにいれてるので、気にしなくてＯＫです
- logs
    - ログです
- .sass-cache
    - compass compile が使った後です。
- .git
    - gitが使ってます。
    - remoteの設定とか、オブジェクトファイルが入ってます
    - いじらないほうがいいです
- slides
    - スライドを保管するためのディレクトリです。
    - slides/username/slidename/1.png...という感じで
    - スライドの各ページが保存されます。
- tmp
    - スライドを変換する前に一時保存してます
    - ↓コレ使えばよかったのでは？
    - https://rubygems.org/gems/tmp/versions/3.1.0 