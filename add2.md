[HOME](https://github.com/tanghocle123/BigInt_v2/wiki) » [TECHNICAL DOCUMENTATION](https://github.com/tanghocle123/BigInt_v2/wiki/TECHNICAL-DOCUMENTATION) » [MISCELLANEOUS](https://github.com/tanghocle123/BigInt_v2/wiki/Miscellaneous) » add2

```C++
BigInt add2(const BigInt& a,const BigInt& b, int64_t start1, int64_t end1, int64_t start2, int64_t end2) const;
```
is a different version of [add()](https://github.com/tanghocle123/BigInt_v2/wiki/add) for multiplication and a subroutine of por_add and por_sub

Unlike [add()](https://github.com/tanghocle123/BigInt_v2/wiki/add) (which reverses the string afterwards then return it), add2() take in 2 reversed strings, and return a reversed string for por_add and por_sub.

That reversed string is then the input of multiply (which only accepts reversed strings and output reversed strings)

Complexity : O(n)