> ##### Selenium实现的测试可以驱动真正的网页浏览器，让我们能从用户的角度查看应用是如何运作的。因此，我们把这类测试叫作“功能测试”。
> ##### 功能测试在某种程度上可以作为应用的说明书。功能测试的作用是跟踪“用户故事”（User Story），模拟用户使用某个功能的过程，以及应用如何响应用户的操作。
> ##### 重要概念 功能测试 = 验收测试 = 端到端测试 = 黑盒测试、用户故事（User Story）、预期失败（意料之中的失败）
> ##### 使用Python标准库中的unittest模块编写用户故事代码
```user story
from selenium import webdriver
import unittest

class NewVisitorTest(unittest.TestCase):

    def setUp(self):
        #设置浏览器参数，解决访问Google浏览器不安全访问被阻止的问题
        options = webdriver.ChromeOptions()
        options.add_argument('--user-data-dir=C:\\Users\\Administrator\\AppData\\Local\\Google\\Chrome\\User Data\\RanJi')
        #启动Google浏览器，注意要下载Google浏览器的驱动程序，放置在Path环境变量中
        self.browser = webdriver.Chrome(chrome_options=options)
        self.browser.implicitly_wait(3) #隐式等待

    def tearDown(self):
        self.browser.quit()
    
    def test_can_start_a_list_and_retrieve_it_later(self):
        # Edith has heard about a cool new online to-do app. She goes
        # to check out its homepage
        self.browser.get('http://localhost:8000')

        # She notices the page title and header mention to-do lists
        self.assertIn('To-Do', self.browser.title)
        self.fail('Finish the test!')

        # She is invited to enter a to-do item straight away

        # She types "Buy peacock feathers" into a text box (Edith's hobby
        # is tying fly-fishing lures)

        # When she hits enter, the page updates, and now the page lists
        # "1: Buy peacock feathers" as an item in a to-do list

        # There is still a text box inviting her to add another item. She
        # enters "Use peacock feathers to make a fly" (Edith is very methodical)

        # The page updates again, and now shows both items on her list

        # Edith wonders whether the site will remember her list. Then she sees
        # that the site has generated a unique URL for her -- there is some
        # explanatory text to that effect.

        # She visits that URL - her to-do list is still there.

        # Satisfied, she goes back to sleep

if __name__ == "__main__":
    unittest.main(warnings = 'ignore')

```