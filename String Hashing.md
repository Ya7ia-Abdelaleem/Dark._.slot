# String and Polynomial Hashing

**الفكرة:** حول الـ string لرقم: `h = h * BASE + ch (mod M)`. لو الـ hash مختلف يبقى الـ strings مختلفة أكيد، ولو متساوي يبقى غالبًا متساوية.

**خلي بالك:** `BASE` لازم تبقى أكبر من عدد قيم الحروف (عشان كده `131`).

**المحتويات**

1. Single Hash
2. Double Hash
3. Rabin-Karp (count pattern occurrences)
4. Full Template (substring hash, random mod)

---

## Single Hash

**استخدمه امتى:** مقارنة strings بتضيف وتشيل من آخرها. أبسط نسخة، بس سهل تتعمل لها hack.

```cpp
#include <bits/stdc++.h>
using namespace std;
const int BASE = 131, mod = 1e9 + 7; 

int add(int a, int b){
    return ((a + b) % mod + mod) % mod;
}
int mul(int a, int b){
    return a * 1LL * b % mod; 
}
int power(int p, int e){
    int ret = 1; 
    while(e){
        if(e & 1)ret = mul(ret, p); 
        p = mul(p, p); 
        e >>= 1; 
    }
    return ret;
}
int inv(int x){
    return power(x, mod - 2); 
}
struct Hash{
    int h{}; 
    
    void push_back(char ch){
        h = mul(h, BASE); 
        h = add(h, ch); 
    }

    void pop_back(char ch){
        h = add(h, -ch); 
        h = mul(h, inv(BASE)); 
    }


}; 
int main() {
	string s1, s2; cin >> s1 >> s2; 
    Hash h1, h2;  
    for(auto &c : s1){
        h1.push_back(c); 
    }
    for(auto &c : s2){
        h2.push_back(c); 
    }
    if(h1.h == h2.h)cout << "YES"; 
    else cout << "NO";  
}
```

---

## Double Hash

**استخدمه امتى:** عايز احتمال collision أقل بكتير: mod مختلفين.

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int BASE = 131; 

int add(int a, int b, int mod){
    return ((a + b) % mod + mod) % mod;
}
int mul(int a, int b, int mod){
    return a * 1LL * b % mod; 
}
int power(int p, int e, int mod){
    int ret = 1; 
    while(e){
        if(e & 1)ret = mul(ret, p, mod); 
        p = mul(p, p, mod); 
        e >>= 1; 
    }
    return ret;
}
int inv(int x, int mod){
    return power(x, mod - 2, mod); 
}
struct Hash{
    int hf{}, hs{}; 
    
    void push_back(char ch){
        hf = mul(hf, BASE, 1e9 + 7); 
        hf = add(hf, ch, 1e9 + 7); 
        hs = mul(hs, BASE, 1e9 + 9); 
        hs = add(hs, ch, 1e9 + 9); 
    }

    void pop_back(char ch){
        hf = add(hf, -ch, 1e9 + 7); 
        hf = mul(hf, inv(BASE, 1e9 + 7), 1e9 + 7); 
        hs = add(hs, -ch, 1e9 + 9);
        hs = mul(hs, inv(BASE, 1e9 + 9), 1e9 + 9); 
    }

}; 
signed main() {
	string s1, s2; cin >> s1 >> s2; 
    Hash h1, h2;  
    for(auto &c : s1){
        h1.push_back(c); 
    }
    for(auto &c : s2){
        h2.push_back(c); 
    }
    if(make_pair(h1.hf, h1.hs) == make_pair(h2.hf, h2.hs))cout << "YES"; 
    else cout << "NO";  
}
```

---

## Rabin-Karp (count pattern occurrences)

**استخدمه امتى:** تعد ظهور `pat` جوه `org`. `O(n + m)`.

**الفكرة:** sliding window طولها `m`: `push_back` للحرف الجديد و `pop_front` للقديم.

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

const int BASE = 131, N = 1e5 + 5;
const int M1 = 1000000007, M2 = 1000000009;
int pw1[N], pw2[N];

int add(int a, int b, int mod) { return ((a + b) % mod + mod) % mod; }
int mul(int a, int b, int mod) { return a * b % mod; }

struct Hash {
    int h1 = 0, h2 = 0, len = 0;

    void push_back(char ch) {
        ++len;
        h1 = add(mul(h1, BASE, M1), ch, M1);
        h2 = add(mul(h2, BASE, M2), ch, M2);
    }

    void pop_front(char ch) {
        --len;  // now pw[len] is the weight of the removed front char
        h1 = add(h1, -mul(ch, pw1[len], M1), M1);
        h2 = add(h2, -mul(ch, pw2[len], M2), M2);
    }

    bool operator==(const Hash &o) const {
        return len == o.len && h1 == o.h1 && h2 == o.h2;
    }
};

signed main() {
    string org, pat;
    cin >> org >> pat;

    pw1[0] = pw2[0] = 1;
    for (int i = 1; i < N; ++i) {
        pw1[i] = mul(pw1[i - 1], BASE, M1);
        pw2[i] = mul(pw2[i - 1], BASE, M2);
    }

    int n = org.size(), m = pat.size(), ans = 0;
    Hash hp, hw;
    for (char c : pat) hp.push_back(c);

    for (int i = 0; i < n; ++i) {
        if (i >= m) hw.pop_front(org[i - m]);
        hw.push_back(org[i]);
        ans += (hw == hp);
    }
    cout << ans << "\n";
}
```

---

## Full Template (substring hash, random mod)

**استخدمه امتى:** عايز hash لأي substring `[l, r]` في `O(1)`، أو تتأكد إنه palindrome.

- `init_hash()` مرة واحدة في الأول.
- `getPrefix(l, r)`: الـ hash بالترتيب العادي.
- `getSuffix(l, r)`: الـ hash بالمعكوس. لو الاتنين متساويين يبقى palindrome.

الـ `BASE` والـ `mod` بيتختاروا random.

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 3e5 + 5;
#define fr first
#define sc second

int B1, B2, MOD1, MOD2;
int pw1[N], pw2[N];

struct Hash {
private:
  vector<pair<int, int>> prefix, suffix;
  int n;

  void hash_prefix(const string &str) {
    int h1 = 0, h2 = 0;
    prefix.clear();
    prefix.reserve(str.size());
    for (char c : str) {
      int x = (unsigned char)c;
      h1 = (1LL * h1 * B1 + x) % MOD1;
      h2 = (1LL * h2 * B2 + x) % MOD2;
      prefix.emplace_back(h1, h2);
    }
  }

  void hash_suffix(const string &str) {
    int h1 = 0, h2 = 0;
    suffix.assign(n, {0, 0});
    for (int i = n - 1; i >= 0; i--) {
      int x = (unsigned char)str[i];
      h1 = (1LL * h1 * B1 + x) % MOD1;
      h2 = (1LL * h2 * B2 + x) % MOD2;
      suffix[i] = {h1, h2};
    }
  }

public:
  Hash() {}
  Hash(const string &s) { build(s); }

  void build(const string &s) {
    assert(B1);
    n = s.size();
    hash_prefix(s);
    hash_suffix(s);
  }

  pair<int, int> getSuffix(int l, int r) {
    auto ret = suffix[l];
    int len = r - l + 1;
    r++;
    if (r < n) {
      ret.fr -= 1LL * suffix[r].fr * pw1[len] % MOD1;
      if (ret.fr < 0) ret.fr += MOD1;
      ret.sc -= 1LL * suffix[r].sc * pw2[len] % MOD2;
      if (ret.sc < 0) ret.sc += MOD2;
    }
    return ret;
  }

  pair<int, int> getPrefix(int l, int r) {
    auto ret = prefix[r];
    int sz = r - l + 1;
    l--;
    if (l >= 0) {
      ret.fr -= 1LL * prefix[l].fr * pw1[sz] % MOD1;
      if (ret.fr < 0) ret.fr += MOD1;
      ret.sc -= 1LL * prefix[l].sc * pw2[sz] % MOD2;
      if (ret.sc < 0) ret.sc += MOD2;
    }
    return ret;
  }
};

void init_hash() {
  if (B1) return;
  random_device rd;
  mt19937 mt(rd());
  auto rnd = [&](int l, int r) { return uniform_int_distribution<int>(l, r)(mt); };
  auto check = [](int x) {
    for (int i = 2; i <= x / i; ++i) if (!(x % i)) return false;
    return true;
  };
  B1 = rnd(100, 500);
  B2 = rnd(100, 500);
  MOD1 = rnd(200000000, 2000000000);
  MOD2 = rnd(200000000, 2000000000);
  while (!check(MOD1)) MOD1--;
  while (MOD1 == MOD2 || !check(MOD2)) MOD2--;
  pw1[0] = pw2[0] = 1;
  for (int i = 1; i < N; ++i) {
    pw1[i] = 1LL * pw1[i - 1] * B1 % MOD1;
    pw2[i] = 1LL * pw2[i - 1] * B2 % MOD2;
  }
}

int main() {
  init_hash();
  string s = "abacaba";
  Hash h(s);
  cout << (h.getPrefix(0, 6) == h.getSuffix(0, 6) ? "palindrome" : "not palindrome") << endl;
  cout << (h.getPrefix(0, 2) == h.getPrefix(4, 6) ? "equal" : "different") << endl;
  return 0;
}
```
