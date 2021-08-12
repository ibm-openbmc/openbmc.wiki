1. Create a clone of repository if you have not already done so. 
   * git clone  git@github.com:ibm-openbmc/openbmc.git
   * Instructions below assume remote to this clone is "origin"

2. Create a fork of the repository
   * Fork button is in upper right of browser

3. Add fork to remote in repository
   * git remote add create-pr git@github.com:<fork-name-location>/openbmc.git

4. Check out or refresh 1020 branch in local repository 
   * to checkout first time: git checkout origin/1020 -b 1020 
   * or to refresh assuming your in 1020 branch by doing git checkout 1020 
   * git pull origin 1020 ( there are other methods to refresh search internet) 
 
5. Make changes in local repository 

6. Push changes to remote fork. Assumption: before pushing the local branch. branch has been refresh against the remote branch 
   * git push create-pr 1020

7. In browser go to either github.com/ibm-openbmc/openbmc or your fork location and select button to create pull request (PR) 
   follow instructions for creating a PR across forks and branches. Target the base 1020 branch (not master)

8. Add appropriate reviewers

9. Once approved the integration manager in collusion with maintainer of repo will merge the PR