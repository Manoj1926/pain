6.
cd ..
git clone https://github.com/<username>/git-lab-demo.git git-lab-demo-clone
cd git-lab-demo-clone 
git remote -v
git branch -a 
git log --oneline 
7.
echo "Local change" >> hello.py
git add hello.py
git commit -m "Local change before rebase" 
git fetch origin 
git log --oneline main 
git log --oneline origin/main
git rebase origin/main
git log --oneline --graph 
git push --force-with-lease origin main 
8.
git switch main
git switch -c branch-a
echo "Version: A" > version.txt
git add version.txt 
git commit -m "Set version to A on branch-a" 
git switch main
git switch -c branch-b 
echo "Version: B" > version.txt 
git add version.txt
git commit -m "Set version to B on branch-b" 
git switch main
git merge branch-a
git merge branch-b 
<<<<<<< HEAD 
Version: A 
======= 
Version: B
>>>>>>> branch-b
echo "Version: A+B merged" > version.txt
 git add version.txt
git commit -m "Resolve merge conflict in version.txt"
git log --oneline --graph --all

9.
git log --oneline
git tag v1.0
git tag v0.9 <commit-hash>
git tag
git show v1.0
git push origin v1.0 
