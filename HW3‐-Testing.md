# Assignment: Average Function Testing and Analysis

---

## **a. Functional Description 

The `average` function calculates the average of the first `k` elements in an array `list`. If `k` exceeds the array length, it calculates the average of all elements. If `k` or the array length is zero, it returns `0`. The function ensures no divide-by-zero errors by checking the condition `n > 0`, where `n` is the minimum of `k` and the array length.

---

## **b. Functional Test Cases 

| Test Case | Input Parameters          | Expected Output | Description                                                                 |
|-----------|---------------------------|-----------------|-----------------------------------------------------------------------------|
| TC1       | `k = 3`, `list = {1, 2, 3, 4}` | `2`             | Calculates the average of the first 3 elements.                             |
| TC2       | `k = 5`, `list = {1, 2, 3}`    | `2`             | Calculates the average of all elements since `k` > array length.            |
| TC3       | `k = 0`, `list = {1, 2, 3}`    | `0`             | Returns `0` since `k = 0`.                                                  |
| TC4       | `k = 3`, `list = {}`          | `0`             | Returns `0` for an empty array.                                             |
| TC5       | `k = -1`, `list = {1, 2, 3}`   | `0`             | Returns `0` since no valid number of elements can be averaged (invalid `k`).|

---

## **c. Partitioning and Partition Test Cases (10 pts)**

### **Input Partitions**
1. `k = 0`
2. `k < 0`
3. `k > 0 && k <= length of list`
4. `k > length of list`
5. `list = {}` (empty array)
6. `list = {non-empty}`

### **Partition Test Cases**

| Test Case | Partition                  | Input                     | Expected Output |
|-----------|----------------------------|---------------------------|-----------------|
| TC1       | `k = 0`                    | `k = 0, list = {1, 2, 3}` | `0`             |
| TC2       | `k < 0`                    | `k = -3, list = {1, 2, 3}`| `0`             |
| TC3       | `k > 0 && k <= length of list` | `k = 2, list = {4, 5}`     | `4`             |
| TC4       | `k > length of list`       | `k = 5, list = {3, 3}`     | `3`             |
| TC5       | `list = {}` (empty array)  | `k = 3, list = {}`         | `0`             |

---

## **d. Boundary Value Test Cases (10 pts)**

| Test Case | Boundary Condition         | Input                     | Expected Output |
|-----------|----------------------------|---------------------------|-----------------|
| TC1       | `k = 0`                    | `k = 0, list = {}`         | `0`             |
| TC2       | `k = length of list`       | `k = 2, list = {1, 2}`     | `1`             |
| TC3       | `k = length of list + 1`   | `k = 4, list = {1, 1, 1}`  | `1`             |

---

## **e. Implementing Average with JUnit Test Cases 

### **Implementation**


public class Average {

    public int average(int k, int[] list) {
        int average = 0;
        int n = Math.min(k, list.length);
        if (n > 0) {
            for (int i = 0; i < n; i++) {
                average += list[i];
            }
            average = average / n;
        }
        return average;
    }
}

## **f. Compile, Run, and Fault Injection (25 pts)**

### **Step 1: Compile and Run Test Cases**
1. **Compilation**: Ensure the `Average` class and `AverageTest` class are in the same package or directory as required by your IDE (e.g., Eclipse or IntelliJ). Compile the code by running the test file.
2. **Execution**: Run the JUnit tests using your IDE’s built-in test runner. The results should show all tests passing.

---

### **Step 2: Inject a Fault**
#### **Fault Examples**
1. **Fault 1**: Modify the loop start index from `i = 0` to `i = 1` in the `average` method:
   ```java
   for (int i = 1; i < n; i++) { // Faulty loop

<img width="1149" alt="Screenshot 2024-12-08 at 11 36 12 PM" src="https://github.com/user-attachments/assets/132c0218-4d13-4bdf-8192-a2c12722c7f0">

<img width="938" alt="Screenshot 2024-12-08 at 11 36 04 PM" src="https://github.com/user-attachments/assets/4e9c44f3-d98e-4b87-af62-2a20c9b0c581">

