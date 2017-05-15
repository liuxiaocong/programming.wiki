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