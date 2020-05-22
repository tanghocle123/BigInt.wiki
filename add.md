[HOME](https://github.com/tanghocle123/BigInt_v2/wiki) » [TECHNICAL DOCUMENTATION](https://github.com/tanghocle123/BigInt_v2/wiki/TECHNICAL-DOCUMENTATION) » [MISCELLANEOUS](https://github.com/tanghocle123/BigInt_v2/wiki/Miscellaneous) » add

```C++
BigInt add(const BigInt& a,const BigInt& b) const;
```
is a subroutine for addition and subtraction, specifically operator + and -.

It takes two BigInt a and b, with |a|>=|b| and returns a BigInt c, which is the sum of |a| and |b|.

First I'll introduce some members to the party, it isn't the most precise way to describe these variables, but they'll work for pseudo-code.
- a[i] : a's digits, from the least significant to the most significant.
- b[j]: b's digits, from the least significant to the most significant.
- c[q] : c's digits, from the least significant to the most significant.
- res : sum of it1 and it2 and carry
- carry : to carry the more significant digit between the two digits in res (if res only has 1 digits, carry will be 0, else carry will be 1) to the next digit in c's digits

Pseudo-code:
```
c is a BigInt with length of (a.length+1)
every digit in c is 0
res=0 and carry=0
Traversing through a's digit, b's digit, c's digit
    if we reach the end of a's digits, a[i]=0
    if we reach the end of b's digits, b[i]=0
    res = a[i] + b[j] + carry
    // Get the less significant digit of res and put it in c[q]
    // We have to watch out for carry too
    c[q] = (res)%10
    carry=res/10
```

Now things don't work out nicely like this in the implementation file.

We have a BigInt c of length (a.length+1), but what if c's real length is only (a.length).

One way is to leave it be, and have a new data member realLength, then everytime we use c with another BigInt to calculate, we use their realLength to traverse through the digits. Printing c with be dealt with using std::cout with std::string_view::substr().

Or we can produce c backwards, pop_back elements to c's real length then use std::reverse to reverse c. We don't have to worry about a new data member and we will have more free memory to use. Printing c with be dealt with using only std::cout


How std::string's allocate and deallocate memory. 
- Std::string erases an element efficiently when the element is at the back of the string using pop_back() - O(1)
- Std::string::erase to erase an element?? O(n)
- std::reverse() to reverse a string? O(n/2)


Add's implementation works exactly like that, producing c backwards and reversing c.