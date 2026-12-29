What is git ?
Its a version contorl system, we are using it to maintain our ansible playbooks and terraform code in our infra.
What Version are you using  ?
git version 2.47.1   

----------------------------------------------------------------------------------------------
Set the username and email 
# git config --global user.name "Rahul"                   --> Set user name 
# git config --global user.email "rahul@gmail.com"        --> Set email 
# git config list                                         --> Check the user name and password 
----------------------------------------------------------------------------------------------

create your first repo 
# mkdir gitlearn && cd  gitlearn          --->  create a directory    
# git init                                ---> initilize the directory this commands create a .git directory to maintain the track  (Creating a local repo)
# git status                              ---> this will show the status what are all files need to be add or commit in git
# git add <filename > / git commit .                                 ---> This will add files to git
# git commit  -m <msg>                           ---> this will commit the changes 
# git log / git log --oneline                 ---> check the log 


Flow --
# create a directory >> do the git init >> create some files >> add to git (git add ) >> commit the changes (git commit)

Term --> Staged   -- This means we have  added in git not commited yet
         Commited --> We have ran git commit 

---------------------------------------------------------------

Now do some changes in file.

# git status  --->  check the status it should show that file has  been modified in red 
# git diff  <File name >  ---> It will show the diff   (Green --added line  && Red -- removed lines)
# git add <File name >     >>>>  git commit -m <msg>    ---> add and commit  again 
# git log --oneline    ---> this time you will show two commit 



 -----------------------------------------------------------------

Now publish the things on git-hub ?

 1.  generate key 
---------------------------------------------------------------------------------------

How you will be prevent developer not to push secret on git ?

Ans : 


------------------------------

Diff between pull &  merge ?

Diff between fork or clone ?

Diff between git merge & git rebase & git  cherry-pick ?






         





