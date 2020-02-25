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

### Important
* A Page Object Model is a class which contains:
  * Reference(locators) of UI elements 
  * Methods to perform possible interactions on web elements,
* then the test is the separate class, which uses the methods of those page object class whenever we need to interact with UI elements.

### BOM
* Java(JDK 1.8)
* Selenium Java Bindings 
* Eclipse IDE to run the scripts
* Browser Drivers(Chrome, Firefox) | Can be optimized using driver manager
* TestNG |Junit


References:
* https://medium.com/edureka/page-object-model-in-selenium-bc4d7c8c4203

