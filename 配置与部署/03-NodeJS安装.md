> 如果大家在自学的过程中，<span style="color: rgb(216,57,49); background-color: inherit">时间紧迫、没有方向、经常遇到难以解决的Bug、没有亮眼的项目、缺少AI大模型经验</span>，而又想快速系统化的学习，高薪就业的小伙伴儿，大家都可以 [<u>🔗</u> <u>直接点我</u>](https://heuqqdmbyk.feishu.cn/wiki/Bw6lwnFxbiT4PQklfGaciQoJneg) ，了解一下我们系统化的课程体系。



安装包，在课程资料中已经提供了。如下：

![](images/03-images/NodeJS安装-image-5.png)

**1). 双击msi文件，勾选我接受**

![](images/03-images/NodeJS安装-image-4.png)



**2). 选择安装到一个，<span style="color: rgb(216,57,49); background-color: inherit">没有中文，没有空格 </span>的目录下（新建一个文件夹NodeJS）**

![](images/03-images/NodeJS安装-image-3.png)



**3). 点击 Next，下一步下一步的安装即可。**

![](images/03-images/NodeJS安装-image.png)



**4). 验证NodeJS的环境变量**

NodeJS 安装完毕后，会自动配置好环境变量，我们验证一下是否安装成功，通过： `node -v`

![](images/03-images/NodeJS安装-image-1.png)



**5). 配置npm的全局安装路径**

![](images/03-images/NodeJS安装-image-2.png)

使用 **<span style="color: rgb(216,57,49); background-color: inherit">管理员身份</span>&#x20;**&#x8FD0;行命令行，在命令行中，执行如下指令：

```java
npm config set prefix "D:\develop\NodeJS"
```

**<span style="color: rgb(216,57,49); background-color: inherit">注意：D:\develop\NodeJS  这个目录是NodeJS的安装目录 !!!!!</span>**

**<span style="color: rgb(216,57,49); background-color: inherit">注意：D:\develop\NodeJS  这个目录是NodeJS的安装目录 !!!!!</span>**

**<span style="color: rgb(216,57,49); background-color: inherit">注意：D:\develop\NodeJS  这个目录是NodeJS的安装目录 !!!!!</span>**





**6). 切换为淘宝镜像，加速下载：**

```java
npm config set registry https://registry.npmmirror.com
```

