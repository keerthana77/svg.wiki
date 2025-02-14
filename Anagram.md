# Anagram problem 

Execution time is 30milliseconds

     var isAnagram = function(s, t) {
      if(s.length !== t.length)return false;

      const sorted = s.split("").sort().join("");
      const sorted1 = t.split("").sort().join("");

      return sorted === sorted1;
    };
    
    
    
The below code executes in 15milliseconds

      var isAnagram = function(s, t) {
        s = s.replace(/\s+/g, "").toLowerCase();
        t = t.replace(/\s+/g, "").toLowerCase();

        if (s.length !== t.length) return false;

        const charObject = {};


        for (let char of s) {
            charObject[char] = (charObject[char] || 0) + 1;
        }

        for (let char of t) {
            if (!charObject[char]) {
                return false;
            }
            charObject[char]--;
        }

        return true;
    };

