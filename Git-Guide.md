There is no real point to summarize how to work with branches again when there are good articles about it online.\
So i'll make it short and sweet and give you some links to some articles and links to some YouTube videos.

# Working With Branches
### When do I open a branch?
When you work on new user story, new issue or when a hotfix is required.

### How do I open a branch?
git branch newbranch \
git checkout newbranch \
or you can do a one-liner: \
git checkout -b newbranch , Note: the -b is important since it creates the new branch.<br/> 
The next commit & push you'll make will create a remote branch for your work. 

### How do I work with a branch
The same way you did before, the only difference is you are probably the only one working on this branch. Use this to your advantage - make commits and push them to the server to backup your work.

### When do I close a branch?
When you are done working on a user story, issue or when a hotfix is ready.

### How do I close a branch?
If its a sub-branch you made to be organized/split your work, you merge it to where you branched out from. \
otherwise you don't really close it - You need to open a new *Pull Request*, pass the *Code Review*(CR for short) and then *Merge* the branch to where you branched out of.

### How do I merge a branch?
first move to the parent branch: git checkout parentbranch
then merge the childbranch to the parentbranch with this command: git merge childbranch

# Links
### Articles
* [Branches Cheatsheet](https://devhints.io/git-branch)
* A good explanation from the [git documentation](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
* An explanation to branches in Hebrew - [click here](https://internet-israel.com/%D7%9E%D7%93%D7%A8%D7%99%D7%9B%D7%99%D7%9D/git/git-%D7%A2%D7%91%D7%95%D7%93%D7%94-%D7%A2%D7%9D-%D7%A2%D7%A0%D7%A4%D7%99%D7%9D-branches/)
* An explanation to pull requests in Hebrew - [click here](https://internet-israel.com/%d7%9e%d7%93%d7%a8%d7%99%d7%9b%d7%99%d7%9d/git/git-%d7%99%d7%a6%d7%99%d7%a8%d7%aa-pull-request/)

### YouTube Videos
* [Branching](https://www.youtube.com/watch?v=QV0kVNvkMxc)
* [Merging](https://www.youtube.com/watch?v=XX-Kct0PfFc)