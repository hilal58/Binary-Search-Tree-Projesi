# Binary-Search-Tree-Projesi
---



## Verilen Dizi
[7, 5, 1, 8, 3, 6, 0, 9, 4, 2]

## Binary Search Tree Kuralları
- Sol alt ağaçtaki değerler root’tan küçüktür.
- Sağ alt ağaçtaki değerler root’tan büyüktür.
- Elemanlar dizi sırasına göre ağaca eklenir.

---

## Aşamalar

1. **7** → Root olarak belirlenir.

2. **5**  
   - 5 < 7 → root’un soluna eklenir.

3. **1**  
   - 1 < 7 → sola  
   - 1 < 5 → 5’in soluna eklenir.

4. **8**  
   - 8 > 7 → root’un sağına eklenir.

5. **3**  
   - 3 < 7 → sola  
   - 3 < 5 → sola  
   - 3 > 1 → 1’in sağına eklenir.

6. **6**  
   - 6 < 7 → sola  
   - 6 > 5 → 5’in sağına eklenir.

7. **0**  
   - 0 < 7 → sola  
   - 0 < 5 → sola  
   - 0 < 1 → 1’in soluna eklenir.

8. **9**  
   - 9 > 7 → sağa  
   - 9 > 8 → 8’in sağına eklenir.

9. **4**  
   - 4 < 7 → sola  
   - 4 < 5 → sola  
   - 4 > 1 → sağa  
   - 4 > 3 → 3’ün sağına eklenir.

10. **2**  
    - 2 < 7 → sola  
    - 2 < 5 → sola  
    - 2 > 1 → sağa  
    - 2 < 3 → 3’ün soluna eklenir.

---
      7
    /   \
   5     8
  / \     \
 1   6     9
/ \


## Oluşan Binary Search Tree

