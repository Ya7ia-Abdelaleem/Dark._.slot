# Square Decomposition: Heavy / Light Nodes

**استخدمه امتى:** graph فيه nodes بتتفتح وتتقفل و edges بتتضاف وتتمسح، وبتسأل: كام جار شغال عند `u`؟ كل العمليات لازم تكون معروفة من الأول (offline).

## الفكرة

نختار حد `B ≈ √(2E)`، و `E` هو عدد الـ edges المختلفة اللي هتظهر في أي وقت.

| النوع | الشرط | لما تسأل عنها | لما تتغير |
|---|---|---|---|
| **Light** | `deg < B` | لف على كل جيرانها | حدّث جيرانها الـ heavy بس |
| **Heavy** | `deg >= B` | الإجابة جاهزة في `cnt[u]` | حدّث جيرانها الـ heavy بس |

- عدد الـ heavy على الأكثر `2E / B`، فأي node ليها حوالي `√(2E)` جار heavy بالكتير.
- `deg` بيتحسب من **كل** الـ edges اللي هتظهر، فالـ node مبتتنقلش بين heavy و light.

## ليه key و id للـ edges؟

وانت بتلف على الجيران محتاج تعرف: الـ edge دي موجودة دلوقتي ولا لأ؟ البحث في `set` جوه اللوب بيزود `log` على كل جار. فبندي كل edge رقم ثابت `id`، ونسأل `alive[id]` في `O(1)`.

1. **key:** رقم واحد للزوج: `min(u,v) * (n+1) + max(u,v)`. كده `(1,3)` و `(3,1)` نفس الـ edge. لازم `long long`.
2. **id:** اعمل `sort` و `unique` لكل الـ keys، والـ id هو مكان الـ key (بـ `lower_bound`).
3. قوائم الجيران بتخزن `{neighbor, id}`، فالـ binary search بيحصل مرة في الـ add / remove بس، مش جوه اللوب.

## الاستخدام

```text
HeavyLight h(n);          // nodes من 1 لـ n ، كلهم off والـ edges كلها مش موجودة
h.declare(u, v);          // لكل edge هتظهر في أي وقت (حتى اللي موجودة من الأول)
h.build();                // مرة واحدة، بعد كل الـ declare
h.addEdge(u, v);          // اللي موجودة من الأول ضيفها هنا
h.removeEdge(u, v);
h.setOn(u, true/false);
h.query(u);               // عدد الجيران الـ on
```

**خلي بالك:**

- أي edge تديها لـ `addEdge` أو `removeEdge` لازم تكون اتعملها `declare`.
- مفيش self-loops.
- إضافة edge موجودة، أو مسح edge مش موجودة، مبيعملوش حاجة.

## التمبلت

```cpp
#include <bits/stdc++.h>
using namespace std;

struct HeavyLight {
    int n, B = 1;
    vector<long long> keys;                  // id -> key
    vector<vector<pair<int, int>>> g;        // all neighbors   {node, id}
    vector<vector<pair<int, int>>> heavy;    // heavy neighbors {node, id}
    vector<char> alive, on;                  // edge exists? / node is on?
    vector<int> cnt;                         // valid for heavy nodes only

    HeavyLight(int n) : n(n), g(n + 1), heavy(n + 1), on(n + 1, 0), cnt(n + 1, 0) {}

    long long key(int u, int v) const {
        return (long long)min(u, v) * (n + 1) + max(u, v);
    }
    int id(int u, int v) const {
        return lower_bound(keys.begin(), keys.end(), key(u, v)) - keys.begin();
    }
    bool isHeavy(int u) const { return (int)g[u].size() >= B; }

    void declare(int u, int v) { keys.push_back(key(u, v)); }

    void build() {
        sort(keys.begin(), keys.end());
        keys.erase(unique(keys.begin(), keys.end()), keys.end());
        int E = keys.size();
        B = max(1, (int)sqrt(2.0 * E));
        alive.assign(E, 0);
        for (int i = 0; i < E; i++) {
            int u = keys[i] / (n + 1), v = keys[i] % (n + 1);
            g[u].push_back({v, i});
            g[v].push_back({u, i});
        }
        for (int u = 1; u <= n; u++)
            for (auto [x, i] : g[u])
                if (isHeavy(x)) heavy[u].push_back({x, i});
    }

    // O(log E)
    void setEdge(int u, int v, bool state) {
        int i = id(u, v);
        if (alive[i] == state) return;
        alive[i] = state;
        int d = state ? 1 : -1;
        if (on[v]) cnt[u] += d;
        if (on[u]) cnt[v] += d;
    }
    void addEdge(int u, int v)    { setEdge(u, v, true); }
    void removeEdge(int u, int v) { setEdge(u, v, false); }

    // O(sqrt E)
    void setOn(int u, bool state) {
        if (on[u] == state) return;
        on[u] = state;
        int d = state ? 1 : -1;
        for (auto [x, i] : heavy[u])
            if (alive[i]) cnt[x] += d;
    }

    // O(sqrt E)
    int query(int u) const {
        if (isHeavy(u)) return cnt[u];
        int ans = 0;
        for (auto [x, i] : g[u])
            ans += alive[i] && on[x];
        return ans;
    }
};
```

**Complexity:** البناء `O(E log E)`، الـ add / remove `O(log E)`، والـ setOn / query `O(√E)`.
