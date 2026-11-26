Python Vector SpaceA lightweight, pure-Python implementation of an $n$-dimensional Euclidean vector space built to explore Python's data model and special (dunder) methods.FeaturesArithmetic Operations: Vector addition (+), subtraction (-), and scalar multiplication (*) via __add__, __sub__, __mul__, and __rmul__.Vector Math: Dot product calculation (@ operator via __matmul__) and Euclidean magnitude (abs() via __abs__).Comparisons & Truthiness: Equality checks (__eq__) and boolean evaluation (__bool__) to distinguish zero vectors.Container & String Protocols: Indexing and iteration (__getitem__, __iter__, __len__), alongside developer-friendly (__repr__) and readable (__str__) formatting.Usagefrom vector import Vector

# Initialize 3D vectors
v1 = Vector(2, 4, 6)
v2 = Vector(1, 2, 3)

# Arithmetic & Dot Product
print(v1 + v2)      # Vector(3, 6, 9)
print(v1 - v2)      # Vector(1, 2, 3)
print(v1 * 2)       # Vector(4, 8, 12)
print(v1 @ v2)      # 28

# Magnitude & Dimensions
print(abs(v2))      # 3.7416573867739413
print(len(v1))      # 3
print(v1[0])        # 2
RequirementsPython 3.8+ (uses only the standard library)# Learn-special-methods-by-building-vector-space
