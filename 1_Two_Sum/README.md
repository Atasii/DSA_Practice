# 🟦 Two Sum

**Difficulty:** 🟢 Easy

---

## 📘 Problem Statement

Given an array of integers `nums` and an integer `target`, return _indices of the two numbers such that they add up to target_.

- You may assume that each input would have **exactly one solution**
- You may **not use the same element twice**
- You can return the answer in **any order**

---

## 🧾 Examples

### 🔹 Example 1

```text
Input: nums = [2,7,11,15], target = 9
Output: [0,1]
Explanation: nums[0] + nums[1] = 2 + 7 = 9
```

---

### 🔹 Example 2

```text
Input: nums = [3,2,4], target = 6
Output: [1,2]
```

---

### 🔹 Example 3

```text
Input: nums = [3,3], target = 6
Output: [0,1]
```

---

## ⚙️ Constraints

- `2 <= nums.length <= 10^4`
- `-10^9 <= nums[i] <= 10^9`
- `-10^9 <= target <= 10^9`
- Only **one valid answer** exists

---

## 🚀 Approach

### 🔹 Brute Force

- Use two loops to check every pair
- If sum equals target → return indices

---

## ⏱️ Complexity

- **Time:** O(n²)
- **Space:** O(1)

---

## 📌 Notes

- This is a **brute-force approach**
- Can be optimized to **O(n)** using a hashmap

---

## 📊 Status

✅ Solved
🚧 Optimization in progress

---
