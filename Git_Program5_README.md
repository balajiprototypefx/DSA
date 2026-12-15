# Program 5: Collaboration and Remote Repositories: Fetch and Rebase

```bash
cd
cd d:
mkdir sudhakar
cd sudhakar
git config --global user.name "sudhakars106"
git config --global user.email "sudhakars106@gmail.com"
git init
git remote add origin https://github.com/sudhakars106/Program5.git
echo "my local file1">file1.txt
echo "my local file2">file2.txt
git add .
git commit -m "local main committed"
git remote -v
git checkout -b feature_branch
echo "my branch file1">bf1.txt
echo "my branch file2">bf2.txt
git add .
git commit -m "branch file committed"
git fetch origin
git rebase origin/main
git push origin feature_branch
```
