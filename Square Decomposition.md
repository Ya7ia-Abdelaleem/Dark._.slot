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

---

# التكنيك التاني: قيم مجموعها ≤ n

**استخدمه امتى:** الشرط رابط قيمة الرقم بعدد ظهوره. زي: "كام رقم `x` بيظهر `x` مرة بالظبط في الرينج `[l, r]`؟" (Codeforces 220B, Little Elephant and Array).

## الفكرة

الرقم `x` مستحيل يبقى إجابة في أي رينج إلا لو ظهر في المصفوفة **كلها** `x` مرة على الأقل. دول بس الـ **candidates**.

## ليه عددهم قليل؟

رتب الـ candidates: `x1 < x2 < ... < xk`. دول أعداد موجبة مختلفة، يبقى `xi >= i`. وكل `xi` واخد `xi` مكان على الأقل في المصفوفة:

```text
1 + 2 + ... + k  <=  x1 + x2 + ... + xk  <=  n
k(k+1)/2 <= n
k <= sqrt(2n)          // n = 1e5  ->  k <= 446
```

يعني بدل قيم لحد `1e9`، عندك أقل من 450 رقم بس.

## الحل

1. عد الظهور، وأي `x` عداده وصل `x` ضيفه للـ candidates.
2. `sort`، والـ id هو مكان الرقم (`lower_bound`).
3. `pref[i][j]` = عدد ظهور الـ candidate رقم `j` في أول `i` عنصر.
4. كل query: لف على الـ candidates، ولو `pref[r][j] - pref[l-1][j] == cand[j]` زود الإجابة.

**الوقت:** `O((n + m) * sqrt(2n))`  |  **الميموري:** `O(n * sqrt(2n))`

**خلي بالك:**

- `lower_bound` بترجع مكان حتى لو الرقم مش candidate، فلازم تتأكد `cand[k] == a[i]`.
- `pref` لازم `int` مش `long long`، كده حوالي 180MB بدل 360MB.

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n, m;
    cin >> n >> m;
    vector<int> a(n), cand;
    map<int, int> frq;
    for (int &x : a) {
        cin >> x;
        if (++frq[x] == x) cand.push_back(x);
    }
    sort(cand.begin(), cand.end());
    int K = cand.size();

    vector<vector<int>> pref(n + 1, vector<int>(K, 0));
    for (int i = 0; i < n; i++) {
        pref[i + 1] = pref[i];
        int k = lower_bound(cand.begin(), cand.end(), a[i]) - cand.begin();
        if (k < K && cand[k] == a[i]) pref[i + 1][k]++;
    }

    while (m--) {
        int l, r, ans = 0;
        cin >> l >> r;
        for (int j = 0; j < K; j++)
            if (pref[r][j] - pref[l - 1][j] == cand[j]) ans++;
        cout << ans << '\n';
    }
}
```

---

# التكنيك التالت: Mo's Algorithm

**استخدمه امتى:** queries على رينج `[l, r]`، كلها معروفة من الأول (offline)، ومفيش updates، وتقدر تضيف أو تشيل عنصر من الرينج بسرعة.

## الفكرة

بدل ما تحسب كل query من الصفر، سيب مؤشرين `l` و `r` على الرينج الحالي، وحركهم خطوة خطوة للـ query اللي بعدها. والمهم ترتب الـ queries بحيث المؤشرين يتحركوا أقل حاجة.

## الترتيب (السورت)

`sort` مبتعرفش تقارن struct لوحدها، فبنكتب `operator<` وهي بتناديه كل ما تحب تعرف مين قبل مين.

1. **الأولوية الأولى: بلوك الـ `l`**، يعني `l / SQ`. البلوك الأصغر ييجي الأول.
2. **الأولوية التانية: الـ `r`**، وبتتقارن بس لو الاتنين في نفس البلوك.

| رقم البلوك `l / SQ` | ترتيب الـ `r` |
|---|---|
| زوجي (0, 2, 4, ...) | من الكبير للصغير |
| فردي (1, 3, 5, ...) | من الصغير للكبير |

## الزجزاج

لو الـ `r` دايماً من الصغير للكبير، كل بلوك جديد هيرجّع `r` من آخر المصفوفة لأولها على الفاضي. بالزجزاج، `r` بينزل في بلوك ويطلع في اللي بعده، فبيكمل من مكانه.

## المؤشرين بيبدأوا وبيمشوا ازاي

البداية `l = 0` و `r = -1`، يعني رينج فاضي.

| الشرط | المعنى | العملية |
|---|---|---|
| `l > lq` | وسّع من الشمال | `add(--l)`: حرك الأول وبعدين ضيف |
| `r < rq` | وسّع من اليمين | `add(++r)`: حرك الأول وبعدين ضيف |
| `l < lq` | ضيّق من الشمال | `del(l++)`: شيل وبعدين حرك |
| `r > rq` | ضيّق من اليمين | `del(r--)`: شيل وبعدين حرك |

بنوسّع الأول وبعدين نضيّق، عشان الرينج ميبقاش مقلوب في النص.

## الإجابة بتتحدث ازاي

`sum` هو عدد الأرقام اللي `frq[x] == x` دلوقتي. في `add` و `del`:

1. لو الرقم كان محسوب، اطرحه.
2. غير عداده.
3. لو بقى محسوب، ضيفه.

كده كل خطوة `O(1)` في المتوسط. والإجابة بتتحط في `ans[id]` عشان تطبع بترتيب الـ input.

## الكود

```cpp
#include <bits/stdc++.h>
using namespace std;
#define db long double
#define int long long
const int SQ = 450;
int sum (int n) {
    return ((n + 1) * n ) / 2;
}

struct query{
    int l, r, id;
    bool operator<(query &other) {
        if(l / SQ != other.l / SQ) return l / SQ < other.l / SQ;
        return (l / SQ & 1 ? r < other.r : r > other.r);
    }
};
void burn() {
    int n, q; cin >> n >> q;
    vector<int> v(n);
    for(auto &i : v)cin >> i;
    vector<query> vq(q);
    for(int i = 0; i < q; ++i) {
        cin >> vq[i].l >> vq[i].r;
        vq[i].id = i;
        vq[i].l--; vq[i].r--;
    }
    int sum{};
    unordered_map<int, int> frq; 
    auto add = [&](int x)->void {
        sum -= (frq[v[x]] == v[x]);
        frq[v[x]]++;
        sum += (frq[v[x]] == v[x]);
    };
    auto del = [&](int x)-> void {
       sum -= (frq[v[x]] == v[x]);
        frq[v[x]]--;
        sum += (frq[v[x]] == v[x]);
    };
    auto query = [&]() -> int {
       return sum;
    };
    sort(vq.begin(), vq.end());
    vector<int> ans(q);
    int l{}, r = -1;
    for(auto &[lq, rq, id] : vq) {
        while(l > lq)add(--l);
        while(r < rq)add(++r);
        while(l < lq)del(l++);
        while(r > rq)del(r--);
        ans[id] = query();
    }
    for(auto &i : ans)cout << i << endl;
}

signed main() {
    int t = 1; //cin >> t;
    while(t--) {
        burn();
        // cout << endl;
    }
}
```

**الوقت:** `O((n + q) * sqrt(n))` حركة  |  **الميموري:** `O(n + q)`

**تحسينات لو محتاج:**

- `operator<` الأحسن تبقى `const`: `bool operator<(const query &other) const`.
- `unordered_map` بطيئة وممكن تتعمل لها hack. استخدم array حجمها `n + 1` وتجاهل أي قيمة أكبر من `n`.

