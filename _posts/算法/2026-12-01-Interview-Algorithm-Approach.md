---
title: Interview Algorithm Approach
layout: post
author: 陈家辉
tags:
  - Algorithm
  - LeetCode
  - Interview
---

# 1. Two pointers

## [167. Two Sum II - Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)

**Approach**

1. We need to find **two** numbers that add up to a specific `target` value.
2. Since there is exactly one solution and the array is already sorted, we can use the **two-pointer** technique.
3. Place the left pointer at index 0 and the right pointer at the last index. Compare the sum of the two pointed values with the target: if the sum is greater than the target, move the right pointer one step to the left; if the sum is smaller than the target, move the left pointer one step to the right; if the sum equals the target, return the indices.



## [15. 3Sum](https://leetcode.com/problems/3sum/)

**Approach**

1. The brute-force solution runs in O(n³) time, but we can optimize it to O(n²) using the **two-pointer** technique.
2. First, sort the array. Then fix the outer pointer `i` at the current element, and place the two inner pointers — `left` at `i + 1` and `right` at the last index.
3. Iterate `i` from index 0 to `length - 3`. For each `i`, adjust `left` and `right` inward so that the sum of the three values approaches the target (0). When the sum equals 0, record the triplet.

# 2. Sliding Window

## [3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)****

**Approach**

1. We use sliding window technique. We iterate through the string , and when we find an existing character, we update the left boundary.
2. Before that, we need to calculate the length. The current length is current index minus left boundary plus 1.
3. We compare the current length with the maxmimum length so far and keep the larger one
4. The time complexity is O of n and space complexity is O of 1.

# 12.Greedy & Intervals

## [121. Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)

**Approach**

1. Iterate through the given array, keeping track of the minimum price seen so far named minPrice. 
2. At each step, calculate the profit as prices[i] -  minPrice. This represents selling today after having bought at the cheapest point before today.
3. Update maxProfit with the largest value seen, and return it at the end.
4. This runs in O of n time and O of 1 space.

## [55. Jump Game](https://leetcode.com/problems/jump-game/)

**Approach**

1. Iterate through the given array, keeping track of the farthest  index reachable so far - call it maxReach.At each index i, maxReach = max(maxReach, i+nums[i]).
2. Before updating,if `i>maxReach`,the current index is unreachable -- return false.
3. if the loop finishes, every index was reachable,so return `true`.

**Spoken**

"**To solve this problem**, I'm gonna use **a** greedy approach. Instead of checking every single jump, I wanna figure out the farthest I can reach at each step.

I'll need a variable to keep track of the farthest index I can reach, and I'll iterate **through** the array.

**Here is the key part**. As I go, I compare the current index with the farthest. If the current index is greater than the farthest, that means I can't reach it — so I return false. Otherwise, I update the farthest to see how far I can go.

If we finish the iteration, that means we can reach every index — so return true.Since I only iterate through the array once, the time complexity is O of n,and the space complexity is O of 1.

## [45. Jump Game II](https://leetcode.com/problems/jump-game-ii/)

**Approach**

1. Maintain three variables: `index` (the farthest index reachable with the steps taken so far), `maxPosition` (the farthest index reachable after one more step), and `step` (the number of jumps taken).
2. Iterate through the array, updating `maxPosition = max(maxPosition, i + nums[i])` at each index `i`. When `i` reaches `index`, the current step's reachable range is exhausted, so increment `step` and set `index = maxPosition`.
3. Return `step`.
4. Time complexity is **O(n)** (single pass) and space complexity is **O(1)**.

**Spoken**

**To solve this problem,** I'm gonna use a greedy approach.Instead of checking every single jump, I wanna figure out the farthest I can reach at each step.

I'll need three variables. First, step to keep track of how many jumps I've made. Second, currentEnd to mark the boundary of my current jump. And third, farthest to track the next boundary.

So I'll iterate through the array.As I go, I keep updating fathest to see how far I can get.**Here is the key part**:if my current index i hits the currentEnd, it means I've exhausted my current jump. I have to take another step.So I'll increase step and update currentEnd to farthest.

Since I only iterate through the array once, the time complexity is O of n,and the space complexity is O of 1.
