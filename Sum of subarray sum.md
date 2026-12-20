# Sum of Subarray Ranges

## Problem statement

You are given an integer array nums. The range of a subarray of nums is the difference between the largest and smallest element in the subarray.

Return the sum of all subarray ranges of nums.

A subarray is a contiguous non-empty sequence of elements within an array.

Example 1:

Input: nums = [1,2,3]
Output: 4
Explanation: The 6 subarrays of nums are the following:
[1], range = largest - smallest = 1 - 1 = 0 
[2], range = 2 - 2 = 0
[3], range = 3 - 3 = 0
[1,2], range = 2 - 1 = 1
[2,3], range = 3 - 2 = 1
[1,2,3], range = 3 - 1 = 2
So the sum of all ranges is 0 + 0 + 0 + 1 + 1 + 2 = 4.
Example 2:

Input: nums = [1,3,3]
Output: 4
Explanation: The 6 subarrays of nums are the following:
[1], range = largest - smallest = 1 - 1 = 0
[3], range = 3 - 3 = 0
[3], range = 3 - 3 = 0
[1,3], range = 3 - 1 = 2
[3,3], range = 3 - 3 = 0
[1,3,3], range = 3 - 1 = 2
So the sum of all ranges is 0 + 0 + 0 + 2 + 0 + 2 = 4.
Example 3:

Input: nums = [4,-2,-3,4,1]
Output: 59
Explanation: The sum of all subarray ranges of nums is 59.
 

Constraints:

1 <= nums.length <= 1000
-109 <= nums[i] <= 109

### Approach
Instead of iterating over each possible subarray and then finding the minimum and maximum element, we can use montonic stack.
For each element in the array, we will find the range till which the current element is greatest and smallest as well. 
By doing so, we will be able to find that how many times the current element will contribute positively and negatively

### Here is the java code which follows the same above approach

```
class Solution {
    public long subArrayRanges(int[] nums) {
        int size = nums.length;
        int[] leftMax = new int[size];
        int[] rightMax = new int[size];
        int[] leftMin = new int[size];
        int[] rightMin = new int[size];

        Stack<Integer> st = new Stack<>();

        for (int i = 0; i < size; i++) {
            rightMax[i] = size - 1;

            while (!st.isEmpty() && nums[st.peek()] < nums[i]) {
                rightMax[st.pop()] = i - 1;
            }

            leftMax[i] = st.isEmpty() ? 0 : st.peek() + 1;
            st.push(i);
        }

        st.clear();

        for (int i = 0; i < size; i++) {
            rightMin[i] = size - 1;

            while (!st.isEmpty() && nums[st.peek()] > nums[i]) {
                rightMin[st.pop()] = i - 1;
            }

            leftMin[i] = st.isEmpty() ? 0 : st.peek() + 1;
            st.push(i);
        }

        long sum = 0;

        for (int i = 0; i < size; i++) {
            long maxCount = (long)(i - leftMax[i] + 1) *
                            (rightMax[i] - i + 1);

            long minCount = (long)(i - leftMin[i] + 1) *
                            (rightMin[i] - i + 1);

            sum += (maxCount - minCount) * nums[i];
        }

        return sum;
    }
}
