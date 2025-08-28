# 📐 Linear Algebra  

Linear Algebra is the foundation of many AI/ML algorithms, especially in handling data, transformations, and optimization.  

---

## 🎯 Learning Objectives
By the end of this section, you should be able to:  
- Understand vectors and matrices and their operations.  
- Apply matrix transformations to data.  
- Work with eigenvalues and eigenvectors.  
- Use Singular Value Decomposition (SVD) in dimensionality reduction.  

---

## 📖 Core Topics
1. **Vectors**  
   - Definition, notation, and operations (addition, scalar multiplication, dot product, cross product).  
   - Applications in representing data points and directions.  

2. **Matrices**  
   - Basics: dimensions, addition, multiplication.  
   - Transpose, inverse, determinant.  
   - Applications: linear equations, transformations.  

3. **Matrix Factorization**  
   - Eigenvalues and Eigenvectors.  
   - Diagonalization.  
   - Singular Value Decomposition (SVD).  

4. **Applications in AI/ML**  
   - Dimensionality reduction (PCA).  
   - Word embeddings.  
   - Image compression.  

---

## 🧩 Examples
- Vector dot product for similarity:  
```python
import numpy as np

a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

similarity = np.dot(a, b)
print("Dot product:", similarity)
