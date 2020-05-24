[HOME](https://github.com/tanghocle123/BigInt_v2/wiki) » [TECHNICAL DOCUMENTATION](https://github.com/tanghocle123/BigInt_v2/wiki/TECHNICAL-DOCUMENTATION) » SUBTRACTION

I write 6 methods for addition.
```C++
int ab_comp(const BigInt&, const BigInt&) const;
bool IsSign(const BigInt& a,const BigInt& b, int a_sign,int b_sign) const;
BigInt& minus();
BigInt add(const BigInt& a,const BigInt& b) const;
BigInt subtract(const BigInt &a, const BigInt &b) const;
BigInt operator -(const BigInt& b) const;
```
[ab_comp](https://github.com/tanghocle123/BigInt_v2/wiki/ab_comp) compares the absolute values of two BigInt a and b, then return 

- -1 if |a|<|b|
- 0 if |a|==|b|
- 1 if |a|>|b|

[IsSign](https://github.com/tanghocle123/BigInt_v2/wiki/IsSign) checks if a has a_sign and b has b_sign as their signs.

[minus()](https://github.com/tanghocle123/BigInt_v2/wiki/Minus) turns a positive number into a negative.

[add](https://github.com/tanghocle123/BigInt_v2/wiki/add) and [subtract](https://github.com/tanghocle123/BigInt_v2/wiki/subtract) works by having a and b, |a| >= |b| in their input and return sum of |a| and |b|, or difference of |a| and |b|.

Using the value returned by ab_comp, and the sign of the two numbers, we decide whether to use add(),subtract() or minus() as subroutines for operator -.

Below is a table for when to use add(), subtract() and minus().
|  			Ab_comp 		 |  			BigInt a’s sign 		 |  			BigInt b’s sign 		 |  			Subtraction result 		                  |
|-----------|-------------------|-------------------|---------------------------------------|
|  			a>b 		     |  			1 		               |  			1 		               |  			subtract(a,b) 		                       |
|  			a>b 		     |  			-1 		              |  			-1 		              |  			subtract(a,b).minus() 		               |
|  			a>b 		     |  			1 		               |  			-1 		              |  			add(a,b) 		                            |
|  			a>b 		     |  			-1 		              |  			1 		               |  			add(a,b).minus 		                      |
|  			a<b 		     |  			1 		               |  			1 		               |  			subtract(b,a).minus()		                |
|  			a<b 		     |  			-1 		              |  			-1 		              |                         subtract(b,a)		 |
|  			a<b 		     |  			1 		               |  			-1 		              |  			add(b,a) 		                            |
|  			a<b 		     |  			-1 		              |  			1 		               |  			add(b,a).mimus()		                     |
|  			a==b 		    |  			1 		               |  			1 		               |  			BigInt("0") 		                         |
|  			a==b 		    |  			-1 		              |  			-1 		              |  			BigInt("0") 		                         |
|  			a==b 		    |  			1 		               |  			-1 		              |  			add(a,b) or add(b,a)	                 |
|  			a==b 		    |  			-1 		              |  			1 		               |  			add(a,b).minus() or add(b,a).minus()		 |