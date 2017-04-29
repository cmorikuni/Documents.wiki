# STEP 0
Make aggregate repo in github = <merge_repo>

```cd ..  // to root of all github repos```

# STEP 1
```mkdir <proj_rename>```

save .git files and subdirectory all other files

```
mv <proj>/.git <proj_rename>/
mv <proj>/.gitignore <proj_rename>/
mv <proj>/ <proj_rename>/<proj>
cd <proj_rename>
git add .
git commit -m "Prep <proj> for merging"
git push
```

# STEP 2
add temp file to <merge_repo>

```
cd <merge_repo>
touch deleteme.txt
git add deleteme.txt
git commit -m "delete me"
```

# STEP 3
```git branch clean```

# STEP 4
```git checkout clean```

# STEP 5
```
git remote add <rm_proj> https://github.com/<user/company>/<proj>.git
git fetch --all
```

# STEP 6
```
git branch <proj_branch> <rm_proj>/master
git checkout <proj_branch>
```

# STEP 7
check branching and files

```
ls -la
git branch --all
```

# STEP 8
```
git checkout master
git merge <proj_branch> master --allow-unrelated-histories

git commit -m "<proj>"

git remote remove <rm_proj>
git branch --all

git push -u origin master
git push -u origin <proj_branch>
```

# FOR ALL OTHER BRANCHES
repeat step 1, 4-8