> ##### 在Python测试社区中，测试山羊是TDD的非官方吉祥物。测试山羊对不同的人有不同意义。
> ##### 对我来说，它是我脑海中的一个声音，告诉我要一直走在测试这条正确的道路上，就像卡通片中在肩膀上浮现的天使或者魔鬼一样，只是没有那么咄咄逼人。我希望让测试山羊也扎根于你的脑海中。
> ##### 遵从测试山羊的教诲，没有测试什么也别做。向山羊老师学习一步一个脚印，开始吧。
> ##### 在你想保存项目代码的地方新建一个Python文件，命名为functional_tests.py，并输入一下代码：
> ##### 
```python
from selenium import webdriver

#设置浏览器参数，解决访问Google浏览器不安全访问被阻止的问题
options = webdriver.ChromeOptions()
options.add_argument('--user-data-dir=C:\\Users\\Administrator\\AppData\\Local\\Google\\Chrome\\User Data\\RanJi')
#启动Google浏览器，注意要下载对应Google浏览器的驱动程序，放置在Path环境变量中
#驱动的下载地址：http://chromedriver.storage.googleapis.com/index.html
browser = webdriver.Chrome(chrome_options=options)

browser.get('http://localhost:8000')

assert 'Django' in browser.title
```
```command
#尝试执行命令
$ python functional_tests.py
Traceback (most recent call last):
  File "functional_tests.py", line 12, in <module>
    assert 'Django' in browser.title
AssertionError
```