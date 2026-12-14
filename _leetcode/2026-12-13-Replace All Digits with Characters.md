---
date: 2026-12-13
categories: [leetcode]
title: Replace All Digits with Characters
published: true
layout: post
author: 陈家辉
tags:
- algorithm

---

## Question

- [1844. Replace All Digits with Characters](https://leetcode.com/problems/replace-all-digits-with-characters/)

  You are given a **0-indexed** string `s` that has lowercase English letters in its **even** indices and digits in its **odd** indices.

  You must perform an operation `shift(c, x)`, where `c` is a character and `x` is a digit, that returns the `xth` character after `c`.

  - For example, `shift('a', 5) = 'f'` and `shift('x', 0) = 'x'`.

  For every **odd** index `i`, you want to replace the digit `s[i]` with the result of the `shift(s[i-1], s[i])` operation.

  Return `s` after replacing all digits. It is **guaranteed** that `shift(s[i-1], s[i])` will never exceed `'z'`.

  **Note** that `shift(c, x)` is **not** a preloaded function, but an operation *to be implemented* as part of the solution.
  
   
  
  **Example 1:**
  
  ```
  Input: s = "a1c1e1"
  Output: "abcdef"
  Explanation: The digits are replaced as follows:
  - s[1] -> shift('a',1) = 'b'
  - s[3] -> shift('c',1) = 'd'
  - s[5] -> shift('e',1) = 'f'
  ```
  
  **Example 2:**
  
  ```
  Input: s = "a1b2c3d4e"
  Output: "abbdcfdhe"
  Explanation: The digits are replaced as follows:
  - s[1] -> shift('a',1) = 'b'
  - s[3] -> shift('b',2) = 'd'
  - s[5] -> shift('c',3) = 'f'
  - s[7] -> shift('d',4) = 'h'
  ```
  
   
  
  **Constraints:**
  
  - `1 <= s.length <= 100`
  - `s` consists only of lowercase English letters and digits.
  - `shift(s[i-1], s[i]) <= 'z'` for all **odd** indices `i`.

## Spoken

Since the input is a string, I'll convert it to a char array first. Then I will iterate through the string with a step of two, and replace the characters at odd indices with the shifted results. This runs in O of n time and O of 1 space.

## Approach



## Code



```java
class Solution {
    public String replaceDigits(String s) {
        char[] charArray = s.toCharArray();
        char base = '0';
        for(int i=0; i+1<charArray.length; i=i+2){
            charArray[i+1] = (char)(charArray[i] + charArray[i+1]-base);
        }
        return new String(charArray);
    }
}
```





