[HOME](https://github.com/tanghocle123/BigInt_v2/wiki) » [TECHNICAL DOCUMENTATION](https://github.com/tanghocle123/BigInt_v2/wiki/TECHNICAL-DOCUMENTATION) » [MISCELLANEOUS](https://github.com/tanghocle123/BigInt_v2/wiki/Miscellaneous) » IsSign

```C++
bool BigInt::IsSign(const BigInt& a,const BigInt& b,int c,int d) const {
    return (a.sign==c && b.sign==d);
}
```
is a subroutine in por_add, por_sub, addition and subtraction.

It returns true if a.sign is c and b.sign is d, false if otherwise
