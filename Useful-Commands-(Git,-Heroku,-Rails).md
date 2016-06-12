Create new branch and switch over to it: git checkout -b name_of_new_branch  

Move changes in working directory from one branch to another:  

    git stash  
    git checkout name_of_another_existing_branch  
    git stash apply stash@{0}  
    # use tab-completion when typing stash@{...  
    # you may have stash@{1} and so on if you do not call clear  
    git stash clear  

Archive branches in Git http://stackoverflow.com/questions/1307114/how-can-i-archive-git-branches 

Undo local and unstaged changes https://githowto.com/undoing_local_changes

"Delete" a commit http://stackoverflow.com/questions/15772134/can-i-delete-a-git-commit-but-keep-the-changes