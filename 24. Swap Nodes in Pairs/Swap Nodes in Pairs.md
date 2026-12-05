# 24. Swap Nodes in Pairs

| Platform | Difficulty | Topic | Language | Status |
|----------|:----------:|-------|----------|:------:|
| [LeetCode](https://leetcode.com/problems/swap-nodes-in-pairs/) | 🟡 Medium | Linked List, Recursion | JavaScript | ✅ Accepted (0 ms) |

---
     
## 📝 Question

Given a linked list, swap every two adjacent nodes and return its head. You must solve the problem **without modifying the values** in the list's nodes (i.e., only nodes themselves may be changed.)

### Example 1

```
Before:   (1) ──► (2) ──► (3) ──► (4)

                    ⬇

After:    (2) ──► (1) ──► (4) ──► (3)
```

**Input:** `head = [1,2,3,4]`

**Output:** `[2,1,4,3]`

### Example 2

**Input:** `head = []`

**Output:** `[]`

### Example 3

**Input:** `head = [1]`

**Output:** `[1]`

### Example 4

**Input:** `head = [1,2,3]`

**Output:** `[2,1,3]`

### Constraints

- The number of nodes in the list is in the range `[0, 100]`.
- `0 <= Node.val <= 100`

---

## 💡 What Is the Question Really Asking?

Picture people standing in a line, holding hands 🤝 with the person in front of them. We want every **pair** to swap places: 1st with 2nd, 3rd with 4th, and so on. If someone is left alone at the end (like `3` in Example 4), they stay where they are.

**The catch:** we're **not** allowed to just swap the numbers written on their shirts (`node.val`). The people themselves have to move, which means we must **change who is holding whose hand** (the `next` arrows).

### Swapping one pair needs 3 hand changes

Say we have `prev → first → second → rest`, and we want `prev → second → first → rest`:

```
Before:   prev ──► first ──► second ──► rest
After:    prev ──► second ──► first ──► rest
```

Here's each hand change as a picture:

**① `first.next = second.next`**: `first` lets go of `second` and grabs `rest`.

```
prev ──► first     second ──► rest
           │                  ▲
           └──────────────────┘
```

**② `second.next = first`**: `second` turns around and grabs `first`.

```
prev ──► first ──► rest
           ▲
second ────┘
```

**③ `prev.next = second`**: `prev` lets go of `first` and grabs `second`.

```
prev ──► second ──► first ──► rest      ✅ pair swapped
```

Then we move `prev` up to `first` (it's now the **back** of the swapped pair) and repeat for the next pair.

### What if the order is wrong? ❌

Try doing ② before ①:

```
second.next = first      →   first ──► second ──► first ──► second …   (a loop!)
                              and the link to "rest" is gone forever
```

`second.next` was the **only** arrow pointing to the rest of the list. Overwrite it first and the rest of the list is lost. That's why ① always comes first: it saves `rest` into `first.next`.

| Hand change | Saves / breaks | Must happen… |
|-------------|----------------|--------------|
| ① `first.next = second.next` | saves `rest` | first |
| ② `second.next = first` | breaks `second → rest` (already saved ✅) | after ① |
| ③ `prev.next = second` | breaks `prev → first` | any time after we've stored `first` |

### Why the `dummy` node?

The very first pair has **no one before it**, so there's no `prev` to update. A fake `dummy` node at the front gives every pair, even the first one, a `prev`. At the end, `dummy.next` is the new head.

---

## ✅ Solution (JavaScript)

```javascript
/**
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/**
 * @param {ListNode} head
 * @return {ListNode}
 */
var swapPairs = function(head) {
    let dummy = new ListNode(0, head);
    let prev = dummy;
    while (prev.next !== null && prev.next.next !== null) {
        let first = prev.next;
        let second = prev.next.next;
        first.next = second.next;
        second.next = first;
        prev.next = second;

        prev = first;
    }

    return dummy.next;
};
```

### What Each Part Does

| Code | In simple words |
|------|-----------------|
| `let dummy = new ListNode(0, head);` | Add a fake node at the front, so the first pair also has a node before it. |
| `let prev = dummy;` | `prev` is the node **just before** the pair we're about to swap. |
| `while (prev.next !== null && prev.next.next !== null)` | Only swap if there are **two** nodes left. Zero or one node left → stop. |
| `let first = prev.next;` | The 1st node of the pair. |
| `let second = prev.next.next;` | The 2nd node of the pair. |
| `first.next = second.next;` | `first` lets go of `second` and holds the rest of the list. |
| `second.next = first;` | `second` now points back to `first`. |
| `prev.next = second;` | The node before the pair now points to `second`, which is the new front of the pair. |
| `prev = first;` | `first` is now the **back** of the swapped pair, so it becomes `prev` for the next pair. |
| `return dummy.next;` | The new head (for `[1,2,3,4]`, that's `2`). |

**Why this exact order?** Step 1 saves the rest of the list into `first.next` **before** step 2 overwrites `second.next`. If you did `second.next = first` first, you'd lose the link to `3` and the rest of the list forever.

---

## 🔍 Step-by-Step Dry Run

### Example 1: `head = [1,2,3,4]`

With the dummy node added:

```
D ──► 1 ──► 2 ──► 3 ──► 4 ──► null
▲
prev
```

### Round 1: swap `1` and `2`

**Check:** `prev.next` = `1` and `prev.next.next` = `2`. Both exist ✅

`first = 1`, `second = 2`

**① `first.next = second.next`**: `1` now points to `3`

```
D ──► 1     2 ──► 3 ──► 4 ──► null
      │           ▲
      └───────────┘
```

**② `second.next = first`**: `2` now points to `1`

```
D ──► 1 ──► 3 ──► 4 ──► null
      ▲
2 ────┘
```

**③ `prev.next = second`**: `D` now points to `2`

```
D ──► 2 ──► 1 ──► 3 ──► 4 ──► null
```

**④ `prev = first`**: `prev` moves to `1`, ready for the next pair

```
D ──► 2 ──► 1 ──► 3 ──► 4 ──► null
            ▲
            prev
```

### Round 2: swap `3` and `4`

**Check:** `prev.next` = `3` and `prev.next.next` = `4`. Both exist ✅

`first = 3`, `second = 4`

Same 3 hand changes, just one pair further along:

| Step | Code | What changes | List now |
|:----:|------|--------------|----------|
| ① | `first.next = second.next` | `3` now points to `null` | `D → 2 → 1 → 3 → null` (and `4 → null`) |
| ② | `second.next = first` | `4` now points to `3` | `4 → 3 → null` |
| ③ | `prev.next = second` | `1` now points to `4` | `D → 2 → 1 → 4 → 3 → null` |
| ④ | `prev = first` | `prev` moves to `3` | |

```
D ──► 2 ──► 1 ──► 4 ──► 3 ──► null
                        ▲
                        prev
```

### Round 3: check

`prev.next` is `null`, so the loop stops.

Return `dummy.next` = `2` → **`[2,1,4,3]`** ✅

### Example 4: `head = [1,2,3]` (odd length)

- **Round 1** swaps `1` and `2` exactly like above: `D → 2 → 1 → 3`, and `prev` moves to `1`.
- **Round 2 check:** `prev.next` = `3`, but `prev.next.next` = `null`. Only one node left, so the loop stops.

`3` stays where it is → **`[2,1,3]`** ✅

### Examples 2 and 3: `[]` and `[1]`

- `[]`: `prev.next` (`dummy.next`) is `null`, so the loop never runs → **`[]`** ✅
- `[1]`: `prev.next` is `1`, but `prev.next.next` is `null`, so the loop never runs → **`[1]`** ✅

### Quick Summary

| Round | Pair | List after |
|:-----:|:----:|------------|
| 1 | `1, 2` | `2 → 1 → 3 → 4` |
| 2 | `3, 4` | `2 → 1 → 4 → 3` |
| 3 | — | stop (nothing left) |

---

## ⚠️ Common Mistakes

**1. Swapping the values instead of the nodes**

`[a.val, b.val] = [b.val, a.val]` gives the right output, but the problem clearly says **don't modify the values**. Only the `next` links may change.

**2. Doing the 3 link changes in the wrong order**

If `second.next = first` runs before `first.next = second.next`, the link to the rest of the list is lost. Always save the rest first.

**3. Forgetting to update `prev.next`**

Without `prev.next = second`, the node before the pair still points to `first`, so `second` disappears from the list.

**4. Moving `prev` to `second` instead of `first`**

After the swap, `first` is at the **back** of the pair. The next pair starts right after `first`, so `prev = first`.

**5. Not handling odd lengths**

Check that **both** `prev.next` and `prev.next.next` exist. Otherwise `second` is `null` and `second.next` crashes.

---

## 🔁 Other Ways to Write It

**Recursion (Python):** swap the first two, then let recursion handle the rest.

```python
class Solution:
    def swapPairs(self, head: Optional[ListNode]) -> Optional[ListNode]:
        if not head or not head.next:       # 0 or 1 node: nothing to swap
            return head

        second = head.next
        head.next = self.swapPairs(second.next)   # first now points to the swapped rest
        second.next = head                         # second points back to first
        return second                              # second is the new front
```

**How the recursion runs on `[1,2,3,4]`:** think of it as "I'll swap my pair, you swap the rest" 🤝

```
swapPairs(1→2→3→4)
│   second = 2, asks: "swap the rest from 3, please"
│
├── swapPairs(3→4)
│   │   second = 4, asks: "swap the rest from null, please"
│   │
│   ├── swapPairs(null)  →  returns null      (nothing to swap)
│   │
│   │   3.next = null,  4.next = 3
│   └── returns 4        (list: 4 → 3)
│
│   1.next = 4,  2.next = 1
└── returns 2            (list: 2 → 1 → 4 → 3)  ✅
```

| | Loop (submitted) | Recursion |
|---|------------------|-----------|
| **Idea** | Walk along, swap each pair in place | Swap the first pair, recursion swaps the rest |
| **Needs a dummy?** | Yes | No, it just returns the new front |
| **Extra space** | `O(1)` | `O(n)` call stack |
| **Easier to…** | run on huge lists | read and write quickly |

**Python (same loop as the JavaScript):**

```python
class Solution:
    def swapPairs(self, head: Optional[ListNode]) -> Optional[ListNode]:
        dummy = ListNode(0, head)
        prev = dummy
        while prev.next and prev.next.next:
            first = prev.next
            second = prev.next.next
            first.next = second.next
            second.next = first
            prev.next = second
            prev = first
        return dummy.next
```

**Java:**

```java
class Solution {
    public ListNode swapPairs(ListNode head) {
        ListNode dummy = new ListNode(0, head);
        ListNode prev = dummy;
        while (prev.next != null && prev.next.next != null) {
            ListNode first = prev.next;
            ListNode second = prev.next.next;
            first.next = second.next;
            second.next = first;
            prev.next = second;
            prev = first;
        }
        return dummy.next;
    }
}
```

**C++:**

```cpp
class Solution {
public:
    ListNode* swapPairs(ListNode* head) {
        ListNode dummy(0, head);
        ListNode* prev = &dummy;
        while (prev->next && prev->next->next) {
            ListNode* first = prev->next;
            ListNode* second = prev->next->next;
            first->next = second->next;
            second->next = first;
            prev->next = second;
            prev = first;
        }
        return dummy.next;
    }
};
```

> Only the JavaScript solution was submitted on LeetCode (accepted, 0 ms). The JavaScript was also tested locally on all four examples and on 2,000 random lists of length 0–100. Those checks also confirmed the **same node objects** are reused and no value is changed. The Python (loop and recursive), Java and C++ versions were tested on all four examples.

---

## ⏱️ Complexity

Let `n` = number of nodes.

| | Value | Why |
|---|:-----:|-----|
| **Time** | `O(n)` | We visit each pair once. |
| **Space** | `O(1)` | Only a few pointers (`dummy`, `prev`, `first`, `second`). The recursive version uses `O(n)` for the call stack. |

---

## 🧩 Same Pattern, Other Problems

The **dummy node + `prev` pointer** trick shows up again and again with linked lists:

| Problem | How the same trick helps |
|---------|--------------------------|
| [19. Remove Nth Node From End of List](../19.%20Remove%20Nth%20Node%20From%20End%20of%20List/Remove%20Nth%20Node%20From%20End%20of%20List.md) | Dummy lets you remove the head with no special case. |
| [23. Merge k Sorted Lists](../23.%20Merge%20k%20Sorted%20Lists/Merge%20k%20Sorted%20Lists.md) | Dummy gives a safe start for building the merged list. |
| [25. Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/) | The "big brother" of this problem: instead of pairs (k = 2), reverse groups of any size `k`. |

---

## 🧠 Key Takeaways

- To move nodes, **re-point the `next` arrows**. Never swap the values.
- Swapping a pair = **3 link changes**, in this order: `first.next = second.next` → `second.next = first` → `prev.next = second`.
- A **dummy node** gives the first pair a `prev`, so there's no special case for the head.
- After swapping, **`first` is the back of the pair**, so it becomes the next `prev`.
- Loop while **two** nodes are left. A single leftover node stays put.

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
