---
title: Interview Algorithm Approach
layout: post
author: 陈家辉
tags:
  - Algorithm
  - LeetCode
  - Interview
---
# 0 Template

The input is xxx. The goal is xxx.( find from the description)

I will use xxx here, and the main idea is

First I initialize the result list, then in the dfs function I add the current number to the path。

This runs in O of N time and O of N space。



| replacement | name                                                         |
| ----------- | ------------------------------------------------------------ |
| Input       | Array, 2D Array                                              |
| Algorithem  | Two pointers,Sliding window,Binary Search, HashMap, Stack, Backtrack, DP, Greedy |
|             |                                                              |
|             |                                                              |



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

## [3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)

**Approach**

1. We use sliding window technique. We iterate through the string , and when we find an existing character, we update the left boundary.
2. Before that, we need to calculate the length. The current length is current index minus left boundary plus 1.
3. We compare the current length with the maxmimum length so far and keep the larger one
4. The time complexity is O of n and space complexity is O of 1.



# 9. Backtracking

## [78. Subsets](https://leetcode.com/problems/subsets/)

**spoken**

This input is a array. The goal is to return all possible subsets.

I will use backtracking to solve this problem. First I will create a variable res to store possible subsets.

And then I need a backtracking function to recursively find the subsets.

In this funtion, I will transfet three input, index, nums and list. I need to compare index with the length of nums. If the length equals index, I will record this subsets. Otherwise, I will put this num into our list and call the backtracking. And I will also not put this num into our list and call the backtracking.

This runs big O of N times 2 to the N time and big O of N space.

## [79. Word Search](https://leetcode.com/problems/word-search/)

**spoken**

The input is a 2D board of characters and a target word. The goal is to **determine** whether the word exists in the board.

I'll use **DFS with backtracking** to solve this. First, I iterate through every cell on the board. If I find a cell that matches the **first character** of the word, I call the DFS function to search for the remaining characters starting from that position.

Inside the DFS, I first check the boundaries and if the current cell matches the target character. If not, return false.

If it matches, I temporarily mark this cell as visited to prevent cycles. Then I recursively call DFS for the four neighbors.

If any of directions return true, I propagate the result up. If none work, I restore the cell and return false.

This runs $O(m*n*3^L)$ time and O(L) space.

## [51. N-Queens](https://leetcode.com/problems/n-queens/)

**Spoken**

This input is n, which represents the size of the board. The goal is to return all distinct solutions to the queens puzzle.

I'll use dfs and backtracking to solve this. First I need a List to store the results. And then I define a dfs function that place one queen per row. For each row, I try every colum, and recursively call dfs to place the queen in the next row. If row equals n, I've placed all queens in the board, so I record this solution.

The key point is how to judge the cell is legal to place the queen. I use three sets to track the occupied columns and diagonals, which lets me validate a position in O of 1 time.

This runs O(n^2) time and O(1) space.

# 10. Graph

## [200. Number of Islands](https://leetcode.com/problems/number-of-islands/)

**Spoken**

The input is a 2D grid and the goal is to find the number of islands.

I'll use dfs to solve this problem.

First, we should use a loop to iterate through the grid. if we find a cell is 1, I increment the island counter.

Inside the dfs function, I first handle the base cases. If the current indices are out of bounds, or if the cell is 0, I simply return. Otherwise I will mark this cell visited by setting this cell to 0 and recursively call the dfs function for its four adjacent neighbors,

This runs O(m*n) time and O(m*n) space.

## [133. Clone Graph](https://leetcode.com/problems/clone-graph/)

**Spoken**

This input is a node and the goal is to clone the graph.

I'll use DFS to solve this problem. In this case, I need to create a map as visited marker.

Inside the recursive function, if the node is null or the node is visited, I will return imediately.Otherwise I will clone a new node, ant put it into the marker map. And then I need to iterate through the neighbors.

This run O of V+E time and O of V+E space.

# 11.Dynamic Programming

## [70. Climbing Stairs](https://leetcode.com/problems/climbing-stairs/)

**Spoken**

This is a classic dp problem.Let dp[n] be the number of ways to reach the nth step.For the base cases, dp[1] equals 1,dp[2] equals 2.

No to reach step n, we can either come from step n minus 1 or step minus 2.So the recurrence is dp[n]=dp[n-1]+dp[n-2], which is basically Fibonacci.

I can fill the array bottom-up in a single loop, which gives O(n) time and O(n) space.And since each state only depends on the previous two,I can optimize the space down to O(1) space by keeping just two variables.

## [198. House Robber](https://leetcode.com/problems/house-robber/)

**Spoken**

To solve this problem,I'm gonna use dp approach.

Let dp[n] be the maximum amount of money we can rob considering only the first n houses.

At each house, the thief has two choices: either rob this house, which means he cannot rob the previous one,so the total amount is dp[n-2]+dp[n]; or skip this house, which keeps the previous maximum dp[n-1].So the recurrence is dp[n]=Math.max(dp[n-1], dp[n-2]+nums[n]).

The base cases are dp[0]=nums[0] and dp[1]=max(nums[0],nums[1]).

We fill the array bottom-up, which is O of n time.Since each state only depends on the previous two, we can keep just two variables and drop the space to O(1).

## [322. Coin Change](https://leetcode.com/problems/coin-change/)

**Spoken**

The input is coins array and an amout. The array reresents coins of different denominations and amount is the total amout of money.

I should find the fewest number of coins that I need to make up that amount. I wll use dp to solve this problem.

First I'll create an array called minCoins, where minCoins[a] represents the fewest number of coins needed to make up the amout a.  I'll initialize minCoins[0] to 0, since it takes zero count to make up, and set others to amount+1, which acts as a sentinel value meaning not yet reachable.

And then I'll use a nested loop . The outer loop iterates over every amount from 1 to amount, and the inner loop iterates over each coin. For each coin, if the coin doesn't exceed the amout, I update the state with this transtion: minCoins[a] = min(minCoins[a], minCoins[a-coin]+1) - meaning the fewest coins for amout a is the best of either not using this coin, or using it plus the result for a-coin.

Finnaly, if minCoins[amout] is still amount+1, it means the amount is unreachable, so I return -1.Otherwise, I return minCoins[amount].

It run O(amount*coins) time, and O(amount) space.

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

**To solve this problem**, I'm gonna use **a** greedy approach. Instead of checking every single jump, I wanna figure out the farthest I can reach at each step.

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
