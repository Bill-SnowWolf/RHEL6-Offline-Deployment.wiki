在1天前发送短信提醒，需要使用Linux的cron job。

rake evaluation:remind

``` bash
# 确认Linux已经安装cron job（应该是默认安装的）
$ crontab -e
```

在打开的文件内，输入以下内容：
``` bash
30 7 * * * cd /var/www/huanyu && bundle exec rake RAILS_ENV=production evaluation:remind
```

保存退出后，可以使用如下命令查看：
``` bash
$ crontab -u userName -l
```

为了确认命令正确，可以执行：
``` bash
$ cd /var/www/huanyu && bundle exec rake RAILS_ENV=production evaluation:remind
# 应该会返回 "Scanning all evaluations..."的信息
```

这里`/var/www/huanyu`是源代码路径，需要根据不同的环境自己更改
`30 7`意思是在7:30运行这个代码。这个基于服务器时区，比如服务器是北京时区，那么就是北京时间早晨7:30运行。
需要更改时间自行修改。

`cd /var/www/huanyu && bundle exec rake RAILS_ENV=production evaluation:remind`这个是实际发送提醒短信的代码，测试时可以手动执行。目前设定是在明天结束的问卷会发送信息。

cron job介绍：http://www.cyberciti.biz/faq/how-do-i-add-jobs-to-cron-under-linux-or-unix-oses/