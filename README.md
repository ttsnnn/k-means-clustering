# K-Means Clustering

Implementation of the K-means clustering algorithm using Lloyd's algorithm in Python.
This project was developed as part of the university course **"Technologies for Data Structure Discovery"** (Laboratory Work №1 — Clustering).

## Overview

The project implements the K-means algorithm for grouping two-dimensional datasets into *k* clusters based on the Euclidean distance between data points and cluster centers.

The implementation includes:

- Lloyd's algorithm for K-means clustering.
- Random initialization of cluster centers.
- Optional data standardization using mean and standard deviation.
- Multiple algorithm runs with different initial centers.
- Selection of the best clustering result based on the minimum objective function value (Q).
- Visualization of datasets before and after clustering.

## Technologies

- Python
- NumPy — numerical computations and data processing.
- Matplotlib — data visualization.

## Project Structure

```text
k-means-clustering/
│
├── main.py
├── 5.txt
├── 9.txt
├── 10.txt
├── 12.txt
├── 13.txt
├── 14.txt
├── 23.txt
│
└── README.md
```

## How It Works

1. Load a two-dimensional dataset from a text file.
2. Optionally standardize the data using:

   `X_new = (X - mean) / std`

3. Specify the number of clusters (*k*).
4. Randomly select initial cluster centers.
5. Assign each data point to its nearest cluster center using Euclidean distance.
6. Recalculate cluster centers as the mean of their assigned points.
7. Repeat the assignment and update steps until convergence or the maximum number of iterations is reached.
8. Calculate the objective function Q.
9. Repeat the algorithm several times and select the result with the lowest Q.

## Results and Observations

The algorithm was tested on seven two-dimensional datasets: `5.txt`, `9.txt`, `10.txt`, `12.txt`, `13.txt`, `14.txt`, and `23.txt`.

The experiments demonstrated that:

- K-means performs well on compact, approximately spherical and well-separated clusters.
- The algorithm is sensitive to the initial cluster centers, which can lead to different results across runs.
- Multiple initializations increase the probability of finding a better clustering solution.
- Standardization is useful when features have significantly different scales, but it can also negatively affect clustering when features have different levels of relevance.
- K-means struggles with non-spherical, overlapping, nested, or differently sized clusters.

## Running the Project

### 1. Clone the repository

```bash
git clone https://github.com/ttsnnn/k-means-clustering.git
cd k-means-clustering
```

### 2. Install dependencies

```bash
pip install numpy matplotlib
```

### 3. Run the program

```bash
python main.py
```

Enter the desired number of clusters (*k*) when prompted.

The program will display the original dataset and the clustering result side by side.

## Academic Context

**Course:** Technologies for Data Structure Discovery  
**Laboratory Work:** №1 — Clustering  
**Author:** Tetiana Matviichuk
