Basic workflow to follow along with tutorials and save changes to your fork, while staying up to date with any changes that happen to the master tutorial.

#### Step 1
_Fork tutorial reposity via the GitHub web user interface. For example, https://github.com/friedrichknuth/geospatial-analysis forked from https://github.com/ICESAT-2HackWeek/geospatial-analysis ._

#### Step 2
_Now clone the forked tutorial to your machine._
```
$ git clone https://github.com/friedrichknuth/geospatial-analysis.git
$ cd geospatial-analysis  
```

#### Step 3
_Add the upstream master so we can stay up to date with any changes made to the main tutorial._

```
$ git remote add upstream https://github.com/ICESAT-2HackWeek/geospatial-analysis.git
```

#### Step 4
_Fetch and merge the latest changes from upstream master._

```
$ git fetch upstream
$ git merge upstream/master
```

#### Step 5
_Checkout a branch to make changes and follow along with the tutorial_

```
$ git checkout -b branch_name  
```

#### Step 6
_Follow along and make changes._

```
$ git commit -am "Make changes"  
$ git push origin branch_name  
```
_Now your fork will have your changes backed up to GitHub under your branch._ 

_If additional changes were made to the upstream master tutorial, you can checkout the master branch `$ git checkout master` and repeat step 4._  


----
Adapted from https://medium.com/sweetmeat/how-to-keep-a-downstream-git-repository-current-with-upstream-repository-changes-10b76fad6d97
