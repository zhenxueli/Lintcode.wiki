/**
 * Definition of TreeNode:
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left, right;
 *     public TreeNode(int val) {
 *         this.val = val;
 *         this.left = this.right = null;
 *     }
 * }
 */
public class Solution {
    /**
     * @param root: The root of binary tree.
     * @return: Preorder in ArrayList which contains node values.
     */
    public ArrayList<Integer> preorderTraversal(TreeNode root) {
       ArrayList<Integer> result = new ArrayList<Integer>();
       Traverse(root,result);
       return result;
    }
    
    //do not need to declear global variable, create a private function,
    //and pass the varibale to this function
    //Recursion Solution
    private void Traverse(TreeNode root, ArrayList<Integer> result){
        if(root == null){
            return;
        }
        
        result.add(root.val);
        TravelRecursion(root.left,result);
        TravelRecursion(root.right,result);
    }
}