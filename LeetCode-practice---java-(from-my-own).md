## Hamming Distance

    public class Solution {
        public int hammingDistance(int x, int y) {
            String a = Integer.toBinaryString(x);
            String b = Integer.toBinaryString(y);
            int maxLength = Math.max(a.length(),b.length());
            int needAddA = maxLength - a.length();
            while(needAddA>0)
            {
                needAddA--;
                a = "0"+a;
            }
            int needAddB = maxLength - b.length();
            while(needAddB>0)
            {
                needAddB--;
                b = "0"+b;
            }
            int ret = 0;
            for(int i = 0;i<maxLength;i++)
            {
                if(a.charAt(i) != b.charAt(i)){
                    ret++;
                }
            }
            return ret;

        }
    }
    public class Solution {
        public int hammingDistance(int x, int y) {
            String a = Integer.toBinaryString(x);
            String b = Integer.toBinaryString(y);
            int maxLength = Math.max(a.length(),b.length());
            int ret = 0;
            for(int i=0;i<32;i++)
            {
                if(((x & 1<<i) ^ (y & 1<<i)) != 0){
                    ret ++;
                }
            }
            return ret;

        }
    }

## Array Partition I
    public class Solution {
        public int arrayPairSum(int[] nums) {
            int sum = 0;
            int[] pool = new int[20001];
            for (int i = 0; i < nums.length; i++) {
                pool[nums[i] + 10000] += 1;
            }
            Integer pending = null;
            for (int j = 0; j < pool.length; j++) {
                int count = pool[j];
                while (count > 0) {
                    if (pending == null) {
                        pending = j - 10000;
                        ;
                    } else {
                        sum += pending;
                        pending = null;
                    }
                    count--;
                }
            }
            return sum;
        }
    }
## Reshape the Matrix
    public int[][] matrixReshape(int[][] nums, int r, int c) {
        int w = nums.length;
        int[][] ret = new int[r][c];
        int point = 0;
        if(w>0)
        {
            int h = nums[0].length;
            if(w*h!=r*c)
            {
                return nums;
            }
            for(int i=0;i<nums.length;i++)
            {
                for(int j=0;j<nums[i].length;j++)
                {
                    int target = nums[i][j];
                    int targetR = point/c;
                    int targetC = point%c;
                    ret[targetR][targetC] = target;
                    point++;
                }
            }
        }
        return ret;
    }

## Distribute Candies
        public class Solution {
        public int distributeCandies(int[] candies) {
            if(candies.length == 0)
            {
                return 0;
            }
            Arrays.sort(candies);
            int ret = 1;
            int targetSize = candies.length/2;
            int lastSisterLog = candies[0];
            int kind = 1;
            int sisterCount = 1;
            int brotherCount = 0;
            for(int i=1;i<candies.length;i++)
            {
                if(sisterCount == targetSize)
                {
                    return kind;
                }else if(brotherCount == targetSize)
                {
                    if(lastSisterLog!=candies[i])
                    {
                        kind++;
                    }
                    lastSisterLog = candies[i];
                    sisterCount++;
                }else{
                    if(lastSisterLog!=candies[i])
                    {
                        kind++;
                        lastSisterLog = candies[i];
                        sisterCount++;
                    }else{
                        brotherCount++;
                    }
                }
            }
            return kind;
        }
    }
## Number Complement
### Given a positive integer, output its complement number. The complement strategy is to flip the bits of its binary representation.

    /**
     * Integer.toBinaryString(30) + "|" + Integer.toBinaryString(31) + ":" + (~num & mask)
     * 11110|11111:1
     * @param
     * @return
     */
    public class Solution {
        public int findComplement(int num) {
            int mask = 1;
            while (mask < num)
            {
                mask = (mask << 1) | 1;
            }
            return ~num & mask;
        }
    }
## Reverse Words in a String III
### Given a string, you need to reverse the order of characters in each word within a sentence while still preserving whitespace and initial word order.
    public class Solution {
        public String reverseWords(String s) {
            int lastPos = 0;
            boolean lastIsBlank = false;
            String ret = "";
            if(s == null || s == "")
            {
                return s;
            }
            for(int i = 0; i< s.length();i++)
            {
                if(Character.toString(s.charAt(i)).equals(" ")){
                    if(lastIsBlank)
                    {
                        ret = ret + " ";
                    }else{
                        String target = s.substring(lastPos,i);
                        target = new StringBuilder(target).reverse().toString();
                        ret = ret + target + " ";
                    }
                    lastIsBlank = true;
                    lastPos = i+1;
                }else{
                    lastIsBlank = false;
                }
            }
            if(ret.length()!=s.length()){
                String target = s.substring(lastPos,s.length());
                target = new StringBuilder(target).reverse().toString();
                ret = ret + target;
            }
            return ret;
        }
    }
    public class Solution {
        public String reverseWords(String s) {
            int lastPos = 0;
            boolean lastIsBlank = false;
            Stack<String> st=new Stack<String>();
            String ret = "";
            if(s == null || s == "")
            {
                return s;
            }
            for(int i = 0; i< s.length();i++)
            {
                if(Character.toString(s.charAt(i)).equals(" ")){
                    if(lastIsBlank)
                    {
                        ret = ret + " ";
                    }else{
                        while(!st.isEmpty()){
                            ret = ret + st.pop();
                        }
                        ret = ret + " ";
                    }
                    lastIsBlank = true;
                    lastPos = i+1;
                }else{
                    st.push(Character.toString(s.charAt(i)));
                    lastIsBlank = false;
                }
            }
            if(ret.length()!=s.length()){
                String target = s.substring(lastPos,s.length());
                target = new StringBuilder(target).reverse().toString();
                ret = ret + target;
            }
            return ret;
        }
    }

    public class Solution {
        public String reverseWords(String s) {
            boolean lastIsBlank = false;
            String pendingStr = "";
            String ret = "";
            if(s == null || s == "")
            {
                return s;
            }
            for(int i = s.length()-1; i>=0;i--)
            {
                String iStr = Character.toString(s.charAt(i));
                if(iStr.equals(" ")){
                    if(lastIsBlank)
                    {
                        ret = " " + ret;
                    }else{
                        ret = " " + pendingStr + ret;
                        pendingStr = "";
                    }
                    lastIsBlank = true;
                }else{
                    pendingStr = pendingStr + iStr;
                    lastIsBlank = false;
                }
            }
            if(ret.length()!=s.length()){
                ret = pendingStr + ret;
            }
            return ret;
        }
    }
## Keyboard Row
### Given a List of words, return the words that can be typed using letters of alphabet on only one row's of American keyboard like the image below.
    public class Solution {
        public String[] findWords(String[] words) {
            ArrayList<String> ret = new ArrayList();
            for (int i = 0; i < words.length; i++) {
                String str = words[i];
                if (isContain(str)) {
                    ret.add(str);
                }
            }
            return ret.toArray(new String[0]);
        }

        public boolean isContain(String str) {
            int count = 0;
            int targetRow = -1;
            boolean add = false;
            char[] firstRow = new char[]{'a', 'A', 's', 'S', 'd', 'D', 'f', 'F', 'g', 'G', 'h', 'H', 'j', 'J', 'k', 'K', 'l', 'L'};
            char[] secondRow = new char[]{'q', 'Q', 'w', 'W', 'e', 'E', 'r', 'R', 't', 'T', 'Y', 'y', 'u', 'U', 'i', 'I', 'o', 'O', 'p', 'P'};
            char[] thirdRow = new char[]{'Z', 'z', 'X', 'x', 'C', 'c', 'V', 'v', 'B', 'b', 'N', 'n', 'M', 'm'};
            for (int j = 0; j < str.length(); j++) {
                if (contain(firstRow, str.charAt(j))) {
                    if (targetRow == -1 || targetRow == 1) {
                        targetRow = 1;
                        count++;
                    } else {
                        return false;
                    }
                } else if (contain(secondRow, str.charAt(j))) {
                    if (targetRow == -1 || targetRow == 2) {
                        targetRow = 2;
                        count++;
                    } else {
                        return false;
                    }
                } else if (contain(thirdRow, str.charAt(j))) {
                    if (targetRow == -1 || targetRow == 3) {
                        targetRow = 3;
                        count++;
                    } else {
                        return false;
                    }
                }
            }
            if (count == str.length()) {
                return true;
            } else {
                return false;
            }

        }

        public boolean contain(char[] row, char c) {
            for (char ca : row) {
                if (ca == c) return true;
            }
            return false;
        }

    }
    public class Solution {
        public List<String> fizzBuzz(int n) {
            ArrayList<String> ret = new ArrayList();
            int target3 = 3;
            int target5 = 5;
            for(int i = 1;i<=n;i++)
            {
                boolean mut3 = false;
                boolean mut5 = false;
                if(i == target3)
                {
                    mut3 = true;
                    target3 = target3+3;
                }
                if(i == target5)
                {
                    mut5 = true;
                    target5 = target5+5;
                }
                if(mut3 && mut5)
                {
                    ret.add("FizzBuzz");
                }else if(mut3)
                {
                    ret.add("Fizz");
                }else if(mut5)
                {
                    ret.add("Buzz");
                }else
                {
                    ret.add(i+"");
                }
            }
            return ret;
        }
    }

## Next Greater Element I
### You are given two arrays (without duplicates) nums1 and nums2 where nums1’s elements are subset of nums2. Find all the next greater numbers for nums1's elements in the corresponding places of nums2.

### The Next Greater Number of a number x in nums1 is the first greater number to its right in nums2. If it does not exist, output -1 for this number.
    public class Solution {
        public int[] nextGreaterElement(int[] findNums, int[] nums) {
            Map<Integer,Integer> vToPMap = new HashMap();
            Map<Integer,Integer> pToVMap = new HashMap();
            for(int i = 0;i<nums.length;i++)
            {
                vToPMap.put(nums[i],i);
                pToVMap.put(i,nums[i]);
            }
            for(int j = 0;j<findNums.length;j++)
            {
                int p = vToPMap.get(findNums[j]);
                int targetValue = -1;
                if(p>=0)
                {
                    while(p+1<nums.length)
                    {
                        if(pToVMap.containsKey(p+1) && pToVMap.get(p+1)>findNums[j]){
                            targetValue = pToVMap.get(p+1);
                            break;
                        }
                        p++;
                    }
                }
                findNums[j] = targetValue;
            }
            return findNums;
        }
    }

## Island Perimeter
### You are given a map in form of a two-dimensional integer grid where 1 represents land and 0 represents water. Grid cells are connected horizontally/vertically (not diagonally). The grid is completely surrounded by water, and there is exactly one island (i.e., one or more connected land cells). The island doesn't have "lakes" (water inside that isn't connected to the water around the island). One cell is a square with side length 1. The grid is rectangular, width and height don't exceed 100. Determine the perimeter of the island.

    public class Solution {
        public int islandPerimeter(int[][] grid) {
            int publicLines = 0;
            int step = 0;
            for(int i = 0;i<grid.length;i++){
                for(int j = 0;j<grid[i].length;j++)
                {
                    if(grid[i][j] == 1)
                    {
                        int pline = findPublicLines(grid,i,j);
                        step = step + (4-pline);
                        publicLines = publicLines + pline;
                    }
                }
            }
            return step;
        }

        int findPublicLines(int[][] grid,int i,int j)
        {
            int ret = 0;
            int leftItemI = i - 1;
            int leftItemJ = j;
            if(leftItemI>=0)
            {
                if(grid[leftItemI][leftItemJ] == 1)
                {
                    ret++;
                }
            }
            int rightItemI = i + 1;
            int rightItemJ = j;
            if(rightItemI<grid.length)
            {
                if(grid[rightItemI][rightItemJ] == 1)
                {
                    ret++;
                }
            }

            int topItemI = i;
            int topItemJ = j + 1;
            if(topItemJ<grid[i].length)
            {
                if(grid[topItemI][topItemJ] == 1)
                {
                    ret++;
                }
            }

            int bottomItemI = i;
            int bottomItemJ = j - 1;
            if(bottomItemJ>=0)
            {
                if(grid[bottomItemI][bottomItemJ] == 1)
                {
                    ret++;
                }
            }
            return ret;
        }
    }
## Max Consecutive Ones
    Input: [1,1,0,1,1,1]
    Output: 3
    Explanation: The first two digits or the last three digits are consecutive 1s.
    The maximum number of consecutive 1s is 3.
    public class Solution {
        public int findMaxConsecutiveOnes(int[] nums) {
            if (nums == null || nums.length == 0) {
                return 0;
            }

            int max = 0;
            int current = 0;

            for (int i = 0; i < nums.length; i++) {
                if (nums[i] == 0) {
                    if (current > max) {
                        max = current;
                    }
                    current = 0;
                } else {
                    current++;
                }
            }
            if (current > max) {
                max = current;
            }
            return max;
        }
    }

## Single Number
   Given an array of integers, every element appears twice except for one. Find that single one.

    public class Solution {
        public int singleNumber(int[] nums) {
            int ret = 0;
            for(int i = 0;i<nums.length;i++)
            {
                ret = ret ^ nums[i];
            }
            return ret;
        }
    }

## Longest Uncommon Subsequence I
   Given a group of two strings, you need to find the longest uncommon subsequence of this group of two strings. The longest uncommon subsequence is defined as the longest subsequence of one of these strings and this subsequence should not be any subsequence of the other strings.
   
     public class Solution {
        public int findLUSlength(String a, String b) {
            //return a.equals(b) ? -1 : Math.max(a.length(), b.length());
            int ret = -1;
            if(a.length()!=b.length()){
                return Math.max(a.length(),b.length());
            }
            for(int i = 0;i<a.length();i++){
                for(int j = i+1;j<=a.length();j++){
                    String str = a.substring(i,j);
                    if(!b.contains(str) && str.length()>ret){
                        ret = str.length();
                    }
                }
            }
            if(ret == a.length() && ret < b.length())
            {
                ret = b.length();
            }
            return ret;
        }
    }

## Average of Levels in Binary Tree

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
    public List<Double> averageOfLevels(TreeNode root) {
        List<Double> ret = new ArrayList();
        List<TreeNode> nodeList = new ArrayList();
        nodeList.add(root);
        ret.add(1.0 * root.val);
        while(nodeList.size()!=0)
        {
            Double count = 0.0;
            Double total = 0.0;
            List<TreeNode> newNodeList = new ArrayList();
            for(int i=0;i<nodeList.size();i++)
            {
                TreeNode node = nodeList.get(i);
                Double[] nodeRet = getTotalValueAndCount(node);
                Double retCount = nodeRet[1];
                Double retTotal = nodeRet[0];
                if(retCount>0)
                {
                    count+=retCount;
                    total+=retTotal;
                }
                if(node.left!=null)
                {
                    newNodeList.add(node.left);
                }
                if(node.right!=null)
                {
                    newNodeList.add(node.right);
                }
            }
            if(count>0.0)
            {
                Double val = total/count;
                ret.add(val);
            }
            nodeList.clear();
            nodeList.addAll(newNodeList);
        }
        return ret;
    }
    
    private Double[] getTotalValueAndCount(TreeNode node)
    {
        Double count = 0.0;
        Double total = 0.0;
        if(node.left!=null)
        {
            count++;
            total = total + node.left.val;
        }
        if(node.right!=null)
        {
            count++;
            total = total + node.right.val;
        }
        return new Double[]{total,count};
    }
    }