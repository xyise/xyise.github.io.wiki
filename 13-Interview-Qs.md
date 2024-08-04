# Math/Stat

## Correlation

* Given x, y, z, we are given the correlations for (x,y) and (y, z). What can we say about correlation between (x, z)? This is very open-ended question. I answered that do eigenvalue decomposition. I think it works as there are three. Probably a better and stable answer is to do LU decomposition (or Cholesky). 

# Derivative Pricing

## Ito and Black-Scholes

Write down Ito lemma is Ito formula.. Duh

How to use the formula to derive Black-Scholes? 

First, write down the GBM process for $S$

$$ \frac{dS}{S} = \mu dt + \sigma dW $$

Apply the Ito' to $V(t, S)$
    
$$ dV = \left( V_t + \mu S \frac{\partial V}{\partial S} + \frac{1}{2} \sigma^2 S^2 \frac{\partial^2 V}{\partial S^2}\right) dt + \sigma S \frac{\partial V}{\partial S} dW $$

which can be written as
    
$$ dV = \left( V_t + \frac{1}{2} \sigma^2 S^2 \frac{\partial^2 V}{\partial S^2}\right) dt + \frac{\partial V}{\partial S} S \left(\mu dt + \sigma  dW \right) $$

or

$$ dV = \left( V_t + \frac{1}{2} \sigma^2 S^2 \frac{\partial^2 V}{\partial S^2}\right) dt + \frac{\partial V}{\partial S} dS $$

So, by buying the delta amount, we can remove the source of randomness and $\mu$.


## Floater

* What would be the duration $\frac{\partial V}{\partial r}$  for a floater?
  * It is *almost* zero if we assume there is no extra spread. Project with Libor and discount with Libor. 
  * Since the first one is fixed, it comes with about 1/4 yr (assuming quarterly payment) duration. The first coupon is fixed and pay at 0.25. All remaining floating coupons and the final principle payment can be thought as 100 at 0.25. 
  * In short, it is like having a fixed payment 0.25 + 100 at 0.25 time-to-maturity. So, PV is given as $ V = (100.25) * e^{-0.25 * r} $. So, the duration is -100.25 * 0.25.
  
* In the presence of OAS, can we think of a situation where the duration is positive. The answer is when the OAS is very large, this is possible.

# Programming

## Algorithm
* Given a one-way linked list, what extra memory is required to reverse the order?

## C++
* What is virtual function? Where are they defined? (Looks like the answer is VTABLE).
* What is `const` at the end of member function?
* pointers and dereferences

```
#include <stdio.h>
#include <string.h>

struct basket
{
    char fruit[10];
};

struct basket a = {"apple"}, b = {"berry"}, c = {"cherry"}, o = {"orange"}, m = {"mango"}, g = {"grape"}, *x;
void make_grape1(struct basket *s) { strcpy(s->fruit, g.fruit); }
void make_grape2(struct basket *s) { *s = g; }
void make_grape3(struct basket *s)
{
    s = (struct basket *)malloc(sizeof(struct basket));
    memcpy(s, &g, (sizeof(struct basket)));
}
void make_grape4(struct basket *s) { s = &g; }
struct basket *make_grape5() { return &g; }
void make_grape6(struct basket *const s) { *s = g; }
void print(struct basket *s) { printf("%s \n", s->fruit); }

int main()
{
    make_grape1(&a);
    print(&a);
    make_grape2(&b);
    print(&b);
    make_grape3(&c);
    print(&c);
    make_grape4(&o);
    print(&o);
    x = make_grape5();
    print(x);
    make_grape6(&m);
    print(&m);
    return 0;
}
```




