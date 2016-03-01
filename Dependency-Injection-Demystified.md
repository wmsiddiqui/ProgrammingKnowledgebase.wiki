##[Dependency Injection Demystified](http://www.jamesshore.com/Blog/Dependency-Injection-Demystified.html)
**22 Mar, 2006**

When I first heard about dependency injection, I thought, "Dependendiwhatsit?" and promptly forgot about it. When I finally took the time to figure out what people were talking about, I laughed. "That's all it is?"

"Dependency Injection" is a 25-dollar term for a 5-cent concept. That's not to say that it's a bad term... and it's a good tool. But the top articles on Google focus on bells and whistles at the expense of the basic concept. I figured I should say something, well, simpler.

The Really Short Version
Dependency injection means giving an object its instance variables. Really. That's it.

The Slightly Longer Version, Part I: Dependency Non-Injection
Classes have these things they call methods on. Let's call those "dependencies." Most people call them "variables." Sometimes, when they're feeling fancy, they call them "instance variables."

    public class Example { 
      private DatabaseThingie myDatabase; 
    
      public Example() { 
        myDatabase = new DatabaseThingie(); 
      } 
    
      public void DoStuff() { 
        ... 
        myDatabase.GetData(); 
        ... 
      } 
    }
Here, we have a variable... uh, dependency... named "myDatabase." We initialize it in the constructor.

The Slightly Longer Version, Part II: Dependency Injection
If we wanted to, we could pass the variable into the constructor. That would "inject" the "dependency" into the class. Now when we use the variable (dependency), we use the object that we were given rather than the one we created.

    public class Example { 
      private DatabaseThingie myDatabase; 
    
      public Example() { 
        myDatabase = new DatabaseThingie(); 
      } 
    
      public Example(DatabaseThingie useThisDatabaseInstead) { 
        myDatabase = useThisDatabaseInstead; 
      }

      public void DoStuff() { 
        ... 
        myDatabase.GetData(); 
        ... 
      } 
    }
That's really all there is to it. The rest is just variations on the theme. You could set the dependency (<cough> variable) in... wait for it... a setter method. You could set the dependency by calling a setter method that's defined in a special interface. You can have the dependency be an interface and then polymorphically pass in some polyjuice. Whatever.

The Slightly Longer Version, Part III: Why Do We Do This?
Among other things, it's handy for isolating classes during testing.

    public class ExampleTest { 
      TestDoStuff() { 
        MockDatabase mockDatabase = new MockDatabase(); 

        // MockDatabase is a subclass of DatabaseThingie, so we can 
        // "inject" it here: 
        Example example = new Example(mockDatabase); 
    
        example.DoStuff(); 
        mockDatabase.AssertGetDataWasCalled(); 
      } 
    }

    public class Example { 
      private DatabaseThingie myDatabase; 

      public Example() { 
        myDatabase = new DatabaseThingie(); 
      } 

      public Example(DatabaseThingie useThisDatabaseInstead) { 
        myDatabase = useThisDatabaseInstead; 
      } 

      public void DoStuff() { 
        ... 
        myDatabase.GetData(); 
        ... 
      } 
    }
That's it. Dependency injection is really just passing in an instance variable.