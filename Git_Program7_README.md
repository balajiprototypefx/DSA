# Program 7: Git Tags and Releases

```bash
cd ..
cd d:
cd sudhakar
git config --global user.name "sudhakars106"
git config --global user.email "sudhakars106@gmail.com"
git init
git remote add origin https://github.com/sudhakars106/git_tag_demo.git
git remote -v
echo "my local file1">file1.txt
git add file1.txt
git commit -m "local file message"
git tag v1.0
git show v1.0
git tag
git log --oneline
git push origin v1.0
git push origin --tags
echo "my second file">file2.txt
git add .
git commit -m "second file commit"
git tag v2.0
git tag
git show v2.0
git push origin --tags
```
