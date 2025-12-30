Reference: https://git-scm.com/book/en/v2/Getting-Started-A-Short-History-of-Git

Reference: https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F

Setup Git:  
```
joelmbaker@espressif ~ % git config --global user.name "Joel Baker"  
joelmbaker@espressif ~ % git config --global user.e-mail "joelmbaker@gmail.com"  
joelmbaker@espressif ~ % git config --global init.defaultBranch main
joelmbaker@espressif ~ % git config --global --list  
user.name=Joel Baker  
user.e-mail=joelmbaker@gmail.com  
init.defaultbranch=main

! Creates a git repository in the folder passes as an argument.
joelmbaker@espressif ~ % cd Documents
joelmbaker@espressif ~ % git init git-series
Initialized empty Git repository in /Users/joelmbaker/Documents/git-series/.git/
joelmbaker@espressif ~ % 
joelmbaker@espressif git-series % 
joelmbaker@espressif git-series % git status
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
joelmbaker@espressif git-series % 
joelmbaker@espressif git-series % echo "# Git Series Readme" > README.md
joelmbaker@espressif git-series % ls
README.md
joelmbaker@espressif git-series % git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	README.md

nothing added to commit but untracked files present (use "git add" to track)
joelmbaker@espressif git-series % 
joelmbaker@espressif git-series % git add README.md
joelmbaker@espressif git-series % git status
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   README.md

joelmbaker@espressif git-series % 

```

