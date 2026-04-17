# base-project
.....
base
...
tip
for i in {1..100}; do
  echo "Commit number $i" >> commits.txt
  git add commits.txt
  git commit -m "Add commit $i"
done
git push origin main
