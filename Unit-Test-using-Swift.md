# What is Unit Tests?

* It tests a single function, method, or class

* Its goal is to verify the correctness of a unit of logic under a variety of conditions

* External dependencies of the unit under test are generally mocked out

* They generally don’t read from or write to disk, render to screen, or receive user actions from outside the process running the test

# Why do we need to write Unit Testing?

**A safety-net**
* Unit Testing is mandatory when working with CI/CD. Without such a mechanism like automated testing as a safety-net, who can guarantee we won't deploy a defective service?