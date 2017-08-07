**Automated Test**  
When most people say "unit tests", they really mean "automated tests".

> Making your tests work harder and smarter.. to make your life easier.

**Unit Test**  
A unit test covers a specific component in isolation. This "component" can be a function, a class, or some composition of them together. As I define it here, a unit test checks for a specific response to a particular input. 

![Unit Test](https://github.com/wwcodekl/python104/blob/master/unit-test.png)

The key idea of a unit test - testing a component in isolation - extends in some non-obvious ways. Strictly speaking, an automated test is not a unit test if it does any of the following:

* Any operation over the network
* Read from or write to any data store
* Connect with any third-party service or API
* Touch the file system, except perhaps to load some initial test data or a fixture

**The Real Value of Unit Tests**  
If your automated tests are segmented in terms of unit tests, you probably have a build environment in which **they can independently run**. The point of the restrictions on unit tests is so they run very fast. Ideally, **all unit tests run in less than one minute** total on your development machine. Even better if it is under a dozen seconds. This allows you to **run them early and often as you develop**, quickly discovering if your changes break some other part of the system.

Credits:- https://powerfulpython.com/blog/automated-tests-types-for-python/