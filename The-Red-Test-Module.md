The **Red Test** module provides simple interface for writing and running asynchronous tests under the `JUnit` framework.

##### Why?
First things first - what is wrong with just using JUnit as it it?
Well, when you write synchronous code, you depend on some function or method to return in order to indicate - it's operation is completed. JUnit is depending on that to mark the test as successfull. If an exception was thrown the test is failed, if we want to assert something, we assert it inside the test method body, right? And If we want to wait for something we use `Thread.sleep()`.

When writing asynchronous code, a function may return, but the operation may still be in progress. An exception may be thrown on some nested callback on a different thread without JUnit even knowing about it, we can use JUnit assert interface - but it will not fail the test since JUnit was not there to catch the assertion error, and we definately don't want the thread to go to sleep!

All of those issues are addressed by the Red Test module, and some more:
- Declaring an asynchronous test.
- Waiting for async callbacks.
- Assertions inside callbacks.
- Schedueling delayed tasks.
- Validating time periods.

#### Declaring an Asynchronous Test
In order to write an async test you should first run the test class with `RedTestRunner`: `@RunWith(RedTestRunner.class)`.
This runner is backwards compatible so that at this point everything remains the same.

Now, methods annotated with JUnit `Test` annotation will be executed as plain synchronous JUnit tests.
In order to transform such a method to an async test, it should receive one parameter of type `RedTestContext`.

A `RedTestContext` is the heart and soul of the async test. More about it below.

#### Waiting for Asynchronous Callbacks
Now that we have an async test, let's define some async operations inside it.
It we are to leave the test empty, it'll run like JUnit would run it by default, and finish with success.

If we are to perform some async operation, this operation will not be over when the call to it will return, right? So we need a way to indicate that the test should wait for it's computation.

First - let's consider an example async method `readFromDB`, which receive a callback that handles a String result. For example:
```
readFromDB(status -> {
	if (status.success()) {
		String result = status.result(); // returns the result
	} else {
		Throwable cause = status.cause(); // returns the failure cause
	}
});
```
Now, if we are to write a test calling this method and asserting it's result, we wan't JUnit to know that the computation is still in progress when the test method returns, but then we need some way to indicate the computation status. Enters - `RedTestContext Forks`.

Each async call should create a single fork of the test context. A fork is created using
```
RedTestContext.Fork fork = redTestContext.fork();
```
If no fork is created until the test method returns, and no exception was thrown during that period, the test succeeds. If we fork the context, each fork should successfully complete in order for the test to complete.

Let's write a test making nested `readFromDB` calls.

```
@Test
public void test(RedTestContext redTestContext) {
    RedTestContext.Fork fork1 = redTestContext.fork();
    RedTestContext.Fork fork2 = redTestContext.fork();
    readFromDB(status -> {
        if (status.success()) {
            fork1.complete();
			readFromDB(status -> {
				if (status.success()) {
					fork2.complete();
				} else {
					fork2.fail(status.cause());
				}
			});
        } else {
            fork1.fail(status.cause());
        }
    });
}
```

Note that all forks must be made before the test method returns. Declaring all forks at the top of the method is considered best practice.

Each fork may be completed by calling `fork.complete()`, and failed by calling either:
- `fork.fail(Throwable cause)`
- `fork.fail(String cause)`
- `fork.fail()`.

Either of those is equivalent to calling 
- `redTestContext.fail(Throwable cause)`
- `redTestContext.fail(String cause)`
- `redTestContext.fail()`
respectively.

#### Assertions Inside Callbacks

#### Schedueling Delayed Tasks

#### Validating Time Periods