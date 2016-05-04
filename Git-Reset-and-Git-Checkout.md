**git reset [commit]**  
move the HEAD completely to that commit, just like back to that commit time. 

![](http://i.stack.imgur.com/Tiv4H.png)

git reset --soft [commit]  change in stage
git reset --mixed [commit] default behavior, changes in working directory, unstaged 
git reset --hard [commit] discard all the changes and go to that commit directly

**git checkout [commit]**  
this will the HEAD to that commit, but branch will remain pointing to latest commit, will create a detached HEAD situation, if commit based on HEAD and then switch to master branch, the commit will be lost.  
common use: to test something or look at the code for some previous commit, after looking, then use git checkout master to go back to original place  
![](http://i.stack.imgur.com/C4BCo.png)

***  

**git reset HEAD [file] or git reset [file]**  
This will unstaged a file. git add [file] will add the file into the staged area, this command will unstage the file and put back into working directory   
common use: if accidentally add a file to the staging area, now want to reset that file. 

**git checkout -- [file] or git checkout HEAD [file]**  
Checkout the file from latest commit, it will overwrite and discard all the local changes.  
common use:  make some change of a file, but want to discard the changes now 

ORIG_HEAD contain the previous HEAD when running some dangerous operation  
git reset [commit] <-- this will set the ORIG_HEAD to be the HEAD before this operation  
git reset ORIG_HEAD will go back to original state  
