# MD-penjelasan
Penjelasan tentang tugas codingan teori bahasa dan automata 

## **1. function check(str)**

Bikin fungsi bernama **check**, dan dia butuh sebuah **string** sebagai input.
Input itu disimpen di variabel parameter bernama `str`.

---

## **2. const stack = []**

Bikin array kosong.
Array ini bakal jadi **penanda berapa banyak buka kurung `(` yang muncul**.

---

## **3. Looping karakter satu per satu**

`for (let i = 0; i < str.length; i++) { ... }`

Artinya:

* Cek semua karakter dari index 0 sampe ujung string.* 

---

## **4. let char = str[i]**

Nyimpen karakter yang lagi dicek ke variabel `char`.

Ini biar gampang dicek di dalam if.

`str[i]` ngambil karakter ke-i.

Contoh `a(b)c`:

| Loop | i | str[i] |
| ---- | - | ------ |
| 1    | 0 | `a`    |
| 2    | 1 | `(`    |
| 3    | 2 | `b`    |
| 4    | 3 | `)`    |
| 5    | 4 | `c`    |

---

## **5. Alternatif lebih simpel**

`for (let char of str)`

Ini versi clean.
Gak butuh index.
Langsung dapet karakter.

Dan fungsinya **100% sama**.

---

## **6. If (char === '(')**

Kalo karakter yang lagi dibaca adalah buka kurung:

```js
stack.push('x');
```

Maksudnya:

* Tambahin penanda.
* Karena 1 buka kurung harus diimbangi sama 1 tutup kurung.

Contoh:
`a((b)c` → stack jadi:

```
["x", "x"]
```

Yang juga udah bener.

---

## **7. else if (char === ')')**


✔ Artinya **“cuma jalan kalau char adalah ')'”**.

Masalah buka kurung itu dicek di dalam kondisi:

```js
if (stack.length === 0) return false;
```

Jadi revisi:

* Kalau kita ketemu `)`
* dan tidak ada satupun `(` yang tersimpan di stack
* maka string invalid.

---

## **8. stack.pop()**

Hapus satu penanda, karena satu tutup kurung nutup satu buka kurung.

Kalau `(()())` maka push-pop-nya seimbang.

Bener.

---

## **9. return stack.length === 0**

Di akhir, kita cek:

* Kalau stack kosong → semua buka kurung sudah ditutup → **valid**
* Kalau masih ada sisa → masih ada `(` yang belum punya pasangan → **invalid**

***Fix dan Bener.***

---

# **VERSI PENJELASAN PALING CLARITY**

Gue bikin ulang biar super jelas:

---

# **VERSI FINAL REVISI**

(Ini yang paling clean dan gak salah)

### **Penjelasan**

1. Buat fungsi `check(str)` yang menerima string sebagai input.
2. Siapkan `stack` untuk nyimpen penanda buka kurung.
3. Loop semua karakter satu per satu.
4. Jika ketemu:

   * `'('` → taruh penanda ke stack.
   * `')'` → cek apakah stack kosong:

     * kalau kosong → invalid → return false.
     * kalau tidak kosong → pop satu penanda.
5. Setelah loop selesai:

   * jika stack kosong → kurung seimbang → return true.
   * jika stack tidak kosong → masih ada `(` sisa → return false.

---

# **VERSI CODE CLEAN**

```js
function check(str) {
  const stack = [];

  // Loop setiap karakter
  for (let char of str) {
    
    // Kalau buka kurung, tambahin penanda
    if (char === '(') {
      stack.push('x');
    }

    // Kalau tutup kurung
    else if (char === ')') {

      // Tapi kalau belum ada buka kurung, ini invalid
      if (stack.length === 0) {
        return false;
      }

      // Hapus satu penanda buka kurung
      stack.pop();
    }
  }

  // Kalau stack kosong, berarti semua sudah ditutup
  return stack.length === 0;
}

const result = check("a(b)c");
console.log(result);
```

---
