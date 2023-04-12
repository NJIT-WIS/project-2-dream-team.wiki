# Review the Pull Request in Pycharm

Step1 : Ensure that you run "git fetch origin" which will show you all the branches

``rajivkumar@Rajivs-MBP project-2-dream-team % git fetch origin``
``remote: Enumerating objects: 6, done.``
``remote: Counting objects: 100% (6/6), done.``
``remote: Compressing objects: 100% (2/2), done.``
``remote: Total 4 (delta 2), reused 4 (delta 2), pack-reused 0``
``Unpacking objects: 100% (4/4), 1.86 KiB | 477.00 KiB/s, done.``
``From github.com:NJIT-WIS/project-2-dream-team``
 ``* [new branch]      githubpagesfix -> origin/githubpagesfix``


Step2 : Run "git checkout branchname

`rajivkumar@Rajivs-MBP project-2-dream-team % git checkout githubpagesfix  `
`branch 'githubpagesfix' set up to track 'origin/githubpagesfix'.`
`Switched to a new branch 'githubpagesfix'`


Step3 :  If you have checked out the branch you want to work on, you can directly start making changes and testing them. However, if you want to ensure that you have the latest changes from the remote repository before you start working on the branch, you can run the git pull command.

The git pull command fetches the latest changes from the remote repository and merges them into your local branch. This ensures that your local branch is up to date with the changes made in the remote repository.