　　对于IOS开发，xib用来做界面设计，在ViewController做业务逻辑；对于Android开发，在xml里面做界面，业务逻辑通则在Activity或者Fragment里面；通过这些方式实现界面和业务进行分离。同样，BIN框架所采用的开发模式，也和IOS和Android开发类似。<br/>
　　在Hello World里面，我们写了一个简单的页面，一个页面通常由HTML+JS两个文件完成，.HTML负责界面的设计,.JS负责业务逻辑的开发。.HTML部分包括HMTL结构和CSS效果，.JS部分则是BIN提供的类View，View其实是Controller的角色，类似IOS里的ViewController，Android里的Activity或者Fragment。<br/>
　　在这个Demo，我们试着用BIN来做一个登陆界面。

# 创建文件
* 在web-app目录下创建login目录
* 在login目录创建index.html和index.js文件

# .HTML界面开发
登陆界面，通常需要用户名和密码的输入框，然后一个登陆按钮。我们把这一块称为input-block，所以用一个div来表示。然后用户名和密码是类似的输入项，所以这一块称为input-item-block。最后登陆按钮，我们简单处理一下。所以HTML代码如下：
``` html
<div id="loginView" class="bin-page">
	<style>
		#loginView .LoginView-input-block
		{
			margin-top: 40%;
			width:100%;
			box-sizing:border-box;
		}

		#loginView .LoginView-input-item-block
		{
			position: relative;
			width: 100%;
			height:2rem;
			font-size: 0rem;
			vertical-align: top;
		}

		#loginView .LoginView-input-icon
		{
			position: relative;
			display: inline-block;
			width: 0.8rem;
			height: 0.8rem;
			top:0.6rem;
			left:0.5rem;
			background-size : 100% 100%;
			background-repeat: no-repeat;
			background-color: #26B795;
			border-radius: 100%;
		}

		#loginView .LoginView-input-wrapper
		{
			position: absolute;
			display: inline-block;
			height:100%;
			left: 2rem;
			right: 0rem;
			top: 0rem;
			bottom: 0rem;
			font-size: 0.8rem;
			line-height: 1rem;
		}

		#loginView .LoginView-input
		{
			position: absolute;
			height:100%;
			width: 100%;
			padding: 0rem;
			border: none;
			font-size: inherit;
			line-height: inherit;
			background-color: transparent;
		}

		#loginView .LoginView-input-line
		{
			position: absolute;
			bottom: 0rem;
			height:1px;
			width: 100%;
			background-color: #B0AEAD;
			z-index: 1;
		}

		#loginView .LoginView-login-button
		{
			margin-top: 2rem;
			width:100%;
			height:2rem;
			font-size: 1rem;
			line-height: 2rem;
			text-align: center;
			background-color: #26B795;
			color: white;
		}
	</style>
	<div class="bin-page-content">
		<div class="LoginView-input-block">
			<div class="LoginView-input-item-block">
				<div class="LoginView-input-icon">
					用户名
				</div><!-- 
			 --><div class="LoginView-input-wrapper">
					<input id="username" class="LoginView-input" type="text" placeholder="请输入手机号">
					</input>
				</div>
				<div class="LoginView-input-line"></div>
			</div>
			<div class="LoginView-input-item-block">
				<div class="LoginView-input-icon">
					密码
				</div><!-- 
			 --><div class="LoginView-input-wrapper">
					<input id="password" class="LoginView-input" type="password" placeholder="请输入密码">
					</input>
				</div>
				<div class="LoginView-input-line"></div>
			</div>
		</div>
		<div id="login" class="LoginView-login-button">登陆
		</div>
    </div>
</div>
```
# .JS逻辑开发
在js这边，我们需要对用户名和密码做一个合法性判断
``` javascript
define(
	["bin/core/pageView"],
	function(Base, disUtil)
	{
		var Class = {};

		Class.events = 
		{
			"click #login" : "onLogin"
		}

		Class.posGenHTML = function()
		{
		}

		Class.asyncPosGenHTML = function()
		{
		}

		Class.onLogin = function()
		{
			var username = this.$("#username").val();
			var password = this.$("#password").val();

			if(!username)
			{
				bin.hudManager.showStatus("请输入手机号");
				return ;
			}

			if(username.length !== 11)
			{
				bin.hudManager.showStatus("请输入11位手机号");
				return ;	
			}

			if(!password)
			{
				bin.hudManager.showStatus("请输入密码");
				return ;
			}

			if(password.length < 6)
			{
				bin.hudManager.showStatus("请重新输入不少于6位的密码");
				return;
			}

			bin.hudManager.alertInfo("username ["+username+"]<br/>password ["+password+"]");
		}

		return Base.extend(Class);
	}
);
```

# 修改Application.run函数
``` javascript
Class.run = function()
{
	Base.prototype.run.call(this);

	console.log("Application.run");
	bin.hudManager.showStatus("Hello BIN Framework");

	bin.naviController.push("login/index");
}
```



