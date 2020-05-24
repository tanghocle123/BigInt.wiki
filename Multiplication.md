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
- add2
- subtract2
- ab_comp2
- por_add
- por_sub
- length()
- sim_mul

The basic idea of multiplication is that we keep on dividing and conquering using karatsuba until we find that grade school multiplication is faster than karatsuba and use the former.
