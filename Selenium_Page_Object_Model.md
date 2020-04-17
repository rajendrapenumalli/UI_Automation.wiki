### Generate Page Object Model (POM) quickly using Page Oject Generator
* https://www.youtube.com/watch?v=x-vH-QOFOMg

### Selenium Page Object Model
* Page Object Model pattern is to separate Locators+Methods and tests
  * basically we will have :
    * Page Class
    * Test class 
* Every page is viewed as a service provider
* Every web page in the application should have a corresponding page class.

### Advantages:
* Easy to maintain code (when locator changes or when method changes)
* Clean Code
* Duplication of Code
* Less Time Consumption


### Important
* A Page Object Model is a class which contains:
  * Reference(locators) of UI elements 
  * Methods to perform possible interactions on web elements,
* then the test is the separate class, which uses the methods of those page object class whenever we need to interact with UI elements.

### BOM
* Java(JDK 1.8)
* Selenium Java Bindings 
* Eclipse IDE to run the scripts
  * Goin Confidence on Eclipse Uage
* Browser Drivers(Chrome, Firefox) | Can be optimized using driver manager
* TestNG |Junit

### Other Important Considerations
  * Identifying stable locators
  * Assertions
    * Hard Assertions
    * Soft assertions
  * Grouping Test cases into Sanity,Regression,Monitoring
  * Selecting Test Cases From a Suite
  * managing input data /Parameterize tests via data provider
    *  Making Configurable to run testsuites across multiple environments
  * Implicit and explicit waits
  * Report generation
  * Running in headless mode to help CI mode


### Page factory
* Page Factory is an inbuilt Page Object Model concept for Selenium WebDriver but it is very optimized. Here, you follow the concept of separation of Page Object Repository and Test Methods.



### Chrome Extensions for Locator Identification
* ChroPath 6.0 

References:
* https://medium.com/edureka/page-object-model-in-selenium-bc4d7c8c4203
* https://www.toptal.com/selenium/test-automation-in-selenium-using-page-object-model-and-page-factory

