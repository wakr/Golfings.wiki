# 1. Pyramid

```scala
0 until n map (i=>" "*(n-(i+1))++"#"*(i + 1))mkString "\n"
```

### Example

```
6
     #
    ##
   ###
  ####
 #####
######
```