# Mac OS 安装jekyll
通常用 gem来安装jekyll,由于Mac OS 10.11以上版本自带了ruby，/usr/bin下, 通过
```bash
gem install jekyll

会报错：ERROR:  While executing gem ... (Gem::FilePermissionError)
    You don't have write permissions for the /Library/Ruby/Gems/2.0.0 directory.
这是因为用了系统默认的gem, 在mac中，这个不允许修改

解决方案:

自己安装ruby: brew install ruby
在cd /usr/local/Cellar/ruby/[version]/bin 下已有安装的gem

 /usr/local/Cellar/ruby/[version]/bin/gem install jekyll 

 jekyll -v 查看是否安装成功