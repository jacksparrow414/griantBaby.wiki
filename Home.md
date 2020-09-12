# 项目运行要求
1. 本地提前安装好JDK8、Maven、Mysql、Nginx
2. 安装Git

# 快速开始
1. fork仓库，并pull到本地
2. 将项目内的nginx配置文件替换自带的nginx
3. 将项目内的vue内的dist文件夹放到一个位置下
4. 修改第2步中的nginx.conf下的 /baby下的root，路径替换为第3步中保存的位置.使用nginx -t 测试配置是否正确
5. 启动nginx并访问本地80端口，会显示出项目首页
6. 本地建立名字为baby的MySQL数据库，并运行sql文件夹下的sql文件
7. 修改appincation-dev.yml中的数据库项中的用户名、密码切换成自己的。并启动项目。
8. 启动成功之后，即可在前端页面点击登录进入首页