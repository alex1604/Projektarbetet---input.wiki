Welcome to the Projektarbetet---input wiki!

Here are the commands that we will be using for our project together with some tips for daily use.

It is not necessary to add and commit changes everytime there are new changes, since this will just create other branches to fall behind. However, if you are done for the day or you have finished a page, of course feel free to add and commit, just not every 5 minutes Everytime we want to add, commit, push sth, here is the whole process. For the sake of our project and our mental health, please let's all stick to this so that it's easier for everyone :

      * git checkout yourbranch (alejandro, anton, joakim, andreas...) to make sure you're on that branch
      * git add . (don't forget the dot, this will add/track any file that you have modified)
      * git commit -m "..." to create a log of the changes
      * git push (to push the commit in this branch to the remote branch with the same name)

##### AFTER THIS, WE DO THE FOLLOWING #####

      * git checkout master
      * git merge yourbranch (this will merge the changes in you personal branch with the content in your master)
      * git push origin (to send the new changes to the repository master which will create a pull and merge request that                     the administrator needs to accept to check there are no conflicts).


##### NEXT STEP #####

      * git checkout master (if you weren't already on your master)
      * git fetch origin (goes out to the repository and gets the updated version of the code including new files other colleagues have updated).
      * git pull (not always necessary but we need to use it to make sure the changes are downloaded into our local master)

      * git checkout yourbranch
      * git merge master (this will merge the new updated code you just downloaded into your local master with your personal branch, to make sure that you can keep working on the right environment with the last updates).
      * git push (we want to update our personal branch on the remote too to keep it up to date with the personal branch on the computer).



#### If you just want to update your local code with the new updates on the remote repository, use this:
      
      * git checkout master (if you weren't already on your master)
      * git fetch origin (goes out to the repository and gets the updated version of the code including new files other colleagues have updated).
      * git pull (not always necessary but we need to use it to make sure the changes are downloaded into our local master)

      * git checkout yourbranch
      * git merge master (this will merge the new updated code you just downloaded into your local master with your personal branch, to make sure that you can keep working on the right environment with the last updates).
      * git push (we want to update our personal branch on the remote too to keep it up to date with the personal branch on the computer).