## 简介
![image](https://user-images.githubusercontent.com/16378826/98345026-0f87df00-204f-11eb-9bd0-9b04540af6f7.png)

启动某个spring服务端项目，将该项目的接口发送到developer中进行管理，在developer系统中提供各种关于接口的功能。

## 工作原理
1，通过RequestMappingHandlerMapping获取到所有接口列表；

2，通过获取到的接口解析该接口的参数、返回值等数据结构；

3，最后将接口相关数据结构通过http发送到developer系统；

## 使用步骤

### 一，安装部署

**1，下载安装压缩包**：<a href="https://github.com/gomcarter/developer/releases" target="_blank">戳这里</a>

**2，导入mysql表结构**

需要mysql5.7版本及以上，SQL文件：<a href="https://github.com/gomcarter/developer/blob/master/java/developer.sql" target="_blank">戳这里</a>

**3，配置数据库连接**

修改database.properties文件:

    #主库配置
    write.jdbc.url=jdbc:mysql://127.0.0.1:3306/developer?useUnicode=true&characterEncoding=utf8&failOverReadOnly=false&useSSL=false
    write.jdbc.user=填写账号
    write.jdbc.password=填写密码

**4，启动服务**
    
如需更换端口，请自行修改startup.sh文件
    
    sh startup.sh

**4，配置账号**

默认登录账号/密码：  admin/admin

在菜单【系统管理】=>【用户管理】下面进行配置用户账号信息

### 二，接口管理

**1，配置后端项目**

菜单：【接口管理】=>【后端服务列表】,自行配置各自的后端服务，如下图：
![image](https://user-images.githubusercontent.com/16378826/98903617-f2da2400-24f2-11eb-8b51-3de1b817f61b.png)

**2，配置前端项目**

我们建议（只是建议，不这么做也行，后面的内容都是建议内容）接口提供给不同的前端项目使用不同的前缀来作区分，举个例子： 
```
http://order.domain.com/merchant/order/list
http://order.domain.com/platform/order/list
http://order.domain.com/webapp/order/list
订单服务提供的订单列表接口，使用了merchant——商户管理后台，platform——平台管理后台，webapp——C端商城，作以区分给不同前端系统提供的接口。
```
画个图表示一下：

![image](https://user-images.githubusercontent.com/16378826/98904191-24072400-24f4-11eb-9669-d14c67272dd3.png)

所有给商户管理后台提供的接口统一使用 **merchant** 前缀

所有给平台管理后台提供的接口统一使用 **platform** 前缀

所有给C端商城提供的接口统一使用 **webapp** 前缀

**3，导入接口**

spring项目接入指南：<a href="https://github.com/gomcarter/frameworks/blob/master/interfaces-starter/README.md" target="_blank">戳这里</a>

**4，接口详情**

接口详情预览图

![image](https://user-images.githubusercontent.com/16378826/75749340-8cdeaf80-5d5c-11ea-91af-3de2f321ced0.png)

![image](https://user-images.githubusercontent.com/16378826/75749320-7e909380-5d5c-11ea-9aca-6fe515578f10.png)

### 三，接口打包管理

### 四，接口mock

### 五，单接口测试

### 六，接口自动化测试

### 七，微服务接口自动聚合
