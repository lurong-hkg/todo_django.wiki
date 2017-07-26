1. How to clone remote repository

  using cd and ls in terminal to make sure the file where the repository will be imported.
  then, find the detailed address of the remote repository and copy it.
  in terminal, input the commit of 'git clone + detail address', the whole repository will be imported in local.
  after that, the virtual environment should be created 'mkvirtualenv + name', pip install + dependencies' , create s folder, 'mkdir + name' input the commit of 'pip freeze > requirements.text' in terminal.
  the commits of 'mkvirtualenv + the name of repository' and 'deactivate' can get into or out the environment 
  which has been created before.

2. How to sync(fetch/pull) remote repository

  if a new branch has been published in github by your teammates, after mergy this branch into master remotely.  
  the commits of 'git fetch' and 'git pull' should be conducted locally. the 'git fetch' is a tool to 'download' 
  the new branches(repository), and git pull just like a tool to envolve and update the downloaded branches into 
  remote branch.

3. How to create a branch

  git checkout -b + (name of the new branch)


4. How to make a commit

  git commit -m '',used to create commit with given message.

5. How to push a branch to remote
  
  (pwd|pbcopy : to git the address of the branch)

  git init

  git add -A

  git commit -m 'init commit'

  (git log ????)

  git remote add origin + address

  git push -u origin master

6. How to create a pull request 

  git pull


7. How to create a repository

 mkdir ***

 pwd|pbcopy 