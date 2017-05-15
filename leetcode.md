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
