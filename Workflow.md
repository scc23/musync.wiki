**Text Editor**
* Set your tabs to use 4 spaces. This will ensure that all our code has the same alignment.

**Workflow**
1.  Make sure your repo is up to date with the master branch.
2.  Create a branch with a name that references your issue number (i.e. 123-your-branch-name).
    * You can do this via the GitLab UI or command line by running "git checkout -b 123-your-branch-name".
3.  Write your magical code.
4.  When you are ready to commit your changes.
5.  When you are done working on your issue, create a merge request and add the necessary code reviewers.<br>(Note: you will not be able to push directly to the master branch)
    * Adding "Closes #123" to your merge request description will automatically close the related issue when the branch is successfully merged.
    * You can pull updates from master into your branch by running "git pull origin master".
    * If there are merge conflicts, resolve them and run "git merge --continue".
6.  Once the merge request is approved and passes CI, merge your branch to master and remove the source branch.
7.  Once your branch has been merged into the master branch, ensure that your issue is closed.


**Tips:**
<br>
**Show a diff of a file:** git diff *filename*
<br>
**Revert all your changes:** git checkout .
<br>
**Revert the changes of a single file:** git checkout -- *filename*
<br>
**Go back 1 commit but keep the changes (unstaged)**: git reset --mixed HEAD~1
<br>
**Rebase with master branch**:
* git checkout master
* git pull
* git checkout your_branch
* git rebase master
* Fix any merge conflicts and then add resolved files
* git rebase --continue
* git push -f


**If you need to work on a quick fix in another branch but are not ready to push your changes in your current working branch:**
1. git stash - This will stash your changes in your current working branch.
2. git checkout another_branch
3. Do your work on another_branch...
4. When you are done working on another_branch, checkout your previous branch and run git stash pop. 


**Git**

Documentation: https://git-scm.com/docs

![git-cheat-sheet](https://www.git-tower.com/blog/content/posts/54-git-cheat-sheet/git-cheat-sheet-large01.png)

**How to run CI locally**
* Run "vendor/bin/phpunit" in your terminal within the project directory