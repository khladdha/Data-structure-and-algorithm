
<img src="tree/images/108-Convert-Sorted-Array-to-Binary-Search-Tree.png" alt="Demo screenshot" width="300" height="500"/>

### Highlighted Core Logic

```java
        1. Array is already sorted.
	2. Find the middle element → make it the root.
	3. Elements on the left → construct left subtree.
	4. Elements on the right → construct right subtree.
	5. Repeat recursively until left > right.
	6. Return null when the range is empty.
```

### Real World Scenario
```java
	Banking scenario: A bank has a sorted list of 1 million customer IDs and wants to build a balanced BST for faster customer lookup.
		- Middle customer ID → Root.
		- Smaller IDs → Left subtree.
		- Larger IDs → Right subtree.
	Why? To create a balanced tree and search customer IDs efficiently in O(log n) time.
```
---

### Full Java Implementation

```java
class Solution {
    public TreeNode sortedArrayToBST(int[] nums) {

        return createBST(nums, 0, nums.length - 1);
        
    }

    public TreeNode createBST(int[] nums, int left, int right){
        if(left>right){return null;}

        // calculate mid

        int mid = left +(right-left)/2;

        // Create root node
        TreeNode root = new TreeNode(nums[mid]);

        // Construct left subtree
        root.left = createBST(nums, left, mid - 1);

        // Construct right subtree
        root.right = createBST(nums, mid + 1, right);

        return root;
    }
}
```
