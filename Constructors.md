Constructors are somewhat of a mess, but I will explain what constructors of BigInt_v2 do.

## Default constructor
```C++
BigInt::BigInt() {
    str="0";
    sign=1;
}
```
The default constructor sets the string to be "0", representing a zero.

And due to the library's sign convention that any number equal or larger than zero will have a sign of 1, meaning plus sign (+), sign is equal to 1

## Copy constructor:
I wrote two copy constructors: one for std::string, and one for BigInt. Let's first look at the std::string one.
### 1. Std::string copy constructor
```C++
BigInt::BigInt(std::string& str2,int i) {
    str=str2;
    if(i==-1)
    {
        sign=-1;
    }
    else 
    {
        sign=1;
    }
}
```
The copy constructor does a deep copy of str2 to str, meaning the memory allocated to str2 and str1 is different.

Int i is how we assign plus sign or negative sign to BigInt.

The way I condition int i to assign values to sign can be easily changed, you can do stuff like:
```C++
if(i<0) { sign=-1; }
else sign=1;
```
### 2. BigInt copy constructor
```C++
BigInt::BigInt(const BigInt& b) {
    this->str=b.str;
    this->sign=b.sign;
}
```
BigInt constructor is pretty straightforward, we deep copy everything BigInt b has to offer, including b.str and b.sign.
## Move constructor:
Move constructor is a way to copy something big B with a low cost, provided that you don't need B anymore.

Examples are reading input from files, long sequences of adding, subtracting, and multiplying.

Find out more about move constructor [here](https://en.cppreference.com/w/cpp/language/move_constructor).

I also wrote 2 move constructors,  one for std::string and one for BigInt.
### 1. Std::string move constructor
```C++
BigInt::BigInt(std::string && str2, int i) {
    //std::cout << "Move constructor for strings called\n";
    str=str2;
    if(i==-1)
    {
        sign=-1;
    }
    else 
    {
        sign=1;
    }
}
```
Suppose you have to read from some files 10000 numbers of 10000 digits. 

The first time you read a string out, you have to construct the string, then to construct a BigInt, if you don't have a move constructor, you would have to spend time deep copy the whole string into the BigInt. But thanks to the move constructor, you only need a constant amount of time to "copy" the string.

Move constructor is a great way to save time and computing power, it only does a shallow copy, meaning it moves ownership of the resources from one object to another.

### 2. BigInt move constructor
```C++
BigInt::BigInt(BigInt&& b) {
    //std::cout << "Move constructor for BigInt called\n";
    this->str=b.str;
    this->sign=b.sign;
}
```