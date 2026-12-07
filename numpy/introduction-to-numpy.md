```python
import numpy as np
```

## DataTypes and Attributes

```python
# NumPy's main datatype is ndarray

a1 = np.array([1,2,3])
a1
```

```text
array([1, 2, 3])
```

```python
type(a1)
```

```text
numpy.ndarray
```

```python
a2 = np.array([[1,2.0,3.3], 
               [4,5,6.5]])

a3 = np.array([[[1,2,3],
                [4,5,6],
                [7,8,9]],
               [[10,11,12],
                [13,14,15],
                [16,17,18]]])
```

```python
a2
```

```text
array([[1. , 2. , 3.3],
       [4. , 5. , 6.5]])
```

```python
a3
```

```text
array([[[ 1,  2,  3],
        [ 4,  5,  6],
        [ 7,  8,  9]],

       [[10, 11, 12],
        [13, 14, 15],
        [16, 17, 18]]])
```

```python
a1.shape
```

```text
(3,)
```

```python
a2.shape
```

```text
(2, 3)
```

```python
a3.shape
```

```text
(2, 3, 3)
```

```python
a1.ndim , a2.ndim, a3.ndim
```

```text
(1, 2, 3)
```

```python
a1.dtype, a2.dtype, a3.dtype
```

```text
(dtype('int64'), dtype('float64'), dtype('int64'))
```

```python
a1.size, a2.size, a3.size
```

```text
(3, 6, 18)
```

```python
type(a1), type(a2), type(a3)
```

```text
(numpy.ndarray, numpy.ndarray, numpy.ndarray)
```

```python
a2
```

```text
array([[1. , 2. , 3.3],
       [4. , 5. , 6.5]])
```

```python
# Create a dataframe from numpy array
import pandas as pd 

df = pd.DataFrame(a2)

```

```python
df
```

<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>0</th>
      <th>1</th>
      <th>2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1.0</td>
      <td>2.0</td>
      <td>3.3</td>
    </tr>
    <tr>
      <th>1</th>
      <td>4.0</td>
      <td>5.0</td>
      <td>6.5</td>
    </tr>
  </tbody>
</table>
</div>

## Creating Numpy Array's

```python
sample_array = np.array([1,2,3])
sample_array
```

```text
array([1, 2, 3])
```

```python
sample_array.dtype
```

```text
dtype('int64')
```

```python
ones = np.ones((2,3))
```

```python
ones
```

```text
array([[1., 1., 1.],
       [1., 1., 1.]])
```

```python
ones.dtype
```

```text
dtype('float64')
```

```python
type(ones)
```

```text
numpy.ndarray
```

```python
zeros = np.zeros((2,3))
```

```python
zeros
```

```text
array([[0., 0., 0.],
       [0., 0., 0.]])
```

```python
range_array = np.arange(0,10,2)
range_array
```

```text
array([0, 2, 4, 6, 8])
```

```python
random_array = np.random.randint(0, 10, size=(3,5))
random_array
```

```text
array([[4, 2, 9, 0, 3],
       [1, 6, 3, 9, 7],
       [1, 6, 5, 1, 1]])
```

```python
random_array.size
```

```text
15
```

```python
random_array.shape
```

```text
(3, 5)
```

```python
random_array_2 = np.random.random((5,3))
random_array_2
```

```text
array([[0.66624417, 0.72760071, 0.55813172],
       [0.55376435, 0.74755347, 0.16185773],
       [0.85130088, 0.11619794, 0.24178162],
       [0.01011171, 0.45582473, 0.25261168],
       [0.9827652 , 0.95467418, 0.84216933]])
```

```python
random_array_2.shape
```

```text
(5, 3)
```

```python
random_array_3 = np.random.rand(5,3)
random_array_3
```

```text
array([[0.71786402, 0.24864886, 0.93679289],
       [0.13027181, 0.96561753, 0.85808926],
       [0.47882752, 0.2707773 , 0.29354444],
       [0.86733952, 0.80584174, 0.00551555],
       [0.1360307 , 0.75371015, 0.48234875]])
```

## Pseudo-random numbers

```python
np.random.seed(seed=0)
random_array_4 = np.random.randint(10, size=(5,3))
random_array_4
```

```text
array([[5, 0, 3],
       [3, 7, 9],
       [3, 5, 2],
       [4, 7, 6],
       [8, 8, 1]])
```

```python
np.random.seed(seed=7)
random_array_5 = np.random.random((5,3))
random_array_5
```

```text
array([[0.07630829, 0.77991879, 0.43840923],
       [0.72346518, 0.97798951, 0.53849587],
       [0.50112046, 0.07205113, 0.26843898],
       [0.4998825 , 0.67923   , 0.80373904],
       [0.38094113, 0.06593635, 0.2881456 ]])
```

```python
random_array_4.shape
```

```text
(5, 3)
```

## Viewing arrays and matrices 

```python
np.unique(random_array_4)
```

```text
array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

```python
a1
```

```text
array([1, 2, 3])
```

```python
a2
```

```text
array([[1. , 2. , 3.3],
       [4. , 5. , 6.5]])
```

```python
a3
```

```text
array([[[ 1,  2,  3],
        [ 4,  5,  6],
        [ 7,  8,  9]],

       [[10, 11, 12],
        [13, 14, 15],
        [16, 17, 18]]])
```

```python
a1[0]
```

```text
np.int64(1)
```

```python
a2.shape
```

```text
(2, 3)
```

```python
a2[0]
```

```text
array([1. , 2. , 3.3])
```

```python
a3.shape
```

```text
(2, 3, 3)
```

```python
a3[0]
```

```text
array([[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]])
```

```python
a2
```

```text
array([[1. , 2. , 3.3],
       [4. , 5. , 6.5]])
```

```python
a2[1]
```

```text
array([4. , 5. , 6.5])
```

```python
a3
```

```text
array([[[ 1,  2,  3],
        [ 4,  5,  6],
        [ 7,  8,  9]],

       [[10, 11, 12],
        [13, 14, 15],
        [16, 17, 18]]])
```

```python
a3[:2,:2,:2]
```

```text
array([[[ 1,  2],
        [ 4,  5]],

       [[10, 11],
        [13, 14]]])
```

```python
a4 = np.random.randint(10, size=(2,3,4,5))
a4
```

```text
array([[[[3, 5, 8, 8, 7],
         [5, 0, 0, 2, 8],
         [9, 6, 4, 9, 7],
         [3, 3, 8, 3, 0]],

        [[1, 0, 0, 6, 7],
         [7, 9, 3, 0, 7],
         [7, 7, 0, 5, 4],
         [3, 1, 3, 1, 3]],

        [[4, 3, 1, 9, 5],
         [9, 1, 2, 3, 2],
         [2, 5, 7, 3, 0],
         [9, 9, 3, 4, 5]]],

       [[[3, 0, 4, 8, 6],
         [7, 2, 7, 3, 8],
         [6, 6, 5, 6, 5],
         [7, 1, 5, 4, 4]],

        [[9, 9, 0, 6, 2],
         [6, 8, 2, 4, 1],
         [6, 1, 5, 1, 6],
         [9, 8, 6, 5, 9]],

        [[7, 5, 4, 9, 6],
         [8, 1, 5, 5, 8],
         [3, 7, 7, 9, 4],
         [7, 5, 9, 6, 2]]]])
```

```python
a4.shape, a4.ndim
```

```text
((2, 3, 4, 5), 4)
```

```python
#Get the first four numbers of the inner most array
a4[:,:,:,:4]

```

```text
array([[[[3, 5, 8, 8],
         [5, 0, 0, 2],
         [9, 6, 4, 9],
         [3, 3, 8, 3]],

        [[1, 0, 0, 6],
         [7, 9, 3, 0],
         [7, 7, 0, 5],
         [3, 1, 3, 1]],

        [[4, 3, 1, 9],
         [9, 1, 2, 3],
         [2, 5, 7, 3],
         [9, 9, 3, 4]]],

       [[[3, 0, 4, 8],
         [7, 2, 7, 3],
         [6, 6, 5, 6],
         [7, 1, 5, 4]],

        [[9, 9, 0, 6],
         [6, 8, 2, 4],
         [6, 1, 5, 1],
         [9, 8, 6, 5]],

        [[7, 5, 4, 9],
         [8, 1, 5, 5],
         [3, 7, 7, 9],
         [7, 5, 9, 6]]]])
```

## Manipulating and Comparing arrays

### Arithmetic

```python
a1
```

```text
array([1, 2, 3])
```

```python
ones = np.ones(3)
ones
```

```text
array([1., 1., 1.])
```

```python
a1 + ones 
```

```text
array([2., 3., 4.])
```

```python
a1 - ones
```

```text
array([0., 1., 2.])
```

```python
a1 * ones
```

```text
array([1., 2., 3.])
```

```python
a2
```

```text
array([[1. , 2. , 3.3],
       [4. , 5. , 6.5]])
```

```python
a1 * a2
```

```text
array([[ 1. ,  4. ,  9.9],
       [ 4. , 10. , 19.5]])
```

```python
a3
```

```text
array([[[ 1,  2,  3],
        [ 4,  5,  6],
        [ 7,  8,  9]],

       [[10, 11, 12],
        [13, 14, 15],
        [16, 17, 18]]])
```

```python
a2.shape
```

```text
(2, 3)
```

```python
a3.shape
```

```text
(2, 3, 3)
```

```python
np.reshape(a2,(2,3,1)) , np.reshape(a2,(2,1,3))

```

```text
(array([[[1. ],
         [2. ],
         [3.3]],

        [[4. ],
         [5. ],
         [6.5]]]),
 array([[[1. , 2. , 3.3]],

        [[4. , 5. , 6.5]]]))
```

```python
# How to reshape a2 to be compatible with a3
# Search: how to reshape numpy array

np.reshape(a2,(2,1,3)) * a3 , np.reshape(a2,(2,3,1)) * a3
```

```text
(array([[[  1. ,   4. ,   9.9],
         [  4. ,  10. ,  19.8],
         [  7. ,  16. ,  29.7]],

        [[ 40. ,  55. ,  78. ],
         [ 52. ,  70. ,  97.5],
         [ 64. ,  85. , 117. ]]]),
 array([[[  1. ,   2. ,   3. ],
         [  8. ,  10. ,  12. ],
         [ 23.1,  26.4,  29.7]],

        [[ 40. ,  44. ,  48. ],
         [ 65. ,  70. ,  75. ],
         [104. , 110.5, 117. ]]]))
```

```python
a1 / ones
```

```text
array([1., 2., 3.])
```

```python
a2 / a1
```

```text
array([[1.        , 1.        , 1.1       ],
       [4.        , 2.5       , 2.16666667]])
```

```python
a2 // a1 
```

```text
array([[1., 1., 1.],
       [4., 2., 2.]])
```

```python
a2 ** 2
```

```text
array([[ 1.  ,  4.  , 10.89],
       [16.  , 25.  , 42.25]])
```

```python
np.square(a2)
```

```text
array([[ 1.  ,  4.  , 10.89],
       [16.  , 25.  , 42.25]])
```

```python
np.add(a1, ones)
```

```text
array([2., 3., 4.])
```

```python
a1 % 2
```

```text
array([1, 0, 1])
```

```python
np.mod(a1, 2)
```

```text
array([1, 0, 1])
```

```python
np.exp(a1)
```

```text
array([ 2.71828183,  7.3890561 , 20.08553692])
```

```python
np.log(a1)
```

```text
array([0.        , 0.69314718, 1.09861229])
```

### Aggregation

Aggregation = performing the same operation on a number of things

```python
listy_list = [1,2,3]

type(listy_list)
```

```text
list
```

```python
sum(listy_list)
```

```text
6
```

```python
a1
```

```text
array([1, 2, 3])
```

```python
sum(a1) #Python sum
```

```text
np.int64(6)
```

```python
np.sum(a1) #Numpy sum
```

```text
np.int64(6)
```

Use python methods `sum()` on python datatypes and use
numpy methods on numpy arrays `np.sum()`

```python
# Create a massive numpy array
massive_array = np.random.random(100000)
massive_array.size

```

```text
100000
```

```python
massive_array[:10]
```

```text
array([0.14629848, 0.02679954, 0.43896203, 0.21919162, 0.50924549,
       0.63324985, 0.09514576, 0.74406295, 0.24829088, 0.96799755])
```

```python
%timeit sum(massive_array) #Python
%timeit np.sum(massive_array) #Numpy
```

```text
3.68 ms ± 43.1 μs per loop (mean ± std. dev. of 7 runs, 100 loops each)
12.4 μs ± 55.5 ns per loop (mean ± std. dev. of 7 runs, 100,000 loops each)
```

```python
a2
```

```text
array([[1. , 2. , 3.3],
       [4. , 5. , 6.5]])
```

```python
np.mean(a2)
```

```text
np.float64(3.6333333333333333)
```

```python
np.max(a2)
```

```text
np.float64(6.5)
```

```python
np.min(a2)
```

```text
np.float64(1.0)
```

```python
#Standard deviation = a measure of how spread out a group of numbers is from the mean
np.std(a2)
```

```text
np.float64(1.8226964152656422)
```

```python
# Variance = measure of the average degree to which each number is different to the mean
# Higher variance = wider range
# Lower variance = lower range
np.var(a2)
```

```text
np.float64(3.3222222222222224)
```

```python
# Standard Deviation = squareroot of variance
np.sqrt(np.var(a2))
```

```text
np.float64(1.8226964152656422)
```

```python

```
