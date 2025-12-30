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
joelmbaker@espressif Documents % 

```

