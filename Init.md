> ##### 在Python测试社区中，测试山羊是TDD的非官方吉祥物。测试山羊对不同的人有不同意义。
> ##### 对我来说，它是我脑海中的一个声音，告诉我要一直走在测试这条正确的道路上，就像卡通片中在肩膀上浮现的天使或者魔鬼一样，只是没有那么咄咄逼人。我希望让测试山羊也扎根于你的脑海中。
> ##### 遵从测试山羊的教诲，没有测试什么也别做。向山羊老师学习一步一个脚印，开始吧。
> ##### 在你想保存项目代码的地方新建一个Python文件，命名为functional_tests.py，并输入一下代码：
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
> ##### 如果Chrome驱动没有问题，你也安装了Chrome浏览器，你应该会看到弹出一个浏览器窗口，并尝试打开localhost:8000，然后会看到上述的错误信息。接着，Google浏览器会停留在桌面上，等待你去关闭它。这可能会让你生气，我们稍后会修正这个问题。
> ##### 让我们的Django运行起来，创建我们的示例项目吧。
```create project
$ django-admin.py startproject pytodo
$ cd pytodo/
$ python manage.py runserver
#让你的django项目跑起来，默认占8000端口，另外再启动一个终端，输入命令
$ python functional_tests.py
#这回你会发现没有了丑陋的AssertionError了，这虽然看起来没什么，但毕竟是我们通过的第一个测试啊！值得庆祝。
```
> ##### 创建Git仓库，并把它上传到GitHub吧
```
#把functional_tests.py文件移动到创建好的项目目录下
$ ls 
functional_tests.py  pytodo
$ mv functional_tests.py pytodo/
$ cd pytodo
$ git init .
```
```
#本地使用Git管理项目
$ ls
db.sqlite3  functional_tests.py  manage.py*  pytodo/
$ echo "db.sqlite3" >> .gitignore
$ echo "# pytodo" >> README.md
$ git add .
$ git status
$ git rm -r --cached pytodo/__pycache__
$ echo "__pycache__" >> .gitignore
$ echo "*.pyc" >> .gitignore
$ git status
$ git commit -m 'init pytodo with django'
```
```
#把本地的Git项目推送到github上
$ git remote add origin https://github.com/ranji1221/pytodo.git
$ git push -u origin master
```
> ##### 哈哈，终于大功告成啦！我们成功的迈出了TDD开发项目的第一步，这是值得庆祝的事儿！祝你好运！