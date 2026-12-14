## 01. Half Diamond Star Pattern

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/triangle-pattern-1661718013/1)

### Problem Description

**Task:** Given an integer n, print the Half Diamond Star Pattern using * characters as shown in the examples.Examples:Input: 5

#### Examples

##### Example 1

- **Explanation:** * * * * * * * * * * * * * * * * * * * * * * * * *Input: 3 * * * * * * * * *

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-14 18:49:40
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public void printHalfStar(int n) {

        for(int i = 0; i < 2*n-1; i++) {

            if(i < n) {
                for(int j = 0; j <= i; j++) {
                    System.out.print("* ");
                }
            }
            else {
                for(int j = 0; j < 2*n-1-i; j++) {
                    System.out.print("* ");
                }
            }

            System.out.println();
        }
    }
}
```

*Generated on: 14/12/2026, 18:50:26*