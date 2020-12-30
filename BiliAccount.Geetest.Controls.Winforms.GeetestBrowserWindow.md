## 公开方法
方法名|返回类型|描述
---|----|--
ShowValidateWindowDialog|System.Windows.Forms.DialogResult|显示验证窗体（+1重载）

## 构造函数
### GeetestBrowserWindow(ref Account)
#### 原型
```C#
public GeetestBrowserWindow(ref Account account)
```

#### 参数
参数名|类型|描述
---|----|--
`ref` account|[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)|账号实例

## 公开方法
### ShowValidateWindowDialog(string, ref Account)
#### 原型
```C#
public static DialogResult ShowValidateWindowDialog(string url, ref Account account)
```

#### 参数
参数名|类型|描述
---|----|--
url|string|验证url
`ref` account|[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)|账号实例

#### 返回值
System.Windows.Forms.DialogResult
运行结果

### ShowValidateWindowDialog(ref Account)
#### 原型
```C#
public static DialogResult ShowValidateWindowDialog(ref Account account)
```

#### 参数
参数名|类型|描述
---|----|--
`ref` account|[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)|账号实例

#### 返回值
System.Windows.Forms.DialogResult
运行结果