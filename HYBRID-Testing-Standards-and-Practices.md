## Tests in Hybrid
Hybrid has two types of high level tests: Modelica tests and Raven tests. The Modelica tests can be further broken down into system tests and unit tests. 

Regression tests in Hybrid are used to test consistent performance of Raven workflows and physical models, and ensure values are not changed as the result of changes in the code. The Modelica tests comprise of systems tests and unit tests.  Unit tests are  tests that try very small portions of code, usually individual component models or functions. These assist in breaking down where larger models may be breaking at. System tests are comprised of several interconnected components that are tested as individual components. System tests help test the underlying Dymola solution methodology as it breaks down the set of interconnected equations. 

### Analytic Tests
The best of both regression tests and unit tests are analytic. By this, we mean tests that have some outputs that have been calculated by hand and should never change, regardless of code changes. Stronger than consistency checks, analytic tests help developers assure that code has not changed behaviors in undesired ways. 

When possible the user should develop unit tests that are analytic in nature. The documentation of such analytic tests should be made in the `Examples` file of the Modelica model within the `NHES` model. 