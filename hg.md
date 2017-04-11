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

---
Merge AMI with MM. 

First in ami_isixcalibur, use `thg` to find the corresponding Rev. Right click it and select "Graft to local ..."

Then go to the MM development isixcalibur, do
```
# you might need to do hg pull and hg update such that it is now the most recent version
# also you need to do hg status and thg commit to discard your local changes
hg pull -r <4311 the new Rev after the graft> ../ami_isixcalibur/
hg merge
hg commit -m "nfc: merge"
hg push
```
Some times, there are multiple heads, you might have to do `hg merge -r <4140; the different head>` and 
`hg heads` to check whether there is only 1 head left.

---
Another way to merge with better cosmetics
```
hg pull -r 4166 ../ami_isixcalibur/
hg phase --force --secret -r 4179
hg graft -r xxxx
```

---
hg merge code

in ami, do the graft. Then use `hg status` to get all the changed files. You might need a shell script to do `diff -w` to
check difference between the changed files and those in isixcalibur. Then in isixcalibur, do `hg pull -r ../ami_isixcalibur`. Using thg, do merge to local.  
