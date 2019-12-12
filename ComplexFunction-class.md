# ComplexFunction class
this class represents a complex function of type y=g(f1(x), f2(x)), where both f1, f2 are functions (or complex functions), y and x are real numbers and g is an operation: plus, mul, div, max, min, comp (f1(f2(x))).
this class implements complex_function interface.

constructors:
1) public ComplexFunction(function f1) - create a complex function with left function and none operation.
2) public ComplexFunction(Operation op, function f1, function f2) - create a complex function were op is operation, f1 is the left function and f2 is the right function.
3) public ComplexFunction(String s, function f1, function f2) - create a complex function were s represents operation, f1 is the left function and f2 is the right function.
* this constructors throws exception in the following cases: 
1) left function is null.
2) None(f1,f2) where f1,f2 exist (not null).
3) plus(f1, null), mul(f1, null), div(f1, null), max(f1, null), min(f1, null), comp(f1, null).


methods:
1) public double f(double x) - this method returns the value of the complex function at point x.
2) public void plus(function f1) - Add to this complex function the f1 function.
3) public void mul(function f1) - Multiply this complex function with the f1 function.
4) public void div(function f1) - Divides this complex function with the f1 function.
5) public void max(function f1) - Computes the maximum over this complex function and the f1 function.
6) public void min(function f1) - Computes the minimum over this complex function and the f1 function.
7) public void comp(function f1) - This method wrap the f1 function with this function: this.f(f1(x)).
8) public function left() - returns the left side of the complex function - this side should always exists (should NOT be null).
9) public function right() - returns the right side of the complex function - this side might not exists (aka equals null).
10) public Operation getOp() - return the operation of this complex funcation.
11) public function copy() - create and return a deep copy of this complex function.
12) public String toString() - return a String representing this complex function.
* in this method when the complex function is "None(left function,null)" the method return a String representing the left function only.
13) public function initFromString(String s) - init and returns a complex function from a String such as: "plus(x^4+12.2x^2-5,23.4)", "max(min(3+1.4X^3-34x,2x^8),10.08x^4)".
14) public double f(double x) - Compute and returns the value of the complex function at point x.
15) public boolean equals(Object obj) - Test if this complex function is logically equals to obj.
* This function is inaccurate and it makes a sample test on the two functions because the requirement is impossible, see more in "issues".
 
