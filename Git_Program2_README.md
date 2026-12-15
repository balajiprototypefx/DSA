# Program 2: Creating and Managing Branches

```bash
git branch feature-branch
git checkout feature-branch
touch welcome.txt
echo "This file created for branch" > welcome.txt
git status
git add welcome.txt
git commit -m "branch commit"
git checkout master
git merge feature-branch
git branch
git checkout -b new-branch
git branch
```
