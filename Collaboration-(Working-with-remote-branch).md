**Check out a remote branch**  
git fetch  
git branch -v (list all the branches, including local and remote)  
git checkout [some_remote_branch]  
[http://stackoverflow.com/questions/1783405/checkout-remote-git-branch](http://stackoverflow.com/questions/1783405/checkout-remote-git-branch)

**Push a new remote branch**  
$ git checkout -b feature_branch_name  
... edit files, add and commit ...  
$ git push -u origin feature_branch_name  
[http://stackoverflow.com/questions/2765421/push-a-new-local-branch-to-a-remote-git-repository-and-track-it-too](http://stackoverflow.com/questions/2765421/push-a-new-local-branch-to-a-remote-git-repository-and-track-it-too)

**Get update from remote**  
git fetch  
git merge origin/master  
  
git pull