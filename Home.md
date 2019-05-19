# Welcome to the mashangzhao.github.io wiki!
------
使用Github Page的托管功能，创建了两个仓库。一个是博客源码文件仓库，另一个是博客发布仓库。

使用了[appveyor](https://ci.appveyor.com/)来部署，大致道理就是
1. 我提交博客源码到一个源码仓库仓库，
2. 然后appveyor从源码仓库中pull；
3. 在appveyor平台上生成静态页面等（中间省去了自己下载安装各种node modules以及时间），接着push到博客发布仓库。

--------

参考教程：

Hexo的版本控制与持续集成 https://formulahendry.github.io/2016/12/04/hexo-ci/
* 我大概以前参考的就是这个
 
 markdown语法参考 https://www.zybuluo.com/mdeditor
