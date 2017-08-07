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

Credits:- https://powerfulpython.com/blog/automated-tests-types-for-python/