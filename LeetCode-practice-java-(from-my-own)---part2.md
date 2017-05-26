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