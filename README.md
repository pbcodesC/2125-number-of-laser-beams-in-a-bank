# 2125-number-of-laser-beams-in-a-bank
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int numberOfBeams(vector<string>& bank) {
        int prev = 0;   // number of devices in the last non-empty row
        int ans = 0;

        for (string &row : bank) {
            int curr = count(row.begin(), row.end(), '1'); // count devices in this row
            if (curr > 0) {
                ans += prev * curr; // add beams between previous and current non-empty row
                prev = curr;        // update previous
            }
        }
        return ans;
    }
};
