git add . (add all files to staging area)  
git add [filename] (add file to staging area)  
git status (look at the status)  

git commit -m "commit message"  

**Unstage a file**  
git reset HEAD [filename]  

**Discard the change of a file, get original file from HEAD**  
git checkout -- [filename]
git checkout [commit] [filename]

**tips for checking the status**
git log -5 (show the last 5 commits)  
git log --oneline  
git log --since="2016-04-20"  
git log --since=2.weeks  
git log --graph --oneline --decorate -all -10  

git diff [filename]
git diff master..new_branch
git diff [commit] filename 
git diff [commit_a]..[commit_b] filename

** reset to a particular commit **  
git reset --soft  (change in working directory and in stage area)  
git reset --mixed (default behavior, change in working directory, unstage)  
git reset --hard  (discard all local change and reset to that commit)  
recommend to just reset to HEAD

**Undo a commit, only revert the most recent commit**  
git revert HEAD (this will create a new commit, to remove the last commit)
git commit --amend -m "new commit message" (change the last commit message only)

**Undo a commit and redo**  
1. $ git commit -m "Something terribly misguided"              (1)  
2. $ git reset --soft HEAD~                                    (2)  
3. << edit files as necessary >>                               (3)  
4. $ git add ...                                               (4)  
5. $ git commit -c ORIG_HEAD                                   (5)  
 