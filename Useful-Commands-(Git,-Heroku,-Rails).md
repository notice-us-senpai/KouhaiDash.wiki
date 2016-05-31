Create new branch and switch over to it: git checkout -b <branch>  

Move changes in working directory from one branch to another:  

    git stash  
    # <branch> is the other branch  
    git checkout <branch>  
    git stash apply stash@{0}  
    # use tab-completion, you may have stash@{1} and so on if you do not call clear  
    git stash clear  

Archive branches in Git http://stackoverflow.com/questions/1307114/how-can-i-archive-git-branches  