# branchの命名規則
|ブランチ機能名|役割|派生元|マージ先|
| ---- | ---- | ---- | ---- |
|master|公開するものを置くブランチ|-|-|		
|develop|開発中のものを置くブランチ|master|master|
|release|次にリリースするものを置くブランチ|develop|develop, master|
|feature-*|新機能開発中に使うブランチ|develop|develop|
|hotfix-*|公開中のもののバグ修正用ブランチ|master|develop, master|

branchの命名は **「_ブランチ機能名/issue番号_」** としてください。

参考元：https://qiita.com/c6tower/items/fe2aa4ecb78bef69928f
