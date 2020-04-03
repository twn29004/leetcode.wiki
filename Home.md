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
string s(num ,c)：生成num个c字符的字符串
string s(str, strbegin,strlen)：将字符串str中从下标strbegin开始、长度为strlen的部分作为字符串初值
//子串的处理
str.substr(pos,len);
str.substr(pos);
str.substr();    
```

### 字符串匹配算法(KMP)    
    [参考链接](https://blog.jm233333.com/page/35/)      
    KMP算法常用于解决字符串的单模式匹配和一些和字符串公共前后缀相关的问题。这里介绍的是用于字符串的单模式匹配问题。[leetcode28 实现strStr](https://leetcode-cn.com/problems/implement-strstr/)。
    关于该算法的几个需要注意的地方。一个是fail数组的计算。采用的是递推的方式。找到前面的符合要求的嘴最长公共前后缀。如果加上新的字符之后能够形成新的公共前后缀，则长度加一。否则，在往前寻找最长公共前后缀的最长公共前后缀。知道到头或者找到为止。     
    关于匹配失败之后的移动。i是匹配串的下表，j是模式串的下标。当不匹配的时候，将j移动到已经匹配的子串的最长公共前后缀处。同时i保持不变，继续比较。


## 关于STL一些常用的函数

### vector
一些常用的函数


### queue

### deque

### map

### set

### multiset

## 一些数学知识

### 常见题

- 约瑟夫环   
      采用的是递归的方式处理，重要的是找出递推公式
- Die Hard(水壶问题)   
       满足ax+by=z。这个就是裴蜀定理。[参考链接](https://blog.csdn.net/ATFWUS/article/details/105006634)
    
### 最大公因数，最小公倍数  

```cpp

#include<iostream>

using namespace std;

//最大公因数
int gcd(int x,int y){
    return x == 0 ? y : gcd(y % x,x);
}
//LCM最小公倍数
int lcm(int x,int y){
    int tmp = gcd(x,y);
    return x * y / tmp;
}
//两个数的乘积等于它们的最大公因数与最小公倍数的乘积
int main(){
    cout<<gcd(20,4)<<endl;
    cout<<lcm(20,4)<<endl;
    return 0;
}
```
