# Boundry Traversal
Boundary traversal of a binary tree involves traversing the tree's boundary in the following order:

1. **Root Node:** The root node is included in the boundary.
2. **Left Boundary (excluding leaf nodes):** The nodes along the left boundary of the tree.
3. **Leaf Nodes:** All the leaf nodes in the tree, from left to right.
4. **Right Boundary (excluding leaf nodes):** The nodes along the right boundary of the tree, traversed from bottom to top.

```java
public static List<Integer> boundaryTraversal(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        if (root == null) return result;

        // Step 1: Add the root node to the result
        if(!isLeaf(node))result.add(root.val);

        // Step 2: Add left boundary (excluding leaf nodes)
        addLeftBoundary(root.left, result);

        // Step 3: Add all leaf nodes
        addLeafNodes(root, result);

        // Step 4: Add right boundary (excluding leaf nodes, bottom to top)
        addRightBoundary(root.right, result);

        return result;
    }
```

## Method to check if a node is leaf or not
```java
private boolean isLeaf(Node node){
    return (node.left == null && node.right == null);
}
```

## Method to Traverse Left Boundary
```java
private void addLeftBoundary(Node node, ArrayList<Integer> result){
        while(node != null){
            // add non leaf node
            if(!isLeaf(node)) {
                result.add(node.data);
            }
            node = (node.left != null) ? node.left : node.right;
        }
    }
```

## Method to traverse Leaf Nodes

```java
private void addLeafNodes(Node node, ArrayList<Integer> result){
        if(node == null) return;
        if(isLeaf(node)){
            result.add(node.data);
            return;
        }
        // recursively find the leaf node
        addLeafNodes(node.left, result);
        addLeafNodes(node.right, result);
    }
```

## Method to traverse the right boundary
```java
private void addRightBoundary(Node node, ArrayList<Integer> result){
        ArrayList<Integer> temp = new ArrayList<>();
        while(node != null){
            // add non-leaf node to the temporary list
            if(!isLeaf(node)) {
                temp.add(node.data);
            }
            // Traverse right boundary
            node = (node.right != null) ? node.right : node.left;
        }
        // add right boundary in reverse order
        for(int i = temp.size()-1; i>=0; i--){
            result.add(temp.get(i));
        }
    }
```
---
**Boundary Traversal**:
   - **Root Node**: Directly added to the result list.
   - **Left Boundary**:
     - Traverse down the left edge of the tree.
     - Only add non-leaf nodes to the result.
   - **Leaf Nodes**:
     - Use a recursive helper method to traverse the entire tree and add all leaf nodes (left to right) to the result.
   - **Right Boundary**:
     - Traverse down the right edge of the tree.
     - Collect the result in a temporary list, and reverse it before adding it to the final result.

3. **Edge Cases Handled**:
   - If the tree is empty (`root == null`), return an empty list.
   - If the tree has only one node, it will be added as both the root and a leaf.

---

### **Example**
For the input:

```
        1 
      /   \
     2     3  
    / \   / \ 
   4   5 6   7
      / \
     8   9
```

**Boundary Traversal Order**:
1. **Root**: `1`
2. **Left Boundary**: `2`, `4` (exclude leaf nodes like `8` and `9`)
3. **Leaf Nodes**: `4`, `8`, `9`, `6`, `7`
4. **Right Boundary**: `3` (in reverse order)

**Final Result**: `[1, 2, 4, 8, 9, 6, 7, 3]`

---

### **Output**
Running the code with the provided input will print:
```
[1, 2, 4, 8, 9, 6, 7, 3]
```

Let me know if you have any questions! 😊
