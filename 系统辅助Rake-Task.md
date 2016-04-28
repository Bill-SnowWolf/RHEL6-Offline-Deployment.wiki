```
# 以下命令需要在源代码目录内执行
# 创建测试Admin用户：
$ RAILS_ENV=production bundle exec rake create_development_admin_user

# 清理损坏数据
$ RAILS_ENV=production bundle exec rake clear_broken_data
```