# Bitap (Shift-And)

Pattern matching بالـ `bitset`، وكل حرف في الـ pattern ممكن يقبل أكتر من حرف.

**المحتويات**

1. When to Use

---

## When to Use

- الحرف في الـ pattern يقبل مجموعة حروف (mappings, wildcards, classes). ده اللي بيبوظ KMP و Rabin-Karp.
- الـ brute force ميعديش: `n * m` أكبر من حوالي `1e9`. لو `<= 1e8` استخدم brute force.
- لو `n * m` أكبر من حوالي `1e11` استخدم FFT.
- لو الـ pattern ثابت من غير مرونة استخدم KMP أو Z-function.

- `allow(a, b)`: الحرف `a` في الـ pattern يقبل `b` (قبل `build`).
- `build(pat)`: `O(m * A)`.
- `find(text)`: أول مكان match أو `-1`، في `O(n * M / 64)`، فخلي `M` على قد أقصى pattern.

**خلي بالك:** الحروف ASCII بس، والـ pattern مش فاضي، ولو فيه أكتر من test case صفّر `ok`.

```cpp
#include <bits/stdc++.h>
using namespace std;

const int M = 100005;            // أقصى طول للـ pattern
const int A = 128;               // حجم الـ alphabet

bitset<M> mask[A];
bool ok[A][A];                   // ok[a][b] = a ينفع يتبدل بـ b
int m;

void allow(char a, char b) { ok[(int)a][(int)b] = true; }

void build(const string& pat) {
  m = pat.size();
  for (int c = 0; c < A; c++) mask[c].reset();
  for (int j = 0; j < m; j++)
    for (int c = 0; c < A; c++)
      if (pat[j] == c || ok[(int)pat[j]][c]) mask[c][j] = 1;
}

int find(const string& text) {
  bitset<M> state;
  for (int i = 0; i < (int)text.size(); i++) {
    state <<= 1;                 // كل المحاولات تتقدم خطوة
    state[0] = 1;                // محاولة جديدة تبدأ
    state &= mask[(int)text[i]]; // نشيل اللي الحرف مش مناسبها
    if (state[m - 1]) return i - m + 1;
  }
  return -1;
}
```
