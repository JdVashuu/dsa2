Cermati DSA Revision - Part 1
HashMap + Two Pointers + Sliding Window
These are the patterns most likely to appear in an Easy–Medium backend interview.

1. Two Sum (HashMap)
Pattern
HashMap
Recognition
Find two numbers
Target sum
One pass lookup
Code
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {

        unordered_map<int,int> mp;

        for(int i=0;i<nums.size();i++){

            int need = target-nums[i];

            if(mp.count(need))
                return {mp[need],i};

            mp[nums[i]]=i;
        }

        return {};
    }
};
Complexity
Time : O(n)

Space : O(n)

1. Contains Duplicate
Pattern
HashSet
Code
class Solution {
public:
    bool containsDuplicate(vector<int>& nums) {

        unordered_set<int> st;

        for(int x:nums){

            if(st.count(x))
                return true;

            st.insert(x);
        }

        return false;
    }
};
Complexity
O(n)

O(n)

1. Valid Anagram
Pattern
Frequency Count
class Solution {
public:
    bool isAnagram(string s, string t) {

        if(s.size()!=t.size())
            return false;

        unordered_map<char,int> mp;

        for(char c:s)
            mp[c]++;

        for(char c:t){

            mp[c]--;

            if(mp[c]<0)
                return false;
        }

        return true;
    }
};
Complexity
O(n)

O(1)

1. Valid Palindrome
Pattern
Two Pointer
class Solution {
public:
    bool isPalindrome(string s) {

        int l=0;
        int r=s.size()-1;

        while(l<r){

            while(l<r && !isalnum(s[l]))
                l++;

            while(l<r && !isalnum(s[r]))
                r--;

            if(tolower(s[l])!=tolower(s[r]))
                return false;

            l++;
            r--;
        }

        return true;
    }
};
Complexity
O(n)

O(1)

1. Move Zeroes
Pattern
Two Pointer
class Solution {
public:
    void moveZeroes(vector<int>& nums) {

        int j=0;

        for(int i=0;i<nums.size();i++){

            if(nums[i]!=0){

                swap(nums[i],nums[j]);

                j++;
            }
        }
    }
};
Complexity
O(n)

O(1)

1. Container With Most Water
Pattern
Two Pointer
class Solution {
public:
    int maxArea(vector<int>& height) {

        int l=0;
        int r=height.size()-1;

        int ans=0;

        while(l<r){

            ans=max(ans,
                    min(height[l],height[r])*(r-l));

            if(height[l]<height[r])
                l++;
            else
                r--;
        }

        return ans;
    }
};
Complexity
O(n)

O(1)

1. Longest Substring Without Repeating Characters
Pattern
Sliding Window
class Solution {
public:
    int lengthOfLongestSubstring(string s) {

        unordered_set<char> st;

        int l=0;

        int ans=0;

        for(int r=0;r<s.size();r++){

            while(st.count(s[r])){

                st.erase(s[l]);

                l++;
            }

            st.insert(s[r]);

            ans=max(ans,r-l+1);
        }

        return ans;
    }
};
Complexity
O(n)

O(n)

1. Maximum Average Subarray I
Pattern
Sliding Window
class Solution {
public:
    double findMaxAverage(vector<int>& nums, int k) {

        double sum=0;

        for(int i=0;i<k;i++)
            sum+=nums[i];

        double ans=sum;

        for(int i=k;i<nums.size();i++){

            sum+=nums[i];

            sum-=nums[i-k];

            ans=max(ans,sum);
        }

        return ans/k;
    }
};
Complexity
O(n)

O(1)

🚀 Part 1 Recognition Cheat Sheet
If the question says...	Use...
Find two numbers, target sum	HashMap
Duplicate detection	HashSet
Character frequency	HashMap
Compare from both ends	Two Pointers
Move elements in-place	Two Pointers
Max area between ends	Two Pointers
Longest/Shortest substring	Sliding Window
Fixed-size subarray	Sliding Window
🎯 Interview Tips
For every solution, explain your reasoning in this order:
1. Pattern:
"This is a HashMap/Two Pointer/Sliding Window problem because we need efficient lookup (or a moving window, or comparisons from both ends)."
1. Approach:
"I'll solve it in one pass using..."
1. Complexity:
"Time complexity is O(n), and space complexity is O(1) or O(n), depending on the auxiliary data structure."
This explanation is often just as important as writing the correct code.

Cermati DSA Revision – Part 2
Binary Search + Stack + Queue/BFS
These patterns appear very frequently in backend interviews.

1. Binary Search
Pattern
Binary Search
Recognition
Sorted array
Find target
O(log n)
Code
class Solution {
public:
    int search(vector<int>& nums, int target) {

        int l = 0;
        int r = nums.size() - 1;

        while (l <= r) {

            int mid = l + (r - l) / 2;

            if (nums[mid] == target)
                return mid;

            else if (nums[mid] < target)
                l = mid + 1;

            else
                r = mid - 1;
        }

        return -1;
    }
};
Complexity
Time : O(log n)

Space : O(1)

1. Search Insert Position
Pattern
Binary Search
class Solution {
public:
    int searchInsert(vector<int>& nums, int target) {

        int l = 0;
        int r = nums.size() - 1;

        while (l <= r) {

            int mid = l + (r - l) / 2;

            if (nums[mid] == target)
                return mid;

            else if (nums[mid] < target)
                l = mid + 1;

            else
                r = mid - 1;
        }

        return l;
    }
};
Complexity
O(log n)

O(1)

1. First Bad Version
Pattern
Binary Search on Answer
class Solution {
public:
    int firstBadVersion(int n) {

        int l = 1;
        int r = n;

        while (l < r) {

            int mid = l + (r - l) / 2;

            if (isBadVersion(mid))
                r = mid;
            else
                l = mid + 1;
        }

        return l;
    }
};
Interview Trick
Whenever you hear
* First
* Minimum
* Earliest
* Smallest valid answer
👉 Think Binary Search on Answer

1. Valid Parentheses
Pattern
Stack
class Solution {
public:
    bool isValid(string s) {

        stack<char> st;

        for (char c : s) {

            if (c == '(' || c == '[' || c == '{')
                st.push(c);

            else {

                if (st.empty())
                    return false;

                if (c == ')' && st.top() != '(')
                    return false;

                if (c == ']' && st.top() != '[')
                    return false;

                if (c == '}' && st.top() != '{')
                    return false;

                st.pop();
            }
        }

        return st.empty();
    }
};
Complexity
O(n)

O(n)

1. Daily Temperatures
Pattern
Monotonic Stack
class Solution {
public:
    vector<int> dailyTemperatures(vector<int>& temp) {

        int n = temp.size();

        vector<int> ans(n);

        stack<int> st;

        for (int i = 0; i < n; i++) {

            while (!st.empty() && temp[i] > temp[st.top()]) {

                int idx = st.top();

                st.pop();

                ans[idx] = i - idx;
            }

            st.push(i);
        }

        return ans;
    }
};
Interview Recognition
Whenever you hear
Next Greater

Next Smaller

Previous Greater

Previous Smaller
👉 Think Monotonic Stack

1. Number of Islands
Pattern
BFS
class Solution {
public:
    int numIslands(vector<vector<char>>& grid) {

        int m = grid.size();

        int n = grid[0].size();

        int islands = 0;

        vector<pair<int,int>> dir = {
            {1,0},{-1,0},{0,1},{0,-1}
        };

        for(int i=0;i<m;i++){

            for(int j=0;j<n;j++){

                if(grid[i][j]=='1'){

                    islands++;

                    queue<pair<int,int>> q;

                    q.push({i,j});

                    grid[i][j]='0';

                    while(!q.empty()){

                        auto [x,y]=q.front();

                        q.pop();

                        for(auto d:dir){

                            int nx=x+d.first;

                            int ny=y+d.second;

                            if(nx>=0 && ny>=0 &&
                               nx<m && ny<n &&
                               grid[nx][ny]=='1'){

                                grid[nx][ny]='0';

                                q.push({nx,ny});
                            }
                        }
                    }
                }
            }
        }

        return islands;
    }
};
Complexity
O(m*n)

O(m*n)

1. Rotting Oranges
Pattern
Multi-source BFS
class Solution {
public:
    int orangesRotting(vector<vector<int>>& grid) {

        queue<pair<int,int>> q;

        int fresh = 0;

        int m = grid.size();

        int n = grid[0].size();

        for(int i=0;i<m;i++){

            for(int j=0;j<n;j++){

                if(grid[i][j]==2)
                    q.push({i,j});

                else if(grid[i][j]==1)
                    fresh++;
            }
        }

        int time = 0;

        vector<pair<int,int>> dir={
            {1,0},{-1,0},{0,1},{0,-1}
        };

        while(!q.empty() && fresh){

            int sz=q.size();

            while(sz--){

                auto [x,y]=q.front();

                q.pop();

                for(auto d:dir){

                    int nx=x+d.first;

                    int ny=y+d.second;

                    if(nx>=0 && ny>=0 &&
                       nx<m && ny<n &&
                       grid[nx][ny]==1){

                        grid[nx][ny]=2;

                        fresh--;

                        q.push({nx,ny});
                    }
                }
            }

            time++;
        }

        return fresh ? -1 : time;
    }
};
Complexity
O(m*n)

O(m*n)

🚀 Part 2 Recognition Cheat Sheet
If the question says...	Think...
Sorted array	Binary Search
First/Last occurrence	Binary Search
Smallest valid answer	Binary Search on Answer
Parentheses	Stack
Next Greater Element	Monotonic Stack
Level by Level	BFS
Shortest Path (Unweighted)	BFS
Grid Traversal	BFS
Spread over time	Multi-source BFS
⭐ Cermati Interview Tips
If interviewer asks
Why BFS instead of DFS?
Answer:
"BFS explores nodes level by level, so it naturally gives the shortest path in an unweighted graph. It's also well-suited for problems like level-order traversal or simulations where changes spread outward, such as Rotting Oranges."

If interviewer asks
Why Stack?
Answer:
"A stack follows Last-In-First-Out (LIFO), which makes it ideal for matching nested structures like parentheses or for maintaining a monotonic sequence to efficiently find the next greater or smaller element."

If interviewer asks
Why Binary Search?
Answer:
"Because the search space is ordered. Binary Search lets us eliminate half of the remaining elements on each step, reducing the time complexity from O(n) to O(log n)."


Cermati DSA Revision – Part 3
DFS + Heap + Prefix Sum + Intervals
These are commonly asked Easy–Medium patterns.

1. Flood Fill
Pattern
DFS
Recognition
Grid
Connected Cells
Paint
Code
class Solution {
public:

    void dfs(vector<vector<int>>& image, int r, int c,
             int oldColor, int newColor){

        if(r<0 || c<0 || r>=image.size() || c>=image[0].size())
            return;

        if(image[r][c]!=oldColor)
            return;

        image[r][c]=newColor;

        dfs(image,r+1,c,oldColor,newColor);
        dfs(image,r-1,c,oldColor,newColor);
        dfs(image,r,c+1,oldColor,newColor);
        dfs(image,r,c-1,oldColor,newColor);
    }

    vector<vector<int>> floodFill(vector<vector<int>>& image,
                                  int sr, int sc, int color) {

        if(image[sr][sc]==color)
            return image;

        dfs(image,sr,sc,image[sr][sc],color);

        return image;
    }
};
Complexity
Time : O(m*n)

Space : O(m*n)

1. Clone Graph
Pattern
DFS + HashMap
Code
class Solution {
public:

    unordered_map<Node*,Node*> mp;

    Node* cloneGraph(Node* node) {

        if(node==NULL)
            return NULL;

        if(mp.count(node))
            return mp[node];

        Node* copy=new Node(node->val);

        mp[node]=copy;

        for(auto nei:node->neighbors){

            copy->neighbors.push_back(cloneGraph(nei));
        }

        return copy;
    }
};
Interview Point
Need HashMap because graphs can have
* Cycles
* Shared Nodes
Without a HashMap you'll create duplicates or recurse forever.

1. Top K Frequent Elements
Pattern
HashMap + Heap
Code
class Solution {
public:
    vector<int> topKFrequent(vector<int>& nums, int k) {

        unordered_map<int,int> freq;

        for(int x:nums)
            freq[x]++;

        priority_queue<pair<int,int>> pq;

        for(auto x:freq){

            pq.push({x.second,x.first});
        }

        vector<int> ans;

        while(k--){

            ans.push_back(pq.top().second);

            pq.pop();
        }

        return ans;
    }
};
Complexity
O(n log n)

O(n)

1. K Closest Points to Origin
Pattern
Heap
Code
class Solution {
public:
    vector<vector<int>> kClosest(vector<vector<int>>& points, int k) {

        priority_queue<pair<int,int>> pq;

        for(int i=0;i<points.size();i++){

            int d=points[i][0]*points[i][0]+
                  points[i][1]*points[i][1];

            pq.push({d,i});

            if(pq.size()>k)
                pq.pop();
        }

        vector<vector<int>> ans;

        while(!pq.empty()){

            ans.push_back(points[pq.top().second]);

            pq.pop();
        }

        return ans;
    }
};
Complexity
O(n log k)

O(k)

1. Subarray Sum Equals K
Pattern
Prefix Sum + HashMap
Recognition
Question contains
Subarray

Sum

Target

Code
class Solution {
public:
    int subarraySum(vector<int>& nums, int k) {

        unordered_map<int,int> mp;

        mp[0]=1;

        int sum=0;

        int ans=0;

        for(int x:nums){

            sum+=x;

            if(mp.count(sum-k))
                ans+=mp[sum-k];

            mp[sum]++;
        }

        return ans;
    }
};
Complexity
O(n)

O(n)

1. Merge Intervals
Pattern
Sorting
Recognition
Intervals

Overlap

Merge

Code
class Solution {
public:
    vector<vector<int>> merge(vector<vector<int>>& intervals) {

        sort(intervals.begin(),intervals.end());

        vector<vector<int>> ans;

        for(auto interval:intervals){

            if(ans.empty() ||
               ans.back()[1]<interval[0]){

                ans.push_back(interval);
            }
            else{

                ans.back()[1]=max(ans.back()[1],
                                  interval[1]);
            }
        }

        return ans;
    }
};
Complexity
Time : O(n log n)

Space : O(n)

⭐ Heap Cheat Sheet
Max Heap
priority_queue<int> pq;
Largest element on top

Min Heap
priority_queue<int,
vector<int>,
greater<int>> pq;
Smallest element on top

Pair Heap
priority_queue<pair<int,int>> pq;
Sorts by first value.

⭐ DFS Template
void dfs(int node){

    visited[node]=true;

    for(auto next:graph[node]){

        if(!visited[next]){

            dfs(next);
        }
    }
}

⭐ Prefix Sum Template
unordered_map<int,int> mp;

mp[0]=1;

int sum=0;

for(int x:nums){

    sum+=x;

    if(mp.count(sum-k))

        ans+=mp[sum-k];

    mp[sum]++;
}

⭐ Merge Interval Template
sort(intervals.begin(),intervals.end());

for(each interval){

    if(no overlap)

        push

    else

        merge
}

🎯 Final Recognition Table (Memorize This)
If you see...	Use...
Two numbers, target	HashMap
Duplicate	HashSet
Frequency	HashMap
Sorted array	Two Pointers / Binary Search
Longest/Shortest substring	Sliding Window
Range sum / Subarray sum	Prefix Sum
Parentheses / Next Greater	Stack
Top K	Heap
Grid traversal	DFS / BFS
Shortest path (unweighted)	BFS
Connected components	DFS
Overlapping intervals	Sort + Merge
🚀 Cermati Last-Minute Interview Advice
If you get stuck during coding, don't stay silent. Say something like:
"I'll first identify the pattern. This looks like a Sliding Window problem because we're looking for the longest substring with a dynamic window."
or
"Since I need fast lookups of previously seen values, I'll use a HashMap to reduce the time complexity from O(n²) to O(n)."
Interviewers usually value this reasoning. It shows that you understand why you're choosing an approach, not just how to write the code.
With Parts 1–3, you now have solutions and templates covering the most common Easy–Medium DSA patterns that are likely to come up in a Cermati-style backend interview. Good luck tomorrow!
