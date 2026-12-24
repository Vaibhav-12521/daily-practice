# 23. Merge k Sorted Lists

| Platform | Difficulty | Topic | Language | Status |
|----------|:----------:|-------|----------|:------:|
| [LeetCode](https://leetcode.com/problems/merge-k-sorted-lists/) | 🔴 Hard | Linked List, Divide and Conquer, Merge Sort | JavaScript | ✅ Accepted (0 ms) |
 
---
 
## 📝 Question
 
You are given an array of `k` linked-lists `lists`, each linked-list is sorted in ascending order.

**Merge all the linked-lists into one sorted linked-list and return it.**

### Example 1

**Input:** `lists = [[1,4,5],[1,3,4],[2,6]]`

**Output:** `[1,1,2,3,4,4,5,6]`

**Explanation:** The linked-lists are:

```
[
  1->4->5,
  1->3->4,
  2->6
]
```

Merging them into one sorted linked list:

```
1->1->2->3->4->4->5->6
```

### Example 2
 
**Input:** `lists = []`
 
**Output:** `[]`
 
### Example 3
 
**Input:** `lists = [[]]`
 
**Output:** `[]`
 
### Constraints
 
- `k == lists.length`
- `0 <= k <= 10⁴`
- `0 <= lists[i].length <= 500`
- `-10⁴ <= lists[i][j] <= 10⁴`
- `lists[i]` is sorted in **ascending** order.
- The sum of `lists[i].length` will not exceed `10⁴`.

---

## 💡 What Is the Question Really Asking?

Imagine `k` queues of students 🧍, and in each queue everyone is already standing from **shortest to tallest**. The teacher wants **one single line**, also from shortest to tallest.

### First, the easy version: merging just **two** lines

If you only had two sorted lines, it's simple:

1. Look at the **front** person of both lines.
2. Whoever is shorter steps into the new line.
3. Repeat. When one line runs out, the rest of the other line just walks in as it is (it's already sorted).

That's the `mergeTwo` helper in the solution. It's exactly the "merge" step from **merge sort**.

### Now with `k` lines

**The slow way 🐢:** merge line 1 with line 2, then that big result with line 3, then with line 4… The big line gets walked over **again and again**, so the early students get moved about `k` times. That's `O(N · k)`.

**The smart way ⚡: merge in pairs, like a tournament 🏆**

```
Round 1:   A + B      C + D      E + F      G + H      (8 lines → 4)
Round 2:     AB + CD       EF + GH                     (4 lines → 2)
Round 3:         ABCD + EFGH                           (2 lines → 1) ✅
```

Each round **halves** the number of lines, so there are only about `log₂(k)` rounds. And in every round, each student is moved just **once**. That's `O(N · log k)`, much faster. This idea is called **divide and conquer**.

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
 * @param {ListNode[]} lists
 * @return {ListNode}
 */
var mergeKLists = function(lists) {
    if (!lists || lists.length === 0) return null;

    const mergeTwo = (l1, l2) => {
        let dummy = new ListNode(0);
        let current = dummy;

        while (l1 && l2) {
            if (l1.val < l2.val) {
                current.next = l1;
                l1 = l1.next;
            } else {
                current.next = l2;
                l2 = l2.next;
            }
            current = current.next;
        }
        current.next = l1 || l2;
        return dummy.next;
    };

    while (lists.length > 1) {
        let merged = [];
        for (let i = 0; i < lists.length; i += 2) {
            let l1 = lists[i];
            let l2 = i + 1 < lists.length ? lists[i + 1] : null;
            merged.push(mergeTwo(l1, l2));
        }
        lists = merged;
    }
    return lists[0];
};
```

### What Each Part Does

| Code | In simple words |
|------|-----------------|
| `if (!lists \|\| lists.length === 0) return null;` | No lines at all (Example 2)? Return an empty list. |
| `const mergeTwo = (l1, l2) => {` | A helper that merges **two** sorted lists into one. |
| `let dummy = new ListNode(0); let current = dummy;` | A fake starting node, so we always have something to attach to. `current` is the end of our new line. |
| `while (l1 && l2)` | Keep going while **both** lists still have people. |
| `if (l1.val < l2.val)` | Compare the two front people. |
| `current.next = l1; l1 = l1.next;` | `l1`'s front is smaller → attach it and move `l1` forward. |
| `else { current.next = l2; l2 = l2.next; }` | Otherwise attach `l2`'s front (this also handles ties). |
| `current = current.next;` | Move to the new end of our line. |
| `current.next = l1 \|\| l2;` | One list ran out. Attach whatever is left of the other one. It's already sorted. |
| `return dummy.next;` | Skip the fake node and return the real head. |
| `while (lists.length > 1)` | Keep doing rounds until only **one** list is left. |
| `for (let i = 0; i < lists.length; i += 2)` | Take the lists **two at a time**: (0,1), (2,3), (4,5)… |
| `let l2 = i + 1 < lists.length ? lists[i + 1] : null;` | If the count is odd, the last list has no partner, so it's paired with `null` and passes through unchanged. |
| `merged.push(mergeTwo(l1, l2));` | Save the merged pair for the next round. |
| `lists = merged;` | The next round works on the merged lists (half as many). |
| `return lists[0];` | The one list that's left is the answer. For `[[]]` (Example 3) it is `null`, which is an empty list. ✅ |

> 📸 The screenshot shows lines 1–28 of the code. The part after the `while` loop of `mergeTwo` (attaching the leftovers and the pairwise rounds) was rebuilt from that start, using the standard divide-and-conquer version. It passes all three examples.

**No new nodes are created.** We only re-point the `next` arrows of the nodes that already exist, like re-linking train carriages instead of building new ones.

---

## 🔍 Step-by-Step Dry Run

### Example 1: `lists = [[1,4,5],[1,3,4],[2,6]]`

Let's name the three lists:

```
A:  1 → 4 → 5
B:  1 → 3 → 4
C:  2 → 6
```

`lists.length` is 3, which is more than 1, so we start a round.

### Round 1: pair them up

| Pair | Lists | What happens |
|:----:|-------|--------------|
| `i = 0` | `A` + `B` | Merge them (below) |
| `i = 2` | `C` + `null` | No partner, so `C` passes through as `2 → 6` |

#### `mergeTwo(A, B)` step by step

| Step | Front of `l1` (A) | Front of `l2` (B) | `l1.val < l2.val`? | Take | New line so far |
|:----:|:-----------------:|:-----------------:|:------------------:|:----:|-----------------|
| 1 | 1 | 1 | `1 < 1` ❌ | B's **1** | 1 |
| 2 | 1 | 3 | `1 < 3` ✅ | A's **1** | 1 → 1 |
| 3 | 4 | 3 | `4 < 3` ❌ | B's **3** | 1 → 1 → 3 |
| 4 | 4 | 4 | `4 < 4` ❌ | B's **4** | 1 → 1 → 3 → 4 |
| 5 | 4 | *(empty)* | loop stops | — | B ran out |

Attach what's left of A (`4 → 5`):

```
AB:  1 → 1 → 3 → 4 → 4 → 5
```

After round 1: `lists = [AB, C]`, so 3 lists became **2**.

### Round 2: one pair left

`mergeTwo(AB, C)`:

| Step | Front of `AB` | Front of `C` | Take | New line so far |
|:----:|:-------------:|:------------:|:----:|-----------------|
| 1 | 1 | 2 | **1** | 1 |
| 2 | 1 | 2 | **1** | 1 → 1 |
| 3 | 3 | 2 | **2** | 1 → 1 → 2 |
| 4 | 3 | 6 | **3** | 1 → 1 → 2 → 3 |
| 5 | 4 | 6 | **4** | 1 → 1 → 2 → 3 → 4 |
| 6 | 4 | 6 | **4** | 1 → 1 → 2 → 3 → 4 → 4 |
| 7 | 5 | 6 | **5** | 1 → 1 → 2 → 3 → 4 → 4 → 5 |
| 8 | *(empty)* | 6 | loop stops | AB ran out |

Attach what's left of C (`6`):

```
1 → 1 → 2 → 3 → 4 → 4 → 5 → 6
```

After round 2: `lists` has just **1** list, so the `while` loop stops.

Return `lists[0]` → **`[1,1,2,3,4,4,5,6]`** ✅

### Example 2: `lists = []`

`lists.length === 0`, so the first line returns `null` → **`[]`** ✅

### Example 3: `lists = [[]]`

`lists.length` is 1, so the `while` loop never runs. `lists[0]` is an empty list (`null`) → **`[]`** ✅

### Quick Summary

| Round | Lists before | Lists after |
|:-----:|--------------|-------------|
| 1 | `A`, `B`, `C` (3) | `AB`, `C` (2) |
| 2 | `AB`, `C` (2) | `ABC` (1) ✅ |

---

## ⚠️ Common Mistakes

**1. Merging one by one into a growing result**

`result = merge(result, lists[i])` works, but the result gets walked again for every list. With `k = 10⁴` lists, that's `O(N · k)`. Merging in pairs keeps it at `O(N · log k)`.

**2. Forgetting to attach the leftovers**

When one list runs out, the rest of the other list must still be attached: `current.next = l1 || l2`. Without it, you lose the tail.

**3. Not handling empty inputs**

`[]` (no lists) and `[[]]` (one empty list) both must return an empty list. Also, some lists in the middle can be empty (`null`). `mergeTwo` handles `null` fine, because the `while` loop just doesn't run.

**4. Copying all values into an array and sorting**

It gives the right answer, but it creates new nodes and costs `O(N log N)` plus extra memory. It also misses the point: the lists are **already sorted**, so merging uses that.

---

## 🔁 Other Ways to Write It

Another classic way is a **min-heap** (priority queue): keep the **front** node of every list in the heap, always pull out the smallest, and push in its `next`. It's also `O(N · log k)`.

**Python** (min-heap with `heapq`):

```python
class Solution:
    def mergeKLists(self, lists: List[Optional[ListNode]]) -> Optional[ListNode]:
        heap = []
        for i, node in enumerate(lists):
            if node:
                heapq.heappush(heap, (node.val, i, node))   # i breaks ties

        dummy = ListNode(0)
        current = dummy
        while heap:
            val, i, node = heapq.heappop(heap)              # smallest front node
            current.next = node
            current = current.next
            if node.next:
                heapq.heappush(heap, (node.next.val, i, node.next))
        return dummy.next
```

**Java** (min-heap with `PriorityQueue`):

```java
class Solution {
    public ListNode mergeKLists(ListNode[] lists) {
        PriorityQueue<ListNode> heap = new PriorityQueue<>((a, b) -> a.val - b.val);
        for (ListNode node : lists) {
            if (node != null) heap.offer(node);
        }

        ListNode dummy = new ListNode(0);
        ListNode current = dummy;
        while (!heap.isEmpty()) {
            ListNode node = heap.poll();
            current.next = node;
            current = current.next;
            if (node.next != null) heap.offer(node.next);
        }
        return dummy.next;
    }
}
```

**C++** (min-heap with `priority_queue`):

```cpp
class Solution {
public:
    ListNode* mergeKLists(vector<ListNode*>& lists) {
        auto cmp = [](ListNode* a, ListNode* b) { return a->val > b->val; };
        priority_queue<ListNode*, vector<ListNode*>, decltype(cmp)> heap(cmp);
        for (ListNode* node : lists) {
            if (node) heap.push(node);
        }

        ListNode dummy(0);
        ListNode* current = &dummy;
        while (!heap.empty()) {
            ListNode* node = heap.top();
            heap.pop();
            current->next = node;
            current = current->next;
            if (node->next) heap.push(node->next);
        }
        return dummy.next;
    }
};
```

> Only the JavaScript solution was submitted on LeetCode (accepted, 0 ms). The JavaScript was also tested locally on all three examples, on 3,000 random inputs (checked against a simple "flatten and sort"), and on `k = 10⁴` one-node lists. The Python, Java and C++ versions were tested on all three examples.

---

## ⏱️ Complexity

Let `N` = total number of nodes, `k` = number of lists.

| | Value | Why |
|---|:-----:|-----|
| **Time** | `O(N · log k)` | There are about `log₂ k` rounds, and in each round every node is moved once. |
| **Space** | `O(k)` | The `merged` array holds up to `k / 2` list heads. No new nodes are created. |

| Approach | Time |
|----------|:----:|
| Merge one by one | `O(N · k)` |
| Flatten + sort | `O(N log N)` |
| **Merge in pairs (this solution)** | **`O(N · log k)`** |
| Min-heap | `O(N · log k)` |

---

## 🧠 Key Takeaways

- **Merging two sorted lists** is the building block: compare the fronts, take the smaller, attach the leftovers.
- **Merge in pairs, like a tournament**, so the number of lists halves every round → only `log k` rounds.
- A **dummy node** gives you a safe place to start building the new list.
- Re-link existing nodes instead of creating new ones.
- A **min-heap** is the other classic `O(N · log k)` way: always pull the smallest front node.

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
