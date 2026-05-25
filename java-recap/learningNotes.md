## Java Notes 

- Java is an object-oriented programming language.
- Java is known for its "Write Once, Run Anywhere" capability, meaning Java code can run on any platform
that has Java Virtual Machine (JVM) installed.
- This platform independence is one of java's biggest strengths.

---

### JDK, JRE & JVM
- JDK is the java development kit - it is a comprehensive software development environment used for 
developing Java applications.It includes everything you need to develop Java program,including 
1. Java compiler - javac : converts java source code .java files to byte code .class file.
2. Development tools like debugger,documentation generator (javadoc)
3. source files for Java core classes 
4. The JRE (which includes JVM)

- JRE is the Java runtime Environment is what's needed to run Java applications on the computer. 
It consists of :
- The Java virtual Machine (JVM)
- compiled core classes like (String,Integer,ArrayList) and supporting files (configuration files that tell java how to run)

- JVM is the Java Virtual Machine where the actual code runs

1. JDK contains JRE which contains JVM
2. Developers need JDK to create Java applications
3. End user only needs JRE to run Java apps 
4. JVM is the actual engine that runs the java bytecode on any platform.
---
Java programs run through a clear pipeline:
1. Source code is written in .java files.
2. Compilation transforms it into platform independent bytecode in .class
3. execution is handled by the JVM,which interprets or complies the bytecode into native code for the specific OS and Hardware allowing code to run seamlessly across different envs.
---
```
Test.java --- compilation(javac)---> bytecode (platform independent) ---- interpretation(JVM) ----> machine code (platform dependent)
```

```java
class Test{
    public static  void main(String[] args){
        System.out.println("Hello World");
    }
}
```




























