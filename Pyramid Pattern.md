## 01. Pyramid Pattern

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/pyramid-patterns/1)

### Problem Description

**Task:** Given an integer n, print a pyramid pattern of stars with n rows. Each row consists of leading spaces followed by asterisks such that the stars are centered, with the first row having 1 star and each subsequent row having 2 more stars than the previous row.Examples:Input: n = 4 Output: * *** ************Explanation: The pyramid has 4 rows. Row 1 has 3 leading spaces and 1 star, row 2 has 2 leading spaces and 3 stars, row 3 has 1 leading space and 5 stars, and row 4 has 0 leading spaces and 7 stars.Input: n = 5 Output: * *** ***** ****************Explanation: The pyramid has 1 row with 0 leading spaces and 1 star.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-16 14:22:46
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public void printPyramid(int n) {
        for(int i = 0; i < n; i++) {

            // Left spaces
            for(int j = 0; j < n-i-1; j++) {
                System.out.print(" ");
            }

            // Stars
            for(int j = 0; j < 2*i+1; j++) {
                System.out.print("*");
            }

            // Right spaces
            for(int j = 0; j < n-i-1; j++) {
                System.out.print(" ");
            }

            System.out.println();
        }
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-14 18:37:54
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public void printPyramid(int n) {
        // code here
        for(int i = 0; i<n; i++){
            //sp
            for(int j = 0; j<n-i-1; j++){
                System.out.print(" ");
            }
            
            //st
            for(int j = 0; j<2*i+1; j++){
                System.out.print("*");
            }
            
             //sp
            for(int j = 0; j<n-i-1; j++){
                System.out.print(" ");
            }
                    System.out.println();
        }

        
    }
}
```

*Generated on: 16/12/2026, 14:23:50*