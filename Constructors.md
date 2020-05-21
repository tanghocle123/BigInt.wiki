Constructors are somewhat of a mess, but I will explain what constructors of BigInt_v2 do.

## Default constructor:
```C++
BigInt::BigInt() {
    str="0";
    sign=1;
}
```
The default constructor sets the string to be "0", representing a zero.

And due to the library's sign convention that any number equal or larger than zero will have a sign of 1, meaning plus sign (+), sign is equal to 1

## Copy constructor:


## Move constructor:
