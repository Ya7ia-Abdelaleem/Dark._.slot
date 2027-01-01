# Techniques

حاجات صغيرة متفرقة.

**المحتويات**

1. Interactive Quick Sort (Nuts and Bolts)
2. Regular Parentheses Check
3. Reset a Node to Its Default Values
4. Coordinate Compression

---

## Interactive Quick Sort (Nuts and Bolts)

**استخدمه امتى:** interactive problem، عندك nuts و bolts ومسموح تقارن nut بـ bolt بس.

**الفكرة:** random pivot nut يقسم الـ bolts، والـ bolt المطابق يقسم الـ nuts، وبعدين recursion. في المتوسط `O(n log n)` queries.

`ask` بترجع `<` أو `>` أو `=`، يعني الـ nut بالنسبة للـ bolt.

```cpp
#include <bits/stdc++.h>
using namespace std;

char ask(int nutId, int boltId) {
    cout << "? " << nutId << ' ' << boltId << endl;
    char c; cin >> c;
    return c;
}
 
// match_[nut] = bolt
map<int, int> match_;

mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());
 
void solve(vector<int> nuts, vector<int> bolts) {
    if (nuts.empty()) return;
    // pick random pivot nut
    int pi = rng() % nuts.size();
    int pivotNut = nuts[pi];
    nuts[pi] = nuts.back(); nuts.pop_back();
 
    vector<int> lessBolts, greaterBolts;
    int pivotBolt = -1;
    for (int b : bolts) {
        char c = ask(pivotNut, b);
        if (c == '<') greaterBolts.push_back(b); // nut < bolt => bolt is bigger
        else if (c == '>') lessBolts.push_back(b);
        else pivotBolt = b;
    }
 
    vector<int> lessNuts, greaterNuts;
    for (int nt : nuts) {
        char c = ask(nt, pivotBolt);
        if (c == '<') lessNuts.push_back(nt);
        else greaterNuts.push_back(nt); // '>' only, since '=' impossible here
    }
 
    match_[pivotNut] = pivotBolt;
 
    solve(lessNuts, lessBolts);
    solve(greaterNuts, greaterBolts);
}
```

---

## Regular Parentheses Check

**استخدمه امتى:** تتأكد إن string أقواس `(` و `)` متوازنة.

**الفكرة:** عداد بيزيد مع `(` وبيقل مع `)`. عمره ما ينزل تحت الصفر، ولازم يخلص بصفر. `O(n)`.

```cpp
#include <bits/stdc++.h>
using namespace std;

bool isreg(const std::string& s) {
    int b = 0;
    for (char c : s) {
        if (c == '(') {
            b++;
        } else if (c == ')') {
            b--;
        }
        
        if (b < 0) {
            return false;
        }
    }
    return b == 0;
}
```

---

## Reset a Node to Its Default Values

**استخدمه امتى:** struct (زي node في segment tree) وعايز ترجعها لقيمها الأصلية وبعدين تحط قيمة جديدة.

**الفكرة:** `*this = Node();` بترجع كل الـ members للـ default. الـ `v` المفروض مش سالبة.

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MOD_K = 5;   // القيمة بتتاخد mod K (غيرها حسب المسألة)

struct Node {
    int pro = 1; 
    array<int, MOD_K> frq{}; // Zero-initialized array

    void update(int v = 1) {
        *this = Node(); 
        pro = v % MOD_K; 
        frq[pro] = 1; 
    }

    Node() = default;
};
```

---

## Coordinate Compression

**استخدمه امتى:** القيم كبيرة (لحد `10^9`) وعايز تستخدمها كـ index في array.

**الفكرة:** `sort` و `unique`، والـ id هو مكان القيمة (بـ `lower_bound`). البناء `O(n log n)` وكل `id` بـ `O(log n)`.

`id(x)` لازم تتنادى على قيمة موجودة في `v`. الـ ids من `0` لـ `v.size() - 1`.

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<int> v;

void build(vector<int> a) {
    v = a;
    sort(v.begin(), v.end());
    v.erase(unique(v.begin(), v.end()), v.end());
}

int id(int x) {
    return lower_bound(v.begin(), v.end(), x) - v.begin();
}
```
