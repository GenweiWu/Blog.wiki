### 背景：
有一个common.css中有默认样式，在组件a中想覆盖其中一个class属性(部分属性)，而组件b中还是用默认的

### 测试结论

 1. 啥也不写：默认是ViewEncapsulation.Emulated

2. encapsulation: ViewEncapsulation.None  
 (a)子样式覆盖父样式  
 (b)此时子样式会变成全局样式影响其他组件

3. encapsulation: ViewEncapsulation.Emulated  
 (a)子样式覆盖父样式  
 (b)此时子样式不会变成全局样式

1. encapsulation: ViewEncapsulation.Native  
 (a)子样式生效，父样式不起作用

**==> 从测试结果看来，使用默认的即可**

