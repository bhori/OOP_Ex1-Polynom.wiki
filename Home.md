Hello to **Ex1** java project!!!

The structure of the project:

    function(interface):                                     functions(interface):
     
      Monom(implements function)                                Function_GUI(implements functions)
     
      cont_function(interface extends function):             Operation- enum that represent the operations between  
                                                                        functions in complex function.
          Polynom_able(interface extends cont_function):     Monom_Comperator-class that allows to compare monoms.
                
                Polynom(implements Polynom_able)             StdDraw-class that allows drawing functions_GUI
      
       complex_function(interface extends function):         Range-class that gives the range of a axis. 
         
            ComplexFunction(implements complex_function)     javax.json-1.1.jar- jar for read from json file.

To [Monom](https://github.com/bhori/Ex1/wiki/Monom-class) page.
To [Polynom](https://github.com/bhori/Ex1/wiki/Polynom-class) page.
To [ComplexFunction](https://github.com/bhori/Ex1/wiki/ComplexFunction-class) page.
To [Functions_GUI](https://github.com/bhori/Ex1/wiki/Functions_GUI-class) page.
