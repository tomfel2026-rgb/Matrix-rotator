# Matrix-Rotator-Java

![Java](https://img.shields.io/badge/Java-17%2B-ED8B00?logo=openjdk&logoColor=white)
![Complexity](https://img.shields.io/badge/Complexity-O(N%5E2)-green)
![Style](https://img.shields.io/badge/Code%20Style-Google-blue)

A clean, object-oriented utility for performing **90-degree clockwise rotations** on 2D integer arrays. This project demonstrates efficient array manipulation and algorithmic logic within the JVM environment.

---

## 📐 Logic & Transformation

The rotation is achieved through a mathematical transformation of the matrix indices. For a square matrix $A$ of size $n$, the clockwise rotation is defined as:

$$A[row][col] \rightarrow A[col][n - 1 - row]$$

### The Two-Step Approach:
1.  **Transposition**: Swap elements across the main diagonal ($A[i][j] \leftrightarrow A[j][i]$).
2.  **Row Reversal**: Reverse the order of elements in each row using a two-pointer approach.

## 🚀 Features

* **Generic-ready**: Built with extensibility in mind for different numeric types.
* **In-place Optimization**: Performs the rotation without creating a secondary matrix (for square matrices).
* **Validation**: Built-in checks for null arrays and non-square (rectangular) dimensions.
* **Modern Java**: Utilizes `IntStream` where applicable for clean row processing.

## 🛠️ Usage Example

```java
MatrixRotator rotator = new MatrixRotator();
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};

rotator.rotateRight(matrix);

// Result:
// 7 4 1
// 8 5 2
// 9 6 3
