import org.openqa.selenium.*;
import org.openqa.selenium.remote.*;
import org.testng.annotations.*;
import java.net.URL;
public class AmazonTest {
    WebDriver driver;
    @Parameters("browser")
    @BeforeMethod
    public void setup(String browser) throws Exception {
        DesiredCapabilities caps = new DesiredCapabilities();
        if (browser.equalsIgnoreCase("chrome")) {
            caps.setBrowserName("chrome");
        } else if (browser.equalsIgnoreCase("firefox")) {
            caps.setBrowserName("firefox");
        } else if (browser.equalsIgnoreCase("edge")) {
            caps.setBrowserName("MicrosoftEdge");
        }
        driver = new RemoteWebDriver(
            new URL("http://localhost:4444/wd/hub"), caps
        );
    }
    public void searchProduct() {
        driver.get("https://www.amazon.in");
        driver.findElement(By.id("twotabsearchtextbox"))
              .sendKeys("Laptop");
        driver.findElement(By.id("nav-search-submit-button"))
              .click();
        System.out.println("Title: " + driver.getTitle());
    }
    public void tearDown() {
        driver.quit();
    }
}
