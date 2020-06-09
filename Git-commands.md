* `git log --all --decorate --oneline --graph` show commit graph
* `git branch <branch name>` creates new branch
* `git branch` shows all branches (asterix next to which branch is checked out)
* `git checkout <branch name>` 
* `git merge <branch name>` fast forward merge (git moves master branch to where future branch is, needs a direct path).
* `git diff <current branch>..<fast forward branch name>` shows what will change when you merge current branch into fast forward branch.
* `graph` check the impact of a merge (i.e. where is the head). 
* `git branch --merged` shows us which branches are merged. 
* `git branch -d <branch name>` delete named branch (only allow if merged, if not merged you can delete with -D but not recommended).
* `git merge <branch name>` 3 day merge into a new commit. Will say 'merge made by the recursive strategy'. 
* `git merge --abort` abort the merge
