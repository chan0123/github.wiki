**git reset [commit]**  
move the HEAD completely to that commit, just like back to that commit time. 

**Example: git reset HEAD~3**  
![](http://i.stack.imgur.com/Tiv4H.png)


**git checkout [commit]**  
this will the HEAD to that commit, but branch will remain pointing to latest commit, will create a detached HEAD situation, if commit based on HEAD and then switch to master branch, the commit will be lost.  
![](http://i.stack.imgur.com/C4BCo.png)