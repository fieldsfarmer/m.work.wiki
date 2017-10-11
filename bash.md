Suppose you have those files in the directory: `a.1.c, b.1.c, c.1.c`. You want change them into `a.c, b.c, c.c`. Run this in your terminal:


```for i in `ls ./ | sed 's:.1.c::'`; do mv $i.1.c $i.c; done```

---

` cut -d\" -f 4 ../special_tests/speakers.json > speakers_id.txt`

```
# 8th column to the end, deliminator .
less speakers.with.profiles | cut -d\. -f 8- 
```

---
scp copy remote to local

```
scp vhost5.interactivesys.com:scm/dev/isixcalibur/xcalibur/scripts/util/changeProfileThresh.py ./
scp slave112.phi.interactivesys.com:xml_parse/a.xml ./
```

---
Check the size `df -h .`

---
 `chmod -R a+rwx sets`

---
### XARGS

list all the files in a path pattern:

```
echo ./*/one_time | xargs -n 1 ls
```
(Here `-n 1` means one output a line )
 
```
find . -name 'p*' | xargs -I {} mv {} ./somewhere/
```
