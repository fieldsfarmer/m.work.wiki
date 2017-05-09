```
sed -e 's:#::g' -e 's:|::g' $i/scoring0317/Hypo1.SpeakerWER.txt | egrep -v -e '\-\-\-' -e 'All Speaker' | awk -v var="$i" '{if(NF>=1){printf("%s",$0);if($1=="Speaker")printf(" thresh\n");else{ printf("%s\n", var);}}}' > $i/$i.result
```

---
```
awk -F "\" '/1/ {print $5}'
```