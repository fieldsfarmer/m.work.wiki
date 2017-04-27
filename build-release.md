- in dev/isixcalibur, do `hg pull; hg update` (`cat .hg/hgrc`)

- go to release/isixcalibur, `hg pull` (`hg heads`). `hg pull ../dev/isixcalibur` Then  `thg`. 
`hg update`. 
Then 
```
hg branch release-v<new number, 134>
hg cat -r <the revision number of last release> cds.version.properties > cds.version.properties
# Then make some change on cds.version.properties. 
hg add cds.version.properties
``` 

- (If you forgot to `hg update`, you have to close the branch. `hg commit --close-branch; hg heads; hg update -r 5885 --clean; hg summary; hg update; hg branch release-v134; ...`)

- `hg commit -m 'nfc: 7.134.0'; hg push --new-branch; hg cat -r 5881 ivy.xml > 1.xml; diff 1.xml ivy.xml; mv 1.xml ivy.xml; hg commit -m 'nfc: update xcaliburblas ivy.xml'; hg push; hg tag release-v134.0; hg push`