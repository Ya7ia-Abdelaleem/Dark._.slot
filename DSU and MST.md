# DSU, MST, Offline DSU

الأجزاء التلاتة دول program واحد: انسخهم ورا بعض بالترتيب. الشرح التفصيلي والأمثلة في الـ comments.

**المحتويات**

1. DSU (Disjoint Set Union)
2. MST (Kruskal)
3. Offline DSU

---

## DSU (Disjoint Set Union)

**استخدمه امتى:** بتوصل عناصر ببعض وبتسأل هل اتنين في نفس المجموعة. تقريبًا `O(1)` للعملية.

```cpp
#include <bits/stdc++.h>
using namespace std;

/* =====================================================================
   1. DSU  (Disjoint Set Union)
   =====================================================================
   امتى استخدمه؟
     لما يكون عندي عناصر بتتوصل ببعض، وعايز اعرف:
     هل دول في نفس المجموعة؟ والمجموعة حجمها كام؟
     (بيضيف وصلات بس، مبيعرفش يمسحها)

   الفكرة:
     كل مجموعة عبارة عن شجرة، وليها كبير واحد (root) بيمثلها.
     par[u] = ابو u في الشجرة، ولو par[u] == u يبقى هو الـ root.

   حركتين بيخلوه سريع:
     1) path compression : وانا طالع للـ root بوصل كل node عليه على طول.
     2) union by size    : المجموعة الصغيرة بتتعلق تحت الكبيرة.

   مثال (n = 5):
     البداية      : {1} {2} {3} {4} {5}     comps = 5
     merge(1, 2)  : {1,2} {3} {4} {5}       comps = 4
     merge(3, 4)  : {1,2} {3,4} {5}         comps = 3
     merge(2, 4)  : {1,2,3,4} {5}           comps = 2
     same(1, 3) = true ,  size(4) = 4

   الاستخدام:
     DSU d(n);          تنفع 0-indexed او 1-indexed
     d.merge(u, v);     بترجع true لو كانوا منفصلين واتوصلوا
     d.merge(u, v, w);  نفس الحاجة وبتسجل وزن الـ edge
     d.same(u, v);      هل في نفس المجموعة؟
     d.size(u);         عدد عناصر مجموعة u
     d.getMin(u);       اقل w دخل المجموعة (INT_MAX = مفيش)
     d.comps;           عدد المجموعات

   Time: تقريبا O(1) لكل عملية
   ===================================================================== */
struct DSU {
    vector<int> par, sz, mn;
    int comps;

    DSU(int n) : par(n + 1), sz(n + 1, 1), mn(n + 1, INT_MAX), comps(n) {
        iota(par.begin(), par.end(), 0);        // كل واحد ابو نفسه
    }

    int find(int u) {
        if (par[u] == u) return u;              // وصلت للـ root
        return par[u] = find(par[u]);           // path compression
    }

    bool merge(int u, int v, int w = INT_MAX) {
        u = find(u), v = find(v);               // من هنا u و v هما الـ roots
        if (u == v) {                           // اصلا متوصلين (cycle)
            mn[u] = min(mn[u], w);              // بس الوزن لسه بيتحسب
            return false;
        }
        if (sz[u] < sz[v]) swap(u, v);          // خلي u هو الكبير
        par[v] = u;                             // علق الصغير تحت الكبير
        sz[u] += sz[v];
        mn[u] = min({mn[u], mn[v], w});
        comps--;
        return true;
    }

    bool same(int u, int v) { return find(u) == find(v); }
    int size(int u) { return sz[find(u)]; }
    int getMin(int u) { return mn[find(u)]; }
};
```

---

## MST (Kruskal)

**استخدمه امتى:** توصل كل الـ nodes بأقل تكلفة. `O(m log m)`. محتاج `DSU` اللي فوق.

```cpp
/* =====================================================================
   2. MST  (Minimum Spanning Tree) - Kruskal
   =====================================================================
   امتى استخدمه؟
     عايز اوصل كل الـ nodes ببعض باقل تكلفة ممكنة.
     الناتج شجرة فيها n-1 edge.

   الفكرة (greedy):
     1) رتب الـ edges من الارخص للاغلى.
     2) خد الـ edge لو بتوصل مجموعتين مختلفين (merge رجعت true).
     3) لو الطرفين متوصلين اصلا سيبها، عشان هتعمل cycle.

   مثال (n = 3):
     edges: (1-2, w=1)  (2-3, w=2)  (1-3, w=3)
     1-2  ناخدها    cost = 1
     2-3  ناخدها    cost = 3
     1-3  نسيبها    (متوصلين خلاص)
     الاجابة = 3

   الاستخدام:
     kruskal(n, edges)   بترجع التكلفة، او -1 لو الجراف مش connected

   خلي بالك:
     - لو فيه اوزان سالبة، -1 ممكن تكون اجابة حقيقية،
       ساعتها اتاكد من d.comps > 1 بدل -1.
     - لو عايز Maximum spanning tree اقلب الترتيب لـ a.w > b.w
     - cost لازم long long.

   Time: O(m log m)
   ===================================================================== */
struct Edge {
    int u, v, w;
};

long long kruskal(int n, vector<Edge> edges) {
    sort(edges.begin(), edges.end(),
         [](const Edge &a, const Edge &b) { return a.w < b.w; });   // الارخص الاول

    DSU d(n);
    long long cost = 0;
    for (auto &[u, v, w] : edges)
        if (d.merge(u, v))                      // وصلت مجموعتين؟ خدها
            cost += w;

    return d.comps == 1 ? cost : -1;            // لازم الكل يبقى مجموعة واحدة
}
```

---

## Offline DSU

**استخدمه امتى:** الـ queries كلها معروفة من الأول وكل واحدة بشرط على وزن الـ edge. `O((m + q) log(m + q))`. محتاج `DSU` و `Edge` اللي فوق.

```cpp
/* =====================================================================
   3. Offline DSU
   =====================================================================
   امتى استخدمه؟
     كل query بتقول: "استخدم بس الـ edges اللي وزنها >= k"
     وكل الـ queries معروفة من الاول (offline).

   المشكلة:
     لو عملت DSU جديد لكل query هيبقى O(q * m) وده بطيء.

   الفكرة:
     رتب الـ queries من الـ k الكبير للصغير.
     كل ما k تقل، edges جديدة بتبقى مسموحة، ومفيش edge بتتشال.
     يعني بضيف بس، وده بالظبط اللي الـ DSU بيعرف يعمله.
     واحفظ الترتيب الاصلي عشان اطبع الاجابات بيه.

   مثال (MooTube):
     edges:   (1-2, 3)  (2-3, 2)  (2-4, 4)
     queries {k, v}:  {1, 2}  {4, 1}  {3, 1}

     بالترتيب من الـ k الكبير:
     k=4 : ضيف 2-4            {2,4} {1} {3}     v=1  الاجابة 0
     k=3 : ضيف 1-2            {1,2,4} {3}       v=1  الاجابة 2
     k=1 : ضيف 2-3            {1,2,3,4}         v=2  الاجابة 3
     الطباعة بالترتيب الاصلي: 3 0 2

   الاستخدام:
     offlineQueries(n, edges, queries)    كل query = {k, v}
     بترجع لكل query: v يقدر يوصل لكام node غيره

   خلي بالك:
     - لو السؤال مختلف، غير سطر ans[i] بس.
     - لو الشرط w <= k : رتب الاتنين من الصغير للكبير
       وخلي شرط الـ while يبقى w <= k.

   Time: O((m + q) log(m + q))
   ===================================================================== */
vector<int> offlineQueries(int n, vector<Edge> edges,
                           const vector<pair<int, int>> &queries) {
    int q = queries.size(), m = edges.size();

    // 1) الـ edges من الاكبر للاصغر
    sort(edges.begin(), edges.end(),
         [](const Edge &a, const Edge &b) { return a.w > b.w; });

    // 2) برتب ارقام الـ queries مش الـ queries نفسها، عشان مضيعش مكانها
    vector<int> order(q), ans(q);
    iota(order.begin(), order.end(), 0);
    sort(order.begin(), order.end(),
         [&](int a, int b) { return queries[a].first > queries[b].first; });

    DSU d(n);
    int j = 0;                                  // اول edge لسه متضافتش
    for (int i : order) {
        auto [k, v] = queries[i];

        // 3) ضيف كل edge بقت مسموحة
        while (j < m && edges[j].w >= k) {
            d.merge(edges[j].u, edges[j].v);
            j++;
        }

        // 4) جاوب، وحط الاجابة في مكانها الاصلي
        ans[i] = d.size(v) - 1;                 // -1 عشان منعدش v نفسه
    }
    return ans;
}

/* =====================================================================
   Example main (USACO MooTube)
   =====================================================================
   Input:                 Output:
     4 3                    3
     1 2 3                  0
     2 3 2                  2
     2 4 4
     1 2
     4 1
     3 1

   على USACO ضيف:
     freopen("mootube.in", "r", stdin);
     freopen("mootube.out", "w", stdout);
   ===================================================================== */
int main() {
    ios::sync_with_stdio(0); cin.tie(0);
    int n, q;
    cin >> n >> q;
    vector<Edge> edges(n - 1);
    for (auto &[u, v, w] : edges) cin >> u >> v >> w;
    vector<pair<int, int>> queries(q);
    for (auto &[k, v] : queries) cin >> k >> v;
    for (int x : offlineQueries(n, edges, queries)) cout << x << '\n';
}
```
