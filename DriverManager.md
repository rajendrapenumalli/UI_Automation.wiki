### DriverManager

### Dependency Management
compile("io.github.bonigarcia:webdrivermanager:3.8.1")


### Working With Chrome
```
package com.mycmp.appname;
import org.openqa.selenium.By;
import org.openqa.selenium.Keys;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import io.github.bonigarcia.wdm.WebDriverManager;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.ExpectedConditions;
import java.util.concurrent.TimeUnit;
import org.openqa.selenium.support.ui.WebDriverWait;
import java.net.URL;

public class SeleniumDemo {
    public static void main(String [] argv) throws Exception {
        WebDriver webDriver = null;
        WebDriverManager.chromedriver().version("80").setup();
	webDriver = new ChromeDriver();
	webDriver.manage().deleteAllCookies();
	webDriver.manage().window().maximize();
	webDriver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);
	webDriver.manage().timeouts().pageLoadTimeout(30, TimeUnit.SECONDS);
        webDriver.navigate().to(new URL("https://google.com/"));
        webDriver.quit();

    }
}


```
### Working With FireFox
```
package com.mycmp.appname;
import org.openqa.selenium.By;
import org.openqa.selenium.Keys;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import io.github.bonigarcia.wdm.WebDriverManager;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.support.ui.ExpectedConditions;
import java.util.concurrent.TimeUnit;
import org.openqa.selenium.support.ui.WebDriverWait;
import java.net.URL;

public class SeleniumDemo {
    public static void main(String [] argv) throws Exception {
        WebDriver webDriver = null;
        WebDriverManager.firefoxdriver().setup();
	webDriver=new FirefoxDriver();
	webDriver.manage().deleteAllCookies();
	webDriver.manage().window().maximize();
	webDriver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);
	webDriver.manage().timeouts().pageLoadTimeout(30, TimeUnit.SECONDS);
        webDriver.navigate().to(new URL("https://google.com/"));
        webDriver.quit();

    }
}


```

### References:
* https://www.toolsqa.com/selenium-webdriver/webdrivermanager/