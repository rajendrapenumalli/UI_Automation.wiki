### Best Practices In UI Automation
* Leverage API Testing to cut functional testing setup overhead
* Use Page Object Model: Separate Page Objets Classes and  Tests
* Parallel Test Execution
* Avoid Repeating Same Steps
* Generate Unique Data On the Fly
* Separate static data of each environment and make it parametrized 
* Use build tool like Maven/Gradle to build automation code
* Use Containers (Test Containers)
* Create Reusable Utility Libraries
* Separate tests those have dependencies with others and run conditionally(JUnit an TestNG annotations will help us )
* Make test Suite to run on multiple environments(dev,tst,stg,prod)

#### Continuous Testing
![CT](https://github.com/rajendrapenumalli/UI_Automation/blob/master/alon_blog_shiftleftandright%203.png)

Refernce: https://qautomation.blog/2019/08/29/continuous-testing/


#### How to Achieve That
* Analyze your applications’ API calls
* Reconstruct API call flow using Postman/Soap UI/any other tool
* Embed into your automation framework

#### References
* https://medium.com/@alexsiminiuc/selenium-tests-should-be-100-independent-7cbbed68f2f5
* https://blog.testproject.io/2020/05/12/make-your-selenium-test-results-live-using-grafana-and-influxdb/#pie-chart
