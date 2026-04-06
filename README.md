# CSC483-Algorithms-Assignment-U2022-5570086

**Course:** CSC 483.1 - Algorithms Analysis and Design  
**Student:** Amafor Divine | U2022/5570086
**Session:** 2025/2026

---

## What's in here

```
src/
  search/               Entry for Question 1
    Product.java
    SearchAlgorithms.java
    HybridIndex.java
    SearchBenchmark.java
  sorting/              Question 2C Entry
    SortAlgorithms.java
    SortBenchmark.java
data/
  products_sample.csv   sample dataset
```

---

## How to compile and run

Open a terminal and navigate to the project root folder (where `src/` is).

**Compile:**
```bash
javac src/search/*.java
javac src/sorting/*.java
```

**Run Question 1 benchmark (search performance):**
```bash
java -cp src search.SearchBenchmark
```

**Run Question 2C benchmark (sorting comparison):**
```bash
java -cp src sorting.SortBenchmark
```

---

