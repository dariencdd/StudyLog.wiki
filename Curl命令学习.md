# 传入空的字段

清空某个字段，传入一个空格，然后用urlencode，比如对于用户个性签名，将它清空，可以用 sign=+,这个+号是python urlencode的后的字符

curl -X 10.2.2.2:8812 www.baidu.com 可以通过代理访问其他站点