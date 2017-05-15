****Hamming Distance****
<pre-formatted>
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
</pre-formatted>