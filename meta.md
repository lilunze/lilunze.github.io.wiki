# HTML-HEAD

[TOC]

A list of something that could use in the &lt;head> of your html document
#  

- 设置页面视图渲染宽度等于设备宽度，初始缩放比为1，并禁止用户缩放
```
<meta name="viewport" content="width=device-width,initial-scale=1,user-scalable=no">
```

- 忽略页面中对手机号码和电子邮件的识别
```
<meta name="format-detection" content="telephone=no,email=no">
```

- 设置页面的编码方式，防止页面乱码
```
<meta charset="utf-8">
```

- 优先使用IE最新版本和chrome浏览器渲染，针对多核浏览器
```
<meta http-equiv="X-UA-Compatible" content="IE=dege,chrome=1">
```

- 设置默认使用的浏览器渲染内核
```
<meta name="renderer" content="webkit|ie-comp|ie-stand">
```

- 禁止浏览器从缓存中访问页面内容，设置后，访问者将无法脱机访问
```
<meta http-equive="Pragma" content="no-cache">
```














