
# Invert Values

Given a set of numbers, return the additive inverse of each. Each positive becomes negatives, and the negatives become positives.

```
invert([1,2,3,4,5]) == [-1,-2,-3,-4,-5]
invert([1,-2,3,-4,5]) == [-1,2,-3,4,-5]
invert([]) == []
```
# Test Plan 
- When given an empty array we expect back an empty array.
- when given an array of zeros we expect an array of zeros to be returned.
- when given an array of one positive number we expect back a negative number.
- when given an array of one negative number we expect back a positive number.
- when given an array of multiple positive numbers we expect back multiple negative numbers.
- when given an array of multiple negative numbers we expect back multiple positive numbers.
- when given an array of multiple mixed numbers we expect back multiple inversed mixed numbers.