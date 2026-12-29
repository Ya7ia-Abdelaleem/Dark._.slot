# Graphs

Topological sort و bridges و SCC. كلهم `O(n + m)`.

**المحتويات**

1. Topological Sort (Kahn)
2. Bridges
3. Strongly Connected Components (Tarjan)
4. Make the Graph Strongly Connected

---

## Topological Sort (Kahn)

**استخدمه امتى:** فيه حاجات لازم تيجي قبل حاجات (dependencies)، أو عايز تكشف cycle في directed graph.

**الفكرة:** ابدأ بالـ nodes اللي `indegree = 0`، وكل ما تاخد node قلل الـ indegree بتاع جيرانها. لو الناتج أقل من `n` يبقى فيه cycle.

```cpp
#include <bits/stdc++.h>
using namespace std;

// ============================================================
// WHEN TO USE TOPOLOGICAL SORT (recognize it from the statement)
// ------------------------------------------------------------
// Use it when you see:
//  1. Items with dependencies / prerequisites:
//     "A must come before B", "task B needs task A first",
//     "course prerequisites", "build order", "beforeItems"
//  2. You must output ANY valid order that respects all the rules
//  3. The statement says "return empty / -1 / impossible"
//     when no valid order exists  --> that is cycle detection
//  4. A graph that is directed and should have no cycles (DAG)
//
// Typical problems:
//  - Course Schedule I / II            (LeetCode 207 / 210)
//  - Alien Dictionary                  (LeetCode 269)
//  - Parallel Courses                  (LeetCode 1136)
//  - Sort Items by Groups (this one)   (LeetCode 1203)
//  - "Minimum time to finish all tasks" (topo + DP on the order)
//  - "Is there a unique order?"        (queue size must always be 1)
//
// How to apply it to ANY problem:
//  Step A: decide what the NODES are      (items, courses, letters...)
//  Step B: decide what the EDGES mean     (u -> v : u comes before v)
//  Step C: build adj, then call topo(n, adj)
//  Step D: if the result is empty, print "impossible" / return {}
//
// Variations you will meet in contests:
//  - Smallest lexicographic order  --> replace queue with
//                                      priority_queue<int, vector<int>, greater<int>>
//  - Longest path / min time       --> compute dp[v] = max(dp[v], dp[u] + cost)
//                                      while processing u in the queue
//  - Two levels (like 1203)        --> call topo twice: groups, then items
//  - Only detect a cycle           --> check if topo(n, adj).empty()
// ============================================================

// Input:  n   = number of nodes (0-indexed)
//         adj = adjacency list, edge u -> v means "u must come BEFORE v"
// Output: a valid ordering of all nodes, or an empty vector if a cycle exists
vector<int> topo(int n, vector<vector<int>>& adj) {
    vector<int> indeg(n, 0), order;

    // Count prerequisites of every node
    for (int u = 0; u < n; ++u)
        for (int v : adj[u]) indeg[v]++;

    // Start with nodes that have no prerequisites
    queue<int> q;
    for (int i = 0; i < n; ++i)
        if (!indeg[i]) q.push(i);

    // Place a ready node, then free the nodes that were waiting for it
    while (!q.empty()) {
        int u = q.front(); q.pop();
        order.push_back(u);
        for (int v : adj[u])
            if (--indeg[v] == 0) q.push(v);
    }

    // Fewer than n placed --> some nodes are stuck in a cycle
    if ((int)order.size() < n) return {};
    return order;
}
```

---

## Bridges

**استخدمه امتى:** undirected graph، وعايز الـ edges اللي لو اتشالت الـ graph يتقسم.

**الفكرة:** `tin[v]` وقت دخول `v`، و `low[v]` أقدم node يقدر يوصلها من الـ subtree. الـ edge `v - to` تبقى bridge لو `low[to] > tin[v]`. الـ nodes هنا 0-indexed.

```cpp
#include <bits/stdc++.h>
using namespace std;

int n, m, timer_;
vector<vector<pair<int,int>>> adj; // {neighbor, edge id}
vector<int> tin, low;
vector<bool> visited;
vector<pair<int,int>> bridges;

void dfs(int v, int parentEdge = -1) {
    visited[v] = true;
    tin[v] = low[v] = timer_++;
    for (auto [to, id] : adj[v]) {
        if (id == parentEdge) continue;
        if (visited[to]) {
            // back edge
            low[v] = min(low[v], tin[to]);
        } else {
            dfs(to, id);
            low[v] = min(low[v], low[to]);
            if (low[to] > tin[v])
                bridges.push_back({v, to});
        }
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> n >> m;
    adj.assign(n, {});
    for (int i = 0; i < m; i++) {
        int a, b;
        cin >> a >> b; // 0-indexed
        adj[a].push_back({b, i});
        adj[b].push_back({a, i});
    }

    timer_ = 0;
    visited.assign(n, false);
    tin.assign(n, -1);
    low.assign(n, -1);

    for (int i = 0; i < n; i++)
        if (!visited[i]) dfs(i);

    cout << bridges.size() << "\n";
    for (auto [u, v] : bridges)
        cout << u << " " << v << "\n";
}
```

---

## Strongly Connected Components (Tarjan)

**استخدمه امتى:** directed graph، وعايز تعرف المجموعات اللي كل node فيها توصل للتانية.

**الفكرة:** لو `low[u] == tin[u]` يبقى `u` هي root الـ SCC، ونطلع الـ stack لحد `u`. الـ nodes هنا 1-indexed.

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m; cin >> n >> m;
    vector<vector<int>> adj(n + 1);
    for (int i = 0; i < m; ++i) {
        int u, v; cin >> u >> v;
        adj[u].push_back(v);          // directed edge u -> v
    }

    int timer = 0, comps = 0;
    vector<int> tin(n + 1, -1), low(n + 1, 0), comp(n + 1, -1), st;
    vector<bool> onStack(n + 1, false);

    function<void(int)> dfs = [&](int u) {
        tin[u] = low[u] = timer++;
        st.push_back(u);
        onStack[u] = true;

        for (int v : adj[u]) {
            if (tin[v] == -1) {                 // tree edge
                dfs(v);
                low[u] = min(low[u], low[v]);
            } else if (onStack[v]) {            // back/cross edge inside current SCC
                low[u] = min(low[u], tin[v]);
            }
        }

        if (low[u] == tin[u]) {                 // u is the root of an SCC
            while (true) {
                int x = st.back(); st.pop_back();
                onStack[x] = false;
                comp[x] = comps;                // component id of x
                if (x == u) break;
            }
            comps++;
        }
    };

    for (int i = 1; i <= n; ++i)
        if (tin[i] == -1) dfs(i);

    cout << comps << '\n';
}
```

---

## Make the Graph Strongly Connected

**السؤال:** أقل عدد edges تضيفه عشان الـ graph كله يبقى SCC واحدة.

**الفكرة:** اعمل condensation للـ SCCs، والإجابة `max(sources, sinks)`، ولو هي SCC واحدة أصلًا الإجابة `0`.

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std; 
void burn(){
    int n, m; cin >> n >> m;
    vector<vector<int>> adj(n + 1);
    for (int i = 0; i < m; ++i) {
        int u, v; cin >> u >> v;
        adj[u].push_back(v);       
    }

    int timer = 0, comps = 0;
    vector<int> tin(n + 1, -1), low(n + 1, 0), comp(n + 1, -1), st;
    vector<bool> onStack(n + 1, false);

    function<void(int)> dfs = [&](int u) {
        tin[u] = low[u] = timer++;
        st.push_back(u);
        onStack[u] = true;

        for (int v : adj[u]) {
            if (tin[v] == -1) {                 
                dfs(v);
                low[u] = min(low[u], low[v]);
            } else if (onStack[v]) {    
                low[u] = min(low[u], tin[v]);
            }
        }

        if (low[u] == tin[u]) {                 
            while (true) {
                int x = st.back(); st.pop_back();
                onStack[x] = false;
                comp[x] = comps;            
                if (x == u) break;
            }
            comps++;
        }
    };
    for (int i = 1; i <= n; ++i) if (tin[i] == -1) dfs(i);

    vector<int> forin(comps, 0), forout(comps, 0); 
    for (int u = 1; u <= n; ++u)
        for (int v : adj[u])
            if (comp[u] != comp[v]) {      // only edges between components
                forout[comp[u]]++;
                forin[comp[v]]++;
            }

    if (comps == 1) { cout << 0; return; }

    int sources = 0, sinks = 0;
    for (int i = 0; i < comps; ++i) {
        sources += (forin[i] == 0);
        sinks   += (forout[i] == 0);
    }
    cout << max(sources, sinks);
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int t = 1; //cin >> t; 
    while(t--){
        burn(); cout << endl; 
    }
}
```
