[HOME](https://github.com/tanghocle123/BigInt_v2/wiki) » [TECHNICAL DOCUMENTATION](https://github.com/tanghocle123/BigInt_v2/wiki/TECHNICAL-DOCUMENTATION) » [MISCELLANEOUS](https://github.com/tanghocle123/BigInt_v2/wiki/Miscellaneous) » AB_COMP2
```C++
int ab_comp2(const BigInt& a,const BigInt& b, int64_t start1 , int64_t end1, int64_t start2, int64_t end2) const;
```
is a subroutine for por_add and por_sub, which are subroutines for multiplication.

Similar to [ab_comp](https://github.com/tanghocle123/BigInt_v2/wiki/ab_comp), its purpose is to compare the absolute value of a part of BigInt a (let's call it c) and a part of BigInt b (let's call it d) and return one of three values:
- -1 if |c| < |d|
- 0 if |c|==|d|
- 1 if |c| > |d|

It differs from [ab_comp](https://github.com/tanghocle123/BigInt_v2/wiki/ab_comp) because although it still returns the same values like ab_comp, it is actually comparing reversed string of a and b due to implementation details of this library's multiplication. That's why you'll see rbegin() instead of begin() like ab_comp inside of the implementation file of this function.

It is recommended that you read this wiki before copying the code, since it only works on reversed string.

It works by first comparing two bigint's length:
```C++
int m=end1-start1+1;
int n=end2-start2+1;
if(m>n) return 1;
if(m<n) return -1;
```
This helps save processing power, the algorthim doesn't have to traverse all the way to the end of each substring only to find out the two differs in length in the first place.

After comparing the two's lengths, if the algorithm hasn't ended yet, this means two BigInt are of the same length, then we can begin traversing from the most significant digit to the least significant digit.
```C++
auto it1=a.str.rbegin() + (a.length()-end1-1);
auto it1_end=a.str.rend() - start1;
auto it2=b.str.rbegin()+ (b.length()-end2-1);
auto it2_end=b.str.rend() - start2;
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
Figuring the starting point of c and d might take a little bit of knowledge on iterators and a little bit of testing.

if the code above is hard to follow, I have a pseudo-code version ( which is exactly like [ab_comp](https://github.com/tanghocle123/BigInt_v2/wiki/ab_comp))
```
c[i] is c's digit , from the most significant to the least significant
d[j] is d's digit, from the most  significant to the least significant
Going from the most  significant to the least significant
    if c[i]<d[j] then |c| is smaller than |d|
    if c[i]>d[j] then |c| is larger than |d|
    if c[i]==d[j] then we cannot decide yet, keep traversing

After traversing through all the digits, if we still couldn't decide yet, that means c's digits and d's digits (sequentially) are completely the same, therefore |c| equals |d|
```

Time complexity
- Worst case: O(n), n is the length of a or b.
- Best case: O(1).
- Average: O(n/2).