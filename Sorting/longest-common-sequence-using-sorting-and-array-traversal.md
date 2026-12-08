# Longest Common Sequence using Sorting and Linear Traversal

- Problem link: https://takeuforward.org/practice/dsa/longest-consecutive-sequence-in-an-array
- Editorial link: https://takeuforward.org/practice/dsa/longest-consecutive-sequence-in-an-array?tab=peer-solutions&template=share-approach&sort=latest&discussion_id=15634

## Intuition
The key observation is that sorting the array brings consecutive elements next to each other, making it easy to identify consecutive sequences.

Once the array is sorted, we only need to traverse it once and keep track of the length of the current consecutive sequence.

There are two important cases to handle:
- Duplicate elements: Ignore them because they do not extend the consecutive sequence.
- Consecutive elements: If the current element is exactly one greater than the previous element, extend the current sequence.

By maintaining the length of the current sequence and the maximum length found so far, we can efficiently determine the longest consecutive sequence.

## Approach
1. Handle the empty array: If nums is empty, return 0 since no consecutive sequence exists.
2. Sort the array: Sorting places elements in increasing order, allowing us to check consecutive numbers by comparing adjacent elements.
3. Initialize counters:
   - current = 1: Tracks the length of the current consecutive sequence.
   - lcs = 1: Stores the length of the longest consecutive sequence found so far.
4. Traverse the sorted array: Start from index 1 and compare each element with its previous element:
   - If both elements are equal: Skip the duplicate because it should not affect the sequence length.
   - If the current element is exactly one greater than the previous element: Increment current to extend the consecutive sequence.
   - Otherwise: Reset current to 1, as a new consecutive sequence starts from the current element.
5. Update the maximum: After processing each element, update lcs with the maximum of its current value and current.
6. Return the answer: Once the traversal is complete, return lcs.

## Solution
```cpp
class Solution {
public:
    int longestConsecutive(vector<int>& nums) {
        if (nums.empty()) return 0;

        sort(nums.begin(), nums.end());

        int current = 1;
        int lcs = 1;

        for (int i = 1; i < nums.size(); i++){
            if (nums[i] == nums[i-1]) continue;

            if (nums[i] == nums[i-1]+1) {
                current++;
            } else {
                current = 1;
            }
            lcs = max(lcs, current);
        }
        
        return lcs;
    }
};
```

## Complexity
**Time Complexity:**
O(n log n) — - Sorting the array takes O(n log n) time & traversing the sorted array takes O(n) time because we visit each element once.

**Space Complexity:**
O(log n) — The sorting algorithm (std::sort) typically uses O(log n) auxiliary space for its recursion stack.

## Note
This solution uses sorting, giving a time complexity of O(n log n). Although it is not the optimal approach, it provides a simple and intuitive way to solve the problem. An optimal O(n) solution can be achieved using an unordered_set (HashSet) to avoid sorting.



## Learning
Sorting makes it easier to identify consecutive sequences by bringing elements together, while handling duplicates carefully avoids incorrect counting. Although this approach takes O(n log n) time, an unordered_set can achieve an expected O(n) time complexity at the cost of O(n) extra space.



