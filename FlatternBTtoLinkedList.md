###1. inorderTravel

###2. cut left branch onto the right branch, Caution: need to attention the preserve the original right branch, or it cause infinite loop.

    /**
     * Definition for a binary tree node.
     * public class TreeNode {
     *     int val;
     *     TreeNode left;
     *     TreeNode right;
     *     TreeNode(int x) { val = x; }
     * }
      */
     public class Solution {
        public void flatten(TreeNode root) {
        if (root == null) return;
        flatternBT(root);
    }
    public TreeNode flatternBT(TreeNode root) {
        TreeNode node = root;
        TreeNode right = root.right;
        if (root.left != null) {
            root.right = root.left;
            node = flatternBT(root.left);
            root.left = null;
        }
        if (right != null) {
            node.right = right;
            node = flatternBT(right);
        }
        return node;
     }
     }