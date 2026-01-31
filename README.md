# ♛ N-Queens Problem – Java Implementation

## 📌 Overview
This project is a Java implementation of the N-Queens problem, a classic backtracking problem in computer science.
The goal is to place N queens on an N×N chessboard such that no two queens attack each other.

## This program:
Finds all safe arrangements of queens
Uses backtracking to explore valid positions
Prints the board configuration for each valid solution

## 🧠 Problem Explanation
In chess, a queen can attack:
Horizontally (same row)
Vertically (same column)
Diagonally
The challenge is to place N queens so that none of them share the same row, column, or diagonal.

## ⚙️ Approach Used
Backtracking Algorithm
Place queens row by row
For each cell, check if placing a queen is safe
If safe → place queen and move to next row
If not → backtrack and try another position

## 🛡️ Safety Check Conditions
A queen placement is considered safe if:
No queen exists in the same column
No queen exists in the upper-left diagonal
No queen exists in the upper-right diagonal

## 📂 Project Structure
N-Queens/
│
├── NQueens.java      # Main Java source file
├── README.md         # Project documentation

▶️ How to Run the Program
1️⃣ Clone the Repository
git clone https://github.com/Gayatri-chippawar/Nqueens_Problem
cd n-queens-java

2️⃣ Compile the Java File
javac NQueens.java

3️⃣ Run the Program
java NQueens

## 🖥️ Sample Output
For N = 4, the output will look like:
. Q . .
. . . Q
Q . . .
. . Q .

----------------
. . Q .
Q . . .
. . . Q
. Q . .


Q → Queen placed safely
. → Empty cell
Each block represents one valid solution.

## 📈 Features
Written in pure Java
Easy to understand and beginner-friendly
Prints all possible safe arrangements
Demonstrates recursion & backtracking

## 🚀 Future Improvements (Optional)
Take N as user input
Count total number of solutions
Display solutions in GUI or chessboard format
Optimize using bit manipulation

## 👩‍💻 Author
Gayatri Chippawar
Feel free to fork, star ⭐, or contribute!
