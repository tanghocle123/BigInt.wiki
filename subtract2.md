[HOME](https://github.com/tanghocle123/BigInt_v2/wiki) » [TECHNICAL DOCUMENTATION](https://github.com/tanghocle123/BigInt_v2/wiki/TECHNICAL-DOCUMENTATION) » [MISCELLANEOUS](https://github.com/tanghocle123/BigInt_v2/wiki/Miscellaneous) » subtract2

```C++
BigInt subtract2(const BigInt &a, const BigInt &b, int64_t start1, int64_t end1, int64_t start2, int64_t end2) const;
```
is a different version of [subtract()](https://github.com/tanghocle123/BigInt_v2/wiki/subtract) for multiplication and a subroutine of por_add and por_sub

Unlike [subtract()](https://github.com/tanghocle123/BigInt_v2/wiki/subtract) (which reverses the string afterwards then return it), subtract2() take in 2 reversed strings, and return a reversed string for por_add and por_sub.

That reversed string is then the input of multiply (which only accepts reversed strings and output reversed strings)

Complexity : O(n)

