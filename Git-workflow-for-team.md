#### Basic git workflow

```
$ git clone https://github.com/ICESAT-2HackWeek/topohack.git  
$ cd topohack  
$ git checkout -b branch_name  
```

_Make changes or add new files._  

```
$ git add new_file #if adding a new file  
$ git commit -am "Make changes"  
$ git push origin branch_name  
```
_Complete pull request and merge with master via GitHub UI._  

_Switch back to the master branch._  
```
$ git checkout master
```

_Check that you are on the master branch._  
```
$ git branch
```

_Now delete the branch. This will delete it on GitHub (remote) and locally (not needed if you click the "delete branch" button on github page)._  
```
$ git push origin --delete branch_name
```
_Finally, git pull all the latest changes (yours and others) to your local master branch._  
```
$ git pull
```
_(HP) I had to do one more step to delete my branch locally:._
```
$ git branch -d branch_name
```
_When you are ready to do more work, checkout another branch and repeat._  

