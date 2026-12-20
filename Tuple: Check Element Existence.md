# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
```
x = ('p', 'y', 't', 'h', 'o', 'n', 5, 8, 12)

has_n = 'n' in x
has_8 = 8 in x

print("Contains 'n':", has_n)
print("Contains 8:", has_8)
```



## Output
```
Contains 'n': True
Contains 8: True
```


## Result

Using Python's membership operator `in`, the program checks tuple `x` for `'n'` and `8` and prints `True` for both, confirming that both elements are present.
