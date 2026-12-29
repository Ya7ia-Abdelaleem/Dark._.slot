# LCA and Tree Queries

Binary lifting و Euler tour، واستخداماتهم على الـ trees.

**المحتويات**

1. LCA by Binary Lifting (path query)
2. LCA by Euler Tour + Sparse Table
3. Path Min and Max
4. Count Paths Through Each Node (recursive DFS)
5. Count Paths Through Each Node (no recursion)

---

## LCA by Binary Lifting (path query)

**استخدمه امتى:** LCA، أو distance، أو `max / min` على path في tree ثابتة.

**Time:** build `O(n log n)`، وكل query `O(log n)`.

```cpp
#include <bits/stdc++.h>
using namespace std;

// ===== Tree Binary Lifting Blackbox =====
// Nodes 1-indexed, node 0 = sentinel.
// build(n, root) : O(n log n)
// LCA(u,v)       : O(log n)
// query(u,v)     : merge of edge values on path u..v
// dist(u,v)      : weighted distance (sum of weights)
// distEdges(u,v) : number of edges on path
// عشان تغير نوع الـ query غيّر T و ID و mrg بس.

const int N = 200005, LG = 18;   // LG >= log2(N) + 1
typedef int T;                   // نوع القيمة

const T ID = 0;                              // max: -INF, sum: 0, min: INF
T mrg(T a, T b) { return max(a, b); }        // TODO

vector<pair<int, T>> adj[N];     // {v, w}
int up[LG][N], lvl[N], LOG;
T dp[LG][N];
long long d[N];                  // weighted depth from root

void build(int n, int root = 1) {
  LOG = __lg(n) + 1;
  for (int i = 0; i < LOG; i++) up[i][0] = 0, dp[i][0] = ID;  // sentinel
  vector<int> q = {root};
  up[0][root] = 0; dp[0][root] = ID; lvl[root] = 0; d[root] = 0;
  for (int h = 0; h < (int)q.size(); h++) {
    int u = q[h];
    for (int i = 1; i < LOG; i++) {
      up[i][u] = up[i - 1][up[i - 1][u]];
      dp[i][u] = mrg(dp[i - 1][u], dp[i - 1][up[i - 1][u]]);
    }
    for (auto [v, w] : adj[u]) {
      if (v == up[0][u]) continue;
      up[0][v] = u; dp[0][v] = w;
      lvl[v] = lvl[u] + 1;
      d[v] = d[u] + w;
      q.push_back(v);
    }
  }
}

int LCA(int u, int v) {
  if (lvl[u] < lvl[v]) swap(u, v);
  int diff = lvl[u] - lvl[v];
  for (int i = 0; diff; diff >>= 1, ++i)
    if (diff & 1) u = up[i][u];
  if (u == v) return u;
  for (int i = LOG - 1; i >= 0; i--)
    if (up[i][u] != up[i][v]) u = up[i][u], v = up[i][v];
  return up[0][u];
}

T query(int u, int v) {
  if (lvl[u] < lvl[v]) swap(u, v);
  T res = ID;
  int diff = lvl[u] - lvl[v];
  for (int i = 0; diff; ++i, diff >>= 1)
    if (diff & 1) res = mrg(res, dp[i][u]), u = up[i][u];
  if (u == v) return res;
  for (int i = LOG - 1; i >= 0; i--)
    if (up[i][u] != up[i][v]) {
      res = mrg(res, mrg(dp[i][u], dp[i][v]));
      u = up[i][u], v = up[i][v];
    }
  return mrg(res, mrg(dp[0][u], dp[0][v]));
}

long long dist(int u, int v) {
  return d[u] + d[v] - 2 * d[LCA(u, v)];
}

int distEdges(int u, int v) {
  return lvl[u] + lvl[v] - 2 * lvl[LCA(u, v)];
}

int kth(int u, int k) {
  if (k > lvl[u]) return 0;
  for (int i = 0; k; ++i, k >>= 1)
    if (k & 1) u = up[i][u];
  return u;
}

// ===== Example =====
// Input:  n q
//         n-1 lines: u v w
//         q lines:   u v
// Output: for each query: LCA, path-max, weighted dist, edges dist
int main() {
  ios::sync_with_stdio(0); cin.tie(0);
  int n, q;
  cin >> n >> q;
  for (int i = 0; i < n - 1; i++) {
    int u, v; T w;
    cin >> u >> v >> w;
    adj[u].push_back({v, w});
    adj[v].push_back({u, w});
  }
  build(n);
  while (q--) {
    int u, v;
    cin >> u >> v;
    cout << LCA(u, v) << ' ' << query(u, v) << ' '
         << dist(u, v) << ' ' << distEdges(u, v) << '\n';
  }
}
```

---

## LCA by Euler Tour + Sparse Table

**استخدمه امتى:** عدد الـ queries كبير جدًا ومحتاج LCA في `O(1)`. الـ nodes هنا 0-indexed.

**الفكرة:** سجل الـ Euler tour، والـ LCA هي أقل node في الـ depth بين أول ظهور لـ `u` و `v`.

املا `adj` الأول، وبعدين `precompute_lca(root)`.

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<vector<int>> adj;
vector<int> in, lvl;
vector<vector<int>> euler;

void dfs0(int u, int par) {
  in[u] = euler[0].size();
  euler[0].emplace_back(u);
  for (auto &v: adj[u]) {
    if (par == v)continue;
    lvl[v] = lvl[u] + 1;
    dfs0(v, u);
    euler[0].emplace_back(u);
  }
}

int mrg(int u, int v) {
  return lvl[u] < lvl[v] ? u : v;
}

void precompute_lca(int root = 0) {
  euler = {{}};
  in.assign(adj.size(), {});
  lvl.assign(adj.size(), {});
  dfs0(root, 0);
  const int sz = euler[0].size();
  for (int msk = 1; (1 << msk) <= sz; ++msk) {
    euler.emplace_back(sz - (1 << msk) + 1);
    for (int i = 0; i + (1 << msk) <= sz; ++i) {
      euler[msk][i] = mrg(
        euler[msk - 1][i],
        euler[msk - 1][i + (1 << (msk - 1))]
      );
    }
  }
}

// LCA في O(1) بعد precompute_lca(root)
int lca(int u, int v) {
  int l = in[u], r = in[v];
  if (l > r) swap(l, r);
  int k = __lg(r - l + 1);
  return mrg(euler[k][l], euler[k][r - (1 << k) + 1]);
}
```

---

## Path Min and Max

**استخدمه امتى:** كل query عايزة أصغر وأكبر وزن على الـ path مع بعض.

```cpp
#include <bits/stdc++.h>
using namespace std;
#define endl "\n"
// ===== Tree Binary Lifting Blackbox =====
// Nodes 1-indexed, node 0 = sentinel.
// build(n, root) : O(n log n)
// LCA(u,v)       : O(log n)
// query(u,v)     : {max, min} of edge weights on path u..v
// kth(u,k)       : k-th ancestor

const int N = 100005, LG = 17;   // LG >= log2(N) + 1
typedef int T;                   // نوع القيمة

T mrgmx(T a, T b) { return max(a, b);}        
T mrgmn(T a, T b){ return min (a, b);}

vector<pair<int, T>> adj[N];    
int up[LG][N], lvl[N], LOG;
T dpmx[LG][N], dpmn[LG][N];

void build(int n, int root = 1) {
  LOG = __lg(n) + 1;
  for (int i = 0; i < LOG; i++) up[i][0] = 0, dpmn[i][0] = INT_MAX, dpmx[i][0] = INT_MIN; 
  vector<int> q = {root};
  up[0][root] = 0; dpmx[0][root] = INT_MIN; lvl[root] = 0;dpmn[0][root] = INT_MAX; 
  for (int h = 0; h < (int)q.size(); h++) {
    int u = q[h];
    for (int i = 1; i < LOG; i++) {
      up[i][u] = up[i - 1][up[i - 1][u]];
      dpmx[i][u] = mrgmx(dpmx[i - 1][u], dpmx[i - 1][up[i - 1][u]]);
      dpmn[i][u] = mrgmn(dpmn[i - 1][u], dpmn[i - 1][up[i - 1][u]]);
    }
    for (auto [v, w] : adj[u]) {
      if (v == up[0][u]) continue;
      up[0][v] = u; dpmx[0][v] = w; dpmn[0][v] = w; 
      lvl[v] = lvl[u] + 1;
      q.push_back(v);
    }
  }
}

int LCA(int u, int v) {
  if (lvl[u] < lvl[v]) swap(u, v);
  int diff = lvl[u] - lvl[v];
  for (int i = 0; diff; diff >>= 1, ++i)
    if (diff & 1) u = up[i][u];
  if (u == v) return u;
  for (int i = LOG - 1; i >= 0; i--)
    if (up[i][u] != up[i][v]) u = up[i][u], v = up[i][v];
  return up[0][u];
}

pair<int, int> query(int u, int v) {
  if (lvl[u] < lvl[v]) swap(u, v);
  pair<int, int> res = {INT_MIN, INT_MAX};
  int diff = lvl[u] - lvl[v];
  for (int i = 0; diff; ++i, diff >>= 1)
    if (diff & 1) res.first = mrgmx(res.first, dpmx[i][u]), res.second = mrgmn(res.second, dpmn[i][u]), u = up[i][u];
  if (u == v) return res;
  for (int i = LOG - 1; i >= 0; i--)
    if (up[i][u] != up[i][v]) {
      res.first = mrgmx(res.first, mrgmx(dpmx[i][u], dpmx[i][v]));
      res.second = mrgmn(res.second, mrgmn(dpmn[i][u], dpmn[i][v])); 
      u = up[i][u], v = up[i][v];
    }
  return {mrgmx(res.first, mrgmx(dpmx[0][u], dpmx[0][v])), mrgmn(res.second, mrgmn(dpmn[0][u], dpmn[0][v]))};
}

int kth(int u, int k) {
  if (k > lvl[u]) return 0;
  for (int i = 0; k; ++i, k >>= 1)
    if (k & 1) u = up[i][u];
  return u;
}

// ===== Example =====
// Input:  n
//         n-1 lines: u v w
//         q
//         q lines:   u v
// Output: for each query: path-min path-max
int main() {
  ios::sync_with_stdio(0); cin.tie(0);
    int n; cin >> n;
    for (int i = 1; i <= n; i++) adj[i].clear();
    for (int i = 0; i < n - 1; i++) {
      int u, v; T w; cin >> u >> v >> w;
      adj[u].push_back({v, w});
      adj[v].push_back({u, w});
    }
    build(n);
    int q; cin >> q; 
    while (q--) {
      int u, v; cin >> u >> v;
        if (u == v) { cout << 0 << ' ' << 0 << endl; continue; }  // adjust to the statement
      auto r = query(u, v);
      cout << r.second << ' ' << r.first << endl;
    }
}
```

---

## Count Paths Through Each Node (recursive DFS)

**المسألة:** CSES Path Queries style.

**الفكرة (difference on tree):** لكل path `(a, b)`: زود `a` و `b`، وقلل `lca` وأبو الـ `lca`، وبعدين اجمع من الـ leaves لفوق. `O((n + m) log n)`.

**خلي بالك:** على chain طويلة الـ recursion ممكن يعمل stack overflow.

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 200005, LOG = 18;
int n, m;
vector<int> g[N];
int up[LOG][N];      // up[k][v] = 2^k-th ancestor of v (0 = none)
int depth_[N];       // depth of each node, root = 0
int cnt[N];          // the +1 / -1 values, then the answer

// DFS 1: fill the parent (up[0]) and depth of every node
void dfs1(int u, int p){
    up[0][u] = p;
    for(int v : g[u]) if(v != p){
        depth_[v] = depth_[u] + 1;
        dfs1(v, u);
    }
}

// DFS 2: after a child is completely done, add its value into its parent
void dfs2(int u, int p){
    for(int v : g[u]) if(v != p){
        dfs2(v, u);
        cnt[u] += cnt[v];
    }
}

int lca(int a, int b){
    if(depth_[a] < depth_[b]) swap(a, b);
    int diff = depth_[a] - depth_[b];
    for(int k = 0; k < LOG; ++k)
        if(diff >> k & 1) a = up[k][a];      // lift a to the depth of b
    if(a == b) return a;
    for(int k = LOG - 1; k >= 0; --k)
        if(up[k][a] != up[k][b]){            // lift both while they differ
            a = up[k][a];
            b = up[k][b];
        }
    return up[0][a];
}

int main(){
    scanf("%d %d", &n, &m);
    for(int i = 0; i < n - 1; ++i){
        int a, b; scanf("%d %d", &a, &b);
        g[a].push_back(b);
        g[b].push_back(a);
    }
    dfs1(1, 0);                              // root = 1
    for(int k = 1; k < LOG; ++k)
        for(int v = 1; v <= n; ++v)
            up[k][v] = up[k-1][ up[k-1][v] ];

    // step 1: put +1 / -1 for every path
    for(int i = 0; i < m; ++i){
        int a, b; scanf("%d %d", &a, &b);
        int l = lca(a, b);
        cnt[a]++;
        cnt[b]++;
        cnt[l]--;
        if(up[0][l]) cnt[up[0][l]]--;        // parent of l, if it exists
    }
    // step 2: one DFS, children add into parents
    dfs2(1, 0);

    for(int v = 1; v <= n; ++v) printf("%d ", cnt[v]);
    printf("\n");
}
```

---

## Count Paths Through Each Node (no recursion)

نفس الفكرة بـ manual stack، آمنة على أي judge.

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 200005, LOG = 18;
int n, m;
vector<int> g[N];
int up[LOG][N];      // up[k][v] = 2^k-th ancestor of v (0 = none)
int depth_[N];       // depth of each node, root = 0
int cnt[N];          // the +1 / -1 values, then the answer
int order_[N];       // nodes in the order they were entered (parent before child)

int lca(int a, int b){
    if(depth_[a] < depth_[b]) swap(a, b);
    int diff = depth_[a] - depth_[b];
    for(int k = 0; k < LOG; ++k)
        if(diff >> k & 1) a = up[k][a];      // lift a to the depth of b
    if(a == b) return a;
    for(int k = LOG - 1; k >= 0; --k)
        if(up[k][a] != up[k][b]){            // lift both while they differ
            a = up[k][a];
            b = up[k][b];
        }
    return up[0][a];
}

int main(){
    scanf("%d %d", &n, &m);
    for(int i = 0; i < n - 1; ++i){
        int a, b; scanf("%d %d", &a, &b);
        g[a].push_back(b);
        g[b].push_back(a);
    }

    // walk the tree from root 1 with a manual stack:
    // fills parent, depth, and the entry order
    int sz = 0;
    vector<int> st = {1};
    up[0][1] = 0;
    while(!st.empty()){
        int u = st.back(); st.pop_back();
        order_[sz++] = u;
        for(int v : g[u]) if(v != up[0][u]){
            up[0][v] = u;
            depth_[v] = depth_[u] + 1;
            st.push_back(v);
        }
    }
    for(int k = 1; k < LOG; ++k)
        for(int v = 1; v <= n; ++v)
            up[k][v] = up[k-1][ up[k-1][v] ];

    // step 1: put +1 / -1 for every path
    for(int i = 0; i < m; ++i){
        int a, b; scanf("%d %d", &a, &b);
        int l = lca(a, b);
        cnt[a]++;
        cnt[b]++;
        cnt[l]--;
        if(up[0][l]) cnt[up[0][l]]--;        // parent of l, if it exists
    }

    // step 2: from the last entered node back to the first,
    // each node adds its value into its parent
    for(int i = n - 1; i > 0; --i){
        int v = order_[i];
        cnt[up[0][v]] += cnt[v];
    }

    for(int v = 1; v <= n; ++v) printf("%d ", cnt[v]);
    printf("\n");
}
```
