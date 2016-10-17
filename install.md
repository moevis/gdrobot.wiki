## 广东省机器人大赛报名系统安装方法

## 运行

### 下载代码

git地址： https://github.com/moevis/gdrobot.git

clone 项目到你的文件夹，比如 ~/gdrobot

### 安装 nodejs 与 npm

推荐这么安装：

```shell
sudo apt-get install npm
sudo npm install -g npm # 升级到最新版 npm
sudo npm install -g n
sudo n latest
```

###  安装 redis 与 sqlite3

推荐自行编译 redis

```shell
wget http://download.redis.io/releases/redis-3.2.4.tar.gz
tar xzf redis-3.2.4.tar.gz
cd redis-3.2.4
make
sudo make install
```

安装 sqlite3

```shell
sudo apt-get install sqlite3
```

## 配置环境

### 运行 redis

项目运行时需要 redis 存储 session，推荐用 tmux 管理终端，至于怎么管理我就不讲了。

打开一个终端，运行redis：

```shell
redis-server
```

### 配置数据库与 cdn

打开 ~/gdrobot/config.example.json，设置数据库文件的储存位置

```json
{
    "db": "/home/zhen/code/data/db.file",
    "resource": "http://gdrobot.moevis.cc"
}
```

resource 项对应的是 cdn 缓存位置，可以设置为空 ""，这样就不用 cdn 了。

修改好后将文件另存为该目录下的  config.json。

### 创建数据库

如果你之前没有数据库，请先打开 ~/gdrobot/script/user.sql 删去前几行带有 drop 的语句，然后到你在 config.json 设定的数据库目录里运行 sqlite3 filename < ~/gdrobot/script/user.sql

```shell
sqlite3 filename
```

这样数据库就创建好了。

注意，数据库初始用户有两个，一个是管理员用户 moevery@gmail.com， 一个是普通用户 moevery@163.com，密码都是 000000，你可以在 sql 中改成你要的，密码是经过 md5 的，也可以改成你要的。

最后一步

在另一个终端下，运行：

```shell
cd ~/gdrobot
npm install
sudo PORT=80 NODE_ENV=production npm start
```

不出意外，就可以运行了。