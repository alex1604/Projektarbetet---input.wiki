Welcome to the Projektarbetet---input wiki!

Here are the commands that we will be using for our project together with some tips for daily use.

Here are some basic principles:

1. It is extremely important to only work on our own branch named after our names. If you stay on master and keep working on files and you've been previously working on the same file but on yourbranch (andreas, anton, joakim, alejandro) there will be a merging conflict like the ones we have been getting today.

2. All the branches on our computers are just copies of the ones on the repository with the same names. Therefore, if we push from the alejandro branch, this will only update the branch on the repository which has the same name.

3. When you add files and commit, make sure you only add the files you have been workin on by using "git add ." or git add "filename" and BY ANY MEANS NECESSARY, AVOID MODIFYING A FILE THAT SOMEONE ELSE IS WORKING ON UNTIL THAT PERSON IS DONE AND YOU HAVE COLLECTED THE MODIFIED FILE.

###### WHEN YOU HAVE NEW CHANGES TO COMMIT, DO AS FOLLOWS:  ########

      * git checkout yourbranch (alejandro, anton, joakim, andreas...) to make sure you're on that branch
      * git add . (don't use git add -A since this replaces all the files and can overwrite your files or create conflicts)
      * git commit -m "..." to create a log for the changes
      * git push (to push the commit in this branch to the remote branch with the same name)

##### AFTER THIS, WE GO TO THE GITHUB WEBSITE #####

      * We should now see the green button that says "Create pull request". Click on it to request your changes to be merged into the base master branch.

#### AFTER THE ADMINISTRATOR HAS APPROVED YOUR PULL REQUEST, AND EVERYTIME THE ADMINISTRATOR APPROVES PULL REQUESTS FROM OTHER COLLABORATORS, OR SIMPLY IF YOU JUST WANT TO GET THE LATEST VERSION OF THE BASE BRANCH, DO THIS:  ######

      * git checkout master
      * git pull
      
##### AFTER THAT, YOU MIGHT ALSO WANT TO UPDATE YOUR OWN SUB-BRANCH (alejandro, andreas, joakim, anton) TO MAKE SURE THAT YOUR WORKING ENVIRONMENT IS UP TO DATE #####

      * git checkout yourbranch
      * git merge master