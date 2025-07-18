# Provider Release 
## Hotfix Release process
1. Merge hotfix branch to master . This will trigger release workflow and push new provider to terraform registry
2. Once workflow from step 1 is complete, we need to sync hotfix changes with develop branch.

 ```
 git checkout master
 git pull
 git checkout develop
 git pull origin develop  # Ensure you have the latest changes
 git merge --no-ff master -m "Merge {hotfix} changes from master to develop"
 resolve merge conflict by accepting current changes for conflicts related to provider version
 git push origin develop
 ```
3. Trigger start hotfix workflow set branch to master. This will start new hotfix by creating an incremented hotfix version branch