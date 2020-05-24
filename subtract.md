[HOME](https://github.com/tanghocle123/BigInt_v2/wiki) » [TECHNICAL DOCUMENTATION](https://github.com/tanghocle123/BigInt_v2/wiki/TECHNICAL-DOCUMENTATION) » [MISCELLANEOUS](https://github.com/tanghocle123/BigInt_v2/wiki/Miscellaneous) » subtract

```C++
BigInt subtract(const BigInt &a, const BigInt &b) const;
```
is a subroutine for addition and subtraction, specifically operator + and -.

It takes two BigInt a and b, with |a|>=|b| and returns a BigInt c, which is the difference between |a| and |b|.

Pseudo-code variables:
- a[i] : a's digits, from the least significant to the most significant.
- b[j]: b's digits, from the least significant to the most significant.
- c[q] : c's digits, from the least significant to the most significant.
- res : difference of a[i] and b[j] and carry
- carry : to carry either 0 or 1 (if res is postive, carry will be 0, else carry will be 1).

Pseudo-code
```
c is a BigInt with length of (a.length)
every digit in c is 0
res=0 and carry=0
Traversing through a's digit, b's digit, c's digit
    if we reach the end of a's digits, a[i]=0
    if we reach the end of b's digits, b[i]=0
    res = a[i] - b[j] - carry
    if(res<0) 
        res+=10
        carry=1
    else
        carry=0
    c[q]=res;
```
subtract also reverses string afterwards like [add](https://github.com/tanghocle123/BigInt_v2/wiki/add)