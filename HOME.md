# 経緯
<div name="story">
*** 坂根先生「あーあ、学生の就職活動の予定を把握できるシステム、誰か作ってくれねえかなぁ！」 ***

白羽の矢🏹➡️➡️➡️僕たち
</div>

# 1 概要
<div name="abstract">
学生の就職活動（会社訪問、面接）の予定をGoogleカレンダーに書き出すシステムです。

学生は、WEBブラウザもしくはLINE上で就職活動の予定の作成・編集等ができます。

管理者（先生側）は、以下のようなことが出来ます。

- 各学生の就職活動予定の管理
- 会社一覧の追加、削除
- 投稿種別の追加、削除
</div>


# 2 開発ルール
<div name="dev_rule"></div>


## 2.1 作業フロー
<div name="flow">
<img src="https://user-images.githubusercontent.com/67830980/120818117-47c3b180-c58d-11eb-9209-2aea4e6d40f1.png" alt="work_flow">
上記のフローチャートを元に開発を進めてください。


ブランチの命名については、<a href="https://github.com/Mr-Kyary/nosakane/wiki/ブランチの命名規則">ブランチの命名規則</a>を参照してください。
</div>


## 2.2 コーディング規約
<div name="code_conv">
VS codeの拡張機能である、「EditorConfig for VS Code」を使いましょう。

.editorconfigは狩野より配布したものを使ってください。

開発途中にコーディング規約を改定しなければいけない状況になった場合、

まず狩野に相談して、検討後、チームメンバ内で共有するものとします。

【参考資料】

 - https://www.neputa-note.net/2020/10/vscode-editorconfig.html
</div>


## 2.3 命名規則
<div name="name_conv"></div>


### 2.3.1 ブランチ
<div name="branch">
|ブランチ機能名|役割|派生元|マージ先|
| ---- | ---- | ---- | ---- |
|master|公開するものを置くブランチ|-|-|		
|develop|開発中のものを置くブランチ|master|master|
|release|次にリリースするものを置くブランチ|develop|develop, master|
|feature-*|新機能開発中に使うブランチ|develop|develop|
|hotfix-*|公開中のもののバグ修正用ブランチ|master|develop, master|

branchの命名は **「_ブランチ機能名/issue番号_」** としてください。

参考元：https://qiita.com/c6tower/items/fe2aa4ecb78bef69928f
</div>


### 2.3.2 データベース
<div name="database">
- 共通
  - 小文字を使用すること。**大文字は使用しない。**
  - スネークケースを使用すること。**単語はアンダースコア（_）で区切ること。**
  - 英語表記とすること。**ローマ字は使用しない。分からない場合は相談しましょう。**
- テーブル
  - 基本は複数形
  - 多対多は　**〜s（複数形） + "_" + 〜s（複数形）**とすること。<br>(e.g.) ❌⇨userscategories、user_categories　🙆‍♂️→users_categories
- カラム
  - データの状態を表す**分かりやすい**名前にすること。
  - 他テーブルの主キーとジョインするカラムは **テーブル名(単数系)_id**　とすること。
  - 時間を表すカラムは **過去分詞_on 、過去分詞_at**　とすること。<br>(e.g.) 🙆‍♂️→created_at、 scheduled_at など

参考元：https://qiita.com/genzouw/items/35022fa96c120e67c637
</div>
