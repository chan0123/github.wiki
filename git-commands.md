git add . (add all files to staging area)  
git add [filename] (add file to staging area)  
git reset HEAD [filename] (un-stage a file)  
git status (look at the status)
git commit -m "commit message"  

**Unstage a file**  
git reset HEAD [filename]

**Discard the change of a file, get original file from HEAD**  
git checkout -- [filename]
git checkout [commit] [filename]

**tips for checking the status and history**  
git log -5 (show the last 5 commits)  
git log --oneline  
git log --since="2016-04-20"  
git log --since=2.weeks  
git log --graph --oneline --decorate -all -10  

**find the difference**
git status (see what is in the staged area)
git diff (working directory)
git diff --cached (staging area)
git diff [filename]
git diff master..new_branch
git diff [commit] filename 
git diff [commit_a]..[commit_b] filename
git diff HEAD^
git diff HEAD~2

**reset to a particular commit, like time travel back**  
git reset --soft  (change in working directory and in stage area)  
git reset --mixed (default behavior, change in working directory, unstage)  
git reset --hard  (discard all local change and reset to that commit)  
recommend to just reset to HEAD, if you reset to a previous commit and create a new commit, then it will branch off from origin/master and you will need to merge  

**Undo a commit, only revert the most recent commit**  
git revert HEAD (this will create a new commit, to remove the last commit)
git commit --amend -m "new commit message" (change the last commit message only)

**Undo a commit and redo**  
1. $ git commit -m "Something terribly misguided"              (1)  
2. $ git reset --soft HEAD~                                    (2)  
3. << edit files as necessary >>                               (3)  
4. $ git add ...                                               (4)  
5. $ git commit -c ORIG_HEAD                                   (5)  
 
**untrack a file inside git repo**  
git rm --cached [filename]  

**Branches**  
git branch [new_branch]  
git checkout [new_branch]  
  
git checkout -b [new_branch] (create a new branch and change branch at the same time)  
git diff master..new_branch  
git branch -m new_branch new_name_branch (rename a branch)  
git branch -d branch_to_delete (will warn if the branch is not merged yet)  
git branch -D branch_to_detete (without warning, force delete)  

git checkout master
git merge new_feature (merge the new feature branch into master)


