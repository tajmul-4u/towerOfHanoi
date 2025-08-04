# 🗼 Tower of Hanoi Solver in C++

This project demonstrates the **Tower of Hanoi** problem solved using **recursive logic** in C++. It prints the step-by-step movement of disks from the source rod to the destination rod.

---

## 📌 Problem Statement

The Tower of Hanoi is a mathematical puzzle involving **three rods** and **n disks** of different sizes, stacked in decreasing size on one rod.  
The goal is to move the entire stack to another rod following these rules:

1. Only one disk can be moved at a time.
2. Only the top disk of any stack can be moved.
3. A larger disk cannot be placed on top of a smaller disk.

---

## 🧠 Recursive Logic

To move `n` disks from rod `A` to rod `C` using rod `B`:

1. Move `n - 1` disks from `A` to `B` using `C`
2. Move the largest disk (`n`) from `A` to `C`
3. Move `n - 1` disks from `B` to `C` using `A`

---

## 🔁 Formula

Total number of moves = `2^n - 1`

For example, if `n = 3`:

Total moves = 2^3 - 1 = 7


---

## 🧾 Sample Output (n = 3)

Move disk 1 from A to C
Move disk 2 from A to B
Move disk 1 from C to B
Move disk 3 from A to C
Move disk 1 from B to A
Move disk 2 from B to C
Move disk 1 from A to C


📂 File Structure:

tower-of-hanoi-cpp/
├── hanoi.cpp         # Main source code
└── README.md         # This file


💡 Concepts Used
Recursion

Divide and Conquer

Mathematical reasoning

👨‍💻 Author
Tajmul Islam
GitHub: https://github.com/tajmul-4u