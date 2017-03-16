[ref](http://coolshell.cn/articles/9104.html)
```
$ cat pets.txt
This is my cat
  my cat's name is betty
This is my dog
  my dog's name is frank
This is my fish
  my fish's name is george
This is my goat
  my goat's name is adam
```
```
$ sed "s/my/Hao Chen's/g" pets.txt
This is Hao Chen's cat
  Hao Chen's cat's name is betty
This is Hao Chen's dog
  Hao Chen's dog's name is frank
This is Hao Chen's fish
  Hao Chen's fish's name is george
This is Hao Chen's goat
  Hao Chen's goat's name is adam

# to make change on the file, use -i
$ sed -i 's/^/#/g' pets.txt
$ cat pets.txt
#This is my cat
#  my cat's name is betty
...

$ sed 's/$/ --- /g' pets.txt
This is my cat ---
  my cat's name is betty ---
...

# change the 3rd line
$ sed "3s/my/your/g" pets.txt 

# change 3 - 6 line
$ sed "3,6s/my/your/g" pets.txt
```

```
$ cat my.txt
This is my cat, my cat's name is betty
This is my dog, my dog's name is frank
This is my fish, my fish's name is george
This is my goat, my goat's name is adam

$ sed '1,3s/my/your/g; 3,$s/This/That/g' my.txt
This is your cat, your cat's name is betty
This is your dog, your dog's name is frank
That is your fish, your fish's name is george
That is my goat, my goat's name is adam

# the above is equivalent to
sed -e '1,3s/my/your/g' -e '3,$s/This/That/g' my.txt

$ sed 's/my/[&]/g' my.txt
This is [my] cat, [my] cat's name is betty
This is [my] dog, [my] dog's name is frank
This is [my] fish, [my] fish's name is george
This is [my] goat, [my] goat's name is adam

$ sed 's/This is my \([^,]*\),.*is \(.*\)/\1:\2/g' my.txt
cat:betty
dog:frank
fish:george
goat:adam
```
