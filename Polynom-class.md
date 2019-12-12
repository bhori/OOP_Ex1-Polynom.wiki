
# ****Polynom class****
This class represents a general Polynom: f(x) = a_1X^b_1 + a_2*X^b_2 + ... + a_n*Xb_n, where: a_1, a_2 ... a_n are real numbers and b_1<b_2..<b_n are none negative integers (naturals).
this class implements Polynom_able interface.

constructors:
1) public Polynom() - create empty polynom.
2) public Polynom(String s) - init a Polynom from a String such as: "x", "3+1.4X^3-34x", s is a string represents a Polynom.

methods:
1) public void add(Polynom_able p1) - add p1 to this Polynom.
2) public void add(Monom m1) - add m1 to this Polynom.
3) public void substract(Polynom_able p1) - subtract p1 from this Polynom.
4) public void multiply(Polynom_able p1) - multiply this Polynom by p1.
5) public void multiply(Monom m1) - multiply this Polynom by Monom m1.
6) public double f(double x) - this method returns the value of the Polynom at point x.
7) public boolean equals(Object  p1) - Test if this Polynom is logically equals to p1.
8) public boolean isZero() - Test if this is the Zero Polynom.
9) public Polynom_able derivative() - Compute and returns a new Polynom which is the derivative of this Polynom.
10) public double area(double x0, double x1, double eps) - Compute a Riman's integral from x0 to x1 in eps steps and return the approximated area above X-axis below this function bounded in the range of [x0,x1].
* in this method if received x0>x1 the method return 0.
11) public double root(double x0, double x1, double eps) - assuming f(x0)*f(x1)<=0, this method compute and return a value x' (x0<=x'<=x1) for with |f(x')| < eps.
* if f(x0)*f(x1)<=0 or x0>x1 the method return exception.
12) public function copy() - create and return a deep copy of this Polynom.
13) public Iterator<Monom> iteretor() - return an Iterator (of Monoms) over this Polynom.
14) public String toString() - return a String that represents the polynom.
15) public function initFromString(String s) - init and returns a new Polynom from a String.