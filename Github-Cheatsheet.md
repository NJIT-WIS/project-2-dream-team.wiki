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

Step4 : Use the "Version Control" tool window in PyCharm to view the changes made in a branch. (You will see Git in bottom of Pycharm as in below screenshot, click on it and you can easily navigate directly to changes
![Screenshot 2023-04-12 at 6 44 21 PM](https://user-images.githubusercontent.com/111255700/231602662-9ba35d42-c6b4-4896-b194-86450a17f480.png)

Step5 : To open the changed file, click on Project explorer at the bottom rightmost where you can see the files changed. Right click on the file and Edit the source

![Screenshot 2023-04-12 at 6 52 39 PM](https://user-images.githubusercontent.com/111255700/231603426-4b14b0f9-550d-413b-aa24-021c11a5150a.png)

Step6 : After change in the files at Pycharm, run below
* git add
* git commit -a -m "comments"
* git push origin head

Step7 : You can still find yourself as reviewer at Github and it will run all the checks as below (So, nothing breaks as reviewer changes)

![Screenshot 2023-04-12 at 7 21 52 PM](https://user-images.githubusercontent.com/111255700/231607211-1bc521d0-a553-4bbe-8745-eeeda2d00650.png)

## Github hard reset
* To perform a hard reset using the Pycharm terminal, you can follow these steps:

* Open the terminal in Pycharm by clicking on the Terminal tab at the bottom of the screen.

* Navigate to your project directory using the cd command.

* Use the git log command to find the hash of the commit you want to reset to.

* Use the git reset command with the --hard flag followed by the hash of the commit you want to reset to. For example:


Copy code
git reset --hard abcdefg



