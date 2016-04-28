系统启动之后，可以在Admin界面里创建新的Admin用户，但是第一个Admin用户需要在后端手动创建，步骤如下：
```
# 进入源代码目录后
$ RAILS_ENV=production bundle exec rails c

# 以下进入Rails Console
> admin = AdminUser.new

# 设置邮箱
> admin.email = '邮箱'

# 设置密码
> admin.password = '密码'
> admin.save
```