Approved
========

- Functions at /kapow/internal/client should have two parts: the first preparing the data to be send, and the second one performing the actual request (usually through Request family of functions at /kapow/internal/http)
- Functions at /kapow/internal/client should normally have two tests:
  - One testing the success result: Testing through the mock that the data has arrived correctly and that no error is returned.
  - Another testing the error condition: Testing that HTTP errors propagate to the caller. A standard 400 is sufficient.
- When writing unit tests name them with the description of the behavior you are testing and prefixed with the name of the thing you are testing. It is useful to build a phrase starting with "It should..." i.e: For a function adding to number named **AddNumbers** *"It should return the sum of the parameters"*. The resulting name should be **TestAddNumbersReturnsTheSumOfTheParameters**
- In tests where is not evident which parameters are used to call the tested function use a descriptive error in the form of **"testedFunctionName(param1, param2)"** with the actual function name and parameter values.
- Should black box testing is desirable then use a different package name.
- Obey the linter (golangci-lint). When in doubt, follow your heart!
- If you need feedback about the code you are about to commit open a pull-request.


Pending discussion
==================

* Follow recommended style: https://golang.org/doc/effective_go.html, https://github.com/golang/go/wiki/CodeReviewComments