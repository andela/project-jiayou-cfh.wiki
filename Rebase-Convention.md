### Main Branches
These branches have an infinite lifetime:
* master
* develop
* staging

We consider **origin/master** to be the main branch where the source code of HEAD always reflects a production-ready state.

We consider **origin/staging** to be the main branch where the source code of HEAD always reflects a state with the source code ready for testing for the next release.

When the source code in the **staging** branch reaches a stable point and is ready to be released, all of the changes should be merged into master and then tagged with a release number.

We consider **origin/develop** to be the main branch where the source code of HEAD always reflects a state with the latest delivered development changes

### Follow the following steps for rebasing 
1. First, and while in your develop branch (git checkout develop), pull in the most recent changes to update your local develop:
```
git pull origin develop
```
2. Check out a feature branch
```
git checkout -b branchname
```
Refer to [branch naming convention](https://github.com/andela/project-jiayou-cfh/wiki/Git-Branch-Naming-Convention) on how to enter your branch name

3. Do work in your feature branch, committing early and often. The commit messages should follow the following     structure:
 You should tag your commits to Tracker stories. Add the following at the end of your commit message:

```
[(Finishes|Fixes|Delivers) #TRACKER_STORY_ID]
```
So, for example if you just fixed a CSS bug for story #109683950, your commit might look like this: <The commit message>[...]

```
CSS bug fixed [Finishes #109683950]
```

4. Rebase frequently to incorporate upstream changes. This is to prevent your branch from diverging significantly:
```
git fetch origin develop
git rebase origin/develop
```

5. Finally, push your changes to the feature branch:
```
git push origin branchname
```

### To Merge with development file

Finished features may be merged into the development branch to definitely add them to the upcoming release:
```
git checkout development

git merge --no-ff branchname

git push origin develop
```

