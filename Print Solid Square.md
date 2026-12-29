## 01. Print Solid Square

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/print-square-wall-1605682270/1)

### Problem Description

**Task:** Given an integer n, print a solid square pattern of size n × n using '*' character. Examples: Input: n = 5

#### Examples

##### Example 1

- **Explanation:** A solid square of size 5 × 5.Input: n = 4Output:* * * * * * * * * * * * * * * * Explanation: A solid square of size 4 × 4.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-29 21:24:33
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public void printSolidSquare(int n) {
        for(int i=1;i<=n;i++){
            for(int j=1;j<=n;j++){
                System.out.print("* ");
            }
                System.out.println();
         }
        
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-29 21:06:39
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public void printSolidSquare(int n) {
        for(int i=1;i<=n;i++){
            for(int j=1;j<=n;j++){
                System.out.print("* ");
            }
                System.out.println();
         }
        
    }
}
```

*Generated on: 29/12/2026, 21:31:22*