# Mac OS 安装jekyll
通常用 gem来安装jekyll,由于Mac OS 10.11以上版本自带了ruby，/usr/bin下, 通过

一般情况下：`gem install jekyll`

会报错：ERROR:  While executing gem ... (Gem::FilePermissionError)
    You don't have write permissions for the /Library/Ruby/Gems/2.0.0 directory.
这是因为用了系统默认的gem, 在mac中，这个不允许修改

解决方案:

自己安装ruby: `brew install ruby`
然后再：`cd /usr/local/Cellar/ruby/[version]/bin` 下已有安装的gem

`/usr/local/Cellar/ruby/[version]/bin/gem install jekyll`  安装jekyll 

 `jekyll -v` 查看是否安装成功

jekyll new myblog出现错误
Dependency Error: Yikes! It looks like you don't have bundler or one of its dependencies installed. In order to use Jekyll as currently configured, you'll need to install this gem. The full error message from Ruby is: 'cannot load such file -- bundler' If you run into trouble, you can find helpful resources at https://jekyllrb.com/help/!

这个是因为没有安装bundle
 `/usr/local/Cellar/ruby/[version]/bin/gem install bundle` 即可解决
 
`bundle -v` 查看是否安装成功



