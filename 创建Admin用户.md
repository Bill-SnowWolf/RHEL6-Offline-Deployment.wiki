系统启动之后，可以在Admin界面里创建新的Admin用户，但是第一个Admin用户需要在后端手动创建，步骤如下：
```
# 进入源代码目录后，运行以下命令并提供邮箱和密码
$ RAILS_ENV=production bundle exec rake create_admin_user email='邮箱' password='密码'
```