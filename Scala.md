# 1. Pyramid

```scala
0 until n map(i=>" "*(n-(i+1))++"#"*(i + 1))mkString "\n"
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

# 2. Quicksort (not optimized)

```scala
 def qs(a: List[Int]): List[Int] = a match {
    case List() => Nil
    case p :: ys =>
      val l = a filter(_<p)
      val r = a filter(_>p)
      val m = a filter(_==p)
      divide(l) ++ m ++ divide(r)
  }
```