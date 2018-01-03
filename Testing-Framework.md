## **Blooming Leaf Testing Environment Overview**

BloomingLeaf is a project that is built upon previous work in GrowingLeaf : https://github.com/amgrubb/GrowingLeaf and there was not extensive testing framework built on the project. Since Version 1.0 of BloomingLeaf, we have included testing environment to include extensive tests for BloomingLeaf features. Our testing environment is built on top of Mocha Testing Framework : https://mochajs.org/ , to run functional and module tests. See Figure 1.

Our testing environment runs on html page with visualization that describes each test and the status of each test runs.

| [[images/testEnv.png]]|
|---|
|Figure 1|

As we can see, the example test page runs two examples of Cycle Detection feature, one with a loop detected and another one with no loop detected. Our testing code will test to check if the returned value of cycle detection function returns correct value. 

## **Detail specification of our testing environment**
Our testing code resides in 
/leaf-ui/test directory and each Javascript file in this directory is referenced by testRunner.html file under /leaf-ui.
In our test, we will load json file that represents different modelling scheme and for each model representation, we test each of our main features to verify the behaviour of our features are running correctly.

