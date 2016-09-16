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

Now we need an annotation to mark all the multi-methods and their respective value.  Throw in an annotation to mark the dispatch method.

```java
@interface DescriptionMulti {
  Age value();

  @interface Dispatcher {
  }
}
```

Now we write the multi-methods, annotate with their respective values, write the dispatch method, and finally write a method which will call into the library to perform the method dispatching.

```java
class MethodExample {
  @DescriptionMulti(Age.Young)
  public String descriptionYoung(Person person) {
    return "You're so young!";
  }

  @DescriptionMulti(Age.Old)
  public String descriptionOld(Person person) {
    return "You're quite old...";
  }

  @DescriptionMulti.Dispatcher
  public Age descriptionDispatch(Person person) {
    return person.years < 60 ? Age.Young : Age.Old;
  }

  @AutoDispatch(multi = DescriptionMulti.class, dispatcher = DescriptionMulti.Dispatcher.class)
  public String description(Person person) {
    return AutoDispatch_MethodExample.description(this, person);
  }
}
```

Given all this code, the library might generate something like this:

```java
class AutoDispatch_MethodExample {
  static String description(MethodExample self, Person person) {
    Age age = self.descriptionDispatch(person);
    if (age == Age.Young) {
      return self.descriptionYoung(person);
    } else if (age == Age.Old) {
      return self.descriptionOld(person);
    } else {
      throw new UnsupportedOperationException(
              "Unable to dispatch Example.description(person=" + person + ")");
    }
  }
}
```
