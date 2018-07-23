# 创建日期
2018年7月23日

# hexo 命令行
## 部署
```bash
hexo generate # 生成静态文件
hexo server # 开启本地服务器
hexo deploy # 根据config.yml中的配置将public文件夹的内容upload到服务器
```

## 编辑
```bash
hexo new "文件名" # 会出现在source目录下的_posts中，模板可以在scaffolds中进行设置
```

# hexo 项目目录结构
```text
public : 最终打包上传的静态文件
scaffolds : hexo new 命令指定的文件模板脚手架
source : markdown文档所在的文件，_drafts是草稿不会被解释成html，_posts一般放正文文档，其他都是与_config.yml中指定的路由对应的菜单选项，另外几个文件与静态服务器部署相关
themes ：存储的是网站主题
_config.yml : 配置文档,可以参考官方文档解释：https://hexo.io/zh-cn/docs/configuration.html
package.json : node.js项目的包管理文件，使用node install后会在根目录产生一个node_modules文件夹
```
