### Follow the following steps for rebasing 
```
git checkout -b branchname
```
Refer to [branch naming convention](https://github.com/andela/project-jiayou-cfh/wiki/Git-Branch-Naming-Convention) on how to enter your branch name

```
git status
```
```
git add .
```
```
git commit -m "Comment"
```
```
git push origin branchname
```

### To Merge with development file
```
git checkout develop
```
```
git merge develop
```
```
git rebase master
```

