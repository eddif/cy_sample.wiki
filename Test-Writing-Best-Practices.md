Tests should resemble how users interact with the app. That means we shouldn’t rely on implementation details because the implementation can change and we’ll have to update our tests. This also increases the chance of false positives when tests are passing but the actual feature is broken.

Good tests are easy to maintain and give you the confidence to change your code.

Tests should be deterministic
A non-deterministic test is a test that sometimes passes and sometimes doesn’t.

> Some possible reasons are:
> * test environment has data the changes (external users)
> * different timezone
> * different filesystem (different path separators)
> * a database, that isn’t cleared and repopulated before each test
> * state, shared between several test cases
> * dependency on the order in which test cases are run
> * timeouts for testing asynchronous behavior

Avoid unnecessary expectations and tests
> examples: 
> * testing that a modal displayed, then also test that something displayed on the modal 
> * testing that a component rendered, then testing the component has specific properties
> * (In both cases, the latter could never happen without the former)


