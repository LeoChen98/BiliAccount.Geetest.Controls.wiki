## 公开方法
方法名|返回类型|描述
---|----|--
Refresh|void|刷新验证页
StartVaildate|void|启动验证

## 公开事件
事件名|委托类型|描述
---|----|--
OnVaildate_Success|[Vaildate_Success_Handler](#Vaildate_Success_Handler)|验证成功事件

## 公开属性
属性名|类型|描述
---|--|--
UIDelay|int|指示加载完毕后多少毫秒显示验证（建议不低于1500）,在验证启动前修改有效，否则不会应用新的值。

## 公开委托
方法名|返回类型|描述
---|----|--
Vaildate_Success_Handler|void|验证成功委托

## 构造函数
#### 原型
```C#
public GeetestBrowser()
```

## 公开方法
### Refresh
#### 原型
```C#
public void Refresh()
```

### StartVaildate
#### 原型
```C#
public void StartVaildate(string url)
```

#### 参数
参数名|类型|描述
---|--|--
url|string|验证地址

## 公开委托
### Vaildate_Success_Handler
#### 原型
```C#
public delegate void Vaildate_Success_Handler(string challenge, string key, string validate);
```

#### 参数
参数名|类型|描述
---|--|--
challenge|string|challenge
key|string|key
validate|string|validate
