
以下は進め方のガイドラインです。  
私が先輩方に教えてもらってやってみて、いいと思ったやり方の紹介です。  
まずは使ってみてください。  

    tl;dr
    - イシュータイトルはユーザーを主語にする
    - イシュー毎にブランチを切る
    - １人でもOKだしたらマージOK

---

### 1.はじめに

HuBoardを使います。  
githubのissueでカンバンできます。  
https://huboard.com/born-in-makuhari/emaki

---

### 2.まずはIssueをおこす

まずは、思いついたらなんでもイシューにします。  
タイトルあればOKです。    
HuBoard上の「Backlog」に表示されます。  

タイトルは、なるべく主語をユーザーにします。  

1. **スマホで自然に閲覧したい！** (これをタイトルにする)
1. グリッドシステムがほしい
1. bootstrapにしようかな？
1. そのためにはあれしてこれして・・・

困ったら[イシューのひな形](https://gist.github.com/craftpaperbag/9350ed30cb4081eb72a3)を使ってください。

---

### 3.Backlogに育てる

アイデアが増えてきたら、__優先度で並べます__。  
誰のイシューでも、並べ替えは自由です。  
いじられることでBacklogが育ちます。  

---

### 4.Backlogを実現する

Backlogのイシューを実装していきます。  
ながれを見ていきます。  

1. Backlog -> Ready
1. Ready -> Working - 実装する！
1. Working -> Done - プルリク送って、レビューして、マージする

#### 4-1.Backlog -> Ready

Backlogにやりたいイシューが見えてきたら、  
「Ready」に移動します。  
このとき、Asigneeをいれておくとスッキリします。  

#### 4-2.Ready -> Working

実装をはじめたらWorkingに移動します。  
この時、イシュー名でブランチを新しく切って使うといいです。  

```
git checkout -b say-hello
git push --set-upstream origin say-hello # リモートにsay-helloブランチを作成、手元のsay-helloと結びつける
```

こまめにpushしておけば、  
いつパソコンがぶっ飛んでも安心です。  

#### 4-3.Working -> Done

終わったら、PullRequestを作成します。   
PullRequestは、「マージしたいんだけど」というレビュー依頼になります。    
GitHubなら変更した行毎にコメントできます。  

誰かが「マージしてもOK」とコメントしたらマージします。　　
これで、masterに反映されます。　　
PullRequestには元になったイシュー番号を  
「#1」のように書いておくといいです。  

---

### 5.開発をサポートする周辺サービス

まだないです。

---

以上、ガイドとして参考にしてください。