---
date: 2026-03-24
---

# Resources 资源

StaticResource 静态资源,加载后不会被改变

DynamicResource 动态资源,使用的时候获取,可以使用设计时未存在的资源

子类能调用父类.

## 资源字典

在根目录下创建`Resource`文件夹,并且在里面添加资源字典
```xml
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <!--设置样式-->
    <Style x:Key="btnStyle" TargetType="Button">
        <Setter Property="Background" Value="DarkRed"/>
    </Style>
</ResourceDictionary>
```
在窗口中使用
```xml
<!--因篇幅问题省略命名空间-->
<Window>
    <!--引入资源-->
    <Window.Resources>
        <ResourceDictionary Source="/Resource/ButtonStyle.xaml"></ResourceDictionary>
    </Window.Resources>

    <!--调用资源里面的样式-->
    <StackPanel>
        <Button Style="{StaticResource btnStyle}">hello</Button>
    </StackPanel>
</Window>

```

## 后置代码

`FindResource("")` 查找资源.

# 文件资源

图片属性设置为资源之后,可以使用相对路径.否则只能使用绝对路径.

pack uri 第三方组件