Multiplication wiki

Multiplication uses the Karatsuba algorithm and grade school long multiplication under the hood.

It is not built on top of + operator and - operator, it is build on top of another set of methods that specialize in reverse string multiplication, addition and subtraction on the string's range.  
Because:
- Operator + and - reverse string afterwards, which is not good for multiplication since Karatsuba uses a lot of addition and subtraction.
- Karatsuba requires substring of the original string to calculate but creating substring is extremely expensive with std::string, and since Karatsuba is a recursive algorithm, we just cannot rely on std::string_view::substr with O(1) to do this.

I write many methods for multiplication:
- [IsSign()](https://github.com/tanghocle123/BigInt_v2/wiki/IsSign)
- [minus()](https://github.com/tanghocle123/BigInt_v2/wiki/Minus)
- multiply_wrapper()
- multiply
- [add2](https://github.com/tanghocle123/BigInt_v2/wiki/add2)
- [subtract2](https://github.com/tanghocle123/BigInt_v2/wiki/subtract2)
- [ab_comp2](https://github.com/tanghocle123/BigInt_v2/wiki/ab_comp2)
- [por_add](https://github.com/tanghocle123/BigInt_v2/wiki/por_add)
- [por_sub](https://github.com/tanghocle123/BigInt_v2/wiki/por_sub)
- length()
- [sim_mul](https://github.com/tanghocle123/BigInt_v2/wiki/sim_mul)

ab_comp2 act just like ab_comp but on a range of a string.

add2() and subtract2() act just like add() and subtract() but on a range of a string.

por_add() and por_sub() act just like operator + and - but on a range of a string.

sim_mul() is the grade school long multiplication.

multiply uses the above methods as subroutines for Karatsuba and sim_mul()

multiply_wrapper wraps around multiply to reverse the two input string (since I design every subroutine for multiply to accept backwards string, and output backwards string)

Operator * then use ab_comp2, IsSign() to determine whether to use minus with multiply_wrapper or not.

The basic idea of multiplication is that we keep on dividing and conquering using karatsuba until we find that grade school multiplication is faster than karatsuba and use the former.


