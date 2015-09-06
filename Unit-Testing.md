**[JUnit](http://junit.org/)**  
The simplest method of implementing unit tests for a java application is by using JUnit, which is a framework written in java built for this purpose. Before being able to use JUnit, you'll need to add it to your project's classpath, exactly how you do this varies depending on your IDE. 

Physically writing test cases is quite easy:

1. Create a designated public (non-static) testing class to contain all the tests for a specific feature, don't throw all your tests into one class. Appending "Test" to the class name containing the methods being tested is a good naming convention and allows the test classes to follow the same package structure of the source.
1. Create each specific test as a method with the following signature `public void someTestName()`
1. Annotate each test method with `@Test`
1. Annotate methods to run before and after each test with the `@Before` and `@After` annotations, respectively.

In order to fail a test, add in one or more of JUnit's swathe of assertion calls, which check if variables pass certain comparisons. (IE `assertNotNull(veryImportantVariable);`) For more information on the specifics of JUnit, feel free to peruse the [JUnit Wiki](https://github.com/junit-team/junit/wiki) or the [JUnit FAQ](http://junit.org/faq.html).

After tests are written, the buildscript will need to be updated with the test classes so it knows to execute them.

For more in-depth advice regarding choosing what and how you test, you can read through these resources:
* [Writing Great Unit Tests: Best and Worst Practices](http://blog.stevensanderson.com/2009/08/24/writing-great-unit-tests-best-and-worst-practises/)
* [Equivalence Partitioning](https://en.wikipedia.org/wiki/Equivalence_partitioning) - Wikipedia
* [Boundary-value analysis](https://en.wikipedia.org/wiki/Equivalence_partitioning) - Wikipedia
* [All-pairs testing](https://en.wikipedia.org/wiki/Equivalence_partitioning) - Wikipedia
* [The Art of Unit Testing](http://www.amazon.com/gp/product/1617290890?ie=UTF8&camp=213733&creative=393185&creativeASIN=1617290890&linkCode=shr&tag=iserializable-20) - Amazon (This book is excellent)
* [How writing Unit Tests forces you to write Good Code: And 7 bad arguments why you shouldn't](http://blog.agilistic.nl/how-writing-unit-tests-force-you-to-write-good-code-and-6-bad-arguments-why-you-shouldnt/)