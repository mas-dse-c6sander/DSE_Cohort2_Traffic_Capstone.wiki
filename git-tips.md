# Git Tips

## resolving merge conflicts
If you get merge conflicts there are a few ways to handle them.
* The good ol' fashion go through all of the files by hand and resolve...no thanks
* Using --theirs or --ours
If you know which version of the file is the correct one to use you can use the following commands
source link http://gitready.com/advanced/2009/02/25/keep-either-file-in-merge-conflicts.html
```
git checkout --ours <filename>
```
or 
```
git checkout --theirs <filename>
```

Then do the usual git add and then push again