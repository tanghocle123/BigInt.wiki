[HOME](https://github.com/tanghocle123/BigInt_v2/wiki) » [TECHNICAL DOCUMENTATION](https://github.com/tanghocle123/BigInt_v2/wiki/TECHNICAL-DOCUMENTATION) » [MISCELLANEOUS](https://github.com/tanghocle123/BigInt_v2/wiki/Miscellaneous) » Minus

```C++
inline BigInt& minus()
{
    this->sign=-1;
    return *this;
}
```
turns a positive BigInt into a negative BigInt.

In case the BigInt is negative already, it will carry out the operation anyway.

Users can use this method because I didn't overload the operator -

Complexity: O(1)