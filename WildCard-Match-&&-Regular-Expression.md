Regular Expression
1. Recursion

    public boolean isMatch(String s, String p){
         if (s.length() == 0) {
           int i = 1;
           while (i < p.length() && p.charAt(i) == '*')
                 i += 2; 
           return i == p.length + 1;
         }
         for (int i = 0; i < s.length(); ++i)
            for (int j = 0; j < p.length(); ++j) {
                  char sc = s.charAt(i);
                  if (p.charAt(j) == '*') {
                        
                   } else
                  
           }
    }

2. DP O(N^2) space & complexity


3. DP  o(n^2) complexity with o (n) space