Regular Expression
## 1. Recursion 
    
    public class Solution {
    public boolean isMatch(String s, String p){
     if (s.length() == 0) {
         int i = 0;
         while (i < p.length() - 1 && p.charAt(i + 1) == '*')
            i += 2;
         return i == p.length();
     }   
     if (p.length() == 0)
        return s.length() == 0;
     if (p.length() > 1 && p.charAt(1) == '*') {
         return ((p.charAt(0) == s.charAt(0)|| p.charAt(0) == '.') && isMatch(s.substring(1), p)) || (isMatch(s, p.substring(2)));
     } else {
         return isMatch(s.substring(1), p.substring(1)) && (s.charAt(0) == p.charAt(0) || p.charAt(0) == '.');
      }
    }
    }
    

## 2. DP O(N^2) space & complexity
    
    
    public class Solution {
   
    public boolean isMatch(String s, String p) {    
    int sL=s.length(), pL=p.length();
    boolean[][] dp = new boolean[sL+1][pL+1];
    dp[0][0] = true; // If s and p are "", isMathch() returns true;
    for(int i=0; i<=sL; i++) {
        // j starts from 1, since dp[i][0] is false when i!=0;
        for(int j=1; j<=pL; j++) {
            char c = p.charAt(j-1);

            if(c != '*') {
                // The last character of s and p should match;
                // And, dp[i-1][j-1] is true;
                dp[i][j] = i>0 && dp[i-1][j-1] && (c=='.' || c==s.charAt(i-1));
            }
            else {
                // Two situations:
                // (1) dp[i][j-2] is true, and there is 0 preceding element of '*';
                // (2) The last character of s should match the preceding element of '*';
                //     And, dp[i-1][j] should be true;
                dp[i][j] = (j>1 && dp[i][j-2]) ||
                           (i>0 && dp[i-1][j] && (p.charAt(j-2)=='.' || p.charAt(j-2)==s.charAt(i-1)));
            }
        }
    }

    return dp[sL][pL];
    }
    }

## 3. DP  o(n^2) complexity with o (n) space