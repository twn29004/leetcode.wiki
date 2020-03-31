Welcome to the leetcode wiki!
# 一些基础知识

## 关于字符串

### 字符转化为字符数组

```cpp
char tmp;
stringstream stream;
string res;
stream << tmp;
res = stream.str();
```

### string的一些常用的函数
```cpp
//构造函数
string str：生成空字符串
string s(str)：生成字符串为str的复制品
string s(str, strbegin,strlen)：将字符串str中从下标strbegin开始、长度为strlen的部分作为字符串初值
//子串的处理
str.substr(pos,len);
str.substr(pos);
str.substr();    
```
