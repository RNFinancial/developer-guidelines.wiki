# Unit Testing Guidelines
*Amadeus guide to writing unit tests*

- [1.0 Objective](#10-objective)
- [2.0 What is a Unit Test](#20-what-is-a-unit-test)
	- [2.1 How to Unit Test](#21-what-to-unit-test)
- [3.0 What a Unit Test is Not](#30-what-a-unit-test-is-not)
- [4.0 When to Unit Test](#40-when-to-unit-test)
- [5.0 Unit Testing Frameworks](#50-unit-testing-frameworks)

## 1.0 Objective

The objective of this guide is to help with getting started in Unit Testing and explain when its necessary.

## 2.0 What is a Unit Test

A unit test is meant to isolate and exercise a specific unit of your code. For example we could be testing the correctness of our custom sort function called `custom_sort` in Python.

```python
def custom_sort(list : unsorted_list) -> list:
	"""
	Sorts a list
	"""
	return unsorted_list
```

Let's construct a unit test by passing in the following list: `[1, 2, 3, 5, 4]`.

```python
result = custom_sort([1, 2, 3, 5, 4])
assertListEqual(result, [1, 2, 3, 4, 5]) # Fails, since our custom sort doesn't do anything.
```

In short, a unit test tests a method in isolation with a specific input against an expected output.

### 2.1 How to Unit Test

Writing unit tests is a skill in itself and sometimes may require more work to implement than the method being tested. A well written unit test should include a range of different inputs that cover all the edge cases. Following the previous example of testing a `custom_sort` method, we should test inputs:

1. A regular, unsorted list `[3, 2, 6, 1, 7]`
2. An empty list `[]`
3. An n=1 list `[1]`
4. A very large list `[1, 2, ... 1000000000]`
5. An already sorted list `[1, 2, 3, 4, 5]`
6. A reverse sorted list `[5, 4, 3, 2, 1]`

Testing this range of inputs accounts for our valid edge cases, i.e. we're only passing in lists. Each of these cases should be passed into the method we are testing and then checked against the correct answer. In most cases, the correct answer should be hard-coded to ensure that it is correct (although, we would need to programmatically generate a million long list).

**Try not to use randomly generated data when unit testing!** The idea is to test known inputs and outputs. If random data is necessary, make sure to set the seed so that tests are equivalent.

```python
test1 = custom_sort([3, 2, 6, 1, 7])
assertListEqual(test, [1, 2, 3, 6, 7])

test2 = custom_sort([])
assertListEqual(test, [])
```
*This pattern is continued for each test case*

## 3.0 What a Unit Test is Not

If you write code that stuffs things into a database or that reads a file from disk, you have not written a unit test.  Unit tests don’t deal with their environment and with external systems to the codebase. If you’ve written something that can fail when run on a machine without the “proper setup,” you haven’t written a unit test.

Unit tests also don’t count as other sorts of tests. If you create some sort of test that throws thousands of requests for a service you’ve written, that qualifies as a smoke test and not a unit test.  Unit tests don’t generate random data and pepper your application with it in unpredictable sequences. They’re not something that QA generally executes.

Finally, unit tests don’t exercise multiple components of your system and how they act. If you have a console application and you pipe input to it from the command line and test for output, you’re executing an end-to-end system test — not a unit test.

## 4.0 When to Unit Test

Whenever you can. **Tested code is always better than untested.** If you are planning on sharing code with others, please provide some form of unit testing so that they can be assured that your function or method does as intended.

## 5.0 Unit Testing Frameworks

#### R
https://cran.r-project.org/web/packages/RUnit/vignettes/RUnit.pdf
#### Python
https://docs.pytest.org/en/latest/
#### C++
https://github.com/google/googletest
