```
# change branch
hg update -C AMI

# go to previous chageset
hg update --rev 1234

# check the current branch
cat .hg/branch

# how the local revision number of the working copy’s current parent using:
hg identify --num
```

