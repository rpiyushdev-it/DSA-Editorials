# Sorting using Repeated Selection and Placement

- Problem link: https://takeuforward.org/practice/dsa/selection-sort
- Editorial link: https://takeuforward.org/practice/dsa/selection-sort?tab=peer-solutions&template=share-approach&sort=latest&discussion_id=15243

## Intuition
The key insight behind Selection Sort is that we repeatedly select the smallest element from the unsorted portion of the array and place it at the beginning of that portion.

We maintain two conceptual portions of the array:
1. Sorted portion: Elements that are already in their correct positions.
2. Unsorted portion: Elements whose correct positions have not yet been determined.
With every iteration, we find the minimum element in the unsorted portion and swap it with the first element of that portion.

This way, the sorted portion grows by one element after every iteration until the entire array is sorted.

## Approach
1. Initialize n with the size of the input vector.

2. Iterate through the vector using i, from index 0 to n-2.
- The index i represents the first position of the unsorted portion.

3. Initialize minIndex = i, assuming the current element is the smallest.
4. Use a second pointer j, starting at i, to traverse the remaining unsorted portion.
- Compare nums[j] with nums[minIndex].
- If nums[j] is smaller, update minIndex = j.



5. Once the inner loop finishes, swap nums[i] with nums[minIndex].



6. Repeat until the unsorted portion is reduced to one element.

7. Return the sorted vector.

Edge cases:
- Empty vector: The loop doesn't execute, and an empty vector is returned.
- Single-element vector: The loop doesn't execute, and the original vector is returned.
- Already sorted vector: The algorithm still performs its comparisons but doesn't make unnecessary swaps.
- Duplicate elements: The algorithm handles duplicates correctly because equal elements don't trigger a minimum-index update.

## Solution
```cpp
class Solution {
public:
    vector<int> selectionSort(vector<int>& nums) {
        int n = nums.size();
        for (int i = 0; i < n-1; i++){
            int j = i;
            int minIndex = j;

            while (j < n) {
                if (nums[j] < nums[minIndex]){
                    minIndex = j;
                }
                j++;
            }
            swap(nums[i], nums[minIndex]);
        }
        return nums;
    }
};
```

## Complexity
**Time Complexity:**
O(n²) — This remains true in the best, average, and worst cases because Selection Sort always searches the entire remaining unsorted portion.

**Space Complexity:**
O(1) — No additional array, data structure, or recursion stack is required.

## Learning
Learned how to divide an array into sorted and unsorted portions, track the minimum element using an index, and place it in its correct position through swapping. Also understood how Selection Sort handles edge cases, why its time complexity remains O(n²) regardless of input order, and how it achieves O(1) auxiliary space through in-place sorting.
