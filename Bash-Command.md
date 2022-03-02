Remove the last line from a file in Bash
```
head -n -1 foo.txt > temp.txt ; mv temp.txt foo.txt
```
Delete the top line
```
tail -n +2 foo.txt
```