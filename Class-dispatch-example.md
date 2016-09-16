Start with the basics.  These are the base classes needed for the example.

```java
class Person {
  int years;
}

enum Age {
  Young,
  Old,
  VeryOld
}
```

Now we need an annotation to mark all the multi-methods and their respective value along with an annotation to mark the dispatch method.

```java
@interface ExampleMulti {
  Age value();
}

@interface ExampleDispatcher {
}
```

Now we write the multi-classes, annotate the constructors with their respective values, write the dispatch method, and finally write a method which will call into the library to get the dispatch class implementation.  Any interfaces implemented by the dispatch abstract class need to be implemented by all multi-classes.

```java
class YoungPerson implements Callable<String> {
  @ExampleMulti(Age.Young)
  public YoungPerson(Person person) {
  }

  @Override
  public String call() throws Exception {
    return "You're so young!";
  }
}

class OldPerson implements Callable<String> {
  @ExampleMulti(Age.Old)
  public OldPerson(Person person) {
  }

  @Override
  public String call() throws Exception {
    return "You're quite old...";
  }
}

@AutoDispatch(multi = ExampleMulti.class, dispatcher = ExampleDispatcher.class)
abstract class ClassExample implements Callable<String> {
  @ExampleDispatcher
  Age dispatch(Person person) {
    return person.years < 60 ? Age.Young : Age.Old;
  }

  public static ClassExample create(Person person) {
    return new AutoDispatch_ClassExample(person);
  }
}
```

Given all this code, the library might generate something like this:

```java
final class AutoDispatch_ClassExample extends ClassExample {
  private final Callable<String> stringCallable;

  AutoDispatch_ClassExample(Person person) {
    Age age = dispatch(person);
    if (age == Age.Young) {
      YoungPerson youngPerson = new YoungPerson(person);
      this.stringCallable = youngPerson;
    } else if (age == Age.Old) {
      OldPerson oldPerson = new OldPerson(person);
      this.stringCallable = oldPerson;
    } else {
      throw new UnsupportedOperationException();
    }
  }

  @Override
  public String call() throws Exception {
    return stringCallable.call();
  }
}
```