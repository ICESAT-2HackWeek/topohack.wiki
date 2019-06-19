#### Basic instructions to work from branch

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
_Complete pull request to master via GitHub UI._  
_Finally, delete the branch, once the changes have been merged with master._  

```
$ git push origin --delete branch_name
```

