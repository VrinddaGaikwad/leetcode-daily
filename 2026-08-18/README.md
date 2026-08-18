# LeetCode Daily — August 18, 2026

## 1. Contains Duplicate

**LeetCode:** #217  
**Status:** Accepted  
**Language:** Java  
**Runtime:** 17 ms — Beats 81.91%  
**Memory:** 108.32 MB — Beats 26.09%

### Approach

Use a `HashSet` to keep track of numbers already seen.  
If a number is already present in the set, a duplicate exists.

### Complexity

- Time: O(n)
- Space: O(n)

### Java Solution

```java
class Solution {
    public boolean containsDuplicate(int[] nums) {

        HashSet<Integer> seen = new HashSet<>();

        for (int i : nums) {

            if (seen.contains(i)) {
                return true;
            } else {
                seen.add(i);
            }
        }

        return false;
    }
}

2. Remove Duplicates from Sorted Array

LeetCode: #26
Status: Accepted
Language: Java
Runtime: 1 ms — Beats 77.40%
Memory: 46.50 MB — Beats 82.68%

Approach

Use two pointers. k tracks the position where the next unique element should be placed. Since the array is sorted, compare each element with the previous unique element.

Complexity
Time: O(n)
Space: O(1)
Java Solution
class Solution {
    public int removeDuplicates(int[] nums) {


        int k = 1;


        for (int i = 1; i < nums.length; i++) {


            if (nums[i] != nums[k - 1]) {
                nums[k] = nums[i];
                k++;
            }
        }


        return k;
    }
}
