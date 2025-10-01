# [Algorithm/Concept Name] - Complexity Analysis - EXAMPLE

## 1. Executive Summary

* **Objective:** [A single sentence describing what this algorithm does. e.g., "To find the smallest element in an unsorted list."]
* **Time Complexity:** [The Big-O result. e.g., "$O(n)$"]
* **Space Complexity:** [The Big-O result. e.g., "$O(1)$"]

## 2. Description of the Algorithm

[Briefly explain how the algorithm works in plain English. Use a numbered or bulleted list to describe the logical steps. This forces you to articulate your understanding.]

1.  Step 1...
2.  Step 2...
3.  Step 3...

## 3. Complexity Analysis

### Time Complexity: **Result: [e.g., $O(n)$]**

**Justification:**
[This is the most critical section. Explain *why* the complexity is what it is. Break it down line-by-line or section-by-section.]

* **Initialization:** [e.g., "Assigning the first element to a variable is a single operation, $O(1)$."]
* **Loop:** [e.g., "The algorithm iterates through the list of `n` elements exactly once. Inside the loop, the comparison and potential assignment are constant time, $O(1)$ operations."]
* **Conclusion:** [e.g., "The dominant term is the loop, which is directly proportional to the size of the input, `n`. Therefore, the time complexity is $O(n)$."]

### Space Complexity: **Result: [e.g., $O(1)$]**

**Justification:**
[Explain the memory usage. Does it grow with the input size?]

* [e.g., "The algorithm uses a fixed number of variables to store the minimum value and the loop index. This memory usage does not increase as the input list `n` grows. Therefore, the space complexity is constant, $O(1)$."]

## 4. Python Implementation Snippet

```python
# Paste the clean, commented Python code you analyzed here.
def find_minimum(numbers):
    # Assume the list is not empty
    min_value = numbers[0]  # O(1) operation
    for number in numbers:      # Loop runs n times
        if number < min_value:  # O(1) operation
            min_value = number  # O(1) operation
    return min_value