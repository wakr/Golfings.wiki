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
def divide(arr: List[Int]): List[Int] = arr match {
    case List() => List()
    case List(x) => List(x)
    case pivot :: ys =>
      val left = for (x <- arr if x < pivot) yield x
      val right = for (x <- arr if x > pivot) yield x
      divide(left) ++ List(pivot) ++ divide(right)
  }
```