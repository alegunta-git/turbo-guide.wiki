## Arrays
### merge sorted array leetcode java

To merge two sorted arrays in Java, as required by the LeetCode "Merge Sorted Array" problem, use a reverse two-pointer technique to fill nums1 in-place, starting from the end. This avoids overwriting valuable data during merging.[^1][^2]

## Problem Statement

Given integer arrays **nums1** and **nums2** (both sorted), and their respective counts (m for nums1, n for nums2), merge the arrays so that the final sorted array resides in nums1. nums1 has enough space to accommodate both arrays; its extra space is padded with zeros.[^2][^3]

## Java Solution Code

```java
class Solution {
    public void merge(int[] nums1, int m, int[] nums2, int n) {
        int i = m - 1; // Pointer for nums1
        int j = n - 1; // Pointer for nums2
        int k = m + n - 1; // Pointer for merged array

        // Merge from end of arrays
        while (j >= 0) {
            if (i >= 0 && nums1[i] > nums2[j]) {
                nums1[k] = nums1[i];
                i--;
            } else {
                nums1[k] = nums2[j];
                j--;
            }
            k--;
        }
    }
}
```


## Example

- Input: nums1 = , m = 3; nums2 = , n = 3[^4][^5][^6][^7][^1]
- Output (after merge):[^4][^5][^6][^7][^3][^2][^1]


## Approach Explained
- Start merging from the backs of the arrays. This ensures there’s always space to place the largest value, as nums1’s end has zeros to accommodate nums2.
- Use three pointers: one for the end of nums1's valid part, one for nums2, and one for the end of the combined array.
- Compare values from nums1 and nums2, putting the larger at the end of nums1.
- Continue until all elements from nums2 have been placed.[^6][^1]


