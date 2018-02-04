# jekyll使用笔记
写作时间：2018-02-02

## jekyll安装  
安装软件及命令如下：
1. ruby ： sudo apt-get install ruby
2. ruby-dev : sudo apt-get install ruby-dev 
3. jekyll : sudo gem install jekyll
4. bundler : sudo gem install bunduler
5. nodejs : sudo gem install nodeis
安装软件中不包含git和python常见软件。可以通过命令加上-v看是否安装成功。

PS： Ruby 的gem类似于Python的pip。gem程序是基于ruby的组件或者库。

## 选择jekyll theme
通过网上筛选，选择：https://github.com/Gaohaoyang/gaohaoyang.github.io
作为我搭建笔记的jekyll theme，原因如下：
1. 国人写的，方便学习
2. 功能强大：主页、摘要、归档、分类、标签、评论、统计、目录等一应俱全。当然了学习门框也提高了，使用到了XXXX技术（现在我所用技术还是小白）。
3. Markdown编写，并且支持mathjax，使得通过Latex编写公式公式很方便。（这也是我选github wiki而用github pages + jekyll的主要原因）

## 启动jekyll theme
输入如下命令：
1. 下载jekyll模板`git clone https://github.com/Gaohaoyang/gaohaoyang.github.io.git` 
2. 进入到模板文件夹内
3. `jekyll s`  

如果提示：Error:  jekyll-paginate。直接按照该工具即可：sudo gem install jekyll-paginate。
执行成功后，在浏览器中打开网页：http://127.0.0.1:4000/  就可以看到下载的界面了。随后我们在一步步将该theme改为使用与自己的博客模板。

## 修改jekyll theme
当每次更改后，可刷新浏览器即可看到定制效果。  
### 清空blog文件
在_posts文件夹中，将博客文章删除。建议保留一两篇作为编写的示例。 刷新浏览器即可看到
当删除博客文章后，相应的Archives、Categories、Tags页面都自动更新。主页的侧边栏同样自动更新。  

### 修改主页
1. 在index.html中修改标题。
### 修改配置
1. 在_config.yml中修改：title， brief-intro， url，disqus_shortname，baidu_tongji_id等内容。注意有些内容需要第三方网站支持，需在这些网站注册相应的账号。
修改完_config.yml后，刷新浏览器并不能看到修改，需要重新执行：jekyll build。  
关于修改配置文件，在网上找到如下教程：
1. https://yq.aliyun.com/articles/26324  

## 编写md文件
### 安装remarkable编辑器
1. 在官网下载deb文件
2. 运行：dpkg -i remarkable_1.62_all.deb （注意版本号可能会稍有不同）
3. sudo apt-get install -f （这个很关键，否则直接执行无法运行）
4. remarkable &   （&表示设置此进程为后台进程）

