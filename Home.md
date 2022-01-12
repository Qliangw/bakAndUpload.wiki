Welcome to the bakAndUpload wiki!
# 功能
> - [x] 黑名单模式
> - [ ] 白名单模式
> - [x] 完成后推送通知
>   - 备份的内容
>   - 文件夹大小
>   - 文件名称

# 使用

1. [配置rclone](https://p3terx.com/archives/rclone-installation-and-configuration-tutorial.html)

2. 安装jq

   1. ubuntu安装 `sudo apt-get install jq`

   2.   [centos参考](https://www.jianshu.com/p/a540d121e651) 

      ```bash
      wget https://github.com/stedolan/jq/releases/download/jq-1.5/jq-1.5.tar.gz
      tar -xzvf jq-1.5.tar.gz 
      cd jq-1.5/
      ./configure && make && sudo make install
      ```

3. 将本脚本clone至本地 `git clone https://github.com/Qliangw/bakAndUpload.git`
4. 进入到bakAndUpload目录复制用户配置文件 `cp user.conf.default user.conf`
5. 根据配置说明完成配置
   1. 企业微信通知参考
6. 测试 `bash bakAndUpload.sh -a`
7. 添加定时任务

# 更新
## v0.0.1
- 基础备份功能
- 过滤文件夹
- 上传云盘
- 通知（使用企业微信）

