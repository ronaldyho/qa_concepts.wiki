# Performance Monitoring 

Basic Tools, that we won't go in depth here:
- `ps` 
- `sar` (System Activity Report)
- `iostat` / `vmstat`


## Collectl / Colmux 

This tool replaces all basic tools mentioned above 
Here are how to get help :

- youtube.com/watch?v=6ks24Ei_p6M
- `collectl -h` OR `collectl -x`



**Brief** & Verbose output 

```bash
# Printing in brief :
$ collectl 

# Multi-line output :
$ collectl --verbose 

# Print to file 
$ collectl -f <filename>

# Playback from file 
$ collectl -p <filename> 
```



**Detailed** mode 

```bash
# The idea here is to run in Brief mode, 
#   then if we want to see something in detailed, we can playback and view it in detailed mode

$ collectl -sCDN [--home]
$ collectl -sCDN [--home] -p <filename>
```



**Formatting**

```bash
# TIME (msec optional):
$ collectl -oTm

# Plottable (Ugly but will look good when GNUplot):
$ collectl -P
```



**Process I/O**

```bash
# Process I/O Data 
$ collectl -sZ

$ collectl --procanalyze
```


## Colmux 
Helps you with executing collectl and viewing it across clusters 