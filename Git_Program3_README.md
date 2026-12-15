# Program 3: Stash Changes, Switch Branches and Apply

```bash
git init
echo "first file created" > sd.txt
git add sd.txt
git status
git commit -m "my first commit"
touch a1.txt a2.txt a3.txt
echo "file1" > a1.txt
echo "file2" > a2.txt
echo "file3" > a3.txt
ls
git add a1.txt a2.txt a3.txt
git stash
git checkout -b feature-branch
ls
git stash apply
ls
```
