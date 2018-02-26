* Create Pull request to **dev** branch

* Create branch from your own fork

* Always `rebase` with `dev` branch before creating any pull requests. Do not use `merge`

* Commit message should be like `Commit message- #XXX: ` (`XXX` is the ISSUE number)
* Review the source code

* Before merge, reviewer should go to **dev** branch and take latest changes of **dev** branch using
command 

    `git pull origin dev`

* Get the latest changes from the person who created the PR 

* You should add `remote` of the person's code in your local, you are going to merge


* Use following git command to merge with development 

    `git fetch abinash`

    `git merge --ff-only abinash/branch_name` [ if you want to merge from remote address]

    `git merge --ff-only branch_name` [ if you want to merge from your local]


* Then, do git push using following command after merging is done

    `git push origin dev`



* If fast forwarding merge fails, then reviewer should ask the PR creator to rebase his branch.
PR creator should rebase his branch with `dev` branch and then should push to his branch using following command

    `git rebase dev`
