 
#一 html使用

# 1 加载必要js文件
~~~js
<script type="text/javascript" src="../lib/x2js.js"></script>
<script type="text/javascript" src="../lib/jszip.min.js"></script>
<script type="text/javascript" src="../lib/eaysjbig2.js"></script>
<script type="text/javascript" src="./EasyOFD.js"></script>
<script type="text/javascript" src="./lib/opentype.min.js"></script
~~~

# 2 定义需要渲染的div
~~~js
   <div id='yourElement'>
~~~

# 3 渲染OFD组件
~~~js
function load(){
	let yourElement=document.getElementById("yourElementId");
	let easyOfd =  new EasyOFD('myofdID', yourElement);     	 
}
~~~
在html加载完成后，定义调用的功能函数，在这里我们定义`load()`函数。
`EasyOFD`展示工具类，只需要两个参数就可以完成页面渲染
>  参数一：是html内渲染后的唯一ID
>  参数二：是1.2定义的渲染div
{.is-info}

加载完成后就可以选择打开按钮浏览本地的OFD文件。 


> 提升：下文为从网络异步加载文件与样式优化
{.is-warning}

# 4 异步从网站获取文件

~~~js 
	  var oReq = new XMLHttpRequest();
    oReq.open("GET", "/files/1.ofd", true); //文件获取路径
    oReq.responseType = "arraybuffer";

    oReq.onload = function (oEvent) {
        var arrayBuffer = oReq.response;
        var blob = new Blob([arrayBuffer]);
        easyOfd.loadFromBlob(blob);
    };

    oReq.send();

~~~

> 此处使用原生的异步调用，在使用JQuery调用时会出现无法转换问题。
{.is-warning}


# 5 设置按钮样式

~~~js 
	.OfdButton{
	  padding: 10px 20px;
	  background-color: #007bff;
	  color: #fff;
	  border: none;
	  border-radius: 5px;
	  cursor: pointer;
	  margin-right: 10px;
	}
~~~



# 6 完整demo
[网址](http://www.easyofd.cn/ofd)

完整的代码
~~~html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="utf-8">
		<title></title>
	</head>
	
	<script type="text/javascript">

	function load(){
            let yourElement=document.getElementById("yourElementId");
	  			  let easyOfd =  new EasyOFD('myofdID', yourElement);
            
	}
	</script>

<style>
	.OfdButton{
	  padding: 10px 20px;
	  background-color: #007bff;
	  color: #fff;
	  border: none;
	  border-radius: 5px;
	  cursor: pointer;
	  margin-right: 10px;
	}
  </style>

	
	<body onload="load()" style="
	    margin: 0;">

  <div id='yourElement'>

  </div>
	<body>
	</body>
	<script type="text/javascript" src="./lib/x2js.js"></script>
	<script type="text/javascript" src="./lib/jszip.min.js"></script>
	<script type="text/javascript" src="./lib/eaysjbig2.js"></script>
	<script type="text/javascript" src="./lib/opentype.min.js"></script>
	<script type="text/javascript" src="./EasyOFD.js"></script>
  
	
</html>

 ~~~

# 7 设置页面模式

~~~html
 
const ofd = new EasyOFD('myofdID', document.getElementById('container'));

// 加载文件后切换模式
ofd.SetViewMode('continuous');  // 连续滚动
ofd.SetViewMode('double');      // 双页并排
console.log(ofd.GetViewMode()); // 当前模式

 ~~~


# 二、 使用VUE3.0


# 1 创建项目
~~~js
npm create vue@latest
~~~
> 按提示完成项目创建

依次执行以下命令，确保项目可以正常运行使用
~~~js
cd useofd
npm install
npm run dev
~~~
在执行完成`npm run dev`后提示如下图片：

> 在浏览器输入`http://localhost:5173/`就可以看到VUE的经典页面，说明创建项目成功
{.is-success}


# 2 安装EAYSOFD依赖和EASYOFD组件
~~~js
//依赖
npm i jszip x2js jb2 opentype.js
//本程序
npm i easyofd
~~~

# 3 程序调整
## 3.1 删除不需要的组件

略

## 3.2 增加使用EASYOFD的VUE组件

### 3.2.1 定义需要渲染的div

~~~js
<template>
      <div id="1111111"> </div>
      
</template>
~~~
### 3.2.2 在控件加载时初始化组件

~~~js
onMounted(() => {
  let yourElement=document.getElementById("1111111");
  let ofd=new EasyOFD('myofdID', yourElement);
})
~~~
`EasyOFD`展示工具类，只需要两个参数就可以完成页面渲染
>  参数一：是html内渲染后的唯一ID
>  参数二：是1.2定义的渲染div
{.is-info}
### 3.2.3 完整代码
~~~js
 <script setup>
import EasyOFD from "easyofd";
import { onMounted } from 'vue'

onMounted(() => {
  let yourElement=document.getElementById("1111111");
  let ofd=new EasyOFD('myofdID', yourElement);
})

</script>

<template>
      <div id="1111111"> </div>
      
</template>

<style >
 .OfdButton{
	  padding: 10px 20px;
	  background-color: #007bff;
	  color: #fff;
	  border: none;
	  border-radius: 5px;
	  cursor: pointer;
	  margin-right: 10px;
	}
</style>
~~~

## 3.3 调整APP.VUE代码

~~~js
<script setup>
  
import UseOfd from './components/UseOfd.vue'

</script>

<template>
   

  <main>
    
    <UseOfd />
  </main>
</template>

<style scoped>
 
</style>
~~~

## 3.4 调整后的目录结构


## 3.5 执行后的效果
~~~js
npm run dev
~~~
> 效果
{.is-success}

 
 # 4 异步从网站获取文件
>  本节内容需要安装在服务器上，例如NGINX,TOMCAT等。本地调试环境无法正常运行。
>  错误内容如下：
Access to XMLHttpRequest at 'http://www.easyofd.cn/files/1.ofd' from origin 'http://localhost:5173' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.
{.is-warning}

 ## 4.1 axios 安装
 ~~~js
npm install axios
~~~
 
## 4.2 程序调整

~~~js
 axios.get('http://www.easyofd.cn/files/1.ofd', { responseType: 'blob' })
        .then(response => {
            const blob = new Blob([response.data], { type: 'application/octet-stream' });
            ofd.loadFromBlob(blob);
        })
        .catch(error => {
            console.error('获取文件失败:', error);
        });
~~~
 
 # 5 完成demo
 [网址](http://www.easyofd.cn/vue)
 
 