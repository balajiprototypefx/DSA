# Program 8: Advanced Git Operations: Cherry-Pick a Range of Commits

```bash
cd
cd d:
cd sudhakar
git branch feature-branch
git checkout feature-branch
echo "first file A">doc1.txt
git add doc1.txt
git commit -m "first file commit 1:doc1"
echo "second file B">doc2.txt
git add doc2.txt
git commit -m "second file commit 2:doc2"
echo "third file C">doc3.txt
git add doc3.txt
git commit -m "third file commit 3:doc3"
git log feature-branch --oneline
git checkout master
git cherry-pick <start-commit>^..<end-commit>
ls
git log master --oneline
```
