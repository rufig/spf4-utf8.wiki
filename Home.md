### Commands to update this repository

Let the branch `spf4.mark` point to the last imported commit in the origin spf4 repo, that is available as `remotes/origin/master`.
It can be initially (when the branches are synced) created as:
```
git remote add origin https://github.com/rufig/spf.git
git branch spf4.mark remotes/origin/master
```

Another way is to find the last imported commit id by the commit message as:
```
git log -1
git log --grep "<message>" origin
git branch spf4.mark <commit-id>
```


The commands to import the new commits from the spf4 orig repo are the following:
```
# the current branch is master
# just to check:
git status

# fetch new commits
git fetch origin

# import
git format-patch -k --stdout spf4.mark..origin | sed -r 's/\r$//' | iconv --from-code=Windows-1251 --to-code=UTF-8 | git am -k

# If all is right, update spf4.mark
git fetch . origin:spf4.mark

# send to the github server
git push

```
