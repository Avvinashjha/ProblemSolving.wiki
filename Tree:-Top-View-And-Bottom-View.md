# Top View
The top view of a binary tree is the set of nodes visible when the tree is viewed from the top. In other words, for each horizontal distance from the root, only the topmost node is visible in the top view.

Algorithm
1. Use a queue for level-order traversal, storing pairs of:
   - The node itself.
   - Its horizontal distance (HD).
2. Use a TreeMap to store the first node encountered at each horizontal distance during the traversal.
3. For every node in the queue:
   - Compute its horizontal distance.
   - If the HD is not already in the map, store it.
   - Add its left and right children to the queue with updated HD values.
4. After traversal, extract values from the map for the top view.

## Code Implementation
- Pair class to store horizontal distance and node
```java
static class Pair {
        TreeNode node;
        int hd; // Horizontal distance

        Pair(TreeNode node, int hd) {
            this.node = node;
            this.hd = hd;
        }
    }
```

-  Method to Implement top View
```java
public static List<Integer> topView(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        if (root == null) return result;

        // Use TreeMap to store horizontal distance (HD) and its corresponding node
        TreeMap<Integer, Integer> map = new TreeMap<>();
        Queue<Pair> queue = new LinkedList<>();

        // Start with root node at HD = 0
        queue.add(new Pair(root, 0));

        while (!queue.isEmpty()) {
            Pair current = queue.poll();
            TreeNode node = current.node;
            int hd = current.hd;

            // If HD is not yet in the map, add it (first occurrence at each HD)
            if (!map.containsKey(hd)) {
                map.put(hd, node.data);
            }

            // Add left child with HD - 1
            if (node.left != null) {
                queue.add(new Pair(node.left, hd - 1));
            }

            // Add right child with HD + 1
            if (node.right != null) {
                queue.add(new Pair(node.right, hd + 1));
            }
        }

        // Traverse the TreeMap and add all values to the result
        for (Map.Entry<Integer, Integer> entry : map.entrySet()) {
            result.add(entry.getValue());
        }

        return result;
    }
```
### **Example**

#### Input:
```text
        1
       / \
      2   3
     / \ / \
    4  5 6  7
```

#### **Explanation**:
- Horizontal distances:  
  - \(HD = -2\): Node \(4\).  
  - \(HD = -1\): Node \(2\).  
  - \(HD = 0\): Node \(1\).  
  - \(HD = +1\): Node \(3\).  
  - \(HD = +2\): Node \(7\).

#### Output:
```text
Top view: [4, 2, 1, 3, 7]
```

---

### **Complexity Analysis**

1. **Time Complexity**:
   - Each node is processed once during the level-order traversal: \(O(n)\).
   - Insertion in the `TreeMap`: \(O(\log n)\) for each node.
   - Overall: \(O(n \log n)\), where \(n\) is the number of nodes.

2. **Space Complexity**:
   - Storage for the `TreeMap`: \(O(n)\) for \(n\) nodes.
   - Queue storage for level-order traversal: \(O(n)\).

---

# Bottom View
Algorithm
1. Use a queue for level-order traversal, storing pairs of:
   - The node itself.
   - Its horizontal distance (HD).
2. Use a TreeMap to store the first node encountered at each horizontal distance during the traversal.
3. For every node in the queue:
   - Compute its horizontal distance.
   - **Update the map with the updated node for that HD**
   - Add its left and right children to the queue with updated HD values.
4. After traversal, extract values from the map for the top view.

## Code Implementation
```java
public ArrayList <Integer> bottomView(Node root)
    {
        ArrayList<Integer> result = new ArrayList<>();
        // Code here
        if(root == null) return  result;
        
        Queue<Pair> queue = new LinkedList<>();
        TreeMap<Integer, Integer> widthNodeMap = new TreeMap<>();
        
        queue.add(new Pair(root, 0));
        
        while(!queue.isEmpty()){
            Pair current= queue.poll();
            Node currentNode = current.node;
            int currentWidth = current.width;
            widthNodeMap.put(currentWidth, currentNode.data);
            if(currentNode.left != null){
                queue.add(new Pair(currentNode.left, currentWidth-1));
            }
            if(currentNode.right != null){
                queue.add(new Pair(currentNode.right, currentWidth + 1));
            }
        }
        for(Map.Entry<Integer, Integer> entry: widthNodeMap.entrySet()){
            result.add(entry.getValue());
        }
        return result;
    }
```