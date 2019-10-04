# Approved

1. Functions at /kapow/internal/client should have two parts: the first preparing the data to be send, and the second one performing the actual request (usually through Request family of functions at /kapow/internal/http)


# Discussion Pending

* Use the "It should..." technique for the part of the test name after *Test*
* Use the "XWhenYReturnZ" technique for the part of the test name after *Test*
* Introduce "testedFunctionName(param1, param2)" in all test errors