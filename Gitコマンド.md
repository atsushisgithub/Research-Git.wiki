# 1. 開発準備  
 ※上から順番にコマンドを実行する  
 git fetch  
 git checkout [おおもとのブランチ名]  
 git checkout -b Issue#[割振番号]  

# 2.開発が終わったら  
 git checkout [おおもとのブランチ名]  
 git log --oneline  ← 修正前の先頭が、どこにいるか確認  
 git checkout Issue#[割振番号]  
 git log --oneline  ← 修正した箇所が、[おおもとのブランチ名]と一致しているか確認  
 git checkout [おおもとのブランチ名]  
  --> [おおもとのブランチ名]と一致していたら、画面のPullrequで、SquashMergeを実行する。  
 git pull origin [おおもとのブランチ名]  

 ※以下、修正した箇所が一致していなかった場合にrebase実行  
  git checkout Issue#[割振番号]  
  git rebase [おおもとのブランチ名] ← 強制的に大元ブランチの変更を取り込む（反映）開始時をずらす  
  ※ rebaseが発生する場合  
　　→ ブランチを作成したタイミングより、大元ブランチの変更が増えていた  

 git log --oneline   ← 他人の開発が取り込まれていることを確認  
 git push -f origin Issue#[割振番号]  ← リベース時にのみ実行（ペア必須！！）  
 → 次に、画面のpullrequで、sqashmarge(複数コミットを一つにまとめてマージする)を実行、残骸コミットをDeleteする。  
 git checkout [おおもとのブランチ名]  
 git pull origin [おおもとのブランチ名]  
 git branch -D Issue#[割振番号] ← 終了済Issueを削除  

# 3.ブランチ外で修正してしまった…
 git stash ← 修正済待避  
 git stash list ← 待避されたことの確認  
 git pull origin [おおもとのブランチ名] ← 最新に更新  
 git checkout -b Isuue#[割振番号] ← 修正するべきブランチの作成/ブランチ内に入る  
 git stash list ← 待避番号(stash@{番号})の確認  
 git stash pop stash@{番号} ← 待避の復元  
 git diff [ファイル名] ← Issue内での変更確認  

# 4.gitログ・ツリー確認
 git log --oneline --graph