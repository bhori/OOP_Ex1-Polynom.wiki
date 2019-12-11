This class represents a simple "Monom" of shape a*x^b, where a is a real number and b is a natural number (none negative integer). this class implements function interface.

class variables:

* Monom ZERO- monom that equal to 0.
* Monom MINUS1- monom that equal to -1.
* double EPSILON = 0.0000001.
* Comparator<Monom> _Comp- for compare between monoms.
* private double _coefficient- the coefficient of the monom.
* private int _power- the power of the monom.

constructors:

1. public Monom(double a, int b) - create monom a*x^b.
2. public Monom(Monom ot) - create new monom equal to ot.
3. public Monom(String s) - init a monom from a String such as: "x^2", "2", "-x", "-3.2x^2","0", s is a string represents a monom.

methods:

1. public double get_coefficient() - return the coefficient of the monom.
2. public int get_power() - return the power of the monom.
3. private void set_coefficient(double a) - set the coefficient of the monom to be equal to a.
1. private void set_power(int p) - set the power of the monom to be equal to p.
1. private static Monom getNewZeroMonom() - return the Monom ZERO.
1. public void add(Monom m) - add m to this Monom.
1. public void multipy(Monom d) - multiply this Monom by Monom d.
1. public double f(double x) - this method returns the value of the Monom at point x.
1. public boolean equals(Object p1) - Test if this Monom is logically equals to p1.
1. public boolean isZero() - Test if this is the Zero Monom.
1. public public Monom derivative() - Compute and returns a new Monom which is the derivative of this Monom.
1. public function copy() - create and return a deep copy of this Monom.
1. public String toString() - return a String that represents the Monom.
1. public function initFromString(String s) - return Monom from  string s, s is a string represents a monom.