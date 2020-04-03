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
