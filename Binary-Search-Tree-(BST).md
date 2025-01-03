A **Binary Search Tree (BST)** is a special type of Binary Tree. It is a data structure that maintains a sorted order of elements, making it efficient for searching, inserting, and deleting operations. BSTs are widely used in practical applications such as databases, searching algorithms, and dynamic data storage.

---

### **Definition of Binary Search Tree**
A Binary Search Tree is a tree where **each node satisfies the following properties**:

1. **The left subtree of a node contains only nodes with values less than the node’s value.**
2. **The right subtree of a node contains only nodes with values greater than the node’s value.**
3. **Both the left and right subtrees must also be binary search trees.**

This ordering property ensures that the tree is structured in a way that searching, insertion, and deletion operations are **efficient**.

---

### **Properties of a Binary Search Tree**

1. **Sorted Order Traversal**:
   - Performing an **inorder traversal** (Left → Root → Right) on a BST will always give the elements in **ascending order**.

2. **Efficiency in Operations**:
   - In an **ideal (balanced)** BST, searching, insertion, and deletion take **O(log n)** time because the height of the tree is minimal.
   - In the **worst case** (when the tree becomes a "linked list"), these operations degrade to **O(n)**.

3. **Unique Values**:
   - Typically, BSTs contain unique values. However, they can be modified to allow duplicates (e.g., with modifications to the left or right subtree to include equal elements).

---

### **Structure of a Binary Search Tree**
Here’s an example of a BST:

```
        8
       / \
      3   10
     / \    \
    1   6    14
       / \   /
      4   7 13
```

1. For any node in the BST:
   - Nodes in the left subtree have values less than the node (e.g., all values in the left subtree of `8` are less than `8`).
   - Nodes in the right subtree have values greater than the node (e.g., all values in the right subtree of `8` are greater than `8`).

2. **Inorder Traversal (Sorted Output)**:
   For this BST, an inorder traversal will produce the following sequence:
   ```
   1, 3, 4, 6, 7, 8, 10, 13, 14
   ```

---

### **BST Operations**
Let’s look at the main operations on a Binary Search Tree:

#### **1. Search**
The search operation takes advantage of the BST structure to quickly find a specific element.

- If the key matches the current node’s value, return the node.
- If the key is smaller, search in the left subtree.
- If the key is larger, search in the right subtree.

Algorithm:
- Time Complexity:
  - Best Case: O(log n) (if the tree is balanced).
  - Worst Case: O(n) (if the tree is skewed).

#### **2. Insert**
To insert a value into the BST:
- Compare the value with the current node:
  - If smaller, move to the left child.
  - If larger, move to the right child.
- When a suitable `null` position is found, insert the new value.

#### **3. Delete**
Deletion is the most complex operation in a BST. There are three possible cases:
1. **Node to be deleted is a leaf** (no children): Simply remove the node.
2. **Node to be deleted has one child**: Replace the node with its child.
3. **Node to be deleted has two children**:
   - Find the **inorder successor** (smallest value in the right subtree) or **inorder predecessor** (largest value in the left subtree).
   - Replace the node’s value with the successor/predecessor value.
   - Remove the successor/predecessor node.

---

### **Advantages of BST**
1. **Fast Lookup**: Searching for a value is efficient due to the sorted property.
2. **Efficient Insertions/Deletions**: When the tree is balanced, operations are O(log n).
3. **Sorted Order Access**: Easy traversal of nodes in sorted order using inorder traversal.

---

### **Disadvantages of BST**
1. **Imbalance**: When the tree becomes skewed (e.g., inserting values in sorted order), the performance degrades to **O(n)**.
2. **No Control over Balance**: Unbalanced trees require rebalancing to maintain efficiency. This can be solved by using self-balancing trees like **AVL Trees** or **Red-Black Trees**.
---
## Problems

- Level Order Traversal: [problem](https://www.geeksforgeeks.org/problems/level-order-traversal/1)
- Check for BST : [problem](https://www.geeksforgeeks.org/problems/check-for-bst/1)
- Left View of Binary Tree : [problem](https://www.geeksforgeeks.org/problems/left-view-of-binary-tree/1)
- Right View Of Binary Tree: [problem](https://www.geeksforgeeks.org/problems/right-view-of-binary-tree/1)
- 
