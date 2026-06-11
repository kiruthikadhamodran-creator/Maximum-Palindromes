Problem Statement

Given a string s and multiple queries (l, r), consider the substring s[l...r].

Using some or all characters of the substring, construct palindromes of maximum possible length. Count how many distinct maximum-length palindromes can be formed and output the result modulo 10⁹ + 7.

Approach

A palindrome is formed by:

Using character pairs to build the left half.
Mirroring the left half to form the right half.
Choosing one odd-frequency character as the center (if any exist).

For a substring:

Count the frequency of each character.
Compute the number of pairs:
pairs = freq[i] // 2
Let:
halfLen = sum(pairs)
oddCount = number of characters with odd frequency
Count distinct arrangements of the left half using multinomial coefficients.
Multiply by the number of possible center characters (oddCount), or 1 if none exist.
Formula

Let:

h=∑⌊
2
f
i
	​

	​

⌋

The number of maximum-length palindromes is:

∏(⌊
2
f
i
	​

	​

⌋!)
h!
	​

×max(1,oddCount)(mod10
9
+7)
Optimization

To answer many queries efficiently:

Use a prefix frequency array to obtain character counts of any substring in O(26).
Precompute:
Factorials
Modular inverse factorials

This allows each query to be answered in constant alphabet time.

Algorithm
Build prefix frequency counts for all characters.
Precompute factorials and inverse factorials modulo 10^9 + 7.
For each query:
Retrieve character frequencies.
Compute pair counts and odd counts.
Calculate multinomial coefficient.
Multiply by possible center choices.
Print the result.
Complexity Analysis
Preprocessing
Time Complexity: O(26 × n)
Space Complexity: O(26 × n)
Per Query
Time Complexity: O(26)
Space Complexity: O(1)
Python 3 Solution
MOD = 1000000007

s = input().strip()
n = len(s)

pref = [[0] * 26 for _ in range(n + 1)]

for i in range(n):
    for j in range(26):
        pref[i + 1][j] = pref[i][j]
    pref[i + 1][ord(s[i]) - ord('a')] += 1

fact = [1] * (n + 1)
for i in range(1, n + 1):
    fact[i] = fact[i - 1] * i % MOD

inv_fact = [1] * (n + 1)
inv_fact[n] = pow(fact[n], MOD - 2, MOD)

for i in range(n, 0, -1):
    inv_fact[i - 1] = inv_fact[i] * i % MOD


def answerQuery(l, r):
    freq = [pref[r][i] - pref[l - 1][i] for i in range(26)]

    half_len = 0
    odd_count = 0

    for f in freq:
        half_len += f // 2
        if f % 2:
            odd_count += 1

    ans = fact[half_len]

    for f in freq:
        ans = (ans * inv_fact[f // 2]) % MOD

    ans = (ans * max(1, odd_count)) % MOD

    return ans


q = int(input())

for _ in range(q):
    l, r = map(int, input().split())
    print(answerQuery(l, r))
Example
Input
week
2
1 4
2 3
Output
2
1
Explanation

For substring "week":

Frequencies: w=1, e=2, k=1
Left-half arrangements: 1
Possible centers: w or k
Total palindromes: 2

They are:

ewe
eke

For substring "ee":

ee

Only one maximum-length palindrome exists, so the answer is 1.
