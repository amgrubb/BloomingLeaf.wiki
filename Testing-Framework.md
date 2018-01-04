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

## **BloomingLeaf Environment**
We first layout overview of BloomingLeaf environment structure. Our BloomingLeaf environment is mainly divided by front-end and backend codes. Front-end codes are in ```\leaf-ui``` directory and backend codes are in ```\leaf-analysis``` directory.
Following is the overall file structure diagram of BloomingLeaf Project. All the testing codes are under ```\leaf-ui``` directory, therefore we will focus the file hierarchy for ```\leaf-ui``` directory.

```
BloomingLeaf
│   README.md
│     
│
└───leaf-ui
│   │   analysis.html
│   │   index.html
│   │   testRunner.html
|   |   package.json
|   |   
│   └─── node_modules
│   |
│   |    
│   └─── js   
│   |    backendComm.js
|   |    jquery.min.js
|   |    |    
|   |    |
|   |    └─── object
|   |
|   └─── scripts
|   |    analysis.js
|   |    main.js
|   |    objects.js
|   |
|   └─── rappid-extensions
|   |
|   |
|   └─── blooming_test
|   |    testScript.js
|   |
|   |
└───leaf-analysis
```
**_index.html_** is our main front-end html file for BloomingLeaf and most of Goal Modelling manipulations are performed by **main.js**. The testing framework has its own front-end html file that looks like _Figure 1_ and all the testing scripts are under ```\blooming_test``` directory.

## **Steps to set-up Testing Environment**
1. Install NodeJS under ```\leaf-ui``` directory. For installing NodeJS, please refer here : https://nodejs.org/en/download/
2. Once NodeJS is installed in the directory, install Mocha JS testing framework under ```leaf-ui``` directory. For steps to install Mocha JS, please refer to here : https://mochajs.org/
3. Once Mocha JS is installed, everything is set and to add more test-cases, it needs to be added in testScript.js.
For ease of testing, if one wants to test if one of the feature is behaving correctly, they should do so by first exporting Goal Modelling from BloomingLeaf

