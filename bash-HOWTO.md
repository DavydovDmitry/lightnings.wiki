* write last in time file to std
```shell script
cat "$(ls -t | head -1)" 
```