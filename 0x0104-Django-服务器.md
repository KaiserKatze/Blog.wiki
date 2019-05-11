# Django
>[django](https://pypi.org/project/Django/) 是
>基于 [python](https://github.com/donizyo/Blog/wiki/0x0313-Python) 的 Web 框架。
>一般将 django 置于 Apache 或 Nginx 后，用于生成内容。
>django 遵守 BSD 协议，采用 MVC 、 ORM 设计模式。

## 安装 django

你可以下载、安装最新稳定版本的 django：

```bash
pip install django
```

>依赖库：
>[pytz](https://pypi.python.org/pypi/pytz)

也可以下载、安装最新测试版本 django：

```bash
pip install git+https://github.com/django/django.git@master
```

查看 django 版本：

```bash
python -m django --version
```

>在线查看 [django 历史版本](https://pypi.python.org/pypi/Django)

## 安装 uwsgi

当你以 nginx 作为前端服务器代理 WSGI 服务时，你需要安装 [uwsgi](https://pypi.python.org/pypi/uWSGI)：

```bash
pip install uwsgi
```

## 使用 django

### 新建 django 项目

假设我们在目录 `/path/to` 新建了一个名为 `project` 的 django 项目。

```bash
cd /path/to
django-admin startproject project
```

为了防范攻击，django 强制要求添加主机名称用于识别：

```python
ALLOWED_HOSTS = [
    "127.0.0.1",
    "example.com",
]
```

由于 django 作为 WSGI 进程时会无法定位项目，所以必须把 django 项目的绝对路径添加到 `path` 中：

```python
import sys

sys.path.insert(0, '/path/to/project')
```

你可以新建一个 `makefile` 文件减少手动输入更新代码工作量：

```makefile
update:
    # 触发热更新
    touch /path/to/project/root_module/wsgi.py

migrate:
    # 利用 ORM 生成 SQL
    python manage.py makemigrations
    # 执行 SQL
    python manage.py migrate

test:
    # 在 0.0.0.0:8000 运行 django 进程
    python manage.py runserver 0:8000
```

### 新建 django 应用

要新建一个名为 `app` 的 django 应用只需要如下操作：

```bash
python manage.py startapp app
```

接下来，你可以在 `app/views.py` 中添加你的第一个视图（View）：

```python
from django.http import HttpResponse

def index(request):
    return HttpResponse('Hello world')
```

为了能在浏览器中访问这个刚刚新建的视图，你需要把它添加到 URL 索引中。

首先新建文件 `app/urls.py`：

```python
from django.conf.urls import url

from . import views

urlpatterns = [
    url(r'^$', views.index),
]
```

接着把刚刚新建的 URL 索引添加到根索引中去：

```python
from django.conf.urls import include, url
from django.contrib import admin

urlpatterns = [
    url(r'^app/', include('app.urls')),
    url(r'^admin/', admin.site.urls),
]
```

### 新建 django 模型

编辑 `app/models.py`：

```python
from django.db import models

class MyModel(models.Model):
    my_field = models.CharField(max_length=1024)
```

>实际上，django [模型](https://docs.djangoproject.com/en/1.11/ref/models/instances/#django.db.models.Model)（Model）
>就是对数据库的封装，每个模型中有
>若干个[字段](https://docs.djangoproject.com/en/1.11/ref/models/fields/#django.db.models.Field)（Field）。
>django 会自动为每个自定义模型添加独一无二的键值。
>
>这就是 ORM （对象关系映射）技术，用于实现面向对象编程语言里不同类型系统的数据之间的转换。

如果你希望让在 python 中定义的模型生效，那么你首先要安装模型定义所在的应用。

打开脚本 `app/apps.py` 可以看见有一个自动生成的类 `AppConfig`。
接下来打开 `rootmodule/settings.py`，把这个类的路径添加到 `INSTALLED_APPS` 中去：

```python
INSTALLED_APPS = [
    'app.apps.AppConfig',
]
```

迁移（Migrate）到数据库中去：

```bash
python manage.py makemigrations app
python manage.py migrate
```

如果要查看具体的数据库语句，可以输入以下的命令：

```bash
python manage.py sqlmigrate app 0001
```

### 开启交互模式

```bash
python manage.py shell
```

### 添加 django 项目管理员

如果你之前没有添加过管理员账户，那么现在你需要添加一个：
```bash
python manage.py createsuperuser
```

接着来开启 django 服务器，进入管理页面（默认是 <http://127.0.0.1:8000/admin>）
即可在图形化界面下进行添加/编辑/删除模型等操作。

如果你忘记了这个管理员账号的密码，你可以执行以下指令：

```bash
python manage.py changepassword <user>
```

跟随提示输入新密码两次，即可更改密码；

或者你也可以在交互模式下，强制修改密码：

```python
>>> from django.contrib.auth.models import User
>>> u = User.objects.get(username='<user>')
>>> u.set_password('<new password>')
>>> u.save()
```

值得注意的是，新模型默认是不能在管理页面进行操作的。如果要在管理页面管理新的模型，则必须在 `app/admin.py` 脚本中进行注册：

```python
from django.contrib import admin

from . import models as local_models

admin.site.register(local_models.MyModel)
```

### 开启 WSGI 守护进程（Apache）

默认状况下，WSGI 应用会在内嵌模式（embedded mode）下运行。这种情况下，每当你更改 WSGI 文件时，只有通过重启 Apache Web 服务器来让更改生效。
毫无疑问这极为不便，尤其是当 Web 服务器是被多个 Web 应用同时共享的资源时，或当你没有 root 权限用来重启服务器时。

运行在 Unix 系统上的 Apache 2.X 服务器在 `mod_wsgi` 模组中定义了一个可以不用重启 Apache Web 服务器也能使更改生效的选项，这就是守护模式（daemon mode）。

每当代码发生变动时，你只需要使用 `touch` 命令标志 WSGI 应用脚本已被更改即可知悉守护进程。
这个设定对于大型 WSGI 项目很有意义。

修改完 `conf` 配置文件以后，你需要重启 Apache 服务器。

### 虚拟主机配置样例（Apache）

```apache
<VirtualHost _default_:*>
</VirtualHost>

<IfModule mod_ssl.c>
<VirtualHost *:443>

    ServerName www.example.com
    ServerAlias example.com
    ServerAdmin webmaster@example.com

    DocumentRoot /usr/local/www/documents

    Alias /robots.txt /usr/local/www/documents/robots.txt
    Alias /favicon.ico /usr/local/www/documents/favicon.ico

    Alias /media/ /usr/local/www/documents/media/

    <Directory /usr/local/www/documents>
        AllowOverride None
        Require all granted
    </Directory>

    WSGIDaemonProcess example.com processes=2 threads=15 display-name=%{GROUP}
    WSGIProcessGroup example.com

    <IfModule mod_wsgi.c>
    WSGIScriptAlias / /usr/local/www/wsgi-scripts/myapp.wsgi
    
    <Directory /usr/local/www/wsgi-scripts>
        Options Indexes FollowSymLinks

        <Files myapp.wsgi>
            AllowOverride None
            Require all granted
        </Files>
    </Directory>
    </IfModule>

</VirtualHost>
</IfModule>
```

### 防范跨站点请求伪造（CSRF, or XSRF , Cross Site Request Forgery）攻击

AngularJS 和 django 分别作为客户端脚本和服务端脚本，对 CSRF 攻击各自都有一套解决体系。
在 [AngularJS](https://docs.angularjs.org/api/ng/service/$http) 发起 XHR 请求时，
读取 Cookies 中的 `XSRF-TOKEN` 项，添加到请求头 `X-XSRF-TOKEN`。
而 [django](https://docs.djangoproject.com/en/1.11/ref/csrf/) 默认发送
名为 `csrftoken` 的 Cookie ，默认读取请求头 `HTTP_X_CSRFTOKEN` 。
为了统一接口，这里要进入 `/path/to/project/root_module/settings.py`，
设定 Cookie 名为 `csrftoken`，设定请求头名为 `X-CSRF-TOKEN`。

```python
CSRF_COOKIE_NAME = 'csrftoken'
CSRF_HEADER_NAME = 'X-CSRF-TOKEN'
```

> 请注意：尽管 AngularJS 提到它会自动从 Cookies 中
> 提取 `XSRF-TOKEN` 添加到 `X-XSRF-TOKEN` 请求头，
> 实际上在其从 1.2.9 到 1.2.10 的[更新](https://stackoverflow.com/a/22132616/4927212) 使得
> 它莫名其妙失去了这个特性。为了达到防范 CSRF 攻击的目的，
> 你只能通过 AngujarJS 手动提取 Cookies 和添加请求头。

在这里用到了一个名叫 `ngCookies` 的 AngularJS 模组。
你应该首先把与主脚本 `angular.js` 版本相匹配的 `angular-cookies.js` 脚本下载好：

```bash
sudo wget https://ajax.googleapis.com/ajax/libs/angularjs/1.6.4/angular-cookies.js
```

然后在 HTML 文档中添加引用：

```html
<script src="angular-cookies.js" type="text/javascript"></script>
```

记得在自定义 AngularJS 应用时，把 `ngCookies` 添加到依赖关系表中去：

```javascript
var app = angular.module('myModule', [
    'ngCookies'
]);
```

接下来只需要在 **每次** 发送 XHR 请求前，添加以下赋值语句即可：

```javascript
var cookie_csrf = $cookies.get('csrftoken');
var request = {
    method: 'POST',
    url: '/query/',
    headers: {
        'X-CSRF-TOKEN': cookie_csrf,
    },
    data: {
    }
};
$http(request).then(cb_success, cb_failure);
```

### 自动化测试

推荐使用 Python 标准库中内建的 [`unittest`](https://docs.python.org/3/library/unittest.html#module-unittest) 模块。除此以外，你也可[使用其他 Python 测试框架](https://docs.djangoproject.com/en/2.1/topics/testing/advanced/#other-testing-frameworks)。

#### 编写测试

首先你需要一个类（Class），用它继承 [`django.test.TestCase`](https://docs.djangoproject.com/en/2.1/topics/testing/tools/#django.test.TestCase)，而 django.test.TestCase 又是 [`unittest.TestCase`](https://docs.python.org/3/library/unittest.html#unittest.TestCase) 的子类（Subclass）。

当你[运行测试]()时，Django 会从项目根路径开始查找所有**名字以 test 开头的文件**（即 `test*.py`），
并在其中寻找所有继承 `unittest.TestCase` 的类；
以此，自动构建并运行测试套件（Test suite）。

> 测试类生存空间：
> 执行 `startapp` 指令时，新应用中默认会生成一个 `tests.py` 文件，你可以在这里面编写测试类进行测试。
> 但随着项目扩大，文件数量也会随之增加，因此你最好创建一个测试包（tests package）；
> 进而把 `tests.py` 分成 `test_models.py`，`test_views.py`，`test_forms.py`，
> 并把它们放在测试包中，以便分别调试应用的不同部分。

> **警告**！！！
> 如果你的测试依赖数据库访问，例如_创建（模型）_或_查询（模型）_，
> 保证你创建的测试类继承自 `django.test.TestCase`，而非 `unittest.TestCase`。
>
> 使用 `unittest.TestCase` 可以避免每次测试时因为刷新（flush）数据库产生的开销；
> 但是如果测试类与数据库进行交互，那么其行为就会严重依赖于执行顺序。
> 这会导致那些单元测试（Unit test）虽然在孤立测试中通过，却在测试套件中失败。

#### 运行测试

你可以通过执行以下指令运行测试：

```
./manage.py test
```

你也可以明示执行哪一项测试：

```
# 执行 `animals.tests` 模块中的所有测试
./manage.py test animals.tests

# 执行指定测试用例（包）
./manage.py test animals

# 执行指定测试用例（类）
./manage.py test animals.tests.AnimalTestCase

# 执行指定测试方法
./manage.py test animals.tests.AnimalTestCase.test_animals_can_speak

# 执行指定目录下的测试
./manage.py test animals/

# 指定文件名，搜索文件并执行其中的测试
./manage.py test --pattern="tests_*.py"
```

当你在测试时，按下 <kbd>CTRL + C</kbd>，进程会等待当前正在运行的测试用例结束，优雅地退出（exit gracefully）。

1. [Testing in Django | Django documentation | Django](https://docs.djangoproject.com/zh-hans/2.1/topics/testing/)
2. [Writing and running tests | Django documentation | Django](https://docs.djangoproject.com/en/2.1/topics/testing/overview/)

### 参考文档
1. [WSGI Quick Configuration Guide](https://modwsgi.readthedocs.io/en/develop/user-guides/quick-configuration-guide.html)
2. [Using the Django authentication system](https://docs.djangoproject.com/en/dev/topics/auth/default/)
3. [Customizing authentication in Django](https://docs.djangoproject.com/en/dev/topics/auth/customizing/)
3. [Request and response objects](https://docs.djangoproject.com/en/dev/ref/request-response/)
4. [File Uploads](https://docs.djangoproject.com/en/dev/topics/http/file-uploads/)
5. [Form fields](https://docs.djangoproject.com/en/dev/ref/forms/fields/)
6. [Model Meta options](https://docs.djangoproject.com/en/dev/ref/models/options/)
7. [Model field reference](https://docs.djangoproject.com/en/dev/ref/models/fields/)
8. [The Django admin documentation generator](https://docs.djangoproject.com/en/dev/topics/auth/customizing/)
8. [Model instance reference](https://docs.djangoproject.com/en/dev/ref/models/instances/)
9. [【django-1.11.3/angular-1.6.4】POST AJAX CSRF verification failed](https://stackoverflow.com/questions/45295091/django-1-11-3-angular-1-6-4-post-ajax-csrf-verification-failed)

# 与前端框架联用

## 参考文档
1. [Vue.js In A Django Template · vsupalov.com](https://vsupalov.com/vue-js-in-django-template/)