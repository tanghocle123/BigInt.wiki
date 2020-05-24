[HOME](https://github.com/tanghocle123/BigInt_v2/wiki) » [TECHNICAL DOCUMENTATION](https://github.com/tanghocle123/BigInt_v2/wiki/TECHNICAL-DOCUMENTATION) » [MISCELLANEOUS](https://github.com/tanghocle123/BigInt_v2/wiki/Miscellaneous) » IsPos

```C++
bool BigInt::IsPos() {
    return sign==1;
}
```
is a method that returns true if BigInt is positive, and false if otherwise.
It is created to be used by users of this library and has nothing to do IsSign().

Complexity : O(1)
