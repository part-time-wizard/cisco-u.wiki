Reference: https://git-scm.com/book/en/v2/Getting-Started-A-Short-History-of-Git

Reference: https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F

Reference: https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository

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

oelmbaker@espressif git-series % mkdir devices
joelmbaker@espressif git-series % echo "sw0.main.office" >> devices/switches
joelmbaker@espressif git-series % echo "sw1.main.office" >> devices/switches
joelmbaker@espressif git-series % echo "sw0.branch.office" >> devices/switches
joelmbaker@espressif git-series % echo "r0.main.office" >> devices/routers
joelmbaker@espressif git-series % echo "r0.branch.office" >> devices/routers
joelmbaker@espressif git-series % git status
On branch main
Untracked files:
  (use "git add <file>..." to include in what will be committed)
	devices/

nothing added to commit but untracked files present (use "git add" to track)
joelmbaker@espressif git-series % git add devices 
joelmbaker@espressif git-series % git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	new file:   devices/routers
	new file:   devices/switches

joelmbaker@espressif git-series % git commit -m "Add switches and routers"
[main 8984588] Add switches and routers
 Committer: Joel Baker <joelmbaker@espressif.kuekeshome.com>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 2 files changed, 5 insertions(+)
 create mode 100644 devices/routers
 create mode 100644 devices/switches
joelmbaker@espressif git-series % git status
On branch main
nothing to commit, working tree clean
joelmbaker@espressif git-series % 
joelmbaker@espressif git-series % git mv devices/switches devices/switch
joelmbaker@espressif git-series % git mv devices/routers devices/router
joelmbaker@espressif git-series % git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	renamed:    devices/routers -> devices/router
	renamed:    devices/switches -> devices/switch

joelmbaker@espressif git-series % git commit -m "Remove plural context for switch and router files"
[main cf6f6e7] Remove plural context for switch and router files
 Committer: Joel Baker <joelmbaker@espressif.kuekeshome.com>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 2 files changed, 0 insertions(+), 0 deletions(-)
 rename devices/{routers => router} (100%)
 rename devices/{switches => switch} (100%)
joelmbaker@espressif git-series % git status
On branch main
nothing to commit, working tree clean
joelmbaker@espressif git-series % 

oelmbaker@espressif git-series % git rm devices/router
rm 'devices/router'
joelmbaker@espressif git-series % git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	deleted:    devices/router

joelmbaker@espressif git-series % git commit -m "Remove router devices file"
[main 8b76b51] Remove router devices file
 Committer: Joel Baker <joelmbaker@espressif.kuekeshome.com>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 1 file changed, 2 deletions(-)
 delete mode 100644 devices/router
joelmbaker@espressif git-series % git status
On branch main
nothing to commit, working tree clean
joelmbaker@espressif git-series % 

joelmbaker@espressif git-series % git log
commit 8b76b5137468a6016a3d2312221453316310be62 (HEAD -> main)
Author: Joel Baker <joelmbaker@espressif.kuekeshome.com>
Date:   Tue Dec 30 19:35:19 2025 -0500

    Remove router devices file

commit cf6f6e7b5aa55d11096bbc986378cfcc752ea8c2
Author: Joel Baker <joelmbaker@espressif.kuekeshome.com>
Date:   Tue Dec 30 19:33:49 2025 -0500

    Remove plural context for switch and router files

commit 8984588c6d9ff5826c217602f07f9779c113d9a5
Author: Joel Baker <joelmbaker@espressif.kuekeshome.com>
Date:   Tue Dec 30 19:31:45 2025 -0500

    Add switches and routers

commit b0dcfbaeb642b729d18474933cc0420d06e0e57a
Author: Joel Baker <joelmbaker@espressif.kuekeshome.com>
Date:   Tue Dec 30 18:10:01 2025 -0500

    Update README.md to include welcome message

commit 1aec028798692d57f5a9a6e416965564c3417a68
Author: Joel Baker <joelmbaker@espressif.kuekeshome.com>
Date:   Tue Dec 30 18:01:49 2025 -0500

    Add new README.md
joelmbaker@espressif git-series % 

joelmbaker@espressif git-series % git show cf6f6e7b5aa55d11096bbc986378cfcc752ea8c2
commit cf6f6e7b5aa55d11096bbc986378cfcc752ea8c2
Author: Joel Baker <joelmbaker@espressif.kuekeshome.com>
Date:   Tue Dec 30 19:33:49 2025 -0500

    Remove plural context for switch and router files

diff --git a/devices/routers b/devices/router
similarity index 100%
rename from devices/routers
rename to devices/router
diff --git a/devices/switches b/devices/switch
similarity index 100%
rename from devices/switches
rename to devices/switch
joelmbaker@espressif git-series % 

```

