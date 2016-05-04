#Work In Progress
Links and rough notes as I explore JavaScript Unit Testing approaches and frameworks. Initially focused on testing within the Meteor framework in support of the associated [projects](https://github.com/msatkinson/ethereum/wiki/Projects)

##Meteor Testing 
  * [The Official Guide (1.3)](http://guide.meteor.com/testing.html)
  * [`meteor test`](http://guide.meteor.com/testing.html)  
    Lazy load everything apart from test files, use the test files to selectively import behaviour under test  
    Provides pluggable [driver package](http://guide.meteor.com/testing.html#driver-packages) support  
    Mocha is [recommended](http://guide.meteor.com/testing.html#mocha)  

###[`meteor test-packages`](http://guide.meteor.com/writing-packages.html#testing)  

####TinyTest for Meteor packages  
  * [writing unit tests with tinytest](https://github.com/clinical-meteor/cookbook/blob/master/cookbook/writing.unit.tests.md)  
  * [`meteor create --package <package name>`](http://docs.meteor.com/#/full/meteorcreate)  
  [`meteor test-packages`](http://docs.meteor.com/#/full/meteortestpackages)  


####Spacejam
  * [Package testing to the command line console with spacejam](https://atmospherejs.com/practicalmeteor/mocha#package-testing-with-meteor-test-packages)  
  * Example: `spacejam test-packages model`  
    Note: use the package name, not the package path

####[`practicalmeteor:mocha`](https://atmospherejs.com/practicalmeteor/mocha)  
  "Write package tests with mocha and run them in the browser or from the command line with spacejam."  
 * _Unable to get mocha to test my package._ The following command line was used:  
  `./node_modules/spacejam/bin/spacejam test-packages --driver-package=practicalmeteor:mocha-console-runner model`

###Meteor Configuration
 * [`package.js` v's `package.json`](http://stackoverflow.com/a/15864286)
 * `package.json` `nodejs` `npm` configuration
 * `package.js` meteor package configuration, refer to:  
   [`meteor create`](http://docs.meteor.com/#/full/meteorcreate)  

###Meteor Testing using Jasmine
 * https://github.com/xolvio/meteor-jasmine
 * [Documentation](https://meteor-testing.readme.io/docs)
 * http://www.webtempest.com/meteor-js-testing  
    provides a useful source code structure for jasmine testing

####Meteor Test Driven Development using `Larka` and phantomjs(http://www.sitepoint.com/test-driven-development-with-meteor/)
  * I appreciated the [link to a discussion](https://trello.com/c/BQ3gu0no/12-official-testing-framework) on the 'official' Meteor testing framework
