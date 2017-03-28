1. Why is Java called the “Platform Independent Programming Language”?
- Because Java can complied code and run in all operating system by JVM, which Java has an inbuilt from installed JDK on the system.
2. What is the difference between JDK and JRE?
- Java Development Kit (JDK) and Java Runtime Environmental (JRE). JRE is the software to run Java Program, but JDK includes everything that is in JRE. It mostly uses for developing.
3. What are the primitive data types supported by Java? What is “Autoboxing and Unboxing”?
- The primitive data types are byte, short, int, long, float, double, boolean and char.
- Autoboxing is the automatic conversion between primitive data types and wrapper classes, on the other hand is Unboxing.
4. What does the “static” keyword as seen in “public static void main
(String[] args)” mean?
- Static is the method that is bound to the class, it can be called without create an instance of the class.
5. Why can’t you access “non-static variables” in the “static” context?
- Because non-static variables are associated with each objects of a class.
6. What is a constructor? What does a “default constructor” look like?
- A constructor is used to initialize the object.

public Student() {
} 
public Student() {
	this.name = name;
} 

7. What is the difference between String s1 = new String(“CSC105”); and String s2 = “CSC105”;?
- s1 will always create a new String object, but s2 is just a String literal.
8. What is the difference between the “==” operator and the “equals” method?
- “==” is used to compare 2 objects that refer to the same place, but "equals" isn’t used to compare in same place. It just compares the contents of 2 objects.
9. What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes?
- String can’t be changed if it was created, and StringBuilder and StringBuffer are similarly that can change the values of the objects. But StringBuilder isn’t safe.
10. What is the difference between the “final” keyword and the “finally” keyword?
- “final” is used to make the variables can’t be changed and “finally” is same, but it’s used in try-catch.
11. What are Java’s “enum” classes?
- “enum” is a data type that is more proper to represent the set of data.
12. What are the basic “Interfaces” of the Java Collections Framework (JCF)?

public interface Java() {
	//operations; 
} 
