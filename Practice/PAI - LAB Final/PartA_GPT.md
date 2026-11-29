# Explain Part A Preparation

# PAI Final Lab Exam - Part A Preparation (Labs 07-11)

(Part A) (Labs 07-11) (Final exam preparation)

We're going to prepare for your PAI final systematically, starting from the fundamentals and progressing towards complete exam-level programming questions.

I've examined both uploaded PDFs\:

1. **Final Lab Exam Announcement** - official syllabus and exam format.
2. **PAI Practice Workbook** - the practice questions Miss Khadeejah provided.

## 1\. Understand your exam first

According to the official announcement\:

| Detail | Information |
|--------|--------|
| Date | Monday, 30 November 2026 |
| Time | 8:20 AM - 10:20 AM |
| Duration | 120 minutes + 5 minutes submission |
| Questions | 3 |
| Total marks | 50 |
| Cheat sheet | Provided |

The announcement explicitly emphasizes understanding the logic behind problems, functions, their parameters, and implementation - not simply memorizing code. fileciteturn0file0L14-L24 fileciteturn0file0L117-L126

### Our division

**Part A - Labs 07-11** (Starting now)

NumPy, Pandas, Visualization, Machine Learning

1. Lab 07 - NumPy
2. Lab 08 - Pandas
3. Lab 09 - Matplotlib and Seaborn
4. Lab 10 - Simple Linear Regression
5. Lab 11 - K-Means Clustering

---

**Part B - Labs 01-06**

Python fundamentals, data structures, functions, OOP and file handling.

We'll cover this after completing Part A.

## 2\. How we're going to study

For every lab, we'll follow this approach\:

1. **Concepts\:** Understand what the library or technique actually does.
2. **Syntax\:** Learn the important functions, parameters and their purposes.
3. **Code walkthrough\:** Understand complete programs line by line.
4. **Dry runs\:** Understand what happens to the data after each operation.
5. **Practice workbook\:** Solve the actual exercises Miss provided.
6. **Exam preparation\:** Practice variations and combined questions.

One important thing: the practice workbook is not just a collection of basic exercises. It includes tasks that combine multiple concepts. We'll prepare for those combinations too.

---

# LAB 07 - NumPy
[![3.2.2 Array Basics | AI Roads](https://images.openai.com/static-rsc-4/KUEnalcY_0XX0juOpxDBlkaV8-77IE9Sw-foAxGCaY9XEFNZDmZ4hTZ1Dggv6Z3nOHeMp9fc3dEFNw8a5DcyceruaaxI-1vBgskLivi95YDe2WS-KBe8T_dPb2KB50TABEBKeXbd64h4nsV4BeQqmVX-RnlDdJ_YpbIFdpXqitGKTtI-wyIQXZPXBxibMtNb?purpose=fullsize)](https://airoads.org/ch03-data-analysis/ch02-numpy/02-array-basics/)

[![NumPy for Machine Learning - Made With ML by Anyscale](https://images.openai.com/static-rsc-4/ZReEEJzPwKGxlBjgbYv0cwiQn1DZ_oyqPFgHiaTc8k1lQ6JcpXuOijDV3puhcyqJfKgg_cM1gxic0lhQ2-GVrNhCx0B6lAuo6XyDG61cSkWg8Mho6f_99nPW3vHAoy2hs7ei3OTyxxOOwdOSzqoPEsHMLROWxnWifcYxW3rxGdYegABryc7r6RVMQoS-e1y7?purpose=fullsize)](https://madewithml.com/courses/foundations/numpy/)

[![Thread by @akshay_pachaar on Thread Reader App – Thread Reader App](https://images.openai.com/static-rsc-4/UfSImQimCXY2Q-lRa249k6fex_qkdKyDjV1DmlSsxGkXduCwQ584L7KPq4myKCAz3XTHgNl5eIx8hmNQ8nFSnsgOSbHT4jT8PNqmH36W1hrhWW9RToQKCiZl7o2VojKikEJkaW2VZ_mtwtZpBhkzV9I4cPxdknJaVeAA3R2vxrY5Z9-oIJEblb7A5wNjj_pD?purpose=fullsize)](https://threadreaderapp.com/thread/1708459260676645266)

[![Notes de cours Python scientifique 3](https://images.openai.com/static-rsc-4/WG4qHjV0N5jzmly78qObHSRgGYKXKfUW19E3izSN7gOldLU3IFhOIlTS4jJpHug5tWDLXJ5KAJ7n5f3IG94RwmcMWgqh2K_IlAPG3OUrX646S-8Tktxw7EO8Xtke_l1WmT3WnaGMBiBXnX_ex80G0vXqA66XCM0ShoWfjpkK91n6LrEz08DAmqzzXgvVz8RG?purpose=fullsize)](https://python-scientific-lecture-notes.developpez.com/tutoriels/note-cours/numpy-scipy-tableau-donnee-polynome/)

[![Introduction to NumPy - Zero to Mastery Data Science and Machine Learning Bootcamp](https://images.openai.com/static-rsc-4/xm9LJNVdKzHajYcA7hcbhOcCBaj9e4aNFCsv7T-tG32pr2okKNTiPQYIghtEO0f6gupt4NqbmwJq6R-6YzSFRW0sQjy-Ies2IpybvrIoKhfyaU7WDu-SBY46WafnkyFwv3xxJ3hiktNvxyqs_4cnf9IzuGpYh3MDa1pn_HOoxTOZTNRywJ5_M-ZLVBuno7bt?purpose=fullsize)](https://dev.mrdbourke.com/zero-to-mastery-ml/introduction-to-numpy/)

[![python - Removing mean from data - Stack Overflow](https://images.openai.com/static-rsc-4/Kmvb5CLl1gsLwx6gBOlx9pr20Iy5pnZk7n2Lrjl2eQbR2mmdJAVEeHzm_avGymapayzkeHjVJbBReWwq0vQkUhD5ZXRdLIJbtChTlbL_8cQQLUSAS8R0vtDvexAhA-lEyRZ8bDeTwJRpELRQDoZFmNY_fsXcamhWMXzQonS9Q8k4MyaXL_M8857PfgKbLVb3?purpose=fullsize)](https://stackoverflow.com/questions/61795527/removing-mean-from-data)

[![3.2.4 Array Operations | AI Roads](https://images.openai.com/static-rsc-4/mFLiD9d91LUnrux0FYCeuaC-Io4B3OP-QKNJNUbwOXWeoP5GLQQVU0rYliLBKJPPqVryc_jgLbQ5QXWcE5jGnEawvQi2086yihrlyHy50bwS8OxRgcHxs8p-jmyuue2kvNBEWK-KUL0T1ur_Tsx4km_uHWX927b4dLEirjVp4cyyxq0UwfsrMT25VYj_pnew?purpose=fullsize)](https://airoads.org/ch03-data-analysis/ch02-numpy/04-operations/)

[![Numpy Cheatsheet for Beginners–Arrays, Slicing, Reshape, Axis and More - Shuvangkar Das’ Blog](https://images.openai.com/static-rsc-4/X63IFmoTmgq-itAyqJI3yyEuuPAM9n5i3xmSIoD_cbWyAv_DvCPYG1GrCGR5JP3jp41Ghjv7IX_98BheQcq_u-h0TJPxrQRqCNEBiEwrsXD8OeI3cYjQVqPIUw7tpXbLMwJoAROBxsU6mH_mqhFYoJEIQhQQO-0Xo5o_4YsVEzIszPLRaxJYU5AuAfLeS_uX?purpose=fullsize)](https://blog.shuvangkardas.com/numpy-cheatsheet-for-beginners)

[![syntax - What is :: (double colon) in Python when subscripting sequences? - Stack Overflow](https://images.openai.com/static-rsc-4/ZUPX8zJHi99HnrzrxKU99mUlQN74UFJR9q5CQKRQHJGMeTaD3_U0qooTQyfmIhq669zw2kx1kprGCKiPi3WBKbGHrU-T8DReosO0F1eEZnIQsqVF-k3wxIRX_AEoj8AN3yvwsF6UDK5QBF_HDiKTXFlmY45ksWDcUbKpXtX_5idS1ozD26_jcSL89J1Sasjr?purpose=fullsize)](https://stackoverflow.com/questions/3453085/what-is-double-colon-in-python-when-subscripting-sequences)

[![Learn Broadcasting | Math with NumPy](https://images.openai.com/static-rsc-4/kEl_dn-kX8Fnh1Gp0wiVxDP730Ctw05UL5M_DZ5ucTSNgwdiBHgAJ2ysuQHitKlc8qglXcuCYwQXyksMgKA6dF8YukNFYCC5pGJKouViUu5dcv7LZK5u_awJjnZhQjzsTGILplgNYy3KnQzvrVa5WsN1Xboj7I7udU65usTLonuIEnT1WzaxSmtNuOku5U1e?purpose=fullsize)](https://codefinity.com/courses/v2/4f4826d5-e2f8-4ffd-9fd0-6f513353d70a/2584cdc3-c6e8-4afb-acfc-70ddb92f9764/536b7012-5bf3-4201-ab90-a726c29a5c87)

[![NumPy Arrays & Jupyter Notebook. Arithmetic Operations , Indexing &… | by J3 | Jungletronics | Medium](https://images.openai.com/static-rsc-4/u_P_ZyTXlvLdbFNFtADwUgixTDIkpDU0luEgC8taGFi83pABtYShrLYp0NpZglOZgfaUH5rH2oevnMtaHKIz40X4aEvfD9Luz7nhoRQWa-SwAAHSbtDQKQVCa8g-HjjZo8oMYP8W0k8Hsj__bM6CwfqcwUUiru9Wj8InLw8I-oOs9GN3Q-98nZXPYDUuy8G0?purpose=fullsize)](https://medium.com/jungletronics/numpy-jupyter-notebook-1182f78ab4e1)

[![NumPy-2: 연산, 브로드캐스트, 복사](https://images.openai.com/static-rsc-4/tLJJDWzG88TSSTxCs9NGKXaCPVksPjTB71SYwYxcjhxI0nnPyN5CPmoCWRtFjVuJjWTLv_zSs2Jv9K9b_iTtasV8aERlyCn-685gBH2tjZSOnWiahfgm0m7AXMw-hwNac9pZr0WSkg9JYnwM_xsjxXeHLmiW6Slq1WqrLF65cV4Lpfahz4nq-8iO4KCNkGuk?purpose=fullsize)](https://www.kim2kie.com/res/html/0_formula/00%20Python/C%20NumPy-2.html)

[![Python — Numpy — Understanding Arrays & Dimensions | by Asha Ponraj | Analytics Vidhya | Medium](https://images.openai.com/static-rsc-4/6m59ftRYURsi0WKxEiJyqETLC_jcXbA8iHR3qvRvwW9tgvBPwUHD8Pk-E9MmIO0r9ugyu9rf53kz1-wWo8nupyxSUHKROQ2HwzqHVrQK_ObdkruW6I43Fpu2jnlBrr_Nivfti6FpbJAz8JS40NdM0zTQEIgWZlNvgBPQUYdJOtv1QZR4OiluTEvv3NPgMzYu?purpose=fullsize)](https://medium.com/analytics-vidhya/python-numpy-understanding-arrays-dimensions-63e8e33b0f81)

## 1\. What is NumPy?

NumPy stands for **Numerical Python**\.

It is a Python library used for numerical computations, especially when working with large amounts of numerical data.

Consider a normal Python list\:

```python
numbers = [10, 20, 30, 40]
```

You cannot directly multiply every element by 2 using\:

```python
numbers * 2
```

This repeats the list instead\:

```python
[10, 20, 30, 40, 10, 20, 30, 40]
```

NumPy solves this problem using arrays.

```python
import numpy as np

numbers = np.array([10, 20, 30, 40])

print(numbers * 2)
```

Output\:

```text
[20 40 60 80]
```

**Important distinction\:**

- Python lists are general-purpose collections.
- NumPy arrays are designed for efficient numerical operations.
- NumPy supports vectorized operations, multidimensional arrays and mathematical functions.

`np` is simply the conventional alias used when importing NumPy.

```python
import numpy as np
```

## 2\. Creating NumPy arrays

The most important function is\:

```python
np.array()
```

### A. One-dimensional array

```python
arr = np.array([10, 20, 30, 40])
print(arr)
```

Output\:

```text
[10 20 30 40]
```

A 1D array is essentially a sequence of elements.

### B. Two-dimensional array

```python
arr = np.array([
    [10, 20, 30],
    [40, 50, 60]
])

print(arr)
```

Output\:

```text
[[10 20 30]
 [40 50 60]]
```

Think of it as a table\:

| Row | Column 0 | Column 1 | Column 2 |
|--------|--------|--------|--------|
| 0 | 10 | 20 | 30 |
| 1 | 40 | 50 | 60 |

A 2D array contains rows and columns.

### C. Creating arrays using NumPy functions

| Function | Purpose | Example |
|--------|--------|--------|
| `np.array()` | Create an array | `np.array([1,2,3])` |
| `np.zeros()` | Create an array of zeros | `np.zeros((2,3))` |
| `np.ones()` | Create an array of ones | `np.ones((2,3))` |
| `np.arange()` | Generate a sequence | `np.arange(1,10)` |
| `np.linspace()` | Generate equally spaced values | `np.linspace(0,10,5)` |
| `np.random.randint()` | Generate random integers | `np.random.randint(1,10,(2,3))` |

Example\:

```python
import numpy as np

a = np.zeros((2, 3))
b = np.ones((2, 3))
c = np.arange(1, 6)
d = np.linspace(0, 10, 5)

print(a)
print(b)
print(c)
print(d)
```

Output\:

```text
[[0. 0. 0.]
 [0. 0. 0.]]

[[1. 1. 1.]
 [1. 1. 1.]]

[1 2 3 4 5]

[ 0.   2.5  5.   7.5 10. ]
```

Notice\:

- `arange(start, stop)` excludes the stop value.
- `linspace(start, stop, num)` includes both endpoints by default and creates `num` values.

### D. Random arrays

Your practice workbook uses\:

```python
np.random.seed(0)

readings = np.random.randint(10, 99, size=(6, 5))
```

Understand each part\:

- `np.random.seed(0)` makes the random sequence reproducible.
- `np.random.randint(10, 99)` generates integers from 10 up to 98.
- `size=(6, 5)` creates 6 rows and 5 columns.

Why use `seed()`?

Without a fixed seed, random values can change every time you run the program. With a fixed seed, the same random sequence is generated.

This is particularly useful when testing programs and comparing answers.

## 3\. Array properties

This is one of the most important topics.

Suppose\:

```python
arr = np.array([
    [10, 20, 30],
    [40, 50, 60]
])
```

NumPy provides several attributes.

### A. shape

```python
print(arr.shape)
```

Output\:

```text
(2, 3)
```

It tells us\:

- 2 rows
- 3 columns

For a 3D array, shape can contain three dimensions.

### B. ndim

```python
print(arr.ndim)
```

Output\:

```text
2
```

It tells us the number of dimensions.

| Array | ndim |
|--------|--------|
| `[1, 2, 3]` | 1 |
| `[[1, 2], [3, 4]]` | 2 |
| 3D array | 3 |

### C. size

```python
print(arr.size)
```

Output\:

```text
6
```

It gives the total number of elements.

### D. dtype

```python
print(arr.dtype)
```

Output\:

```text
int64
```

It tells us the data type of array elements.

Other possible types include\:

- `int32`
- `int64`
- `float32`
- `float64`
- `bool`

**Remember the difference\:**

| Attribute | Meaning |
|--------|--------|
| `shape` | Dimensions and their sizes |
| `ndim` | Number of dimensions |
| `size` | Total number of elements |
| `dtype` | Data type of elements |

These are attributes, not functions. Therefore\:

```python
arr.shape       # Correct
arr.shape()     # Incorrect
```

## 4\. Indexing and slicing

You must understand this extremely well.

Consider\:

```python
arr = np.array([
    [10, 20, 30, 40],
    [50, 60, 70, 80],
    [90, 100, 110, 120]
])
```

Visualize the indices\:

|  | Column 0 | Column 1 | Column 2 | Column 3 |
|--------|--------|--------|--------|--------|
| Row 0 | 10 | 20 | 30 | 40 |
| Row 1 | 50 | 60 | 70 | 80 |
| Row 2 | 90 | 100 | 110 | 120 |

### A. Accessing individual elements

Syntax\:

```python
arr[row, column]
```

Examples\:

```python
print(arr[0, 0])  # 10
print(arr[1, 2])  # 70
print(arr[2, 3])  # 120
```

You can also use\:

```python
arr[1][2]
```

But the usual NumPy approach is\:

```python
arr[1, 2]
```

### B. Accessing an entire row

```python
print(arr[1])
```

Output\:

```text
[50 60 70 80]
```

### C. Accessing an entire column

```python
print(arr[:, 2])
```

Output\:

```text
[ 30  70 110]
```

Now understand the colon.

```python
arr[:, 2]
```

- `:` means select all rows.
- `2` means select column index 2.

### D. Slicing a range of rows and columns

General syntax\:

```python
arr[row_start:row_end, column_start:column_end]
```

Remember that the ending index is excluded.

Example\:

```python
print(arr[0:2, 1:3])
```

Output\:

```text
[[20 30]
 [60 70]]
```

Why?

- `0:2` selects rows 0 and 1.
- `1:3` selects columns 1 and 2.

### E. Negative indexing

```python
print(arr[-1])
```

Output\:

```text
[ 90 100 110 120]
```

`-1` means the last row.

```python
print(arr[:, -1])
```

Output\:

```text
[ 40  80 120]
```

It selects the last column.

### Your actual practice workbook task

Miss gives you a `(6, 5)` array and asks for\:

1. Third row.
2. Last column.
3. Top-left 3 × 3 block.

The solutions are\:

```python
third_row = readings[2, :]
last_column = readings[:, -1]
top_left = readings[:3, :3]

print(third_row)
print(last_column)
print(top_left)
```

Remember that the third row has index 2 because indexing starts at zero.

fileciteturn0file1L114-L132

## 5\. Reshaping arrays

Reshaping means changing the dimensions of an array without changing its data.

Suppose\:

```python
arr = np.array([1, 2, 3, 4, 5, 6])
```

Currently\:

```python
print(arr.shape)
```

Output\:

```text
(6,)
```

Convert it into a 2 × 3 array\:

```python
new_arr = arr.reshape(2, 3)

print(new_arr)
```

Output\:

```text
[[1 2 3]
 [4 5 6]]
```

Now\:

```python
print(new_arr.shape)
```

Output\:

```text
(2, 3)
```

### Important rule

The total number of elements must remain the same.

For example\:

- 6 elements → 2 × 3 = 6: valid.
- 6 elements → 3 × 2 = 6: valid.
- 6 elements → 2 × 4 = 8: invalid.

You can also use `-1` to let NumPy calculate one dimension.

```python
arr.reshape(2, -1)
```

NumPy automatically determines the second dimension.

## 6\. Vectorized computations

Vectorization means performing operations on entire arrays without explicitly writing loops.

Example\:

```python
arr = np.array([10, 20, 30, 40])

print(arr + 5)
print(arr * 2)
print(arr ** 2)
```

Output\:

```text
[15 25 35 45]
[20 40 60 80]
[100 400 900 1600]
```

You can also perform operations between arrays.

```python
a = np.array([10, 20, 30])
b = np.array([1, 2, 3])

print(a + b)
print(a * b)
```

Output\:

```text
[11 22 33]
[10 40 90]
```

The operations happen element by element.

### Important mathematical functions

```python
arr = np.array([10, 20, 30, 40])

print(np.sum(arr))    # 100
print(np.mean(arr))   # 25.0
print(np.max(arr))    # 40
print(np.min(arr))    # 10
print(np.std(arr))    # Standard deviation
print(np.median(arr)) # 25.0
```

These are common operations for numerical datasets.

## 7\. Boolean masking

This is extremely important for your exam.

Boolean masking allows us to select elements based on conditions.

Consider\:

```python
arr = np.array([10, 25, 40, 55, 70, 85])
```

Suppose we want all values greater than 50.

```python
mask = arr > 50

print(mask)
```

Output\:

```text
[False False False  True  True  True]
```

The condition creates a Boolean array.

Now use that Boolean array to filter the original array\:

```python
print(arr[mask])
```

Output\:

```text
[55 70 85]
```

We can combine both operations\:

```python
print(arr[arr > 50])
```

Output\:

```text
[55 70 85]
```

### Counting values satisfying a condition

```python
count = np.sum(arr > 50)

print(count)
```

Output\:

```text
3
```

Why does this work?

In NumPy\:

- `True` behaves like 1.
- `False` behaves like 0.

Therefore, summing a Boolean array counts the `True` values.

### Calculating percentages

```python
count = np.sum(arr > 50)
percentage = (count / arr.size) * 100

print(percentage)
```

Output\:

```text
50.0
```

### Multiple conditions

Use\:

- `&` for AND.
- `|` for OR.
- `~` for NOT.

Example\:

```python
arr = np.array([10, 25, 40, 55, 70, 85])

result = arr[(arr > 20) & (arr < 70)]

print(result)
```

Output\:

```text
[25 40 55]
```

Important: Put parentheses around each condition when using `&` or `|`\.

## 8\. Changing values using masks

Miss's workbook asks\:

> Raise every reading below 20 up to 20 without changing the original.

Suppose\:

```python
readings = np.array([10, 15, 25, 35, 12])
```

We can use\:

```python
new_readings = np.where(readings < 20, 20, readings)
```

Output\:

```text
[20 20 25 35 20]
```

Understand the syntax\:

```python
np.where(condition, value_if_true, value_if_false)
```

For every element\:

- If the condition is true, use the second argument.
- Otherwise, use the third argument.

The original array remains unchanged because we stored the result in a new variable.

Another way is\:

```python
new_readings = readings.copy()
new_readings[new_readings < 20] = 20
```

Both approaches work.

### Another `np.where()` example

```python
scores = np.array([30, 60, 45, 80, 90])

result = np.where(scores >= 50, "High", "Low")

print(result)
```

Output\:

```text
['Low' 'High' 'Low' 'High' 'High']
```

This is exactly the type of high/low split requested in the workbook.

## 9\. Broadcasting

(Very important exam topic)

Broadcasting allows NumPy to perform operations between arrays of different shapes without manually repeating elements.

Consider\:

```python
arr = np.array([
    [10, 20, 30],
    [40, 50, 60]
])

numbers = np.array([1, 2, 3])

print(arr + numbers)
```

Output\:

```text
[[11 22 33]
 [41 52 63]]
```

Why does this work?

The 2D array has shape\:

```text
(2, 3)
```

The 1D array has shape\:

```text
(3,)
```

NumPy conceptually applies the second array to each row.

[![Learn Broadcasting | Math with NumPy](https://images.openai.com/static-rsc-4/kEl_dn-kX8Fnh1Gp0wiVxDP730Ctw05UL5M_DZ5ucTSNgwdiBHgAJ2ysuQHitKlc8qglXcuCYwQXyksMgKA6dF8YukNFYCC5pGJKouViUu5dcv7LZK5u_awJjnZhQjzsTGILplgNYy3KnQzvrVa5WsN1Xboj7I7udU65usTLonuIEnT1WzaxSmtNuOku5U1e?purpose=fullsize)](https://codefinity.com/courses/v2/4f4826d5-e2f8-4ffd-9fd0-6f513353d70a/2584cdc3-c6e8-4afb-acfc-70ddb92f9764/536b7012-5bf3-4201-ab90-a726c29a5c87)

### Broadcasting rules

Compare shapes from right to left.

Two dimensions are compatible if\:

1. They are equal.
2. One of them is 1.
3. One array has no corresponding dimension, which is treated as 1.

Examples\:

| Array A | Array B | Compatible? |
|--------|--------|--------|
| `(2, 3)` | `(3,)` | Yes |
| `(2, 3)` | `(2, 1)` | Yes |
| `(2, 3)` | `(1, 3)` | Yes |
| `(2, 3)` | `(2,)` | No |
| `(3, 4)` | `(4,)` | Yes |

Do not confuse `(2,)` with `(2,1)`\. They are different shapes.

### Workbook application: weighted scores

Miss provides\:

```python
scores = np.array([
    [72, 85, 60, 91],
    [55, 64, 78, 70],
    [88, 92, 81, 95],
    [41, 58, 67, 52]
])

weights = np.array([0.2, 0.3, 0.2, 0.3])
```

Each row represents a student.

Each column represents a component of their score.

The weights represent the importance of each component.

For example\:

$$
72(0.2)+85(0.3)+60(0.2)+91(0.3)
$$

$$
=78.7
$$

We can calculate all four students without a loop\:

```python
weighted_totals = np.sum(scores * weights, axis=1)

print(weighted_totals)
```

Output\:

```text
[78.7 66.6 89.9 54.4]
```

Why does `scores * weights` work?

- `scores` shape: `(4, 4)`
- `weights` shape: `(4,)`

Broadcasting applies each weight to its corresponding column.

Then `np.sum(..., axis=1)` adds each row.

## 10\. Understanding axis

This is a very common source of mistakes.

Consider\:

```python
arr = np.array([
    [10, 20, 30],
    [40, 50, 60]
])
```

### `axis=0`

```python
print(np.mean(arr, axis=0))
```

Output\:

```text
[25. 35. 45.]
```

It calculates the mean down each column.

- Column 0: (10 + 40) / 2 = 25
- Column 1: (20 + 50) / 2 = 35
- Column 2: (30 + 60) / 2 = 45

### `axis=1`

```python
print(np.mean(arr, axis=1))
```

Output\:

```text
[20. 50.]
```

It calculates the mean across each row.

- Row 0: (10 + 20 + 30) / 3 = 20
- Row 1: (40 + 50 + 60) / 3 = 50

[![NumPy Array Operations & NumPy Matrix Multiplication](https://images.openai.com/static-rsc-4/9va6CCZIg7CftXu4CZQ-YwdqD6Lwn6mg98_vMgGVTsMaoSNcPdjlF4yV-SSe7asNdUBVjZ1rpohtEXLytffMuaATgu62gyOE7DWmEXXkdsRklYhcMzcLFaesfvpLpAGa7aFYgqBKM5NpcXF4-UBIoMG6YehmasJlxM2mq9QVWNjJE6G1dqkv03qoKX8z2Nln?purpose=fullsize)](https://codingnomads.com/numpy-array-operations)

Remember\:

| Axis | Operation |
|--------|--------|
| `axis=0` | Work down rows, producing column-wise results |
| `axis=1` | Work across columns, producing row-wise results |
| `axis=None` | Work on all elements |

### `keepdims=True`

Your workbook also asks you to standardize each column using `keepdims`\.

```python
means = np.mean(scores, axis=0, keepdims=True)
stds = np.std(scores, axis=0, keepdims=True)

standardized = (scores - means) / stds
```

What does `keepdims=True` do?

Without it\:

```python
np.mean(scores, axis=0).shape
```

Output\:

```text
(4,)
```

With it\:

```python
np.mean(scores, axis=0, keepdims=True).shape
```

Output\:

```text
(1, 4)
```

It preserves the reduced dimension, making broadcasting with the original matrix straightforward.

The standardization formula is\:

$$
z=\frac{x-\mu}{\sigma}
$$

Where\:

- $x$ \= original value.
- $\mu$ \= column mean.
- $\sigma$ \= column standard deviation.

After standardization, each column should have approximately mean 0 and standard deviation 1.

## 11\. Sorting and locating elements

Three more functions appear in your practice workbook.

### A. `np.argsort()`

Returns the indices that would sort an array.

```python
arr = np.array([40, 10, 30, 20])

print(np.argsort(arr))
```

Output\:

```text
[1 3 2 0]
```

Why?

Sorted values\:

```text
10, 20, 30, 40
```

Their original indices\:

```text
1, 3, 2, 0
```

For descending order\:

```python
indices = np.argsort(arr)[::-1]

print(indices)
```

### B. `np.argmax()`

Returns the index of the maximum value.

```python
arr = np.array([10, 50, 30, 90])

print(np.argmax(arr))
```

Output\:

```text
3
```

The maximum value is 90, located at index 3.

### C. `np.unravel_index()`

Useful for finding the row and column of a maximum value in a multidimensional array.

```python
arr = np.array([
    [10, 20, 30],
    [40, 90, 60]
])

index = np.argmax(arr)

position = np.unravel_index(index, arr.shape)

print(position)
```

Output\:

```text
(1, 1)
```

The maximum value is at row 1, column 1.

### Lab 07 practice workbook checklist

fileciteturn0file1L114-L143

You must be able to solve both exercises\:

- 4.1 - A table of readings.
- 4.2 - Weights and broadcasting.

The important functions from these exercises are\:

```python
np.random.seed()
np.random.randint()
np.array()
.shape
.ndim
.size
.dtype
np.mean()
np.sum()
np.where()
np.argsort()
np.argmax()
np.unravel_index()
.reshape()
np.std()
```

---

# LAB 08 - Pandas
[![Pandas DataFrame](https://images.openai.com/static-rsc-4/-FZTBSBlC3uKhPbSbEcHYVY9WckXoXmpzLsudMHLxaWTUYylyJgTr2uHLPS2kXXItzwWGhFEQCaeUJ4UXgCjrO591loCurGSynq6AWY1bGnCzE6WNcBZUihQxcuWYJ57F_6IxrSHvYXjqfYU0MTstvEOCMGcrB1-a_PUqYeZemQ-RKoQvZYPyYU4cPMHGQoP?purpose=fullsize)](https://codefinity.com/blog/Pandas-DataFrame)

[![XII IP Ch 1 Python Pandas - I Series.pdf](https://images.openai.com/static-rsc-4/G7bh8rIv4OzgZqIwkyH71PBLEKXRojzrdLXT8p3fbugNaOczSTZA4Nvpp53Umx_ixuT0Q1CXieYH-UbEdzawypTed8TB79gffkRMnhEXrUmeB7Ugl3HEzPrDtV2zoNsFwmpyUgsTO8gtxkLKeX_SMBYO7lTeDomUESONUC3MxArw3uQ76g_uXuv4VBZnGTe5?purpose=fullsize)](https://www.slideshare.net/slideshow/xii-ip-ch-1-python-pandas-i-series-pdf/270412326)

[![Python Data Cleaning: Complete Guide with Examples](https://images.openai.com/static-rsc-4/9aMTpxD0bjYQr3fdS8DfiRcdRK6JTcERcoB418lHeHco22VqmVoGZ5Wjy_r9r5GgcFgN7imr83A-cP64djK77d1pBYXOEXD3UUQjNmr6mO4R8qY0s_u_Lr_NlPR0WAZ24INCVqawGbukx_Kr4bb05Q2FkMlNpTc3wpghKrCYH7GmCVjXByb5R-GZRd5bb8xM?purpose=fullsize)](https://www.upgrad.com/blog/python-data-cleaning/)

[![Data-Frame](https://images.openai.com/static-rsc-4/C-YSOjX-oORiprkIyzZ9Pwrr5NYu1I_dpSyv6tnq1FdOUUJm4by-sq8qQICJEU9a-n2YRvZFbE2jagE27qbb2-Uhv9RSj1PU2uAgpLwlPXf-xO2GyIgdEbSt-dq-liHODGAeZZOd2ERyXdkH-IHzY-B68s94eBEKVsTkxq-emhix-FAAmBS9J91F83p-8iYb?purpose=fullsize)](https://vlab.andcollege.du.ac.in/csSc/dataframe/dataFrame.html)

[![5.パンダによるデータ分析 - Excel用Python \[Book\]](https://images.openai.com/static-rsc-4/Npf-m6CwrM3wYSPfiqaqGXvSiAJ_1xU_bLGXEbMKf0wXTZgM3qiKrPAWhlndNfNYFiCzM1m6oqfca3S9P2w6vjRoShGLuWz9A8Vz746lDDeW4LPKmhyETZh4LSgTZngOZgIoeu6XENYbCqaQa4c-IZazRTiuj6JWf4Ag_Yrp0UUhgbqim1-MXgBifUyN4M8s?purpose=fullsize)](https://www.oreilly.com/library/view/excelyong-python/9798341634947/ch05.html)

[![How to Handle Missing Data In Pandas | by Avi Chawla | TDS Archive](https://images.openai.com/static-rsc-4/Sw1_0ElY7XJoje_poMKKAUVlX-thxDuwDA5legSEofXBjpjY3TEfYnmImJhVDTuJ32jnXMjbKz_Zv4oyH-oOdNzTK5YIoN6Z4I4F_RGN9r2EXd7Rbw4weu-5wY-4HWgRo8pQSgrur8fw9MyL-qkZoXUFq4QLIXB7Nu4uCgcQYgiOwD12WmRax0v2h61eCW4g?purpose=fullsize)](https://medium.com/data-science/why-you-should-handle-missing-data-and-heres-how-to-do-it-270c321a4d6f)

[![Handling missing values in pandas | by sathwika suggala | Medium](https://images.openai.com/static-rsc-4/SFeJIIuwPzT8F97tKkYKFmwcI4HLXdTiLlJuO9BLXr-DT9KQRnX-c5fXtHXHW6ZFwJTztiw6md6B2B3bINizb07bvGlmXL792lSOzEZjDzdRaVdC5VRZVIdKiQ0vi8GYppt6biBi7bp552BF8ArkIQXx6ArrvzdBJvmroq1qz3esOF6DaOX7mQrSHxYsXeWI?purpose=fullsize)](https://medium.com/%40sathwikasuggala17/handling-missing-values-in-pandas-f8cee9f44682)

[![92. Pandas 数据处理基础 — 动手实战人工智能 AI By Doing](https://images.openai.com/static-rsc-4/gcx-VRjWjjiP_um_YeEKbory74l6UYIWn_TNJmFeNDxWMCEWLD3kXh9_wp_1DLuIVTqudWVT4Eqgw0u2fKHGM8gbAwU7jMVKAkOkt_3DhkJqJtmI4KERzFw65mfYBcT93Rd_YCg5o4nZcn7pKUaMyuWNkH_sMue5ZsPaGGFk39tKV_moV2B4z-1_fkaHC9Sf?purpose=fullsize)](https://aibydoing.com/notebooks/appendix02-02-basic-of-pandas-data-processing)

[![판다스(Pandas) 사용법 알아보기 · 괭이쟁이](https://images.openai.com/static-rsc-4/IzRZces_gaKkni-MEqu0Fotpgk__G1tHzUQNPK2xM-XE6H5FnP5ks4QrPQ9uus0CPeob0G4sziGgzxudu408ZJgdBj9GqzccP755-h50DFGKbrGS4Mv9IxmOrgv_Ug31OC48pLB_5oR_KeujjDy-K3u6F-8wyFqGY_txpR9dzTfCjhAGjDf2cuaFDCZQ2ZEa?purpose=fullsize)](https://laboputer.github.io/machine-learning/2020/04/07/pandas-10minutes/)

## 1\. What is Pandas?

Pandas is a Python library used for **data manipulation and analysis**\.

Imagine you have a dataset containing information about students\:

| Name | Age | Marks | City |
|--------|--------|--------|--------|
| Ali | 20 | 85 | Karachi |
| Sara | 19 | 92 | Lahore |
| Ahmed | 21 | 67 | Karachi |
| Zoya | 20 | 78 | Islamabad |

You want to\:

- Select students from Karachi.
- Calculate average marks.
- Find students with marks above 80.
- Handle missing information.
- Group students by city.

Pandas makes these operations easier.

Import\:

```python
import pandas as pd
```

The most important concepts are\:

1. Series
2. DataFrame
3. Loading datasets
4. Selecting columns and rows
5. Filtering
6. Creating new columns
7. Missing values
8. Grouping
9. Merging

## 2\. Series vs DataFrame

### A. Series

A Series is a one-dimensional labeled collection.

```python
marks = pd.Series([85, 92, 67, 78])

print(marks)
```

Output\:

```text
0    85
1    92
2    67
3    78
dtype: int64
```

It has\:

- Values.
- An index.
- A data type.

### B. DataFrame

A DataFrame is a two-dimensional table consisting of rows and columns.

```python
data = {
    "Name": ["Ali", "Sara", "Ahmed", "Zoya"],
    "Age": [20, 19, 21, 20],
    "Marks": [85, 92, 67, 78]
}

df = pd.DataFrame(data)

print(df)
```

Output\:

```text
    Name  Age  Marks
0    Ali   20     85
1   Sara   19     92
2  Ahmed   21     67
3   Zoya   20     78
```

Notice that Pandas automatically creates an index starting from zero.

**Remember\:**

- Series = one-dimensional.
- DataFrame = two-dimensional.

## 3\. Loading datasets

Pandas supports different file formats.

### A. CSV

CSV stands for Comma-Separated Values.

```python
df = pd.read_csv("students.csv")
```

### B. Excel

```python
df = pd.read_excel("students.xlsx")
```

### C. JSON

```python
df = pd.read_json("students.json")
```

You can also save datasets\:

```python
df.to_csv("output.csv", index=False)
df.to_excel("output.xlsx", index=False)
df.to_json("output.json")
```

`index=False` prevents Pandas from saving the DataFrame index as an additional column.

## 4\. Exploring a DataFrame

(Frequently tested)

Suppose\:

```python
df = pd.DataFrame({
    "Name": ["Ali", "Sara", "Ahmed", "Zoya"],
    "Age": [20, 19, 21, 20],
    "Marks": [85, 92, 67, 78]
})
```

### A. `head()`

Displays the first five rows by default.

```python
print(df.head())
```

You can specify the number\:

```python
print(df.head(2))
```

### B. `tail()`

Displays the last five rows by default.

```python
print(df.tail())
```

### C. `shape`

```python
print(df.shape)
```

Output\:

```text
(4, 3)
```

Four rows and three columns.

### D. `columns`

```python
print(df.columns)
```

Output\:

```text
Index(['Name', 'Age', 'Marks'], dtype='object')
```

### E. `info()`

```python
df.info()
```

Displays\:

- Number of entries.
- Column names.
- Non-null values.
- Data types.
- Memory usage.

### F. `describe()`

```python
print(df.describe())
```

Calculates statistical summaries of numerical columns.

| Statistic | Meaning |
|--------|--------|
| count | Number of non-missing values |
| mean | Average |
| std | Standard deviation |
| min | Minimum |
| 25% | First quartile |
| 50% | Median |
| 75% | Third quartile |
| max | Maximum |

### Quick comparison

| Function / Attribute | Purpose |
|--------|--------|
| `head()` | First rows |
| `tail()` | Last rows |
| `shape` | Rows and columns |
| `columns` | Column names |
| `info()` | Structure and data types |
| `describe()` | Statistical summary |

These are especially important in your workbook's wine dataset exercise. fileciteturn0file1L146-L160

## 5\. Selecting columns

Consider\:

```python
df = pd.DataFrame({
    "Name": ["Ali", "Sara", "Ahmed", "Zoya"],
    "Age": [20, 19, 21, 20],
    "Marks": [85, 92, 67, 78]
})
```

### A. Selecting one column

```python
print(df["Name"])
```

Output\:

```text
0      Ali
1     Sara
2    Ahmed
3     Zoya
```

This returns a Series.

### B. Selecting multiple columns

```python
print(df[["Name", "Marks"]])
```

Output\:

```text
    Name  Marks
0    Ali     85
1   Sara     92
2  Ahmed     67
3   Zoya     78
```

This returns a DataFrame.

**Why double square brackets?**

- Outer brackets select columns from the DataFrame.
- Inner brackets create a list of column names.

This distinction becomes extremely important in Machine Learning.

```python
df["Marks"]       # Series
df[["Marks"]]     # DataFrame
```

## 6\. Selecting rows using `loc` and `iloc`

Both are used for selecting rows and columns, but they work differently.

### A. `loc`

Uses labels.

```python
print(df.loc[0])
```

Returns the row with index label 0.

You can select particular rows and columns\:

```python
print(df.loc[0:2, ["Name", "Marks"]])
```

Important: `loc` includes the ending label in a slice.

### B. `iloc`

Uses integer positions.

```python
print(df.iloc[0])
```

Returns the first row.

Select first two rows and first two columns\:

```python
print(df.iloc[0:2, 0:2])
```

Important: `iloc` excludes the ending position.

### Difference

| `loc` | `iloc` |
|--------|--------|
| Label-based | Position-based |
| Uses index/column labels | Uses integer positions |
| Slice endpoint included | Slice endpoint excluded |

For your exam, understand both rather than memorizing only one.

## 7\. Filtering DataFrames

(Very important)

Filtering means selecting rows that satisfy a condition.

Suppose\:

```python
df = pd.DataFrame({
    "Name": ["Ali", "Sara", "Ahmed", "Zoya"],
    "Age": [20, 19, 21, 20],
    "Marks": [85, 92, 67, 78]
})
```

### A. Single condition

Find students scoring above 80\:

```python
result = df[df["Marks"] > 80]

print(result)
```

Output\:

```text
   Name  Age  Marks
0   Ali   20     85
1  Sara   19     92
```

Understand\:

```python
df["Marks"] > 80
```

Creates a Boolean Series\:

```text
0     True
1     True
2    False
3    False
```

Pandas uses that Boolean Series to select the matching rows.

### B. AND condition

Find students with\:

- Marks above 80.
- Age greater than 19.

```python
result = df[
    (df["Marks"] > 80) &
    (df["Age"] > 19)
]
```

Only Ali satisfies both.

### C. OR condition

Find students who are either\:

- Scoring above 90.
- Younger than 20.

```python
result = df[
    (df["Marks"] > 90) |
    (df["Age"] < 20)
]
```

### D. NOT condition

```python
result = df[~(df["Marks"] > 80)]
```

Returns students who do not have marks above 80.

Remember\:

&#124; Operator &#124; Meaning &#124;
&#124;---&#124;---&#124;
&#124; `&` &#124; AND &#124;
&#124; `|` &#124; OR &#124;
&#124; `~` &#124; NOT &#124;

Use parentheses around individual conditions.

### Actual workbook exercise

Miss asks you to filter the wine dataset using\:

- Alcohol greater than 14.
- Color intensity greater than 5.

```python
result = df[
    (df["alcohol"] > 14) &
    (df["color_intensity"] > 5)
]

print(result)
```

fileciteturn0file1L162-L165

## 8\. Creating new columns

Suppose\:

```python
df = pd.DataFrame({
    "Name": ["Ali", "Sara", "Ahmed"],
    "Marks": [85, 45, 70]
})
```

Create a new column\:

```python
df["Grade"] = ["A", "F", "B"]

print(df)
```

You can also create columns using calculations\:

```python
df["Bonus"] = df["Marks"] * 0.10
```

Or conditional operations\:

```python
df["Result"] = np.where(
    df["Marks"] >= 50,
    "Pass",
    "Fail"
)
```

Output\:

```text
    Name  Marks  Bonus Result
0    Ali     85    8.5   Pass
1   Sara     45    4.5   Fail
2  Ahmed     70    7.0   Pass
```

Notice that `np.where()` is from NumPy, but it works perfectly with Pandas columns.

### `value_counts()`

Counts how often each value appears.

```python
print(df["Result"].value_counts())
```

Output\:

```text
Result
Pass    2
Fail    1
```

This is useful for counting categories.

## 9\. Handling missing values

(Extremely important)

Real datasets often contain missing values.

For example\:

| Name | Age | Marks |
|--------|--------|--------|
| Ali | 20 | 85 |
| Sara | NaN | 92 |
| Ahmed | 21 | NaN |
| Zoya | 20 | 78 |

`NaN` means Not a Number and is commonly used to represent missing numerical data.

### A. Detecting missing values

```python
print(df.isnull())
```

Produces True/False values indicating missing cells.

### B. Counting missing values per column

```python
print(df.isnull().sum())
```

Example output\:

```text
Name     0
Age      1
Marks    1
```

This is a very common exam instruction.

### C. Checking whether any values are missing

```python
print(df.isnull().any())
```

For the entire DataFrame\:

```python
print(df.isnull().sum().sum())
```

This returns the total number of missing cells.

### D. Removing missing values - `dropna()`

```python
new_df = df.dropna()
```

Removes rows containing missing values.

Important\:

```python
df.dropna()
```

does not normally modify `df` itself. It returns a new DataFrame.

To modify the original\:

```python
df.dropna(inplace=True)
```

### E. Filling missing values - `fillna()`

Instead of deleting rows, we can replace missing values.

For example\:

```python
df["Age"] = df["Age"].fillna(df["Age"].mean())
```

This replaces missing ages with the average age.

Similarly\:

```python
df["Marks"] = df["Marks"].fillna(df["Marks"].mean())
```

Or\:

```python
df["Age"] = df["Age"].fillna(0)
```

### Difference between `dropna()` and `fillna()`

| `dropna()` | `fillna()` |
|--------|--------|
| Removes missing rows/columns | Replaces missing values |
| May lose data | Preserves rows |
| Useful when missing records cannot be trusted | Useful when a reasonable replacement exists |

### Workbook exercise: Cleaning data

Miss provides\:

```python
dirty = df.copy()

rng = np.random.default_rng(3)

for col in ["alcohol", "proline", "hue"]:
    dirty.loc[
        rng.choice(dirty.index, 8, replace=False),
        col
    ] = np.nan
```

Let's understand it.

**Step 1\:**

```python
dirty = df.copy()
```

Creates a separate copy so the original dataset remains unchanged.

**Step 2\:**

```python
rng = np.random.default_rng(3)
```

Creates a reproducible random number generator.

**Step 3\:**

```python
rng.choice(dirty.index, 8, replace=False)
```

Randomly selects eight row indices without selecting the same index twice.

**Step 4\:**

```python
dirty.loc[selected_indices, col] = np.nan
```

Places missing values in the selected rows of the current column.

Now count the missing values\:

```python
print(dirty.isnull().sum())
```

Fill them using each column's own mean\:

```python
for col in ["alcohol", "proline", "hue"]:
    dirty[col] = dirty[col].fillna(dirty[col].mean())
```

Confirm\:

```python
print(dirty.isnull().sum())
```

All three columns should now have zero missing values.

Alternatively, on a fresh copy\:

```python
dropped = dirty.dropna()

print(len(dirty) - len(dropped))
```

This calculates how many rows were removed.

**Subtle point\:** Because the same eight indices are independently chosen for three columns, the number of unique affected rows may be less than 24. Also, if a row is missing multiple values, `dropna()` removes it just once.

## 10\. Grouping with `groupby()`

(High-priority exam topic)

Grouping allows us to divide data into categories and perform calculations on each group.

Suppose\:

```python
df = pd.DataFrame({
    "Name": ["Ali", "Sara", "Ahmed", "Zoya", "Usman"],
    "City": ["Karachi", "Lahore", "Karachi", "Lahore", "Karachi"],
    "Marks": [85, 92, 67, 78, 95]
})
```

We want to calculate the average marks of each city.

```python
result = df.groupby("City")["Marks"].mean()

print(result)
```

Output\:

```text
City
Karachi    82.333333
Lahore     85.000000
```

Understand the sequence\:

```python
df.groupby("City")
```

Groups rows by city.

```python
["Marks"]
```

Selects the Marks column.

```python
.mean()
```

Calculates the mean for each group.

### Other groupby operations

```python
df.groupby("City")["Marks"].sum()
df.groupby("City")["Marks"].mean()
df.groupby("City")["Marks"].max()
df.groupby("City")["Marks"].min()
df.groupby("City")["Marks"].count()
```

### Grouping multiple columns

```python
result = df.groupby("City")[["Marks"]].agg(
    ["mean", "max", "min"]
)
```

`agg()` allows you to apply multiple aggregation functions.

### Actual wine exercise

Miss asks\:

> Print the mean alcohol, color\_intensity and proline per variety.

```python
result = df.groupby("variety")[
    ["alcohol", "color_intensity", "proline"]
].mean()

print(result)
```

This is a very realistic exam question because it combines\:

- `groupby()`
- Column selection.
- `mean()`\.

## 11\. Merging DataFrames

Merging combines information from multiple DataFrames using a common column.

Suppose we have\:

**DataFrame 1 - Students**

| ID | Name |
|--------|--------|
| 1 | Ali |
| 2 | Sara |
| 3 | Ahmed |

**DataFrame 2 - Marks**

| ID | Marks |
|--------|--------|
| 1 | 85 |
| 2 | 92 |
| 3 | 67 |

We want to combine them.

```python
students = pd.DataFrame({
    "ID": [1, 2, 3],
    "Name": ["Ali", "Sara", "Ahmed"]
})

marks = pd.DataFrame({
    "ID": [1, 2, 3],
    "Marks": [85, 92, 67]
})

result = pd.merge(students, marks, on="ID")

print(result)
```

Output\:

```text
   ID   Name  Marks
0   1    Ali     85
1   2   Sara     92
2   3  Ahmed     67
```

### Understanding `on`

```python
pd.merge(students, marks, on="ID")
```

`on="ID"` tells Pandas that ID is the common column used to match records.

### Types of joins

| Join | Meaning |
|--------|--------|
| Inner | Only matching records |
| Left | All left records, matching right records |
| Right | All right records, matching left records |
| Outer | All records from both |

Example\:

```python
pd.merge(students, marks, on="ID", how="inner")
```

```python
pd.merge(students, marks, on="ID", how="left")
```

```python
pd.merge(students, marks, on="ID", how="outer")
```

For your workbook, the important point is that merging the variety-to-region mapping should not cause any wine rows to disappear.

If you want to preserve every row from the original wine DataFrame\:

```python
result = pd.merge(df, regions, on="variety", how="left")
```

### Lab 08 practice workbook checklist

fileciteturn0file1L146-L176

Your actual exercise is section 5\:

- 5.1 Getting to know a table.
- 5.2 Filtering and new columns.
- 5.3 Cleaning and joining.

Master these functions\:

```python
pd.read_csv()
pd.DataFrame()
df.head()
df.tail()
df.info()
df.describe()
df.shape
df.columns
df["column"]
df.loc[]
df.iloc[]
df.isnull()
df.isnull().sum()
df.dropna()
df.fillna()
df.groupby()
df.mean()
df.value_counts()
pd.merge()
df.copy()
```

---

# LAB 09 - Data Visualization
[![matplotlib - learn-pip-trends](https://images.openai.com/static-rsc-4/VA8EvKkwAP_q2Mnm67DyLVJowead2KjWPr91kxm1lbfOXMhlZK5Ju5N-u4k0eiJqDfSKdVuG4Nzf7WQLAMCZ5wk8jHapTFdU_ruzq6zsmg2ASNVq1uGFdhU7i6-Pg6v3TH9PHT4Z_7HX9veK9QhHwkd_8cpMZ9Oq_sE1cpjCMZ8Jn2OawUCtYCudzRo3CO-T?purpose=fullsize)](https://learn.piptrends.com/getting-started/package-articles/matplotlib/)

[![Master Data Visualization with Python Bar Chart: Tips, Examples, and Techniques #4 | by Mustafa Celik | Medium](https://images.openai.com/static-rsc-4/T3kMpaaG-AbGC9W0C3Rs2XjzR8CrDR7SXSmZCFTPV5Dzu2MhSKRGW3vqdIem_oA9NQok9UI3cpT-Iz7DYlo0r6L65AExLSd96RiG4JT3RLLYaEmOPApKgtKpD8cXF4Yrx5c-dV3xPvafZsu8mafLrQwI5t4V_DCqPtl-LqN1kRowntqnP3qPlc6wT67jTbk_?purpose=fullsize)](https://celikmustafa89.medium.com/master-data-visualization-with-python-bar-chart-tips-examples-and-techniques-4-d43c207751f7)

[![matplotlib vs seaborn：データ可視化ライブラリ徹底比較！ | アマチュア無線局JS2IIU](https://images.openai.com/static-rsc-4/i-urCoYMlO3LZ0fXpv3lQ9mkrziLWA6XN6jRJ0DnEB5HLgsHV5--HznlRZh2UOW8TlcSpDHmJJgvdlYXtoQOOCYmho1L0enIgPxBhwKi96TQpIm4BdyCzf_u20JotP4Xr8A_WKxRU7aFIVvy6SxyvC9P0V5rv5ZthuP-dGQ5bsXDUOdVm7ZtyD2-8e3yVjJB?purpose=fullsize)](https://js2iiu.com/2024/12/28/matplotlib-vs-seaborn/)

[![Mastering Matplotlib: A Guide to Bar Charts, Histograms, Scatter Plots, and Pie Charts - DEV Community](https://images.openai.com/static-rsc-4/LBMHyupYZBQi9yFnAOgDbQ630adGlfwQVi9_peF1tiLs33j5sDgjlgO_0e6H5PzkZ-ULGCAeBOU2Am8Buf5LDANEj3P214i2trPyxuqSTvPZakXkx0lGKzMs5ZxtRDKV1Yjy557R0uaeM1ugliNotWxXgGVs1kTSXOMLPqXjo9a5896pjtDl0bhsj-OvdQ2m?purpose=fullsize)](https://dev.to/lohith0512/mastering-matplotlib-a-guide-to-bar-charts-histograms-scatter-plots-and-pie-charts-mgb)

[![Matplotlib Introduction](https://images.openai.com/static-rsc-4/kD-8WGDJZ6s9cgDDQZeA83KEFRCY2iJYyBTPfKxgTyP5g84NQOAxHZhEQcjXhuXH755LGz5xwamsOUe6EneOiyMh7wLgWElCUG5uFBbqXqqFxSxGE3tcTqRigYRJApeXFhUNKHzysXvgMhOFuuqAEcNMyHg1fJkqkyT57_CmTLOdP-XBHB8eL3HuKSJpbQBP?purpose=fullsize)](https://www.tutorialspoint.com/matplotlib/matplotlib_introduction.htm)

[![How To Create Charts With Matplotlib | by Praise James | Medium](https://images.openai.com/static-rsc-4/NfpeTzWmLJTleVBiQ8L-cLx7Xbu8lScoksC6ZYCDFYdlEpECmvTdeSht5KOukbWrrcPGjeT7-dnCZaOioiGSttSaO5h3qkSHmIRZkkl1-smk68FoqJlvQAy9g7wQozP7aBXRy7LfbOq2KqRjWy6dL7Yel3fw6S0zMKVV9DDtKFLAwFz_W9RyLMQ79E8Oe7dn?purpose=fullsize)](https://medium.com/%40techwithpraisejames/creating-charts-with-matplotlib-a-beginners-guide-2ba88c18a41e)

[![How To Properly Generate Professional-Looking Scatter Plots in Python – Fusion of Engineering, Control, Coding, Machine Learning, and Science](https://images.openai.com/static-rsc-4/-54IVqf00E-vSc3c7TMmNoL2q3KOMtX84FIIU7n7WzDkQwDPGf7M8qD40J6qwAsjtFvDfQdO_3yVEDxArhjJKcxkgZx7ilySeQ5GMg8YGXdaEHOMI2U13d-ctghLsqeH55rlDvOro-UQIhIlXmppDYCpgnfEO7HTJ5wx8wydPxrcNfHynLTexI7Usw7hgXd3?purpose=fullsize)](https://aleksandarhaber.com/how-to-properly-generate-professional-scatter-plots-in-python/)

[![Data Visualization in Python: Overview, Libraries & Graphs | Simplilearn](https://images.openai.com/static-rsc-4/ILi8CHWSD1_vZPMbxILQw7DBCgWoDUDyxHlAIjCBFNGgFZIBkdpDhbeZ7KT2Dy8kkfYLznADH_lCZ7L9xXatIkyr6MNQX490Rj4ILaUGwJW85nAo3YHaJzUgn6n7MAP4hrLuIZ8ciWk4ntL2b5XitHn83TsfLzuJhu8g1x0kpn9XhCxKjdAtYGOGWWK9EQtx?purpose=fullsize)](https://www.simplilearn.com/tutorials/python-tutorial/data-visualization-in-python)

## 1\. What is Data Visualization?

Data visualization means representing data graphically.

Instead of looking at hundreds of numerical values, we create charts to understand patterns.

For example, imagine you have the following marks\:

```python
marks = [40, 50, 60, 70, 80, 90]
```

A chart can help us understand\:

- How values change.
- Which category has the highest value.
- Whether two variables are related.
- How values are distributed.

There are two libraries in your syllabus\:

1. Matplotlib
2. Seaborn

## 2\. Matplotlib

Matplotlib is a Python library used to create charts and graphs.

Import it\:

```python
import matplotlib.pyplot as plt
```

`plt` is the conventional alias.

The most important chart functions in your syllabus are\:

- `plt.plot()`
- `plt.bar()`
- `plt.scatter()`
- `plt.hist()`

Let's understand each.

## 3\. Line plot

A line plot shows how values change across a sequence, usually time.

Example\:

```python
import matplotlib.pyplot as plt

months = [1, 2, 3, 4, 5]
sales = [100, 150, 120, 200, 250]

plt.plot(months, sales)

plt.title("Monthly Sales")
plt.xlabel("Month")
plt.ylabel("Sales")

plt.show()
```

[![2.6 데이터 가시화 개념과 방법 이해 - 챗지피티를 이용한 데이터 분석](https://images.openai.com/static-rsc-4/Pc2lcSNr0_AiIH8-bC3CO5e0Gpvha1f-ocXa1fyfsi8FWR9V78ddzB2jHDVQ51Y_vLMPHaZ5q07qkxbokUyQQb9LAJ94Q9ZXZ93UbKhWUp3Br2BhjsZ1FJ-2Q1rASu9we6g-w-7m8RgSj8TshkKQRULKf8OvvfUmXfHwVfXirDzja5piboS19AjUa4-WRJPD?purpose=fullsize)](https://wikidocs.net/259516)

### Parameters

```python
plt.plot(x, y)
```

- `x`\: Values on the horizontal axis.
- `y`\: Values on the vertical axis.

Additional options\:

```python
plt.plot(
    months,
    sales,
    color="blue",
    marker="o",
    linestyle="--",
    label="Sales"
)
```

| Parameter | Purpose |
|--------|--------|
| `color` | Line color |
| `marker` | Marker for each data point |
| `linestyle` | Line appearance |
| `label` | Name used in legend |

A line plot is appropriate when you want to show trends or continuous changes.

## 4\. Bar chart

A bar chart compares values across different categories.

Example\:

```python
students = ["Ali", "Sara", "Ahmed", "Zoya"]
marks = [85, 92, 67, 78]

plt.bar(students, marks)

plt.title("Student Marks")
plt.xlabel("Students")
plt.ylabel("Marks")

plt.show()
```

[![How To Annotate Bars in Barplot with Matplotlib in Python? - GeeksforGeeks](https://images.openai.com/static-rsc-4/NCF_HeHxmRZRP6qRdWZp_bfMY0_IsQrCKmOwq9NJdWUBaHQyrfrnKYVkSfwTIMd8iByKHhbSta_G2aXLF1UOKIaSUU5_a7rWWFIwvd-6y2u1VBXnPqLzvnq9A43le-JT0Z6g8OcDxAw0u-6gHAAefCxgAKh7e2fcysIfgl0EWrSy6PEwNHGhx6QAabo_dCUe?purpose=fullsize)](https://www.geeksforgeeks.org/python/how-to-annotate-bars-in-barplot-with-matplotlib-in-python/)

Syntax\:

```python
plt.bar(x, height)
```

- `x`\: Categories.
- `height`\: Values associated with categories.

### Horizontal bar chart

```python
plt.barh(students, marks)
```

This displays horizontal bars.

### When to use a bar chart?

When comparing categories.

Examples\:

- Average marks per class.
- Sales per product.
- Number of students per department.

## 5\. Scatter plot

A scatter plot shows the relationship between two numerical variables.

Example\:

```python
hours = [1, 2, 3, 4, 5]
marks = [40, 50, 60, 75, 90]

plt.scatter(hours, marks)

plt.title("Study Hours vs Marks")
plt.xlabel("Study Hours")
plt.ylabel("Marks")

plt.show()
```

[![Data Analysis Lecture 8: Learn How to Analyse Your Data with Matplotlib | by YogiCode | Coding Nexus | Medium](https://images.openai.com/static-rsc-4/hVqeFmkIt0EzQie7W-A1RA9gSRg2nx8BFAnUsX3b67T8vK8vSM40KbwBiN_Ll83qjs1O7zlST7qVxff2apFK47UGfOPC4jvw16KHgAzhr0Dvlmnuw3P7odSnQ7OdBzDF4FEAzn7pto6ZbkjuodbwG0ChZcj2nJC2lHUaMlnhUFjTiB2gi8ufVj9--bbYzh4C?purpose=fullsize)](https://medium.com/coding-nexus/data-analysis-lecture-8-learn-how-to-analyse-your-data-with-matplotlib-4005175f1e90)

Each dot represents one observation.

For example\:

- X-axis = study hours.
- Y-axis = marks.

### Important: Correlation patterns

A scatter plot can show\:

[![Statistics in Biology: Types, Methods & Examples | StudySmarter](https://images.openai.com/static-rsc-4/i2yltJ8FrezSQwsr5SMvLvh7upIxt1-BV_sQwMcIKHw_mMlDLMf3qmZCRyzWdjRMC7LmNwlMuFEzc1ASwj66AfCH6eor3-xN2XNTRXKXLWYC9_FmnGSisgHpsmhh61wzzlPwx4cG7Whvv5uxGb7wgt5U7ey69Cy7kkx18xFyPDZ-g4lbWQUPuaGVYYSRqtLm?purpose=fullsize)](https://www.studysmarter.co.uk/explanations/biology/biology-experiments/statistical-analysis-in-biology/)

**Positive correlation**

As X increases, Y generally increases.

[![Data Handling - Definition, Steps, Graphical Representation, Examples](https://images.openai.com/static-rsc-4/iTtmflLqipsWRPmJVKhjpswLjDVVgcepzOSkhkM5xU-pFqDBZkcI9JN_3nHbNShHgRPBPl6aWINtm_UUvsQC2WIRY7cF6VUfRufmIq44oKo119Pe8wdjcUYVDC22_ESB_nBS1N0dkgFv7xJQmPXrY_AUls_LKwx06uOrxv01sb3gh1jxVoYLyGYSvq56Iahx?purpose=fullsize)](https://www.cuemath.com/data/data-handling/)

**Negative correlation**

As X increases, Y generally decreases.

[![How to interpret scatterplots 📉 | sebhastian](https://images.openai.com/static-rsc-4/WvY6o7CqhQ50gcR9luLBlb99s9Z0gvOsvo5_OokUFKqgPLx8nNoAgzhNXhNRQepfL0umDG6fVFNWCBieNqdSRyR97PXojX6uqvABSkJaIjZ29VmshbAs7pIXOBhbEkR0xfOrw5zI5phdRCSzW2LiYA7yNlaL21NCJxxXty3h9bArX3_uAj-Ca6j-emHZ8zPf?purpose=fullsize)](https://sebhastian.com/interpret-scatterplots/)

**No clear correlation**

No obvious linear pattern.

[![Data Visualization Guide: Histograms, Box Plots & Scatter Plots for Exploratory Analysis - Interactive | Michael Brenndoerfer | Michael Brenndoerfer](https://images.openai.com/static-rsc-4/FyFHimCE5tycQ8xZ2tpfQrV6uazdwZzZZcZEhAvjTzVi6k_GF8GvyTAL6-HfT3IGi75gN93CCxgimaNvzKhUKwGGQACDOq1nXZ3MaoqPznLaBGdhubQBXFxXkabt-Yx34CPfvtGKtfXFxFlCFAhTcu7sXZKAiFWIRyn5tEhNO1mxNsm1E78LqmWrqvZ2GKGo?purpose=fullsize)](https://mbrenndoerfer.com/writing/data-visualization-histograms-boxplots-scatterplots)

**Nonlinear relationship**

A curved pattern may appear.

### Scatter plot with categories

Your workbook asks for a scatter plot of\:

- Alcohol.
- Color intensity.
- Wine variety.

```python
for variety in df["variety"].unique():

    subset = df[df["variety"] == variety]

    plt.scatter(
        subset["alcohol"],
        subset["color_intensity"],
        label=variety
    )

plt.title("Alcohol vs Color Intensity")
plt.xlabel("Alcohol")
plt.ylabel("Color Intensity")
plt.legend()

plt.show()
```

Why use a loop?

Because we want a separate group of points for each wine variety.

`unique()` returns the different categories.

`subset` selects rows belonging to the current category.

`label` assigns a name to each group.

`legend()` displays those names.

## 6\. Histogram

A histogram shows the distribution of numerical data.

Example\:

```python
marks = [40, 45, 50, 55, 60, 65, 70, 75, 80, 85, 90]

plt.hist(marks, bins=5)

plt.title("Distribution of Marks")
plt.xlabel("Marks")
plt.ylabel("Frequency")

plt.show()
```

[![Python — Matplotlib (DATA VISUALIZATION) | by Shovit Kafle | Medium](https://images.openai.com/static-rsc-4/cYabiTLGtulDvqUzOaNFTAQhKZ0UWTu4f20H6U6P9CK9t0kpdRQYalv5-b2Bii4Ekv3bQOqW3i6RDiI9fkf7On2h5_UoaIN4oCuOLc5BxLnZ4lhcRs5yKUADZmcwUNzX9CMvSUfgpTGpgaIx0sHhfIDMLArgR9HAw6ufVCv9bTrmyfOrm8s5SGI5mFwiD8d0?purpose=fullsize)](https://medium.com/%40shovitkafle/python-matplotlib-data-visualization-97129dcf83d2)

### What are bins?

Bins are intervals into which numerical values are divided.

Suppose\:

```python
plt.hist(marks, bins=5)
```

Matplotlib divides the data range into five intervals.

The height of each bar represents the number of observations falling within that interval.

### Histogram vs bar chart

This distinction is important.

| Histogram | Bar chart |
|--------|--------|
| Numerical continuous data | Categories |
| Shows distribution | Compares categories |
| Bars generally touch | Bars generally have gaps |
| X-axis represents intervals | X-axis represents categories |

For example\:

- Histogram: distribution of student marks.
- Bar chart: marks of individual students.

## 7\. Titles, labels and legends

Your instructor explicitly states that every chart must have\:

- A title.
- Both axis labels.
- A legend when there is more than one series.
- `savefig()` before `show()`\.

fileciteturn0file1L178-L193

Let's understand each.

### A. Title

```python
plt.title("Student Performance")
```

### B. X-axis label

```python
plt.xlabel("Study Hours")
```

### C. Y-axis label

```python
plt.ylabel("Marks")
```

### D. Legend

```python
plt.plot(x, y1, label="Class A")
plt.plot(x, y2, label="Class B")

plt.legend()
```

A legend explains what each plotted series represents.

### E. Grid

```python
plt.grid(True)
```

Makes the chart easier to read.

### F. Saving charts

```python
plt.savefig("chart.png")
plt.show()
```

Remember the order: save first, show afterwards.

## 8\. Adding a mean line to a histogram

Your practice workbook asks\:

> Histogram of alcohol, 20 bins, with a dashed line at the mean.

Solution\:

```python
mean_value = df["alcohol"].mean()

plt.hist(df["alcohol"], bins=20, label="Alcohol")

plt.axvline(
    mean_value,
    color="red",
    linestyle="--",
    label="Mean"
)

plt.title("Alcohol Distribution")
plt.xlabel("Alcohol")
plt.ylabel("Frequency")

plt.legend()
plt.savefig("histogram.png")
plt.show()
```

Understand\:

```python
plt.axvline()
```

Draws a vertical line.

```python
plt.axvline(mean_value)
```

Places the line at the mean value.

```python
linestyle="--"
```

Makes it dashed.

Similarly\:

```python
plt.axhline()
```

Draws a horizontal line.

## 9\. Multiple plots using `plt.subplots()`

(Important workbook task)

Miss asks you to display four charts in one 2 × 2 figure.

This means\:

- Two rows.
- Two columns.
- Four subplots.

Example\:

```python
fig, ax = plt.subplots(2, 2)

ax[0, 0].hist(df["alcohol"], bins=20)
ax[0, 0].set_title("Alcohol Histogram")

ax[0, 1].bar(
    ["A", "B", "C"],
    [10, 20, 30]
)
ax[0, 1].set_title("Bar Chart")

ax[1, 0].scatter(
    df["alcohol"],
    df["color_intensity"]
)
ax[1, 0].set_title("Scatter Plot")

ax[1, 1].boxplot(df["proline"])
ax[1, 1].set_title("Boxplot")

plt.tight_layout()
plt.savefig("four_charts.png")
plt.show()
```

Visualize the arrangement\:

**Histogram**

**Bar chart**

**Scatter plot**

**Boxplot**

Conceptual 2 × 2 subplot layout

### Understanding the returned variables

```python
fig, ax = plt.subplots(2, 2)
```

- `fig` represents the entire figure.
- `ax` contains the individual subplot axes.

Their positions\:

| Position | Meaning |
|--------|--------|
| `ax[0, 0]` | Top-left |
| `ax[0, 1]` | Top-right |
| `ax[1, 0]` | Bottom-left |
| `ax[1, 1]` | Bottom-right |

Notice the difference between\:

```python
plt.title()
```

and\:

```python
ax[0, 0].set_title()
```

When using `plt.subplots()`, you generally configure each individual chart through its corresponding `ax` object.

Similarly\:

```python
ax[0, 0].set_xlabel("Alcohol")
ax[0, 0].set_ylabel("Frequency")
```

## 10\. Seaborn

Seaborn is another Python visualization library.

It is built on top of Matplotlib and provides convenient statistical visualizations.

Import\:

```python
import seaborn as sns
```

### A. Basic Seaborn plot

```python
sns.scatterplot(
    data=df,
    x="alcohol",
    y="color_intensity",
    hue="variety"
)

plt.show()
```

Understand\:

- `data=df`\: DataFrame containing the data.
- `x`\: Column for horizontal axis.
- `y`\: Column for vertical axis.
- `hue`\: Column used to distinguish categories by color.

### B. Seaborn heatmap

(Must prepare)

A heatmap represents numerical values using different colors.

It is particularly useful for visualizing correlations.

First, calculate the correlation matrix\:

```python
corr = df.corr(numeric_only=True)
```

Then\:

```python
sns.heatmap(
    corr,
    annot=True
)

plt.title("Correlation Heatmap")
plt.show()
```

### Understanding each parameter

```python
df.corr(numeric_only=True)
```

Calculates pairwise correlations between numerical columns.

`numeric_only=True` ensures that non-numerical columns are excluded.

```python
annot=True
```

Displays the numerical correlation values inside the heatmap cells.

[![seabornでヒートマップを表示してみる - こけこっこー](https://images.openai.com/static-rsc-4/2maX-t9-KzMoC64O07PvTSlS5lS9-RB3vB-lVUWGh890IpzoDfv7G9-tTGbGirkUUmB-bzI-lakAJcgusbunucHYxiLmKsrKQo5-DFKXlZoWhzJCvoPVWP6wGw2MmekET-gnqMDGtq1bCjCSXRJ2HyV2_QvdPtU27vfpzNR7srErzMsu3946IAmLF8f9bDSO?purpose=fullsize)](https://monisoi.hatenablog.com/entry/2017/10/23/232437)

### Understanding correlation values

Correlation measures the strength and direction of a linear relationship.

Its value ranges from -1 to +1.

| Correlation | Interpretation |
|--------|--------|
| \+1 | Perfect positive correlation |
| \+0.8 | Strong positive correlation |
| \+0.5 | Moderate positive correlation |
| 0 | No linear correlation |
| \-0.5 | Moderate negative correlation |
| \-0.8 | Strong negative correlation |
| \-1 | Perfect negative correlation |

Example\:

If alcohol and another variable have a correlation of 0.8, they have a strong positive linear relationship.

**Important\:** Correlation does not prove causation.

### Finding strongest positive and negative pairs

You can inspect the correlation matrix\:

```python
corr = df.corr(numeric_only=True)

print(corr)
```

For the diagonal, every variable has correlation 1 with itself. Ignore those self-correlations when identifying the strongest pair.

### Lab 09 practice workbook checklist

fileciteturn0file1L178-L193

You must be able to create\:

1. Histogram of alcohol with 20 bins and a mean line.
2. Bar chart of mean proline per variety.
3. Scatter plot of alcohol against color intensity, colored by variety.
4. Four charts in one 2 × 2 figure.
5. Seaborn correlation heatmap.

---

# LAB 10 - Machine Learning: Simple Linear Regression
[![線性回歸(Linear Regression) - Tommy Huang - Medium](https://images.openai.com/static-rsc-4/f7H-uuB0Mp0-8l1p8uqjgdbWTiTZ91MUpOwzmPxKUnPMwkhKB8d3Jh7DqObmON65taoDvRRhs-rGRIxth0MEidfoIQ8EqP15BOro6LS3Il3gUN_wEYZQpsIOh9OeKDJ-CJNUGnQes2bl9m2HbbvZQrPevSajqwzU_hSKTnqcUN9Le4ppwS0MVP-TY2Jsqe0d?purpose=fullsize)](https://chih-sheng-huang821.medium.com/%E7%B7%9A%E6%80%A7%E5%9B%9E%E6%AD%B8-linear-regression-3a271a7453e)

This is one of the most important parts of your final.

We will understand both the concept and the complete implementation.

## 1\. What is Machine Learning?

Machine Learning is a branch of Artificial Intelligence in which computers learn patterns from data and use those patterns to make predictions or decisions.

For example\:

Imagine you have data about students\:

| Study Hours | Marks |
|--------|--------|
| 1 | 40 |
| 2 | 50 |
| 3 | 60 |
| 4 | 70 |
| 5 | 80 |

You want to predict the marks of a student who studies for 6 hours.

Instead of manually deciding the answer, we train a model using the existing data.

The model learns the relationship between study hours and marks.

This is Machine Learning.

## 2\. Supervised vs Unsupervised Learning

Your syllabus covers both.

| Supervised Learning | Unsupervised Learning |
|--------|--------|
| Uses labeled data | Uses unlabeled data |
| Correct output is known during training | Correct output is not provided |
| Learns to predict outputs | Finds patterns or groups |
| Example: Linear Regression | Example: K-Means |

### Supervised Learning example

| Study Hours (X) | Marks (Y) |
|--------|--------|
| 1 | 40 |
| 2 | 50 |
| 3 | 60 |
| 4 | 70 |

The model sees both X and Y.

It learns how X relates to Y.

### Unsupervised Learning example

Imagine you have customer information but no customer categories.

The algorithm groups customers based on similarities.

It discovers the groups itself.

## 3\. What is Linear Regression?

Linear Regression is a supervised Machine Learning algorithm used to predict a continuous numerical value.

Examples\:

- Predicting house prices.
- Predicting salaries.
- Predicting marks.
- Predicting sales.

It attempts to find a straight line that best represents the relationship between input and output.

The equation is\:

$$
\boxed{y=mx+c}
$$

Where\:

| Symbol | Meaning |
|--------|--------|
| $y$ | Predicted output |
| $x$ | Input feature |
| $m$ | Slope |
| $c$ | Intercept |

### Understanding slope

Slope tells us how much the predicted output changes when X increases by one unit.

For example\:

$$
y=10x+20
$$

Here\:

- Slope = 10.
- Intercept = 20.

If\:

$$
x=3
$$

Then\:

$$
y=10(3)+20=50
$$

If X increases by one, predicted Y increases by 10.

### Understanding intercept

The intercept is the predicted value of Y when X equals zero.

In\:

$$
y=10x+20
$$

When $x=0$\:

$$
y=20
$$

## 4\. What is a feature and target?

This is extremely important.

Suppose\:

| Study Hours | Marks |
|--------|--------|
| 1 | 40 |
| 2 | 50 |
| 3 | 60 |

You want to predict marks using study hours.

- Feature (X): Study Hours.
- Target (Y): Marks.

**Feature\:** Input variable used by the model to make predictions.

**Target\:** Output variable the model is trying to predict.

In your workbook, Miss uses the Diabetes dataset.

```python
from sklearn.datasets import load_diabetes

df = load_diabetes(as_frame=True).frame
```

The target column represents disease progression after a year.

The workbook asks you to identify the strongest predictor and use it as the single feature. The answer is `bmi`\. fileciteturn0file1L196-L213

## 5\. Understanding the Machine Learning workflow

**1\. Load dataset**

Obtain the data

**2\. Select features and target**

Separate X and y

**3\. Train-test split**

Separate training and testing data

**4\. Train model**

model.fit()

**5\. Make predictions**

model.predict()

**6\. Evaluate model**

R², MAE, RMSE

Let's understand every step.

## 6\. Loading a dataset

Your workbook uses\:

```python
from sklearn.datasets import load_diabetes

df = load_diabetes(as_frame=True).frame
```

`load_diabetes()` loads a built-in dataset from Scikit-learn.

`as_frame=True` asks Scikit-learn to return the dataset in a Pandas-friendly format.

`.frame` retrieves the combined DataFrame, including the target.

Now explore\:

```python
print(df.shape)
print(df.head())
print(df.describe())
print(df.isnull().sum())
```

This is the same exploration process you learned in Pandas.

## 7\. Finding correlation with the target

Miss asks you to calculate the correlation of every column with `target`\.

```python
correlation = df.corr(numeric_only=True)["target"]

print(correlation)
```

This calculates the correlation of every numerical column against the target.

To sort\:

```python
print(correlation.sort_values(ascending=False))
```

To find the strongest positive predictor, excluding the target itself\:

```python
correlation = correlation.drop("target")

strongest = correlation.abs().idxmax()

print(strongest)
```

Why `.abs()`?

Because a correlation of -0.9 is just as strong as a correlation of +0.9, although the relationship has the opposite direction.

The workbook identifies `bmi` as the strongest predictor, with correlation approximately 0.5865.

## 8\. Selecting X and y

Now\:

```python
X = df[["bmi"]]
y = df["target"]
```

Understand the double brackets.

```python
df["bmi"]
```

Returns a Series with shape\:

```text
(442,)
```

But\:

```python
df[["bmi"]]
```

Returns a DataFrame with shape\:

```text
(442, 1)
```

Scikit-learn expects the feature matrix X to be two-dimensional.

This is one of the explicit traps in your practice workbook.

| Variable | Shape | Meaning |
|--------|--------|--------|
| `X` | `(442, 1)` | 442 samples, 1 feature |
| `y` | `(442,)` | 442 target values |

**Remember\:**

- X = features, generally 2D.
- y = target, generally 1D for regression.

## 9\. Train-test split

We should not train and evaluate a model using exactly the same data.

Why?

Because we want to check whether the model can perform on data it has not seen before.

We divide the dataset into\:

- Training data.
- Testing data.

Your workbook uses an 80/20 split.

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42
)
```

### Understanding the parameters

| Parameter | Purpose |
|--------|--------|
| `X` | Input features |
| `y` | Target values |
| `test_size=0.2` | 20% testing data |
| `random_state=42` | Reproducible split |

What are the four returned variables?

| Variable | Contains |
|--------|--------|
| `X_train` | Training features |
| `X_test` | Testing features |
| `y_train` | Training targets |
| `y_test` | Testing targets |

Check\:

```python
print(X_train.shape)
print(X_test.shape)
print(y_train.shape)
print(y_test.shape)
```

The diabetes dataset has 442 rows.

With 80/20 splitting\:

- Training: 353 rows.
- Testing: 89 rows.

## 10\. Creating and training the model

Import\:

```python
from sklearn.linear_model import LinearRegression
```

Create the model\:

```python
model = LinearRegression()
```

Train it\:

```python
model.fit(X_train, y_train)
```

What does `fit()` do?

It trains the model using the training data.

It learns the best-fitting line by determining the slope and intercept.

**Important distinction\:**

```python
model = LinearRegression()
```

Creates the model.

```python
model.fit(X_train, y_train)
```

Trains the model.

## 11\. Getting slope and intercept

After training\:

```python
print(model.coef_)
print(model.intercept_)
```

For a simple linear regression\:

- `coef_` gives the slope.
- `intercept_` gives the intercept.

Your workbook's expected values are approximately\:

```text
Slope: 998.58
Intercept: 152.00
```

Therefore, the equation is\:

$$
\boxed{y=998.58x+152.00}
$$

This is the model's learned equation.

## 12\. Making predictions

Now we use the trained model on unseen test data.

```python
y_pred = model.predict(X_test)
```

What happens?

The model takes every input value in `X_test` and predicts its corresponding target.

Example\:

```python
print(y_pred)
```

The result is an array of predicted numerical values.

Compare\:

- `y_test`\: Actual values.
- `y_pred`\: Predicted values.

This distinction is essential when evaluating a model.

## 13\. Evaluating the model

(Extremely important)

Your instructor expects you to understand three evaluation metrics\:

1. R² Score
2. MAE
3. RMSE

Import\:

```python
from sklearn.metrics import (
    r2_score,
    mean_absolute_error,
    mean_squared_error
)
```

### A. R² Score

R² stands for the coefficient of determination.

It tells us how well the model explains the variation in the target variable.

```python
r2 = r2_score(y_test, y_pred)

print(r2)
```

General interpretation\:

| R² | Interpretation |
|--------|--------|
| 1.0 | Perfect predictions |
| 0.8 | Strong fit |
| 0.5 | Moderate explanatory power |
| 0.0 | No improvement over predicting the test mean in the standard evaluation |
| Negative | Worse than predicting the test mean |

The diabetes exercise gives approximately\:

```text
R² = 0.2334
```

This is a relatively weak model.

It means the model explains approximately 23.34% of the variation in the test targets.

**Important\:** R² does not mean that the model is 23.34% accurate.

### B. MAE - Mean Absolute Error

MAE measures the average absolute difference between actual and predicted values.

Formula\:

$$
MAE=\frac{1}{n}\sum_{i=1}^{n}|y_i-\hat y_i|
$$

In simple words\:

How far are predictions from actual values on average, ignoring the direction of the error?

Code\:

```python
mae = mean_absolute_error(y_test, y_pred)

print(mae)
```

Expected workbook result\:

```text
MAE = 52.26
```

### C. RMSE - Root Mean Squared Error

RMSE is the square root of the mean squared errors.

Formula\:

$$
RMSE=\sqrt{\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2}
$$

Code\:

```python
mse = mean_squared_error(y_test, y_pred)

rmse = np.sqrt(mse)

print(rmse)
```

Expected workbook result\:

```text
RMSE = 63.73
```

### MAE vs RMSE

| MAE | RMSE |
|--------|--------|
| Average absolute error | Square root of average squared error |
| Less sensitive to large errors | More sensitive to large errors |
| Easy to interpret | Penalizes larger errors more |

For both metrics\:

**Lower is generally better**, provided you are evaluating the same target and comparable data.

### Complete evaluation

```python
r2 = r2_score(y_test, y_pred)
mae = mean_absolute_error(y_test, y_pred)
rmse = np.sqrt(mean_squared_error(y_test, y_pred))

print("R2:", r2)
print("MAE:", mae)
print("RMSE:", rmse)
```

## 14\. Visualizing Linear Regression

Your workbook asks you to draw the test points and the fitted line.

```python
plt.scatter(X_test, y_test, label="Actual")

plt.plot(
    X_test,
    y_pred,
    color="red",
    label="Predicted"
)

plt.title("Linear Regression")
plt.xlabel("BMI")
plt.ylabel("Target")

plt.legend()
plt.show()
```

One important improvement: `X_test` is randomly ordered, so connecting predictions in that order can create a zigzag line.

For a properly displayed fitted line, sort the X values first\:

```python
order = np.argsort(X_test["bmi"].values)

plt.scatter(X_test["bmi"], y_test, label="Actual")

plt.plot(
    X_test["bmi"].values[order],
    y_pred[order],
    color="red",
    label="Regression Line"
)

plt.title("Linear Regression")
plt.xlabel("BMI")
plt.ylabel("Target")

plt.legend()
plt.show()
```

The scatter plot shows actual observations, while the line represents model predictions.

## 15\. Understanding the two traps in the workbook

### Trap 1: Training and testing on the same data

Miss asks you to intentionally make this mistake\:

```python
model.fit(X_test, y_test)

pred = model.predict(X_test)

print(r2_score(y_test, pred))
```

Why is this wrong?

Because the model is being trained and evaluated on the same observations.

It is not a proper test of generalization to unseen data.

Correct approach\:

```python
model.fit(X_train, y_train)

pred = model.predict(X_test)

print(r2_score(y_test, pred))
```

### Trap 2: Using a Series instead of a DataFrame

Incorrect\:

```python
X = df["bmi"]
```

Correct\:

```python
X = df[["bmi"]]
```

Why?

Scikit-learn expects a two-dimensional feature matrix.

A Series is one-dimensional, whereas a DataFrame containing one column is two-dimensional.

## 16\. Different random states

Miss also asks you to split five times with five different random states.

Example\:

```python
for state in [0, 1, 2, 3, 4]:

    X_train, X_test, y_train, y_test = train_test_split(
        X,
        y,
        test_size=0.2,
        random_state=state
    )

    model = LinearRegression()

    model.fit(X_train, y_train)

    pred = model.predict(X_test)

    print(r2_score(y_test, pred))
```

Why do scores change?

Because each random state can produce a different training and testing split.

The model learns from different training observations and is evaluated on different test observations.

This demonstrates that model performance can depend on the particular data split.

### Lab 10 practice workbook checklist

fileciteturn0file1L196-L218

You must master\:

- Dataset loading and exploration.
- Correlation.
- Feature and target selection.
- `train_test_split()`\.
- `LinearRegression()`\.
- `fit()`\.
- `coef_` and `intercept_`\.
- `predict()`\.
- R², MAE and RMSE.
- Regression visualization.
- Data leakage / incorrect evaluation.
- Series vs DataFrame.

---

# LAB 11 - Machine Learning: K-Means Clustering
[![K-Means Clustering : What I Learned In Unsupervised Learning | by Aniket | Feb, 2026 | Medium](https://images.openai.com/static-rsc-4/gaKNHB4AJKQwRRRsYjKYC7xpHjQp7OrZovBoGw8keyH2_exb9XZ2I72wlj2VwiweP4skEwv2RVotNszD4c7IkXIe-zwJtJ0-tg8ScFJQWtMbW6Qk0lVPFXoOMS8_hm4ilI5sARqkQQZ4XpyFWxMu3PoLjOSbH2yrpYxeDA_ZS_kg9GbOKdAF_6xowNYFxMZ6?purpose=fullsize)](https://medium.com/%40aniani2521/k-means-clustering-what-i-learned-in-unsupervised-learning-e83bfc3ce4bf)

This is the second Machine Learning topic in your syllabus.

Linear Regression predicts a numerical value.

K-Means does something different: it discovers groups in data.

Let's understand it properly.

## 1\. What is Clustering?

Clustering means grouping similar data points together.

Imagine you have 10 customers with different\:

- Annual spending.
- Number of purchases.

You don't know which customer belongs to which category.

You want the computer to discover groups based on similarities.

For example\:

- Group 1: Low-spending customers.
- Group 2: Medium-spending customers.
- Group 3: High-spending customers.

This is clustering.

## 2\. What is K-Means?

K-Means is an unsupervised Machine Learning algorithm that divides data into K clusters.

Here, K represents the number of clusters.

For example\:

```python
K = 3
```

Means we want three clusters.

[![K Means explained – short, clear and quickly!](https://images.openai.com/static-rsc-4/xzRNhsW0uJ1ocXASsANnuuVnQ8mN_R2CA8_xxTH4Nc6bKbabTOWQTyGQpA_2Kc2F6T09fWYN-SpxWxiI57N4jvX4yOSrqr8s5I3YDqKfPSkiU2NRUyZtwwumb4qLK4tnDNr7WSWqXyfsOcqhNvtWg2803LBZIByBjndxIe5r2HyAnbof_Vp8VM5JZ82mNMhs?purpose=fullsize)](https://aigents.co/learn/K-Means)

The algorithm tries to group nearby data points together based on their distances from cluster centers.

### What is a centroid?

A centroid is the center of a cluster.

It represents the average position of the data points belonging to that cluster.

For example, if a cluster contains these points\:

```text
(2, 4)
(4, 6)
(6, 8)
```

Its centroid is\:

$$
\left(\frac{2+4+6}{3},\frac{4+6+8}{3}\right)
$$

$$
=(4,6)
$$

The centroid is the mean position of all the points in that cluster.

## 3\. How does K-Means work?

There are four main steps.

**Step 1 - Initialize centroids**

Select K initial cluster centers.

[![Clustering (Unsupervised ML) — Dataiku DSS 14 documentation](https://images.openai.com/static-rsc-4/wB-SxOntNPBwwgHeoGNYJuwmSMzBNQaTswSCY9fJ5utSUKCserFrBsIa-31P9Ge9YrqoWgfiiEj-PQcP8Z71wJzdXDGRINq8NR-nE4PSCugim1Xn_VzkTGFqu45aqRX_R2W9L_apMPzBQc9Y_NggUcRCL3zgyTeGYRYn6XaWzFRam33ayXFXwV802CFyQF0F?purpose=fullsize)](https://knowledge.dataiku.com/latest/courses/intro-to-ml/clustering/clustering-summary.html)

---

**Step 2 - Assign points**

Assign every data point to its nearest centroid.

[![Slide View : Computer Vision : Spring 2026](https://images.openai.com/static-rsc-4/KzJACZl9RjuOR2o8TjqJcZQeaCG5MaodJW38-CTJ1svY4K3g6fiJbePiHhREWY2Xp7Zpr_UG6zajTWF4zQPTb50iydrXVqi-UzwMKLSuDzuRZuLBLiuE5TuFwT5gOVd5A6OfmmcvrK4PEz3blrTteY1miS2JPvDEueriiaAF8iumM1rKwQ_IqsW0kp5LV2UF?purpose=fullsize)](https://16385.courses.cs.cmu.edu/spring2026/lecture/bow/slide_059)

---

**Step 3 - Update centroids**

Calculate the mean position of the points in each cluster.

[![PPT - Introduction to Clustering PowerPoint Presentation, free download - ID:1706352](https://images.openai.com/static-rsc-4/QNbmTERvUTUrHAk1OHmxiUtraj3ly0NfgQRVRBC3JzESUCr7ZZRR2swh63TRoh7JlhjiUKEx7GWPW4QHF4aNMnDDvBi0ykjr2jJX0dIuN9BnKMW5HtPNKwRClIgkmn8FfIppiaTHrl9dmvSz31sLm8oPBkjbIe2MsVCg9bHvwxhp264qLTh9pDCDWugsZr_Q?purpose=fullsize)](https://www.slideserve.com/zola/introduction-to-clustering-powerpoint-ppt-presentation)

---

**Step 4 - Repeat**

Repeat assignment and centroid updating until the clusters stabilize or the algorithm reaches its stopping condition.

[![K-means Clustering: Complete Guide with Algorithm, Implementation & Best Practices - Interactive | Michael Brenndoerfer | Michael Brenndoerfer](https://images.openai.com/static-rsc-4/h48-A-9XqyscwiNrhjm810RrZUpH0gTgNRRzZqAxLOtp4ySlqbaI-Bqx5bRMt-q4xAXy2xQ6xhnV0vddmrK1Olt_iPuALF4X6Mo5GtMMlfckSMcihftl53dP_M7aRkPFM4aS_UHtXdiUf0C-15y-nIc-64Sr80wmQoGduAxM-yXEbbsJjJ7L6Co5FNzT41Y7?purpose=fullsize)](https://mbrenndoerfer.com/writing/kmeans-clustering-complete-guide)

The main objective is to make points within the same cluster as close to their centroid as possible.

## 4\. Importing K-Means

```python
from sklearn.cluster import KMeans
```

Scikit-learn provides the implementation.

## 5\. Loading the Iris dataset

Your workbook uses the Iris dataset.

```python
from sklearn.datasets import load_iris

df = load_iris(as_frame=True).frame
```

The dataset contains measurements of iris flowers.

It includes\:

- Sepal length.
- Sepal width.
- Petal length.
- Petal width.
- Target species.

The target column contains the actual species classification.

However, remember something important\:

**K-Means is unsupervised, so we do not give the target column to the algorithm during clustering.**

The algorithm must discover groups using features alone.

## 6\. Selecting features

Your instructor specifically asks you to use two petal features\:

```python
X = df[[
    "petal length (cm)",
    "petal width (cm)"
]]
```

Why only two columns?

Because the exercise asks you to visualize the data using a two-dimensional scatter plot.

Each flower is represented by\:

- X-coordinate = petal length.
- Y-coordinate = petal width.

The resulting feature matrix has\:

```text
(150, 2)
```

150 observations and two features.

## 7\. Visualizing the original data

Before clustering, plot the features.

```python
plt.scatter(
    X["petal length (cm)"],
    X["petal width (cm)"]
)

plt.xlabel("Petal Length")
plt.ylabel("Petal Width")
plt.title("Iris Dataset")

plt.show()
```

Why do we do this?

To visually inspect whether the data appears to contain separate groups.

This can help us develop an idea of how many clusters might be appropriate.

However, visual appearance alone does not prove the best number of clusters.

## 8\. Training a K-Means model

Suppose we want three clusters.

```python
model = KMeans(
    n_clusters=3,
    random_state=42
)

model.fit(X)
```

Understand the parameters\:

| Parameter | Purpose |
|--------|--------|
| `n_clusters=3` | Number of clusters |
| `random_state=42` | Reproducible initialization |
| `fit(X)` | Train clustering algorithm |

Unlike Linear Regression, we don't provide `y` to `fit()`\.

Why?

Because K-Means is unsupervised.

It does not need known target labels.

## 9\. Getting cluster labels

After training\:

```python
labels = model.labels_

print(labels)
```

This gives every flower a cluster assignment.

For example\:

```text
[1 1 1 1 1 0 0 0 2 2 ...]
```

The numbers represent cluster IDs.

They do not represent actual species labels.

For example\:

- Cluster 0.
- Cluster 1.
- Cluster 2.

The algorithm has discovered these groups itself.

You can also use\:

```python
labels = model.predict(X)
```

For the training dataset, this returns its cluster assignments.

## 10\. Understanding cluster centers

```python
print(model.cluster_centers_)
```

This returns the coordinates of the centroids.

For three clusters and two features, the shape is\:

```text
(3, 2)
```

That means\:

- Three centroids.
- Two coordinates per centroid.

Each centroid contains the average feature values of its cluster.

## 11\. Understanding inertia

(Extremely important - Elbow Method)

Inertia measures how tightly the data points are grouped around their assigned centroids.

Mathematically\:

$$
Inertia=\sum_{i=1}^{n}
\left\|x_i-\mu_{c_i}\right\|^2
$$

Where\:

- $x_i$ \= a data point.
- $\mu_{c_i}$ \= centroid of its assigned cluster.
- $n$ \= number of observations.

In simple words\:

It calculates the total squared distance between every data point and its assigned centroid.

### Understanding the result

- Lower inertia generally means tighter clusters.
- Higher inertia means data points are farther from their centroids.

After training\:

```python
print(model.inertia_)
```

This returns the model's inertia value.

### Important question

Why can't we simply choose the K value with the lowest inertia?

Because increasing the number of clusters generally reduces inertia.

Consider\:

| K | Inertia |
|--------|--------|
| 1 | 550.9 |
| 2 | 86.4 |
| 3 | 31.4 |
| 4 | 19.5 |
| 5 | 13.9 |

The lowest inertia would generally occur when each point gets its own cluster.

That defeats the purpose of grouping the data.

We need to find a reasonable balance between\:

- A small number of clusters.
- Compact clusters.

## 12\. Elbow Method

The Elbow Method helps us select a reasonable number of clusters.

We\:

1. Train K-Means for different values of K.
2. Record the inertia for each value.
3. Plot K against inertia.
4. Identify the point where the decrease starts slowing down considerably.

This point is called the elbow.

[![K-means Clustering: Choosing Optimal K, Process, and Evaluation Methods | by Nirmal Sankalana | Medium](https://images.openai.com/static-rsc-4/bnciAPJs4D_c6ZwifviLQqgfG-hLsXwKq8Qfw42wpByCSmEXl48pcK_IDdvZh24eBentsqARbCTfGe3leX0Z9JcSZeHXOx3hXtXLShr-yy-gIgqtOXlAErLeGa2GZckIk0EZYszXATKZ2coV7OdH1LuP2ORB0ArKCF64YxgKlTa18sUCtXQQm0ysRbJQqKLf?purpose=fullsize)](https://medium.com/%40nirmalsankalana/k-means-clustering-choosing-optimal-k-process-and-evaluation-methods-2c69377a7ee4)

### Actual workbook exercise

Miss asks you to test\:

```python
K = 1, 2, 3, ..., 10
```

Complete solution\:

```python
inertias = []

for k in range(1, 11):

    model = KMeans(
        n_clusters=k,
        random_state=42
    )

    model.fit(X)

    inertias.append(model.inertia_)

print(inertias)
```

Now plot\:

```python
plt.plot(
    range(1, 11),
    inertias,
    marker="o"
)

plt.title("Elbow Method")
plt.xlabel("Number of Clusters (K)")
plt.ylabel("Inertia")

plt.show()
```

Based on the workbook's expected results\:

```text
550.9 → 86.4 → 31.4 → 19.5 → 13.9
```

The elbow is at\:

$$
\boxed{K=3}
$$

fileciteturn0file1L222-L236

## 13\. Training the final K-Means model

Once you select K = 3\:

```python
model = KMeans(
    n_clusters=3,
    random_state=42
)

model.fit(X)
```

Get labels\:

```python
labels = model.labels_
```

Get centroids\:

```python
centers = model.cluster_centers_
```

Get inertia\:

```python
print(model.inertia_)
```

## 14\. Counting cluster sizes

Your instructor asks you to print cluster sizes.

Use\:

```python
import pandas as pd

print(pd.Series(labels).value_counts())
```

Alternatively\:

```python
for i in range(3):

    count = np.sum(labels == i)

    print("Cluster", i, ":", count)
```

Expected sizes from the workbook\:

```text
50, 52, 48
```

This tells us how many observations were assigned to each cluster.

## 15\. Visualizing clusters and centroids

Now we want to show the three clusters using different colors.

```python
plt.scatter(
    X["petal length (cm)"],
    X["petal width (cm)"],
    c=labels,
    cmap="viridis",
    label="Flowers"
)

plt.scatter(
    centers[:, 0],
    centers[:, 1],
    color="red",
    marker="X",
    s=200,
    label="Centroids"
)

plt.xlabel("Petal Length")
plt.ylabel("Petal Width")
plt.title("K-Means Clustering")

plt.legend()
plt.show()
```

Let's understand the important parameters.

### First scatter plot

```python
c=labels
```

Colors each point according to its cluster assignment.

```python
cmap="viridis"
```

Chooses the color map.

### Second scatter plot

```python
centers[:, 0]
```

Selects the first coordinate of every centroid.

```python
centers[:, 1]
```

Selects the second coordinate of every centroid.

```python
marker="X"
```

Displays the centroids using X-shaped markers.

```python
s=200
```

Controls marker size.

## 16\. Comparing clusters with actual species

(Important conceptual question)

The Iris dataset contains actual species labels.

Your workbook asks you to compare the K-Means labels against the original target using\:

```python
pd.crosstab()
```

Example\:

```python
print(
    pd.crosstab(
        df["target"],
        labels
    )
)
```

What does this do?

It creates a cross-tabulation showing how actual species are distributed across predicted clusters.

Imagine the result\:

| Actual species | Cluster 0 | Cluster 1 | Cluster 2 |
|--------|--------|--------|--------|
| Setosa | 0 | 50 | 0 |
| Versicolor | 45 | 0 | 5 |
| Virginica | 5 | 0 | 45 |

This would suggest that Setosa has separated perfectly, while the other two species overlap.

The workbook says\:

- Setosa separates perfectly.
- The other two overlap by approximately six flowers.

### Why doesn't K-Means use target?

Because K-Means is unsupervised.

We only use the target afterwards to inspect how well the discovered groups correspond to actual species.

### Important: Cluster numbers are arbitrary

Suppose\:

- Cluster 0 contains Setosa.
- Cluster 1 contains Virginica.
- Cluster 2 contains Versicolor.

Another K-Means run could assign different cluster numbers to the same groups.

Cluster 0 does not inherently mean Setosa.

## 17\. Why are features important?

Your workbook's final K-Means task asks you to repeat the entire exercise using sepal features instead of petal features.

Petal features\:

```python
X = df[
    ["petal length (cm)", "petal width (cm)"]
]
```

Sepal features\:

```python
X = df[
    ["sepal length (cm)", "sepal width (cm)"]
]
```

Then repeat\:

1. Scatter plot.
2. Elbow method.
3. K-Means training.
4. Cluster sizes.
5. Centroids.
6. Cross-tabulation.

### Why can different features produce different results?

Because K-Means groups points based on the numerical distances between their feature values.

If two features distinguish species well, their clusters may be more separated.

If the features overlap significantly between species, the clustering may be less meaningful.

The workbook expects you to compare petal and sepal features and explain why the petal pair separates the Iris species better.

## 18\. Why is there no accuracy score for K-Means?

This is a conceptual question that you should prepare.

Accuracy requires known correct labels against which predictions can be compared.

But K-Means does not train using the actual target labels.

It discovers clusters without knowing the correct species.

Furthermore, cluster IDs are arbitrary and don't necessarily correspond directly to species IDs.

Therefore, ordinary classification accuracy cannot be applied directly without first matching cluster IDs to actual classes.

Instead, your exercise uses\:

```python
pd.crosstab(df["target"], labels)
```

This lets us inspect the relationship between discovered clusters and actual species.

### Lab 11 practice workbook checklist

fileciteturn0file1L222-L240

Master\:

- `KMeans()`
- `n_clusters`
- `random_state`
- `fit()`
- `labels_`
- `cluster_centers_`
- `inertia_`
- Elbow Method
- Cluster sizes
- Cluster visualization
- `pd.crosstab()`
- Feature selection and interpretation

---

# 3\. Complete Part A function reference

This is your revision sheet for Labs 07-11.

## NumPy

| Function / Attribute | Purpose |
|--------|--------|
| `np.array()` | Creates an array |
| `np.zeros()` | Creates zeros |
| `np.ones()` | Creates ones |
| `np.arange()` | Generates a sequence |
| `np.linspace()` | Generates equally spaced values |
| `np.random.seed()` | Makes random generation reproducible |
| `np.random.randint()` | Generates random integers |
| `.shape` | Returns dimensions |
| `.ndim` | Returns number of dimensions |
| `.size` | Returns element count |
| `.dtype` | Returns data type |
| `.reshape()` | Changes dimensions |
| `np.mean()` | Calculates mean |
| `np.sum()` | Calculates sum |
| `np.std()` | Calculates standard deviation |
| `np.where()` | Conditional selection/replacement |
| `np.argsort()` | Returns sorting indices |
| `np.argmax()` | Index of maximum |
| `np.unravel_index()` | Converts flat index to multidimensional coordinates |

## Pandas

| Function / Attribute | Purpose |
|--------|--------|
| `pd.DataFrame()` | Creates a DataFrame |
| `pd.Series()` | Creates a Series |
| `pd.read_csv()` | Loads CSV |
| `.to_csv()` | Saves CSV |
| `.head()` | First rows |
| `.tail()` | Last rows |
| `.shape` | Dimensions |
| `.columns` | Column names |
| `.info()` | DataFrame information |
| `.describe()` | Statistical summary |
| `.loc[]` | Label-based selection |
| `.iloc[]` | Position-based selection |
| `.isnull()` | Detects missing values |
| `.dropna()` | Removes missing rows/columns |
| `.fillna()` | Replaces missing values |
| `.groupby()` | Groups records |
| `.value_counts()` | Counts occurrences |
| `.mean()` | Mean |
| `pd.merge()` | Combines DataFrames |
| `pd.crosstab()` | Cross-tabulation |
| `.corr()` | Correlation matrix |

## Matplotlib and Seaborn

| Function | Purpose |
|--------|--------|
| `plt.plot()` | Line plot |
| `plt.bar()` | Bar chart |
| `plt.barh()` | Horizontal bar chart |
| `plt.scatter()` | Scatter plot |
| `plt.hist()` | Histogram |
| `plt.boxplot()` | Boxplot |
| `plt.subplots()` | Multiple charts |
| `plt.title()` | Chart title |
| `plt.xlabel()` | X-axis label |
| `plt.ylabel()` | Y-axis label |
| `plt.legend()` | Legend |
| `plt.grid()` | Grid |
| `plt.axvline()` | Vertical reference line |
| `plt.savefig()` | Save figure |
| `plt.show()` | Display figure |
| `sns.heatmap()` | Heatmap |
| `sns.scatterplot()` | Seaborn scatter plot |

## Machine Learning

| Function / Attribute | Purpose |
|--------|--------|
| `train_test_split()` | Splits dataset |
| `LinearRegression()` | Creates regression model |
| `.fit()` | Trains model |
| `.predict()` | Makes predictions |
| `.coef_` | Regression coefficient |
| `.intercept_` | Regression intercept |
| `r2_score()` | R² evaluation |
| `mean_absolute_error()` | MAE evaluation |
| `mean_squared_error()` | MSE evaluation |
| `KMeans()` | Creates clustering model |
| `.labels_` | Cluster assignments |
| `.cluster_centers_` | Centroid coordinates |
| `.inertia_` | Within-cluster squared distances |

---

# 4\. Understanding how the practice workbook connects to Part A

This is important because you should prioritize the actual questions Miss has provided.

| Workbook exercise | Topic | Priority |
|--------|--------|--------|
| 4.1 | NumPy readings | Very high |
| 4.2 | Broadcasting and standardization | Very high |
| 5.1 | Pandas exploration and groupby | Very high |
| 5.2 | Filtering and new columns | Very high |
| 5.3 | Missing values and merging | Very high |
| 5.4 | Four charts and heatmap | Very high |
| 6.1 | Complete Linear Regression | Very high |
| 6.2 | Regression mistakes and random states | Very high |
| 7.1 | K-Means and elbow method | Very high |
| 7.2 | Petal vs sepal features | Very high |

There is also a longer mixed-practice section.

- **8.1\:** Damaged ticket file to DataFrame and charts - combines file handling, Pandas and visualization.
- **8.2\:** Classes, CSV and reports - mainly Part B.
- **8.3\:** Breast cancer classification - an additional Machine Learning exercise, but classification is not explicitly listed in the official Lab 10-11 syllabus.

The official syllabus specifically lists Simple Linear Regression and K-Means, so prioritize those before the additional classification exercise. fileciteturn0file0L78-L115 fileciteturn0file1L248-L266

# 5\. Most important differences to memorize

These are the types of conceptual questions that can easily cost marks.

| Concept 1 | Concept 2 | Difference |
|--------|--------|--------|
| NumPy array | Pandas DataFrame | Numerical array vs labeled table |
| `shape` | `size` | Dimensions vs total elements |
| `axis=0` | `axis=1` | Column-wise vs row-wise operations |
| `loc` | `iloc` | Labels vs integer positions |
| `dropna()` | `fillna()` | Remove vs replace missing values |
| `groupby()` | `merge()` | Group and aggregate vs combine tables |
| Histogram | Bar chart | Numerical distribution vs category comparison |
| Scatter | Line plot | Relationship between variables vs trends |
| Linear Regression | K-Means | Numerical prediction vs grouping |
| Supervised | Unsupervised | Uses known targets vs discovers patterns |
| `fit()` | `predict()` | Training vs making predictions |
| `X` | `y` | Features vs target |
| MAE | RMSE | Absolute error vs squared-error-based metric |
| `labels_` | `cluster_centers_` | Cluster assignments vs centroid coordinates |
| Inertia | R² | Clustering compactness vs regression explanatory power |

# 6\. How to prepare for the actual three-question exam

Since the exam has only three questions, I recommend preparing to combine multiple topics in one program.

**Practice Question 1 - NumPy and Pandas**

(Core preparation)

- Generate a 2D NumPy array.
- Print its properties.
- Perform slicing and masking.
- Apply broadcasting.
- Create a DataFrame.
- Filter and group the data.
- Handle missing values.
  
  ---
  
  **Practice Question 2 - Visualization**

(Core preparation)

- Load the Wine dataset.
- Explore the DataFrame.
- Group by variety.
- Create a histogram, bar chart and scatter plot.
- Generate a correlation heatmap.
  
  ---
  
  **Practice Question 3 - Machine Learning**

(Core preparation)

- Perform Linear Regression.
- Split training and testing data.
- Evaluate predictions.
- Apply K-Means.
- Find the elbow.
- Visualize clusters and compare them with actual labels.

These are practice combinations based on the workbook, not predictions of the exact exam questions.

# 7\. Your Part A preparation checklist

Use this to track your progress.

**Part A mastery tracker**

# %

of  topics completed

[Reset progress]

---

# 8\. What I want you to do next

Don't try to memorize all five labs in one sitting. Understanding the concepts and implementing them yourself is much more important.

My recommended order\:

1. Finish NumPy concepts and solve exercises 4.1 and 4.2 without looking at solutions.
2. Move to Pandas and solve exercises 5.1-5.3.
3. Implement every chart in exercise 5.4 yourself.
4. Write the complete Linear Regression program from scratch.
5. Write the complete K-Means program from scratch.
6. Attempt the mixed questions.

**One important exam strategy\:** Even though a cheat sheet will be provided, don't become dependent on it. You should know which function to use, what its parameters mean, what its output looks like, and how to combine it with other functions.

(Our next step)

I recommend starting with a dedicated NumPy practical session. I'll give you small questions, check your code and reasoning, correct mistakes, and gradually increase the difficulty until you can independently solve Miss's entire 4.1 and 4.2 exercises.

We will not move to Pandas until you're comfortable with NumPy.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)