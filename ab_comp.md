[HOME](https://github.com/tanghocle123/BigInt_v2/wiki) » [TECHNICAL DOCUMENTATION](https://github.com/tanghocle123/BigInt_v2/wiki/TECHNICAL-DOCUMENTATION) » [MISCELLANEOUS](https://github.com/tanghocle123/BigInt_v2/wiki/Miscellaneous) » AB_COMP


```C++
int ab_comp(const BigInt&, const BigInt&) const;
```
is a subroutine for addition, and operator ==

Its purpose is to compare the absolute values of two BigInt a, b and return one of three values:
- -1 if |a| < |b|
- 0 if |a|==|b|
- 1 if |a| > |b|

It works by first comparing two bigint's length:
```C++
int m=a.length();
int n=b.length();
if(m>n) return 1;
if(m<n) return -1;
```
This helps save processing power, the algorthim doesn't have to traverse all the way to the end of each string only to find out the two differs in length in the first place.

After comparing the two's lengths, if the algorithm hasn't ended yet, this means two BigInt are of the same length, then we can begin traversing from the most significant digit to the least significant digit.
```C++
auto it1=a.str.begin();
auto it1_end=a.str.end();
auto it2=b.str.begin();
auto it2_end=b.str.end(); 
for(;it1!=it1_end && it2!=it2_end;++it1,++it2)
    {
        if(*it1<*it2)
        {
            return -1;
        }
        else if(*it1>*it2)
        {
            return 1;
        }
    }
return 0;
```
if the code above is hard to follow, I have a pseudo-code version
```
a[i] is a's digit , from the most significant to the least significant
b[j] is b's digit, from the most  significant to the least significant
Going from the most  significant to the least significant
    if a[i]<b[j] then |a| is smaller than |b|
    if a[i]>b[j] then |a| is larger than |b|
    if a[i]==b[j] then we cannot decide yet, keep traversing

After traversing through all the digits, if we still couldn't decide yet, that means a's digits and b's digits (sequentially) are completely the same, therefore |a| equals |b|
```

Time complexity
- Worst case: O(n), n is the length of a or b.
- Best case: O(1).
- Average: O(n/2).