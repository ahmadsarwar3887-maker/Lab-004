# Dynamic Array Allocation

A C++ program that creates an array at runtime using dynamic memory allocation, reads values from the user, prints them, and frees the memory.

## File
`array_dynamic_lab_1.cpp`

## How It Works
1. Asks the user for the array size `n`.
2. Allocates the array on the heap with `new int[n]`.
3. Reads `n` values using pointer notation (`*(array + i)`).
4. Prints the entered values, one per line.
5. Releases the memory and prints `MEmory free`.

## Concepts Covered
- Dynamic memory allocation with `new`
- Pointer arithmetic to access array elements
- Freeing heap memory

## Sample Run
Input: size `3`, values `10 20 30`
```
enter the size of array3
enter the values 
10
20
30
the values you enters are10
20
30
MEmory free
```

## Notes
- Memory allocated with `new[]` should be freed with `delete[] array;`. The current code uses `delete array;`, which is technically undefined behavior; changing it to `delete[]` is recommended.
- Output prompts have no trailing spaces or newlines (e.g. `the values you enters are10`); adding `endl` or a space would improve readability.

## Compile & Run
```bash
g++ array_dynamic_lab_1.cpp -o array_dynamic
./array_dynamic
```
