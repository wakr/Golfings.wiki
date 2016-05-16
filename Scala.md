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
def divide(a: List[Int]): List[Int] = a match {
    case List() => Nil
    case p :: ys =>
      val l = for (x <- a if x < p) yield x
      val r = for (x <- a if x > p) yield x
      divide(left) ++ List(p) ++ divide(right)
  }
```