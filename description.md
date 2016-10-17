# 广东省机器人大赛报名系统架构简述

## 主要文件与目录

```
.
├── app.js
├── bin
│   └── www
├── config.example.json
├── package.json
├── public
│   ├── fonts
│   ├── images
│   ├── javascripts
│   └── stylesheets
├── routes
│   ├── admin.js
│   ├── index.js
│   ├── report.js
│   └── users.js
├── utils
│   ├── db.js
│   ├── db-test.js
│   ├── global.js
│   ├── redis.js
│   ├── regex.js
│   └── schema
└── views
    ├── admin
    │   ├── article.html
    │   ├── configure.html
    │   ├── overview.html
    │   ├── reportList.html
    │   ├── simple-form.html
    │   └── userManage.html
    ├── error.html
    ├── index.html
    ├── needLogin.html
    ├── page.html
    ├── report
    │   └── form.html
    ├── template
    │   ├── footer.html
    │   ├── goToLogin.html
    │   ├── header.html
    │   ├── layout.html
    │   └── simple-form.html
    ├── user
    │   ├── login.html
    │   ├── notice.html
    │   ├── profile.html
    │   ├── register.html
    │   └── reportList.html
    └── user.html
```

## 主要框架

由 nodejs 写的的 express 作为服务器框架，使用 nunjucks 作为模板引擎，在前端使用 bootstrap 制作界面，使用 vuejs 实现交互与数据绑定。

后台使用 sqlite3 做数据库，使用 redis 做缓存，值得一提的是，验证码使用的一个叫 svg-captcha 的库生成基于 svg 的图形验证码，后台不需要装各种图形库了。

## 数据库字段

### user 表

```sql
create table user (
	id integer primary key autoincrement,
	name varchar(32),
	email varchar(32),
	phone varchar(16),
	password char(32),
	wx varchar(32),
	role int default 0,
	created timestamp default CURRENT_TIMESTAMP
);
```

采用 id 为索引，password 储存 md5 过的字段，wx 是保留用作以后微信绑定的，role 是权限，0 是普通用户， 1 是管理员。

### report 表

```sql
create table report (
	id integer primary key autoincrement,
	schoolName varchar(64),
	teamName varchar(64),
	entry integer,
	topic varchar(64),
	address varchar(255),
	userId integer,
	teachers varchar(1024) default "[]",
	students varchar(1024) default "[]",
	status integer default 0,
	created timestamp default CURRENT_TIMESTAMP
);
```

以上是核心的报名表，entry 是竞赛项目，teachers 和 students 这两个字段存储 json，用来保存老师和同学。

topic 是报告题目，但是目前不需要，在前端也隐去了。

status 是报名表状态，分别是以下几个对应值：

| 状态码  | 状态   | 备注                                       |
| :--- | ---- | ---------------------------------------- |
| 0    | 未提交  | 默认，用户可以随意修改。                             |
| 1    | 已提交  | 用户不能修改。                                  |
| 2    | 通过审核 | 报名表被管理员确认。                               |
| 3    | 未通过  | 报名表被管理员拒绝。                               |
| 4    | 已过期  | 假如报名系统还存着去年的信息的话，我认为去年的表应该是已过期状态，不过还没做这个功能。 |

### notice 表

此表被预留用来做通知，但是还没写。

### article 表

文章表是用来对应首页的显示和规则的显示

```sql
create table article (
	id integer primary key autoincrement,
	title varchar(128),
	content text,
	created timestamp default CURRENT_TIMESTAMP
);
```

硬编码 index 页面的文章 id 为1，rules 规则界面为 2.

### option 表

一些设置参数，目前两个，一个是 start_time 和 stop_time，由管理员在 overview 页面更改，目前好像没有用到了，两个 time 是用来规定报名表提交的最早和最晚时间的。好像用处不大，不写了。

## 页面模板

模板的目录在 views/ 目录下，使用了 nunjucks 引擎，具体语法看教程 https://mozilla.github.io/nunjucks/

*基本上*每个页面最基本的框架都是继承 views/template/layout.html，layout.html 定义了每个页面所需的公用 js，css 等。

唯一没有使用 layout.html 的页面是 views/admin/simple-form.html，用来给管理员查看用户填的报名表内容的页面，其继承的是 views/template/simple-form.html

可以从 route/ 文件夹里面的路由信息看到各个页面与 url 的关系，每个页面在 public/ 文件夹下都会有同名的 css 文件和 js 文件，可以很容易找到关系，有些文件是空的，因为需要自定义样式的地方并不多。主要的 js 是用来写 vuejs 框架的一些方法的变量，逻辑都是相当简单，不过要先学一下 vuejs，网址在这 https://vuejs.org/

管理员界面还是有一些功能没完成，比如查看用户最近活动，封禁用户等等。

### Q&A

- 页面上的视频是怎么插入的？

这个要把编辑器切换为源代码模式，然后写上 video 标签，然后把你的视频地址贴上去。比如这样

```html
<video class="col-xs-12" controls="">
<source src="http://gdrobot.moevis.cc/%E6%9C%BA%E5%99%A8%E4%BA%BA%E6%8E%A5%E5%8A%9B%E8%B5%9B%E9%80%89%E9%9B%86.mov">
</video>
```

有可能格式自己会飘来飘去，因为 标签中用了 col-xs-12，这告诉浏览器在小屏幕（手机）上视频要占满100%宽度，而这个属性自带 float，所以记得要在后面文字前清除浮动，这些涉及前端细节了。

- 代码无法运行？

看看是不是没开 redis-server， 容易忘。

- 用户不能提交报名表？

用管理员看看 overview 页面里面的 start_time 和 stop_time， 看看是不是时间不对，提交只能在这个时间段里提交。



## 其他问题？

Email to me：moevery@gmail.com

唯一还要注意的大概就是我前期用 report 表示报名表，后来变成 form 了，所以，有时候被搞晕的时候多想想。