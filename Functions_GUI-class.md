This class  represents a collection of mathematical functions
which can be presented on a GUI window and can be saved (and load) to file. this class implements functions interface that extends Collection<function>.

class variables:

* ArrayList<function> functions- array of functions
* public static Color[] Colors- array of Color for draw the functions 

constructor:

public Functions_GUI() - create empty Functions_GUI. 

methods:

1. public boolean add(function arg0) - Ensures that this collection contains arg0.
1. public boolean addAll(Collection<? extends function> arg0) - Adds all of the functions in the specified collection to this collection.
1. public void clear() - Removes all of the functions from this collection.
1. public boolean contains(Object arg0) - Returns true if this collection contains the specified function.
1. public boolean containsAll(Collection<?> arg0) - Returns true if this collection contains all of the functions in the specified collection.
1. public boolean isEmpty() - Returns true if this collection contains no functions.
1. public Iterator<function> iterator() - Returns an iterator over the functions in this collection. 
1. public boolean remove(Object arg0) - Removes a single instance of the specified function from this collection, if it is present. 
1. public boolean removeAll(Collection<?> arg0) - Removes all of this collection's functions that are also contained in the specified collection. 
1. public boolean retainAll(Collection<?> arg0) - Retains only the functions in this collection that are contained in the specified collection.
1. public int size() - Returns the number of functions in this collection.
1. public Object[] toArray() - Returns an array containing all of the functions in this collection.
1. public <T> T[] toArray(T[] arg0) - Returns an array containing all of the functions in this collection; the runtime type of the returned array is that of the specified array.
1. public Object get(int i) - return functions[i].
1. public void initFromFile(String file) throws IOException - Init a new collection of functions from a file. Throw IOException if the file does not exists of unreadable (wrong format).
1. public void saveToFile(String file) throws IOException - The method received name and write all functions in the collection  in file with the same name. If the file not exist the method create the file. Throw IOException if the file is not writable.
1. public void drawFunctions(int width, int height, Range rx, Range ry, int resolution) - Draws all the functions in the collection in a GUI window using the given parameters for the GUI window and the range & resolution. width - the width of the window - in pixels, height - the height of the window - in pixels, rx - the range of the horizontal axis, ry - the range of the vertical axis, resolution - the number of samples with in rx: the X_step = rx/resulution.
1. public void drawFunctions(String json_file) - Draws all the functions in the collection in a GUI window using the given JSON file. If the file id not readable or in wrong format use default values.
1. public String toString() - return a String that represents all the functions in the collection .

