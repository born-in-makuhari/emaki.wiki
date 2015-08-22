ruby, rspec, redis, などのTipsをメンバー間で共有するためのページ

# rspec

### 実行するテストをしぼりこむ

describe/context メソッドの第二引数にはハッシュを指定できる。コレを使うと、テストを分類することができる。railsではMVCモデルに合わせて、model/view/controllerで分類するのが一般的。

たとえば、フィーチャースペック（画面結合のテスト）を区別したいなら、以下のように書いておくと

```
describe '...', type: :feature do
  ....
end

describe '...', type: :feature do
  ....
end
```

以下のように、type=featureに絞り込んで実行できる。

```
rspec -t type:feature
```

### テストを使いまわす

テストケースは`shared_example`で切り出して、`it_behaves_like`で使いまわすことができる。テストケースに加えて、`before``after`も持つことができる。`shared_example`を入れ子にすることもできる。ただし切り出せないものもある。capybaraの`click_link`は切り出せなかった。

テストケースではない部分、before/afterやletなどを使いまわすときは`shared_context/include_context`が使える。

```

shared_example '普通のページ' do
  it { expect(last_response).to be_ok }
end

describe 'あるページ' do
  it_behaves_like '普通のページ'
end

```