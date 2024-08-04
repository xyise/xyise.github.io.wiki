* rebase: 
  * from a feature repo, call ` git rebase main`
  * then, *incoming* is from the feature. *current* is from the main. (not the other way!). See [here](https://www.creepingcoder.com/2019/09/21/incoming-change-in-vscode/).
* clean commit history:
  * If the history in the branch is linear:
    * pull the main branch: Do need to change to checkout main.
    * rebase to main: (let's assume not conflict for now)
    ```
    git rebase main
    ```
    
    * look at the history:
    ```
    git log
    ```

    * reset to the commit starting point: 
    ```
    git reset [commit hash]
    ```
    This will make the latest files as if unstaged changes. 
    
    * stage them (`git add -A`) and commit (`git commit -m "msg"`)
    
    * push with force: `push -f`

  * using interactive rebase: [here](https://thoughtbot.com/blog/git-interactive-rebase-squash-amend-rewriting-history)
  * squal all commits: from [here](https://stackoverflow.com/questions/25356810/git-how-to-squash-all-commits-on-branch). Note the main/master branch name.
    ```
    git checkout yourBranch
    git reset $(git merge-base main $(git branch --show-current))
    git add -A
    git commit -m "one commit on yourBranch"
    ```
    
  * To set certain files/folders to a certain commit (see [here](https://stackoverflow.com/questions/7147270/hard-reset-of-a-single-file))
  ```
  git checkout [commit hash] -- [file or folder path]
  ```
  * Also this see [here](https://stackoverflow.com/questions/2620775/revert-changes-to-a-file-in-a-commit)
  ```
  git show [hash] -- [file] | git apply -R
  ```
  In the link above, it shows how to rewrite a history (so a cleaner way, I presume). But, it is more involved.

* to reset: https://stackoverflow.com/questions/12481639/remove-file-from-latest-commit

* checkout remote branches
  ```
  git fetch origin
  git branch -a
  git checkout -b [BRANCH NAME] origin/[BRANCH NAME]
  ```
  
* git pull script: When there are other repo dependencies, it would be good to update those dependent repos except the current repo. A script would be something like: 
   ```
   #!/bin/bash
   echo "pull dependent repos..."
   cd [TO THE ROOT FOLDER]
   for file in *; do 
       if [[ -d "$folder" && "$folder" != "[the folder]" ]]; then 
           echo "$folder"
           cd $folder; git pull
           cd ..
       fi 
   done
   ```

