# How to use Git to do a complete code review
 
The following is an updated version of [this gist](https://gist.github.com/azu/31ba02b605e87bcb6d30).

When using GitHub’s pull request/code review feature, you can only review and comment on the code that has changed between two branches. To be able to review all code in a branch, we will have to use the following workaround.

1. Fork the repository, you want to review. We are doing this, so we won’t affect the actual code if something goes wrong (it’s Git, so it’s likely something goes wrong...).
1. Clone the fork.
1. Create a new orphaned branch: `git checkout --orphan empty`
1. Remove all the files that you want to review.
1. Remove the files you just removed from git (using `git rm`), e.g.  `git rm README.md`.
1. Git status should now tell you that the branch is `empty` and there is nothing to commit. You might see some files to be committed if you didn't remove all files (if not all files should be reviewed).   
`> git status`  
`On branch empty`  
`No commits yet`  
1. Commit your branch: `git commit --allow-empty -m "create empty branch"`
1. Create a new branch of this empty branch and switch to it: `git checkout -b dh-code-review`
1. Now merge the branch you want to review into this branch. You will have to add the allow-unrelated-histories flag to make this work (the following assumes you want to review the `main` branch):  
`git merge main --allow-unrelated-histories`
1. Push the review and the empty branch:  
`git push origin dh-code-review`  
`git push origin empty` 
 
Now you can go to GitHub and create a pull request from `dh-code-review` to `empty`. When opening the pull request, we recommend you title it "DH Code Review" and put the following into the description field:
> The ticket for this code review is: [link to ticket]
> 
> This repository is ready for review
