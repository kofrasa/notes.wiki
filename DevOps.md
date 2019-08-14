## Processes
### High memory usage

1. Compute memory usage and sort
```
ps aux  | awk '{print $6/1024 " MB\t\t" $11}'  | sort -nr | head -10
```

```
ps -eo pmem,pcpu,vsize,pid,cmd | sort -k 1 -nr | head -10
```

2. Use top
```
From inside top you can try the following:
 1. Press SHIFT+f
 2. Press the Letter corresponding to %MEM
 3. Press ENTER
```

https://danielmiessler.com/study/tcpdump/