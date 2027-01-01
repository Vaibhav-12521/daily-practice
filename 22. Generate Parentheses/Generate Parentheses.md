# 22. Generate Parentheses

| Platform | Difficulty | Topic | Language | Status |
|----------|:----------:|-------|----------|:------:|
| [LeetCode](https://leetcode.com/problems/generate-parentheses/) | 🟡 Medium | Backtracking, Recursion, String | JavaScript | ✅ Accepted (0 ms) |

---
 
## 📝 Question

Given `n` pairs of parentheses, write a function to **generate all combinations of well-formed parentheses**.  

### Example 1

**Input:** `n = 3` 

**Output:** `["((()))","(()())","(())()","()(())","()()()"]`   

### Example 2

**Input:** `n = 1`
  
**Output:** `["()"]`

### Constraints

- `1 <= n <= 8`

---
 
## 💡 What Is the Question Really Asking?
 
You have `n` **opening** brackets `(` and `n` **closing** brackets `)`. Write down **every** possible way to line them up so the result is "well-formed". 
 
**Well-formed** means every `(` gets closed by a `)` that comes **after** it, like doors you open and then close:
 
| String | Well-formed? | Why |
|--------|:------------:|-----|
| `(())` | ✅ | Open, open, close, close. Every door is closed. |
| `()()` | ✅ | Open, close, open, close. |
| `)(` | ❌ | Closes a door that was never opened. |
| `(()` | ❌ | One door is left open. |

### The slow way: try everything 🐢

Make every string of length `2n` from `(` and `)`, then throw away the bad ones. For `n = 3` that's `2⁶ = 64` strings, and only **5** are valid. For `n = 8` it's **65,536** strings for 1,430 answers. Lots of wasted work.

### The smart way: only ever make valid moves ⚡

Build the string **one character at a time**, and before adding a character, check two simple rules:

1. **Can I add `(`?** Only if I still have some left: `open < n`.
2. **Can I add `)`?** Only if there's an unclosed `(` waiting for it: `close < open`.

If we follow these two rules, we can **never** build a bad string. When the string reaches length `2n`, it's a guaranteed valid answer. Save it, then go back and try the other choice. That "try, then go back and try something else" is called **backtracking**.

Think of it like walking through a maze 🌿 where you're only allowed to turn into paths that lead somewhere. Every path you finish is an answer.

---

## ✅ Solution (JavaScript)

```javascript
/**
 * @param {number} n
 * @return {string[]}
 */
var generateParenthesis = function(n) {
    let result = [];

    function backtrack(current, open, close) {
        if (current.length === n * 2) {
            result.push(current);
            return;
        }

        if (open < n) {
            backtrack(current + "(", open + 1, close);
        }

        if (close < open) {
            backtrack(current + ")", open, close + 1);
        }
    }

    backtrack("", 0, 0);
    return result;
};
```

### What Each Part Does

| Code | In simple words |
|------|-----------------|
| `let result = [];` | A basket to collect every valid string. |
| `function backtrack(current, open, close)` | A helper that keeps building. `current` = the string so far, `open` = how many `(` used, `close` = how many `)` used. |
| `if (current.length === n * 2)` | The string is full (`n` opens + `n` closes). Because we only made valid moves, it's correct… |
| `result.push(current); return;` | …so save it and go back to try other choices. |
| `if (open < n)` | We still have `(` left, so try adding one. |
| `backtrack(current + "(", open + 1, close);` | Go deeper with one more `(`. |
| `if (close < open)` | There's an open `(` that hasn't been closed yet, so a `)` is allowed. |
| `backtrack(current + ")", open, close + 1);` | Go deeper with one more `)`. |
| `backtrack("", 0, 0);` | Start with an empty string and nothing used. |
| `return result;` | Return all the valid strings. |

**Why `close < open` and not `close < n`?** With `close < n`, we could write `)` at the very start and get `)(`, which is broken. `close < open` makes sure every `)` has a `(` before it to match.

**Why no "undo" step?** `current + "("` makes a **new** string, so the old `current` is untouched. When the call returns, we're automatically back where we were. (In Java/C++ below, we use one shared builder, so there we must undo with `deleteCharAt` / `pop_back`.)

---

## 🔍 Step-by-Step Dry Run

### Small one first: `n = 2`

We start with `backtrack("", 0, 0)`.

| Step | `current` | open | close | `open < 2`? | `close < open`? | What happens |
|:----:|-----------|:----:|:-----:|:-----------:|:---------------:|--------------|
| 1 | `""` | 0 | 0 | ✅ | ❌ | Only `(` allowed → go to `"("` |
| 2 | `"("` | 1 | 0 | ✅ | ✅ | **Both** allowed. Try `(` first → `"(("` |
| 3 | `"(("` | 2 | 0 | ❌ | ✅ | Only `)` → `"(()"` |
| 4 | `"(()"` | 2 | 1 | ❌ | ✅ | Only `)` → `"(())"` |
| 5 | `"(())"` | 2 | 2 | — | — | Length 4 = full → **save `(())`** ✅ and go back |
| 6 | back to `"("` | 1 | 0 | | | Now try the second choice, `)` → `"()"` |
| 7 | `"()"` | 1 | 1 | ✅ | ❌ | Only `(` → `"()("` |
| 8 | `"()("` | 2 | 1 | ❌ | ✅ | Only `)` → `"()()"` |
| 9 | `"()()"` | 2 | 2 | — | — | Full → **save `()()`** ✅ |

Nothing left to try. Result: **`["(())", "()()"]`** ✅

Notice at step 7: `close < open` is `1 < 1`, which is **false**, so we can't write `"())"`. The rule stopped a bad string before it was even made.

### The real example: `n = 3`

Here is the whole maze as a tree. Each branch goes **`(` first, then `)`**, which is why the answers come out in this exact order:

```
""
└─ (
   ├─ ((
   │  ├─ (((
   │  │  └─ ((()  →  ((())  →  ((()))     ✅ 1
   │  └─ (()
   │     ├─ (()(  →  (()()  →  (()())     ✅ 2
   │     └─ (())
   │        └─ (())(  →  (())()           ✅ 3
   └─ ()
      └─ ()(
         ├─ ()((  →  ()(()  →  ()(())     ✅ 4
         └─ ()()
            └─ ()()(  →  ()()()           ✅ 5
```

A few spots worth looking at:

| At | open | close | Why only one way? |
|----|:----:|:-----:|-------------------|
| `(((` | 3 | 0 | All 3 `(` are used, so only `)` from here on. |
| `(())` | 2 | 2 | Everything opened is closed (`2 < 2` is false), so only `(`. |
| `()` | 1 | 1 | Same: no open door to close, so only `(`. |

We never visit a single broken string like `())` or `)((`. Every leaf of the tree is an answer.

**Result:** `["((()))","(()())","(())()","()(())","()()()"]` ✅

---

## ⚠️ Common Mistakes

**1. Using `close < n` instead of `close < open`**

Allows strings like `)(` or `())(()`. A `)` is only safe when there's an unmatched `(` before it.

**2. Generating everything and filtering**

It works for small `n`, but it builds `2^(2n)` strings and throws most away. Checking the rules **while building** skips all the bad paths.

**3. Forgetting to undo when using a shared builder**

In Java/C++ with a `StringBuilder` / `string&`, you must remove the last character after the recursive call. Otherwise the next branch starts with leftover characters. (JS `current + "("` creates a new string, so it doesn't have this problem.)

**4. Stopping at the wrong length**

The full string is `2 * n` long, not `n`. Stop at `n` and you'd only get half-strings.

---

## 🔁 Other Ways to Write It

**Python:**

```python
class Solution:
    def generateParenthesis(self, n: int) -> List[str]:
        result = []

        def backtrack(current, open_, close):
            if len(current) == 2 * n:
                result.append(current)
                return
            if open_ < n:
                backtrack(current + "(", open_ + 1, close)
            if close < open_:
                backtrack(current + ")", open_, close + 1)

        backtrack("", 0, 0)
        return result
```

**Java** (one shared `StringBuilder`, so we undo after each try):

```java
class Solution {
    public List<String> generateParenthesis(int n) {
        List<String> result = new ArrayList<>();
        backtrack(result, new StringBuilder(), 0, 0, n);
        return result;
    }

    private void backtrack(List<String> result, StringBuilder current, int open, int close, int n) {
        if (current.length() == n * 2) {
            result.add(current.toString());
            return;
        }
        if (open < n) {
            current.append('(');
            backtrack(result, current, open + 1, close, n);
            current.deleteCharAt(current.length() - 1);   // undo
        }
        if (close < open) {
            current.append(')');
            backtrack(result, current, open, close + 1, n);
            current.deleteCharAt(current.length() - 1);   // undo
        }
    }
}
```

**C++:**

```cpp
class Solution {
public:
    vector<string> generateParenthesis(int n) {
        vector<string> result;
        string current;
        backtrack(result, current, 0, 0, n);
        return result;
    }

private:
    void backtrack(vector<string>& result, string& current, int open, int close, int n) {
        if ((int)current.size() == n * 2) {
            result.push_back(current);
            return;
        }
        if (open < n) {
            current.push_back('(');
            backtrack(result, current, open + 1, close, n);
            current.pop_back();                            // undo
        }
        if (close < open) {
            current.push_back(')');
            backtrack(result, current, open, close + 1, n);
            current.pop_back();                            // undo
        }
    }
};
```

> Only the JavaScript solution was submitted on LeetCode (accepted, 0 ms). The JavaScript was also tested locally against a brute-force checker for every `n` from 1 to 8 (`n = 8` gives 1,430 strings). The Python, Java and C++ versions were tested on both examples and on `n = 8`.

---

## ⏱️ Complexity

| | Value | Why |
|---|:-----:|-----|
| **Time** | `O(4ⁿ / √n)` | The number of valid answers is the **n-th Catalan number** (1, 2, 5, 14, 42, … 1,430 for `n = 8`), which grows like `4ⁿ / n√n`. Each answer takes `O(n)` to build. |
| **Space** | `O(n)` | The recursion goes at most `2n` levels deep (not counting the output list). |

---

## 🧠 Key Takeaways

- **Backtracking** = build step by step, and only take steps that can still lead to a valid answer.
- Two rules make every string valid: add `(` if **`open < n`**, add `)` if **`close < open`**.
- Checking rules **while building** is much faster than building everything and filtering.
- With immutable strings (JS/Python), there's no undo step. With a shared builder (Java/C++), always undo after the recursive call.
- The answer count follows the **Catalan numbers**: 1, 2, 5, 14, 42, 132, 429, 1430.

---

## 🤝 Connect With Me

<a href="https://vaibhav1.me" target="_blank">
  <img src="https://img.shields.io/badge/🌐_Portfolio-vaibhav1.me-00D4FF?style=for-the-badge" alt="Portfolio"/>
</a>
<a href="https://www.linkedin.com/in/vaibhavsingh125/" target="_blank">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="mailto:singh12521vaibhav@gmail.com">
  <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>
<a href="https://leetcode.com/u/vaibhav125s/" target="_blank">
  <img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"/>
</a>

[⬅️ Back to all problems](../README.md)
