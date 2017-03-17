```
sed -e 's:#::g' -e 's:|::g' 1/scoringv7_/Hypo1.SpeakerWER.txt | egrep -v -e '\-\-\-' -e 'All Speaker' | awk '{if(NF>=1){printf("%s",$0);if($1=="Speaker")printf(" thresh\n");else{printf("0\n");}}}' > 1.result
```