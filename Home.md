### Commands to update this repository

Let the branch `spf4.mark` points to the last imported commit in the origin spf4 repo that is available as `remotes/origin/master`
It can be initially (when the branches a synced) created as
```
git branch spf4.mark remotes/origin/master
```

The commands to import new commits from the spf4 orig repo
```
# the current branch is master
# just for check:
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
