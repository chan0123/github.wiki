git add . (add all files to staging area)  
git add [filename] (add file to staging area)  
git status (look at the status)  

git commit -m "commit message"  

**Unstage a file**  
git reset HEAD [filename]  

**Discard the change of a file, get original file from HEAD**  
git checkout -- [filename]



**Undo a commit, only revert the most recent commit**  
git revert HEAD (this will create a new commit, to remove the last commit)
git commit --amend -m "new commit message" (change the last commit message only)

**Undo a commit and redo**  
1. $ git commit -m "Something terribly misguided"              (1)  
2. $ git reset --soft HEAD~                                    (2)  
3. << edit files as necessary >>                               (3)  
4. $ git add ...                                               (4)  
5. $ git commit -c ORIG_HEAD                                   (5)  
 