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


joelmbaker@espressif git-series % git commit  
! Note you must press ESC then :wq to save the commit message in Vi
[main (root-commit) 1aec028] Add new README.md
 Committer: Joel Baker <joelmbaker@espressif.kuekeshome.com>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 1 file changed, 1 insertion(+)
 create mode 100644 README.md
joelmbaker@espressif git-series % git status
On branch main
nothing to commit, working tree clean
joelmbaker@espressif git-series % 
joelmbaker@espressif git-series % echo >> README.md
joelmbaker@espressif git-series % echo 'Welcome to my first local repository!' >> README.md
joelmbaker@espressif git-series % git status
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   README.md

no changes added to commit (use "git add" and/or "git commit -a")
joelmbaker@espressif git-series % git diff
diff --git a/README.md b/README.md
index 9e8201a..7e16aee 100644
--- a/README.md
+++ b/README.md
@@ -1 +1,3 @@
 # Git Series Readme
+
+Welcome to my first local repository!
joelmbaker@espressif git-series % git commit -a -m "Update README.md to include welcome message"
[main let's] Update README.md to include welcome message
 1 file changed, 2 insertions(+)
joelmbaker@espressif git-series % git status
On branch main
nothing to commit, working tree clean
joelmbaker@espressif git-series % 


```

