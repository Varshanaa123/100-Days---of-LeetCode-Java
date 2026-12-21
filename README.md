# 100-Days---of-LeetCode-Java
My 100 days of coding challenge to improve java programming and Data Structures and algorithm through LeetCode

Day 01 – Two Sum

LeetCode Problem: #1

Topic: Array, HashMap

Language: Java

Difficulty: Easy

Problem

Given an array of integers and a target value, return the indices of two numbers whose sum equals the target.

Approach: HashMap

1. Create a HashMap to store numbers and their indices.
2. Calculate the complement of the current number.
3. Check whether the complement exists in the HashMap.
4. If found, print both indices.
5. Otherwise, store the current number and its index.

Example

Input: nums = [2, 7, 11, 15], target = 9

Output: Indices: 0, 1

Time Complexity

O(n)

Space Complexity

O(n)

Status

Completed
--------------------------------------------------
Day 03 – Remove Duplicates from Sorted Array

LeetCode Problem: #26

Topic: Arrays, Two Pointers

Language: Java

Difficulty: Easy

Problem

Given a sorted array, remove duplicates in-place so that each element appears only once.

Approach: Two Pointers

1. Initialize the second pointer at index 0.
2. Traverse the array using the first pointer.
3. Compare the current element with the element at the second pointer.
4. If they are different, move the second pointer forward.
5. Replace the next position with the current element.
6. Print the unique elements.

Example

Input: [1, 1, 2, 2, 3]

Output: [1, 2, 3]

Number of unique elements: 3

Time Complexity

O(n)

Space Complexity

O(1)

Status

Completed
