# 发票查验账号中心

此公开仓库存放网页发布文件，通过 GitHub Pages 发布。

发票文件由Windows 客户端 读取和处理。账号、邮箱验证码和额度服务由 Supabase 提供。执行税务查验时，所需票面字段会提交给税务平台。

配置文件 `public-config.json` 只接受 Supabase 项目 URL 和浏览器公开密钥。SMTP 授权码、service_role 密钥和个人发票禁止放入此仓库。

完整源码保留在维护者本地项目中。第三方许可见 `THIRD_PARTY_NOTICES.txt`。
