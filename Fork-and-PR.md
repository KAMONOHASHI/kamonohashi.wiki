
### 登場人物
- Contributors
- KAMONOHAHI team

### Fork and Development
1. 【Contributors】KAMONOHASHI/kamonohashiのGitHubリポジトリを開く
2. 【Contributors】GitHub画面右上のForkボタンを押してForkし、{{your GitHub account}}/kamonohashiのようなリポジトリを作る
3. 【Contributors】{{your GitHub account}}/kamonohashiをローカルにcloneする
4. 【Contributors】ブランチを切る(新機能開発ならfeature_~、バグ修正ならfix_~とか。#~といったIssue番号を含めると、Pull Request番号との区別がつきにくくなるため非推奨)  
   - `git checkout -b "fix_pulldown"`

5. 【Contributors】作成したブランチに対してコミットする
   - コミットメッセージにGitHubのIssue番号を"#130 "といった形で付与しておくと、Issueと自動で結びつく

6. 【Contributors】作成したブランチを{{your GitHub account}}/kamonohashiにpushする
   - `git push origin "fix_pulldown"`

7. 【Contributors】作成したブランチをKAMONOHASHI/kamonohashiにPull requestを送る
   - コミットが1つの場合、コミット名が自動的にプルリクエストタイトルとなる。しかしコミットにIssue番号が記載されている場合、Pull request番号との区別がつきにくくなるため非推奨
   - どのブランチにPull requestを送るかは、要検討。新機能ならmaster、あるバージョンに対してのバグ修正ならそのブランチ、両方なら両方?

8. 【KAMO】Pull requestに対してレビュアーをアサインする
9. 【KAMO】レビュアーがレビューする(レビュー方法参照)
   - Approveであれば、レビュアーがマージする。このマージにより、Issueがcloseする場合Issueのクローズ処理も行う。マージ時のコメントに`close #100`のように記載すると、該当するIssueをクローズすることができる。
   - Request Changesであれば、マージせずに修正依頼する
  
10. 【Contributors】 Request Changesであった場合は5に戻って、修正作業を行う。修正作業が完了次第pushすることで、Pull requestが更新される。
11. 【Contributors】 マージされた場合はブランチを削除する(任意)
   - GitHub上のブランチはBranchesの画面から消せる
   - ローカルのブランチは`git branch -D "fix_pulldown"`

※Pull requestはあるブランチを何らかのブランチにマージする申請であるため、Pull request後に同一ブランチに対して変更を行うと、その変更も取り込まれる可能性がある。そこで、ブランチを切って開発する必要がある。
※【Contributors】"Allow edits from maintainers"のチェックボックスを有効にしておくこと。


### レビュー方法
1. 開発に用いているリポジトリのディレクトリに移動する。  
   - `cd kamonohashi`
2. 本流のリポジトリ(KAMONOHASHI/kamonohashi、現状はhama1080/PrivatePlatypus)の、リモートリポジトリとしての登録がまだであれば、登録する。
   - `git remote add upstream https://github.com/KAMONOHASHI/kamonohashi`

3. 該当Pull requestのページを開き、Pull request番号を確認する。
4. 該当Pull requestをfetchする。例えばPull request番号が132の場合、以下のコマンドでfetchできる(branchコマンドでは出てこないFETCH_HEADブランチが作成される)。
   - `git fetch upstream pull/132/head`
   - ※`git fetch upstream pull/ID/head:BRANCHNAME`と、末尾にブランチ名をつけることで、新たなブランチを作ることも出来る
4. FETCH_HEADブランチをcheckoutする。
   - `git checkout FETCH_HEAD`
   - ※FETCH_HEADはmasterブランチに対するPull requestの場合、masterブランチの最新状態に対して新たな変更が加えられたもの。0.9ブランチに対するPull requestの場合、0.9ブランチの最新状態に対して新たな変更が加えられたものとなる。
5. 動作が適切かや、コードが不明瞭でないかなどをレビューする
   - 問題なければApproveコメントをつけてレビューを完了する。
   - 受け入れがたいものであれば、Request changesコメントをつけてレビューを完了する。
6. ローカルのブランチをもとに戻す
   - `git checkout master`

### (メモ)レビュアー側でPull requestを修正する方法
Pull requestを出す人が、"Allow edits from maintainers"のチェックボックスを有効にしている場合、レビュアー側でコードの修正が出来る。  
参考: https://www.ncaq.net/2017/10/16/  
  
例えば"testUser"の"fix_window_title"ブランチを編集する場合  

1. 該当Pull requestを出した人のリポジトリをリモートリポジトリとして登録する。
   - `git remote add testUser https://github.com/testUser/PrivatePlatypus.git`
2. branchを取得
   - `git fetch -p --all`
3. pull requestが出されたブランチをcheckout
   - `git checkout -b fix_window_title testUser/fix_window_title`
4. 修正、コミット
5. pull requestが出されたブランチにpush
   - `git push --set-upstream testUser fix_window_title`
6. pull requestが更新される