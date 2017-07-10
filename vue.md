# vue
vue:
	读音:	v-u-e
	view

	vue到底是什么?
		一个mvvm框架(库)、和angular类似
		比较容易上手、小巧
	mvc:
		mvp
		mvvm
		mv*
		mvx
	官网:http://cn.vuejs.org/
	手册： http://cn.vuejs.org/api/

vue和angular区别?
	vue——简单、易学
		指令以 v-xxx
		一片html代码配合上json，在new出来vue实例
		个人维护项目

		适合: 移动端项目,小巧

		vue的发展势头很猛，github上start数量已经超越angular
	angular——上手难
		指令以 ng-xxx
		所有属性和方法都挂到$scope身上
		angular由google维护

		合适: pc端项目

	共同点: 不兼容低版本IE
-------------------------------------------
vue基本雏形:
	angular展示一条基本数据:
		var vm=angular.module('vm',[]);

		vm.controller('xxx',function($scope){	//C
			$scope.msg='welcome'
		})

		html:
		div ng-controller="xxx"
			{{msg}}
			-----------------------------------------------------
	vue:
		html:
			<div id="box">
				{{msg}}
			</div>

			var c=new Vue({
				el:'#box',	//选择器  class tagName
				data:{
				    msg:'welcome vue'
				}
			});
常用指令:
	angular:
		 ng-model   ng-controller
		 ng-repeat
		 ng-click
		 ng-show

		$scope.show=function(){}
	指令: 扩展html标签功能,属性

	v-model	一般表单元素(input)	双向数据绑定

	循环:
		v-for="name in arr"
			{{$index}}

		v-for="name in json"
			{{$index}}	{{$key}}
	-----------------------------------------------------
		v-for="(k,v) in json"
	事件:
		v-on:click="函数"

		v-on:click/mouseout/mouseover/dblclick/mousedown.....

		new Vue({
			el:'#box',
			data:{ //数据
			    arr:['vmle','banana','orange','pear'],
			    json:{a:'vmle',b:'banana',c:'orange'}
			},
			methods:{
			    show:function(){	//方法
			        alert(1);
			    }
			}
		});
	显示隐藏:
		v-show=“true/false”
bootstrap+vue简易留言板(todolist):

	bootstrap: css框架	跟jqueryMobile一样
		只需要给标签 赋予class，角色
		依赖jquery

	确认删除？和确认删除全部么?
-----------------------------------------
事件:
	v-on:click/mouseover......

	简写的:
	@click=""		推荐

	事件对象:
		@click="show($event)"
	事件冒泡:
		阻止冒泡:
			a). ev.cancelBubble=true;
			b). @click.stop	推荐
	默认行为(默认事件):
		阻止默认行为:
			a). ev.preventDefault();
			b). @contextmenu.prevent	推荐
	键盘:
		@keydown	$event	ev.keyCode
		@keyup

		常用键:
			回车
				a). @keyup.13
				b). @keyup.enter
			上、下、左、右
				@keyup/keydown.left
				@keyup/keydown.right
				@keyup/keydown.up
				@keyup/keydown.down
			.....
-----------------------------------------
属性:
	v-bind:src=""
		width/height/title....

	简写:
	:src=""	推荐

	<img src="{{url}}" alt="">	效果能出来，但是会报一个404错误
	<img v-bind:src="url" alt="">	效果可以出来，不会发404请求
-----------------------------------------
class和style:
	:class=""	v-bind:class=""
	:style=""	v-bind:style=""

	:class="[red]"	red是数据
	:class="[red,b,c,d]"

	:class="{red:a, blue:false}"

	:class="json"

		data:{
			json:{red:a, blue:false}
		}
	--------------------------
	style:
	:style="[c]"
	:style="[c,d]"
		注意:  复合样式，采用驼峰命名法
	:style="json"
-----------------------------------------
模板:
	{{msg}}		数据更新模板变化
	{{*msg}}	数据只绑定一次

	{{{msg}}}	HTML转意输出
-----------------------------------------
过滤器:-> 过滤模板数据
	系统提供一些过滤器:

	{{msg| filterA}}
	{{msg| filterA | filterB}}

	uppercase	eg:	{{'welcome'| uppercase}}
	lowercase
	capitalize

	currency	钱

	{{msg| filterA 参数}}

	....
-----------------------------------------
交互:
	$http	（ajax）

	如果vue想做交互

	引入: vue-resouce

	get:
		获取一个普通文本数据:
		this.$http.get('aa.txt').then(function(res){
		    alert(res.data);
		},function(res){
		    alert(res.status);
		});
		给服务发送数据:√
		this.$http.get('get.php',{
		    a:1,
		    b:2
		}).then(function(res){
		    alert(res.data);
		},function(res){
		    alert(res.status);
		});
	post:
		this.$http.post('post.php',{
		    a:1,
		    b:20
		},{
		    emulateJSON:true
		}).then(function(res){
		    alert(res.data);
		},function(res){
		    alert(res.status);
		});
	jsonp:
		https://sug.so.360.cn/suggest?callback=suggest_so&word=a

		https://sp0.baidu.com/5a1Fazu8AA54nxGko9WTAnF6hhy/su?wd=a&cb=jshow

		this.$http.jsonp('https://sp0.baidu.com/5a1Fazu8AA54nxGko9WTAnF6hhy/su',{
		    wd:'a'
		},{
		    jsonp:'cb'	//callback名字，默认名字就是"callback"
		}).then(function(res){
		    alert(res.data.s);
		},function(res){
		    alert(res.status);
		});

https://www.baidu.com/s?wd=s

	作业:
		1. 简易留言-> 确认删除? 确认删除全部
		2. 用vue get 写个例子	weibo



	//vue

	-------------------文本插值
	模板语法来声明式的将数据渲染进 DOM
	DOM:
	<div id="vm">
  {{ message }}
   //Mustache” 语法 双大括号
   // v-once 指令 ：执行一次性地插值
   //输出真正的 HTML: v-html="rawHtml"
   //模版的data属性 rawHtml:'<p>内容将会被替换成为属性值 rawHtml</p>'
</div>

模板语法:
//Vue 实例
//传入的对象可以是：数据、模板、挂载元素、方法、生命周期钩子
var vm = new Vue(object)  //ViewModel 的简称 这个变量名表示 Vue 实例


var vm = new Vue({
el:'#vm'     //class id elename
,data{
	mode-name:'hello vue'
}
})
--------------------------------

//html属性
Mustache 不能在 HTML 属性中使用 应使用 v-bind 指令
v-bind:id="dynamicId"
v-bind:disabled="isButtonDisabled"

使用 JavaScript 表达式
绑定都只能包含单个表达式
{{ number + 1 }}
{{ ok ? 'YES' : 'NO' }}
{{ message.split('').reverse().join('') }}
模板表达式都被放在沙盒中，只能访问全局变量的一个白名单，如 Math 和 Date 。你不应该在模板表达式中试图访问用户定义的全局变量。
指令：v-on  v-bind
参数:在指令后以冒号指明 v-bind:href v-on:click //监听的事件名
修饰符：v-on:submit.prevent  //. 指明的特殊后缀
过滤器：过滤器应该被添加在 JavaScript 表达式的尾部，由“管道”符指示：
				<!-- in mustaches -->
				{{ message | capitalize }}
				<!-- in v-bind -->
				<div v-bind:id="rawId | formatId"></div>
				//可以串联
				{{ message | filterA | filterB }}
				//过滤器函数
				new Vue({
				  // ...
				  filters: {
				    capitalize: function (value) {
				      if (!value) return ''
				      value = value.toString()
				      return value.charAt(0).toUpperCase() + value.slice(1)
				    }
				  }
				})
				
				{{ message | filterA('arg1', arg2) }}
				//表达式message的值作为第一个参数 ，字符串 'arg1' 将传给过滤器作为第二个参数， arg2 表达式的值将被求值然后传给过滤器作为第三个参数。

缩写：
v-bind 缩写 ：
v-on 缩写：@


--------------------------计算属性
DOM:
<div id="example">
  <p>Original message: "{{ message }}"</p>
  <p>Computed reversed message: "{{ reversedMessage }}"</p>
</div>
模版语法：
var vm = new Vue({
  el: '#example',
  data: {
    message: 'Hello'
  },
  computed: {
    // a computed getter
    //计算属性 reversedMessage
    reversedMessage: function () {
      // `this` points to the vm instance
      return this.message.split('').reverse().join('')
    }
  }
})
				
console.log(vm.reversedMessage) // -> 'olleH'
vm.message = 'Goodbye'
console.log(vm.reversedMessage) // -> 'eybdooG'

//计算属性 对比 Methods
我们为什么需要缓存？假设我们有一个性能开销比较大的的计算属性 A ，它需要遍历一个极大的数组和做大量的计算。然后我们可能有其他的计算属性依赖于 A 。如果没有缓存，我们将不可避免的多次执行 A 的 getter！如果你不希望有缓存，请用 method 替代。
message改变，才会执行计算属性

Computed 属性 对比 Watched 属性
	当你有一些数据需要随着其它数据变动而变动时.通常更好的想法是使用 computed 属性.
	
计算 setter
计算属性默认只有 getter 
不过在需要时你也可以提供一个 setter 
DOM:
<div id="demo">{{ fullName }}</div>
 
模版语法：

data: {
  firstName: 'Foo',
  lastName: 'Bar'
},
computed: {
  fullName: {
    // getter
    get: function () {
      return this.firstName + ' ' + this.lastName
    },
    // setter
    set: function (newValue) {
      var names = newValue.split(' ')
      this.firstName = names[0]
      this.lastName = names[names.length - 1]
    }
  }
}

观察  watch
当你想要在数据变化响应时，执行异步操作或开销较大的操作
DOM：
 <input v-model="question">
  <p>{{ answer }}</p>
  
模版语法：
  data: {
    question: '',
    answer: 'I cannot give you an answer until you ask a question!'
  },
  watch: {
    // 如果 question 发生改变，这个函数就会运行
    question: function (newQuestion) {
      this.answer = 'Waiting for you to stop typing...'
      this.getAnswer()
    }
  },
    methods: {
    getAnswer:function (){
    
    }
  }
-----------------------------------Class 与 Style 绑定
 v-bind:class 指令可以与普通的 class 属性共存。
绑定 HTML Class:
对象:  

v-bind:class="{ active: isActive }"

data: {
  isActive: true,
  hasError: false
}

-----------------------------------Vue的属性与方法
每个 Vue 实例都会代理其 data 对象里所有的属性：
var data = { key: 1 }//代理的
var vm = new Vue({
  data: data
})

vm.key === data.key // -> true
//如果在实例创建之后添加新的属性到实例上，它不会触发视图更新
属性1
vm.$data === data // -> true
属性2
vm.$el === document.getElementById('example') // -> true
属性3
// $watch 是一个实例方法
vm.$watch('key', function (newVal, oldVal) {
  // 这个回调将在 `vm.key`  改变后调用

})

-----------------------------vue实例生命周期
实例化过程中会调用一些 生命周期钩子
created 这个钩子：
var vm = new Vue({
  data: {
    a: 1
  },
  created: function () {
    // `this` 指向 vm 实例
    //这个钩子在实例被创建之后被调用
    console.log('a is: ' + this.a)
  }
})

// mounted、updated、destroyed。钩子的 this 指向调用它的 Vue 实例
--------------------------------------vue生命周期
new Vue()  --->created之前需要 配置数据观测，编译模版，挂载实例到 DOM，在数据变化时更新 DOM


	------------------------------------------
		绑定 DOM 元素属性:
		例如鼠标悬停：v-bind:title
		DOM:
		  <span v-bind:title="message">
    鼠标悬停几秒钟查看此处动态绑定的提示信息！
  </span>

  模版语法：
  message: '页面加载于 ' + new Date()

	--------------------条件
		DOM:
	 <p v-if="seen">现在你看到我了</p>

	 模版语法：
	  seen: true

	  非模版设置：
	  vm.seen = false

	--------------------循环
		DOM:
		  <ol>
    <li v-for="todo in todos">
      {{ todo.text }}
    </li>
  </ol>

	模版语法：
	    todos: [
      { text: '学习 JavaScript' },
      { text: '学习 Vue' },
      { text: '整个牛项目' }
    ]
	非模版控制：
	vm.todos.push({ text: '新项目' })

	------------------------处理用户输入
	v-on 指令绑定一个事件监听器
	通过它调用我们 Vue 实例中定义的方法
	DOM：
	  <p>{{ message }}</p>
  <button v-on:click="onMessage">逆转消息</button>

  模版语法：
    data: {
    message: 'Hello Vue.js!'
 	 },
 	 //方法
 	 methods: {
 	 //自定义
    reverseMessage: function () {
    //渲染dom
    //字符串处理
    //DOM 操作都由 Vue 来处理
      this.message = this.message.split('').reverse().join('')
    }
  }
  ----------------------------表单输入和应用状态之间的双向绑定
  v-model指令
    <p>{{ message }}</p>
  <input v-model="message">

  模版语法：
   message: 'Hello Vue!'
   //你在input中输入什么文本值也会变化，双向绑定

   --------------------------Vue 中注册组件  Vue 组件非常类似于自定义元素

   DOM:
   <ol>
  <todo-item v-for="item in groceryList" v-bind:todo="item"  v-bind:key="item.id" ></todo-item>
	</ol>

	模版语法：
	  data: {
    groceryList: [
      { id: 0, text: '蔬菜' },
      { id: 1, text: '奶酪' },
      { id: 2, text: '随便其他什么人吃的东西' }
    ]
  }

   构建另一个组件模板:
   // 定义名为 todo-item 的新组件
	Vue.component('todo-item', {
  props: ['todo'],//自定义属性 对应v-bind:todo
  template: '<li>{{ todo.text }}</li>'
})


---------------------------扩展 Vue 构造器
//预定义选项 创建 可复用的组件构造器
var MyComponent = Vue.extend({
  // 扩展选项
})
// 所有的 `MyComponent` 实例都将以预定义的扩展选项被创建
var myComponentInstance = new MyComponent()

------------------------------
































