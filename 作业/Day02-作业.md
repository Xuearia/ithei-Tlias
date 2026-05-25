> 大家学习中如果碰到任何的困难(BUG、学习规划、学习资料等)，都可以加入[**黑马智学伴侣(有问题点我)**](https://heuqqdmbyk.feishu.cn/wiki/OFI5wHhUpiCGTkk2L86cXY2hngF)寻求帮助，有学习交流群，老师、同学在线答疑。还有独享的企业级项目，避免与人撞车。



### 作业0：完成当天的课程中所讲解的所有代码，并整理Xmind，梳理知识脉络。【必须】



### 作业1：基于Vue把数据，动态的展示到table中 【必须】

**需求：**

* 将数据模型中定义的数组内容，遍历展示在table表格中

* 表格中的 序号，需要从1开始

* 状态   如果为1，展示启动；如果未0，展示禁用



**思考：**

* 用vue中的什么指令进行遍历？语法是什么？应该加在哪个标签上？



**素材：**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>作业1</title>
    <style>
        table {
          width: 80%;
          border-collapse: collapse;
          margin: 0 auto;
        }
        th,td {
          border: 1px solid #000;
          padding: 10px 0px;
        }
    </style>
</head>

<body>
    <!--3 将模型数据和视图进行绑定-->
    <div id="app">
        <!--扩展需求：在下方表格中展示品牌信息-->
        <table id="brandTable">
            <tr>
                <th>序号</th>
                <th>品牌名称</th>
                <th>企业名称</th>
                <th>排序</th>
                <th>品牌介绍</th>
                <th>状态</th>
                <th>操作</th>
            </tr>
            <tr align="center">
                <td>1</td>
                <td>三只松鼠</td>
                <td>三只松鼠</td>
                <td>10</td>
                <td>三只松鼠，好吃不上火</td>
                <td> 
                    <span style="color: green;">启用</span>
                    <span style="color: red;">禁用</span>
                </td>
                <td><a href="#">修改</a> <a href="#">删除</a></td>
            </tr>
        </table>
    </div>

    <script type="module">
      import { createApp } from 'https://unpkg.com/vue@3/dist/vue.esm-browser.js'
      
      createApp({
        data() {
          return {
            brands: [{
              id: 10,
              brandName: "三只松鼠",
              companyName: "三只松鼠",
              ordered: "100",
              description:"三只松鼠，好吃不上火",
              status: 1
            }, {
              id: 20,
              brandName: "优衣库",
              companyName: "优衣库",
              ordered: "10",
              description:"优衣库，服适人生",
              status: 0
            }, {
              id: 30,
              brandName: "小米",
              companyName: "小米科技有限公司",
              ordered: "1000",
              description:"为发烧而生",
              status: 0
            }, {
              id: 40,
              brandName: "华为",
              companyName: "华为科技有限公司",
              ordered: "100",
              description:"没有伤痕累累，哪来皮糙肉厚，英雄自古多磨难",
              status: 1
            }]
          }
        }
      }).mount('#app')
    </script>
</body>
</html>
```



**效果：**

![|1000](images/02/image.png)


### 作业2：根据需求完成如下页面数据列表展示 【选做】

**需求：**&#x56;ue挂载完成后,通过axios发送异步请求到服务端,获取学生列表数据,并通过Vue展示在页面上.

**获取数据url：https://mock.apifox.cn/m1/3128855-0-default/student**

**素材：**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>作业2</title>
    <style>
      table {
        width: 80%;
        border-collapse: collapse;
        margin: 0 auto;
      }
      th,td {
        border: 1px solid #000;
        padding: 10px 0px;
      }
  </style>
</head>
<body>
    
    <!-- 需求: Vue挂载完成后, 通过axios发送异步请求到服务端, 或者学生列表数据, 并通过Vue展示在页面上. -->
    <div id="app">
        
        <table>
            <tr>
                <th>编号</th>
                <th>姓名</th>
                <th>图像</th>
                <th>年龄</th>
                <th>性别</th>
                <th>成绩</th>
                <th>等级</th>
            </tr>

            <tr align="center">
                <td>1</td>
                <td>张三</td>
                <td><img src="https://web-tlias.oss-cn-hangzhou.aliyuncs.com/1.jpg" height="50" width="70"></td>
                <td>18</td>
                <td>
                    <span>男</span>
                    <span>女</span>
                </td>
                <td>100</td>
                <td>
                    <span style="color: green;">优秀</span>
                    <span style="color: yellow;">及格</span>
                    <span style="color: red;">不及格</span>
                </td>
            </tr>
        </table>

    </div>
    
    <script src="https://unpkg.com/axios/dist/axios.min.js"></script>
    <script type="module">
      import { createApp } from 'https://unpkg.com/vue@3/dist/vue.esm-browser.js'
      
      createApp({
        data() {
          return {
            students:[] 
          }
        }
      }).mount('#app')
    </script>
</body>
</html>
```

**说明：**

* 性别 gender：1 为男，2为女。 &#x20;

* 分数 score：

  * \>= 85  优秀

  * \>= 60 并且 <85  及格

  * < 60 不及格

**效果展示：**

![](images/02/image-1.png)





### 作业3：基于Vue+Ajax完成员工列表数据的动态加载与渲染。 【必须】

* 需求：

  * 点击 "查询" 按钮的时候，动态根据输入的条件查询符合条件的员工信息

  * 点击 "清空" 按钮的时候，清空输入框的数据，并再次查询

* 服务端url地址：https://web-server.itheima.net/emps/list?name=xxx\&gender=xxx\&job=xxx

* 原始页面内容如下：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tlias智能学习辅助系统</title>
    <style>
      body {
        margin: 0;
      }

      /* 顶栏样式 */
      .header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        background-color: #c2c0c0;
        padding: 20px 20px;
        box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      }
      
      /* 加大加粗标题 */
      .header h1 {
        margin: 0;
        font-size: 24px;
        font-weight: bold;
      }

      /* 文本链接样式 */
      .header a {
        text-decoration: none;
        color: #333;
        font-size: 16px;
      }

      /* 搜索表单区域 */
      .search-form {
        display: flex;
        align-items: center;
        padding: 20px;
        background-color: #f9f9f9;
      }

      /* 表单控件样式 */
      .search-form input[type="text"], .search-form select {
        margin-right: 10px;
        padding: 10px 10px;
        border: 1px solid #ccc;
        border-radius: 4px;
        width: 26%;
      }

      /* 按钮样式 */
      .search-form button {
        padding: 10px 15px;
        margin-left: 10px;
        background-color: #007bff;
        color: white;
        border: none;
        border-radius: 4px;
        cursor: pointer;
      }

      /* 清空按钮样式 */
      .search-form button.clear {
        background-color: #6c757d;
      }

      .table {
         min-width: 100%; 
         border-collapse: collapse;
      }

      /* 设置表格单元格边框 */
      .table td, .table th { 
        border: 1px solid #ddd; 
        padding: 8px; 
        text-align: center;
      }
      
      .avatar { 
        width: 30px; 
        height: 30px; 
        object-fit: cover; 
        border-radius: 50%; 
      }

      /* 页脚版权区域 */
    .footer {
        background-color: #c2c0c0;
        color: white;
        text-align: center;
        padding: 10px 0;
        margin-top: 30px;
    }

    .footer .company-name {
        font-size: 1.1em;
        font-weight: bold;
    }

    .footer .copyright {
        font-size: 0.9em;
    }

    #container {
      width: 80%;
      margin: 0 auto;
    }
    </style>
</head>
<body>
    
  <div id="container">
    <!-- 顶栏 -->
    <div class="header">
      <h1>Tlias智能学习辅助系统</h1>
      <a href="#">退出登录</a>
    </div>

    <!-- 搜索表单区域 -->
    <form class="search-form" action="#" method="post">
      <input type="text" placeholder="姓名"/>

      <select>
          <option value="">性别</option>
          <option value="1">男</option>
          <option value="2">女</option>
      </select>

      <select>
          <option value="">职位</option>
          <option value="1">班主任</option>
          <option value="2">讲师</option>
          <option value="3">学工主管</option>
          <option value="4">教研主管</option>
          <option value="5">咨询师</option>
      </select>

      <button type="button">查询</button>
      <button type="button" class="clear">清空</button>
    </form>

    <table class="table table-striped table-bordered">
      <thead>
          <tr>
              <th>序号</th>
              <th>姓名</th>
              <th>性别</th>
              <th>头像</th>
              <th>职位</th>
              <th>入职日期</th>
              <th>最后操作时间</th>
              <th>操作</th>
          </tr>
      </thead>

      <tbody>
        <tr>
          <td>1</td>
          <td>令狐冲</td>
          <td>男</td>
          <td><img src="https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg" alt="令狐冲" class="avatar"></td>
          <td>讲师</td>
          <td>2021-03-15</td>
          <td>2023-07-30T12:00:00Z</td>
          <td class="btn-group">
              <button class="edit">编辑</button>
              <button class="delete">删除</button>
          </td>
        </tr>
      </tbody>
    </table>

  </div>

  <script src="https://unpkg.com/axios/dist/axios.min.js"></script>
  <script type="module">
    import { createApp } from 'https://unpkg.com/vue@3/dist/vue.esm-browser.js'
    
    createApp({
      data() {
        return {
          searchEmp:{
            name: '',
            gender: '',
            job: ''
          },
          empList: []
        }
      },
      methods: {

      }
    }).mount('#container')
  </script>
</body>
</html>
```

