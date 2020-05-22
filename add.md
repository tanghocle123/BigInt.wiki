[HOME](https://github.com/tanghocle123/BigInt_v2/wiki) » [TECHNICAL DOCUMENTATION](https://github.com/tanghocle123/BigInt_v2/wiki/TECHNICAL-DOCUMENTATION) » [MISCELLANEOUS](https://github.com/tanghocle123/BigInt_v2/wiki/Miscellaneous) » add

```C++
BigInt add(const BigInt& a,const BigInt& b) const;
```
is a subroutine for addition, specifically operator +.

It takes two BigInt a and b, with |a|>=|b| and returns a BigInt c, which is the sum of a and b.

First I'll introduce some members to the party, it isn't the most precise way to describe these variables, but they'll work for pseudo-code.
- it1 : a's digits, from the least significant to the most significant.
- it2 : b's digits, from the least significant to the most significant.
- it3 : c's digits, from the least significant to the most significant.
- res : sum of it1 and it2 and carry
- carry : to carry the more significant digit between the two digits in res (if res only has 1 digits, carry will be 0, else carry will be 1) to the next digit in c's digits

Pseudo-code:
```
c is a BigInt with length of (a.length+1)
every digit in c is 0
res=0 and carry=0
Traversing through a's digit, b's digit, c's digit
    res = it1 + it2 + carry
    // Get the less significant digit of res and put it in it3
    // We have to watch out for carry too
    it3 = (res)%10
    carry=res/10
```