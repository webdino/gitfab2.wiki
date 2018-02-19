![image](https://user-images.githubusercontent.com/60980/35190257-6d2df47e-fea0-11e7-91e1-7e6189c2cf04.png)

> Fabbleは情報をいつでも「使える」状態に保つことが重要だと考えています。先にあげたFork（分岐）機能は他人のレシピを再利用するための機能です。また、スライドショー機能を使うと作ったレシピを、ステップバイステップでブラウザいっぱいに表示できます。製作の過程を一度書けば製作メモとしても、プレゼンテーションファイルとしても機能します。
> https://fabcross.jp/topics/fabble/20151104_fabble_05.html

## フォーク

他のオーナーの`Project`を複製して、自分または自分が所属するグループの`Project`として作成する機能。

### フォークが可能なプロジェクト

自分が閲覧可能なすべてのプロジェクト

### 変更されるもの

- プロジェクトのオーナー `Project#owner`
  - フォーク時に指定したユーザー`User`またはグループ`Group`
- フォーク元 `Project#original`
  - 複製元の`Project`になる
- プロジェクト名（プロジェクトページのURL `http://fabble.cc/username/xxxxx`の`xxxxx`部分）
  - オーナーが同名のプロジェクトを持っていた場合に`xxxxx-1` `xxxxx-2`のように番号を付ける

### 複製されるもの

- プロジェクト`Project`
- `Recipe`
- `State`
  - `Recipe`に紐付いている
- `Figure`
  - `Project`および各`State`に紐付いている

※ただし『変更されるもの』に含まれるものは除く
※画像`Figures`が紐付けられている場合、それらも複製が作成される

### 複製されないもの

基本的に上記『複製されるもの』以外のすべて。

- `Collaborator`（共同作業者？）
- `Annotation`（注記？）
  - 各`State`に紐付いている
- `Like`（★）
  - `Project`および各`State`に紐付いている
- `Usage`（利用例？）
- `Tag`
- `Comment`
  - 各`State`に紐付いている
- `Note`（メモ）

### クリエイティブ・コモンズ

フォーク後のプロジェクトのライセンスは、フォーク元と同じか厳しくする方向（先ほどの例）で可能

![image](https://user-images.githubusercontent.com/60980/35221251-d7678a04-ffbc-11e7-9032-add701ec2ae7.png)

左から１の場合は、フォーク後は、１−４が。２の場合は2-4が選択できる
