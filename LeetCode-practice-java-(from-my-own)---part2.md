## Detect Capital
   
   Given a word, you need to judge whether the usage of capitals in it is right or not.

   We define the usage of capitals in a word to be right when one of the following cases holds:

   All letters in this word are capitals, like "USA".
   All letters in this word are not capitals, like "leetcode".
   Only the first letter in this word is capital if it has more than one letter, like "Google".
   Otherwise, we define that this word doesn't use capitals in a right way.

     public class Solution {
        public boolean detectCapitalUse(String word) {
            boolean firstLetterIsCapital = false;
            int capitalLetterCount = 0;
            for(int i = 0;i<word.length();i++){
                char c = word.charAt(i);
                if(isCapitalLetter(c))
                {
                    capitalLetterCount++;
                    if(i == 0)
                    {
                        firstLetterIsCapital = true;
                    }
                }
            }
            if(capitalLetterCount == word.length())
            {
                return true;
            }else if(capitalLetterCount == 1 && firstLetterIsCapital)
            {
                return true;
            }else if(capitalLetterCount == 0)
            {
                return true;
            }
            return false;
        }

        private boolean isCapitalLetter(char c)
        {
            return c - 'A'>=0 && 'Z' - c >=0;
        }
    }

## Find All Numbers Disappeared in an Array
   Given an array of integers where 1 ≤ a[i] ≤ n (n = size of array), some elements appear twice and others appear once.
   Find all the elements of [1, n] inclusive that do not appear in this array.
   Could you do it without extra space and in O(n) runtime? You may assume the returned list does not count as extra space.

    public class Solution {
        public List<Integer> findDisappearedNumbers(int[] nums) {
            List<Integer> ret = new ArrayList();

            for(int j = 0;j<nums.length;j++)
            {
                nums[Math.abs(nums[j])-1] = -Math.abs(nums[Math.abs(nums[j])-1]);
            }
            for(int i = 0; i < nums.length; i++) {
                if(nums[i] > 0) {
                    ret.add(i+1);
                }
            }
            return ret;
        }
    }

## Maximum Depth of Binary Tree
   Given a binary tree, find its maximum depth.
   The maximum depth is the number of nodes along the longest path from the root node down to the farthest leaf node.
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
        public int maxDepth(TreeNode root) {
            return getDepth(0,root);
        }

        private int getDepth(int currentDepth,TreeNode node)
        {
            if(node == null)
            {
                return currentDepth;
            }
            currentDepth++;
            int leftDepth = getDepth(currentDepth,node.left);
            int rightDepth = getDepth(currentDepth,node.right);
            return  Math.max(leftDepth,rightDepth);
        }
    }