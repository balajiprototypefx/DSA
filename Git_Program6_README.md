# Program 6: Merge a Feature Branch with a Custom Commit Message

```bash
cd
cd d:
cd sudhakar
git init
git config --global user.name "sudhakars106"
git config --global user.email "sudhakars106@gmail.com"
echo "master version file" >welcome.txt
git add welcome.txt
git commit -m "master commit"
cat welcome.txt
git checkout -b branch_prog6
echo "branch version file">>welcome.txt
git add welcome.txt
git commit -m "branch commit"
cat welcome.txt
git checkout master
git merge branch_prog6 --no-ff -m "Merge feature-branch : implemented login functionality"
git push origin master
git push origin branch_prog6
```
