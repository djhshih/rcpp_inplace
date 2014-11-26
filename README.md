2014-11-26

```{r}
library(Rcpp);
sourceCpp("clear.cpp");
```

A function `clear_matrix` is defined in `clear.cpp` and it sets all elemenents of the input numeric matrix to `-1.0`.

Whether this function can modify the input numeric matrix inplace is affected by how the numeric matrix was instantiated and whether it has been modified.

Expected behaviour is either consistent copy-on-write (like R) or consistent variable modification (like C++). However, the actual behaviour is always the same.

```{r}
x0 <- matrix(1, 3, 4);
print(x0);
clear_matrix(x0);
print(x0);
```
x0 is modified in-place.


```{r}
x1 <- matrix(rep(1, 12), 3, 4);
print(x1);
clear_matrix(x1);
print(x1);
```
x1 is modified in-place.


```{r}
x2 <- matrix(1:12, 3, 4);
print(x2);
clear_matrix(x2);
print(x2);
```
x2 is not modified in-place.


```{r}
x3 <- matrix(c(1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12), 3, 4);
print(x3);
clear_matrix(x3);
print(x3);
```
x3 is not modified in-place.


```{r}
x4 <- matrix(sample(1:12), 3, 4);
print(x4);
clear_matrix(x4);
print(x4);
```
x4 is not modified in-place.


```{r}
x5 <- matrix(c(3, 2, 1, 3, 5, 3, 2, 5, 2, 11, 10, 12), 3, 4);
print(x5);
clear_matrix(x5);
print(x5);
```
x5 is modified in-place.


```{r}
x6 <- x2;
print(x6);
clear_matrix(x6);
print(x6);
```
x6 is not modified in-place.


```{r}
x7 <- x2;
x7[2,2] <- 3;
print(x7);
clear_matrix(x7);
print(x7);
```
x7 is modified in-place.
After having modified one element, x7 is now modifiable by clear_matrix.


```{r}
sessionInfo();
``` 

