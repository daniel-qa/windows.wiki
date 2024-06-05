# JScript

JScript 是一種 Microsoft 的 JavaScript 實現，通常用於 Windows 平台上的腳本開發，包括網頁自動化測試。

> node web_test.js

* web_test.js

```
// 引入 Selenium WebDriver
var webdriver = require('selenium-webdriver');

// 使用 Chrome 瀏覽器
var chrome = require('selenium-webdriver/chrome');
var path = require('chromedriver').path;
var service = new chrome.ServiceBuilder(path).build();
chrome.setDefaultService(service);

// 建立 Chrome 瀏覽器實例
var driver = new webdriver.Builder()
    .withCapabilities(webdriver.Capabilities.chrome())
    .build();

// 設定瀏覽器窗口大小
driver.manage().window().setSize(1280, 720);

// 載入網頁
driver.get('https://www.example.com');

// 找到文本輸入框，輸入文字
driver.findElement(webdriver.By.name('q')).sendKeys('Hello, World!');

// 提交表單
driver.findElement(webdriver.By.name('q')).submit();

// 驗證頁面標題
driver.getTitle().then(function(title) {
    if (title === 'Expected Page Title') {
        console.log('測試通過：頁面標題正確');
    } else {
        console.log('測試失敗：頁面標題不正確');
    }
});

// 等待 5 秒鐘
driver.sleep(5000);

// 關閉瀏覽器
driver.quit();

```

* JS Debug

Node.js自带了调试工具，你可以在命令行中执行 **node inspect your_file.js** 来进入调试模式。然后，你可以使用调试器命令来检查代码中的问题。