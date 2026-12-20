## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
<img width="380" height="325" alt="Screenshot 2026-12-20 121241" src="https://github.com/user-attachments/assets/1e1ef271-c813-49af-bf66-17256a840f19" />

## Output
<img width="405" height="67" alt="Screenshot 2026-12-20 121248" src="https://github.com/user-attachments/assets/7a0a5308-9c14-4fe4-ba5c-87b29d35acef" />

## Result
A Python function merge() was defined using dictionary unpacking (**) to combine dict1 and dict2, where overlapping key 'b' took the value 20 from dict2 and all unique keys from both dictionaries were included in the result.
