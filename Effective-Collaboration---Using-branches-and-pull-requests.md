### Using branches

This practice is useful for small teams, who are working on different features (like ours). 
So that none of our code in the master branch will break whenever we push something in the repo, we need
to use **branches**. Whenever you have a feature you want to create, we can create as many branches
as we could. 
```
# Assuming you've already cloned the project
git checkout -b erikka-add-item

# Do some edits here...

# Commit Changes
git commit -am 'Added item feature'

# Push to the git under the same branch name
git push -u origin erikka-add-item
```

#### Creating multiple branches
```
git fetch origin
git checkout -b erikka-branch-2 origin/master
git commit -am 'Added another feature'
```

### Merge your branch with another branch's changes

Given another branch roselle-branch. Erikka wants to merge this new branch with her own branch erikka-branch-2
```
git fetch origin
git merge origin/roselle-branch

# We need to push the merged work in erikka-branch-2 to the roselle-branch on the server.
git push -u origin erikka-branch-2:roselle-branch
```
### References

https://git-scm.com/docs/git-request-pull
https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project
http://codeinthehole.com/writing/pull-requests-and-other-good-practices-for-teams-using-github/