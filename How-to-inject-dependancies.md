# How to inject dependencies

To inject Dependencies in JARs, to a JAR file you can use `InjectedCLassLoader`;

For this example we'll use [SJDB](https://github.com/DEMnetwork/SJDB).

This is an example class:

```java
import io.github.demnetwork.sjdb.DatabaseManager;

public class Test1 {
    public void main() {
        DatabaseManager dbMgr = new DatabaseManager();
        System.out.println(dbMgr.toString());
    }
}
``` 

We're going to use it in the root package, but you can change the package;

We're going to compile the class using:

```bash
javac -cp "path/to/sjdb-1.0.0.jar:." Test1.java
```

And we'll pack the compiled class in JAR, but we'll only package the class, without the library;


After that we can make our Injector Class:
```java
package io.github.demnetwork.tests;

import java.io.File;
import java.io.PrintStream;
import java.lang.reflect.InvocationTargetException;

import io.github.demnetwork.runtime.inject.InjectedClassLoader;
import io.github.demnetwork.runtime.utils.memory.OffHeapMemoryStorage;

public class Main3 {
    public static void main(String[] args) throws Exception {
        InjectedClassLoader icl = new InjectedClassLoader(new File("./myJar.jar").toURI().toURL(),
                new File("./path/to/sjdb-1.0.0.jar").toURI().toURL()); // Create a InjectedClassLoader
        Class<?> clazz = icl.loadClass("Test1"); // Load the class
        Object test1obj = clazz.getConstructor().newInstance(); // Instantiate an Instance of the Class
        try {
            clazz.getDeclaredMethod("main").invoke(test1obj);
        } catch (InvocationTargetException e) {
            // Add more complex logging here
            // But for now just print the stackTrace
            // It is very unlikely to trigger an exception, except if you forgot to add an JAR, or when multiple dependencies, you might have conflicts;
            e.printStackTrace();
        }
        icl.close(); // Close the class Loader
    }
}
```

And you'd see something similar in the output to the following:

```bash
io.github.demnetwork.sjdb.DatabaseManager@37bba400
```

