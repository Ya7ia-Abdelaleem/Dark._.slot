# Bitmask DP

الأجزاء التلاتة program واحد: انسخهم ورا بعض بالترتيب.

**المحتويات**

1. State and Operations
2. Recursive (top-down)
3. Iterative (bottom-up)

---

## State and Operations

**استخدمه امتى:** `n` صغيرة (لحد حوالي 22) والنتيجة بتعتمد على مين اتعمل قبل كده. `O(2^n * n)`.

```cpp
#include <bits/stdc++.h>
using namespace std;

/* =====================================================================
   Bitmask DP
   =====================================================================
   امتى استخدمه؟
     لما n صغيرة (لحد حوالي 22)، وعايز احسن ترتيب او احسن اختيار،
     والنتيجة بتعتمد على مين اتعمل قبل كده (مش على ترتيبهم).

   الفكرة:
     الـ state هي mask: الـ bit رقم i بواحد يعني node i اتعملت.
     الـ order مش محتاج يتخزن: popcount(mask) + 1.

   العمليات:
     (mask >> i) & 1          هل i موجودة؟
     mask | (1 << i)          ضيف i
     mask & ~(1 << i)         شيل i
     (1 << n) - 1             كله اتعمل
     __builtin_popcount(mask) عدد الواحدات

   الـ dependencies:
     pre[v] = mask فيها كل الـ parents بتوع v
     v تنفع تتضاف لو: هي لسه مش في mask، و (pre[v] & mask) == pre[v]
     خلي بالك من الاقواس: == اقوى من &

   المثال (المسألة):
     DAG، وكل node ليها score. رتبهم topological order
     بحيث مجموع score * position يبقى اكبر ما يمكن.

   Time : O(2^n * n)
   Space: O(2^n)
   لو الارقام كبيرة: خلي الـ dp و الـ memo بـ long long
   ===================================================================== */

vector<int> buildPre(int n, const vector<vector<int>>& edges) {
    vector<int> pre(n);
    for (auto &e : edges) pre[e[1]] |= (1 << e[0]);     // e[0] لازم قبل e[1]
    return pre;
}
```

---

## Recursive (top-down)

`dp(mask)` = أحسن ربح من هنا لحد الآخر.

```cpp
/* =====================================================================
   1. Recursive (top-down)
   =====================================================================
   dp(mask) = احسن ربح من هنا لحد الاخر
   البداية: dp(0)   ,   base case: dp(full) = 0
   ===================================================================== */
int maxProfitRecursive(int n, const vector<vector<int>>& edges, const vector<int>& score) {
    vector<int> pre = buildPre(n, edges);
    vector<int> memo(1 << n, -1);
    int full = (1 << n) - 1;

    function<int(int)> dp = [&](int msk) -> int {
        if (msk == full) return 0;                      // base case
        int &ret = memo[msk];
        if (ret != -1) return ret;                      // اتحسبت قبل كده
        int order = __builtin_popcount(msk) + 1;
        int best = 0;
        for (int i = 0; i < n; ++i) {
            if (msk & (1 << i)) continue;               // اتعملت خلاص
            if ((pre[i] & msk) != pre[i]) continue;     // الـ parents لسه
            best = max(best, dp(msk | (1 << i)) + order * score[i]);
        }
        return ret = best;                              // احفظ قبل ما ترجع
    };
    return dp(0);
}
```

---

## Iterative (bottom-up)

`dp[mask]` = أحسن ربح للـ nodes اللي في `mask` بس. الـ `main` بتجرب المثالين: الناتج `8 8` و `25 25`.

```cpp
/* =====================================================================
   2. Iterative (bottom-up)
   =====================================================================
   dp[mask] = احسن ربح للـ nodes اللي في mask بس
   البداية: dp[0] = 0   ,   الاجابة: dp[full]
   next دايما اكبر من msk، فنمشي من 0 لفوق
   ===================================================================== */
int maxProfitIterative(int n, const vector<vector<int>>& edges, const vector<int>& score) {
    vector<int> pre = buildPre(n, edges);
    vector<int> dp(1 << n, -1);                         // الحجم 1 << n
    dp[0] = 0;

    for (int msk = 0; msk < (1 << n); ++msk) {
        if (dp[msk] == -1) continue;                    // مفيش طريق ليها
        int order = __builtin_popcount(msk) + 1;
        for (int i = 0; i < n; ++i) {
            if (msk & (1 << i)) continue;
            if ((pre[i] & msk) != pre[i]) continue;
            int next = msk | (1 << i);
            dp[next] = max(dp[next], dp[msk] + order * score[i]);
        }
    }
    return dp[(1 << n) - 1];
}

int main() {
    // Example 1 -> 8
    cout << maxProfitRecursive(2, {{0, 1}}, {2, 3}) << ' '
         << maxProfitIterative(2, {{0, 1}}, {2, 3}) << '\n';
    // Example 2 -> 25
    cout << maxProfitRecursive(3, {{0, 1}, {0, 2}}, {1, 6, 3}) << ' '
         << maxProfitIterative(3, {{0, 1}, {0, 2}}, {1, 6, 3}) << '\n';
}
```
