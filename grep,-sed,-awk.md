```
sed -e 's:#::g' -e 's:|::g' $i/scoring0317/Hypo1.SpeakerWER.txt | egrep -v -e '\-\-\-' -e 'All Speaker' | awk -v var="$i" '{if(NF>=1){printf("%s",$0);if($1=="Speaker")printf(" thresh\n");else{ printf("%s\n", var);}}}' > $i/$i.result
```

---
```
awk -F\ '{print $5}'
```
---
### count word frequency
Suppose you have a `words` file. Each line contains one word. You want to count the word frequency and print them out, i.e. `word frequency`
```
awk '{if(!count[$1]){count[$1]=1;list[i++]=$1;}else{count[$1]++;}}END{for(j=0;j<i;j++){word=list[j];printf("%s  %d\n",word,count[word]);}}' words
```
Another way. (Here `tr -s ' ' '\n'` can replace all space with new-line)
```
cat words.txt | tr -s ' ' '\n' | sort | uniq -c | sort -r | awk '{ print $2, $1 }'
```

---
### filter words 1 
Suppose you have a word frequency file like above called `words.frequency` and a `rejects` file which each line contains one word. You want find the frequency of words in `rejects` and print them out.
```
awk '{if(NF==1)seen[$1]=1;else{if(seen[$1]) print;}}' rejects words.frequency > rejects.frequency

# You can also sort the result by its frequency
sort -rn -k 2 rejects.frequency > sorted
```
### filter words 2
Suppose you have three word list files `A, B, C`. Each of them contain a word on one line. You have a word frequency file `wf`. You want which word in not in the three files and its frequency.
```
awk '{if(NF==1){seen[$1]=1;}else{w=tolower($1);if(!seen[w])print;}}' A B C wf > result
```