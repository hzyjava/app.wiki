# css
### 什么是浮动？
本来两个黑色对象盒子是在红色盒子内，因为对两个黑色盒子使用了float浮动，所以两个黑色盒子产生了浮动，导致红色盒子不能撑开，这样浮动就产生了。
### 会有什么效果？
浮动产生负作用：
1、背景不能显示
由于浮动产生，如果对父级设置了（CSS background背景）CSS背景颜色或CSS背景图片，而父级不能被撑开，所以导致CSS背景不能显示。

2、边框不能撑开
如上图中，如果父级设置了CSS边框属性（css border），由于子级里使用了float属性，产生浮动，父级不能被撑开，导致边框不能随内容而被撑开。

3、margin padding设置值不能正确显示
由于浮动导致父级子级之间设置了css padding、css margin属性的值不能正确表达。特别是上下边的padding和margin不能正确显示。

### CSS怎么清除浮动？
    .divcss5{ width:400px; border:1px solid #F00; background:#FF0} 
    .divcss5-left,.divcss5-right{ width:180px; height:100px; 
     border:1px solid #00F; background:#FFF} 
    .divcss5-left{ float:left} 
    .divcss5-right{ float:right} 

    <div class="divcss5"> 
        <div class="divcss5-left">left浮动</div> 
        <div class="divcss5-right">right浮动</div> 
    </div> 

解决：
1、对父级设置适合CSS高度
对父级设置适合高度样式清除浮动，这里对“.divcss5”设置一定高度即可，一般设置高度需要能确定内容高度才能设置。这里我们知道内容高度是100PX+上下边框为2px，这样具体父级高度为102px

2、clear:both清除浮动
为了统一样式，我们新建一个样式选择器CSS命名为“.clear”，并且对应选择器样式为“clear:both”，然后我们在父级“</div>”结束前加此div引入“class="clear"”样式。这样即可清除浮动。

3、父级div定义 overflow:hidden
对父级CSS选择器加overflow:hidden样式，可以清除父级内使用float产生浮动。优点是可以很少CSS代码即可解决浮动产生。

推荐第三点和第二点解决清除浮动方法

背景：
background-image:url('img_tree.png');/*图片平铺，占满*/
background-repeat:no-repeat;/*不重复*/
background-position:right top;/*背景图片位置靠 右 在上*/
简写：
background:#ffffff url('img_tree.png') no-repeat right top;

文本对齐方式：
text-align:right;/*靠右边*/
text-align:justify;/*每一行被展开为宽度相等，左，右外边距是对齐（如杂志和报纸）。*/
text-decoration:none;/*删除链接的下划线*/

h1 {text-decoration:overline;}/*上下划线显示*/
h2 {text-decoration:line-through;}/*中间下划线显示 如划线的价格*/
h3 {text-decoration:underline;}/*下下划线显示*/
/*转化为大写，小写，首字母大写*/
p.uppercase {text-transform:uppercase;}
p.lowercase {text-transform:lowercase;}
p.capitalize {text-transform:capitalize;}
/*文本缩进属性是用来指定文本的第一行的缩进*/
text-indent:50px;

字体像素
16px=1em
px/16=em

a:link {color:#000000;text-decoration:none;background-color:#B2FF99;}      /* 未访问链接*/
a:visited {color:#00FF00;text-decoration:none;background-color:#B2FF99;}  /* 已访问链接 */
a:hover {color:#FF00FF;text-decoration:none;background-color:#B2FF99;}  /* 鼠标移动到链接上 */
a:active {color:#0000FF;text-decoration:none;background-color:#B2FF99;}  /* 鼠标点击时 */

a:hover 必须在 a:link 和 a:visited 之后
a:active 必须跟在 a:hover后面

ul
{
	list-style-type:none;/*list-style-type:none - 移除列表前小标志*/
	padding:0px;
	margin:0px;
}
ul li
{
	background-image:url(sqpurple.gif);
	background-repeat:no-repeat;
	background-position:0px 5px; 
	padding-left:14px;
}


    ul:
        设置列表样式类型为没有删除列表项标记
        设置填充和边距0px（浏览器兼容性）
    ul中所有li:
        设置图像的URL，并设置它只显示一次（无重复）
        您需要的定位图像位置（左0px和上下5px）
        用padding-left属性把文本置于列表中


    margin:25px 50px 75px 100px;
        上边距为25px
        右边距为50px
        下边距为75px
        左边距为100px

    margin:25px 50px 75px;
        上边距为25px
        左右边距为50px
        下边距为75px

    margin:25px 50px;
        上下边距为25px
        左右边距为50px

    margin:25px;
        所有的4个边距都是25px


 padding:25px 50px 75px 100px;

    上填充为25px
    右填充为50px
    下填充为75px
    左填充为100px

  padding:25px 50px 75px;

    上填充为25px
    左右填充为50px
    下填充为75px

  padding:25px 50px;

    上下填充为25px
    左右填充为50px

  padding:25px;

    所有的填充都是25px


h1,h2,p
{
color:green;
}

隐藏元素 - display:none或visibility:hidden
visibility:hidden可以隐藏某个元素，但隐藏的元素仍需占用与未隐藏之前一样的空间

块元素是一个元素，占用了全部宽度，在前后都是换行符。

块元素的例子：

    <h1>
    <p>
    <div>

内联元素只需要必要的宽度，不强制换行。

内联元素的例子：

    <span>
    <a>

/*图片廊*/
div.img {
    margin: 5px;
    border: 1px solid #ccc;
    float: left;
    width: 48%;
}



div.img img {
    width: 100%;
    height: auto;
}

div.desc {
    padding: 15px;
    text-align: center;
}


<div class="responsive">
  <div class="img">
    <a target="_blank" href="http://static.runoob.com/images/demo/demo1.jpg">
      <img src="http://static.runoob.com/images/demo/demo1.jpg" alt="图片文本描述" width="300" height="200">
    </a>
    <div class="desc">这里添加图片文本描述</div>
  </div>
</div>
 
<div class="responsive">
  <div class="img">
    <a target="_blank" href="http://static.runoob.com/images/demo/demo2.jpg">
      <img src="http://static.runoob.com/images/demo/demo2.jpg" alt="图片文本描述" width="300" height="200">
    </a>
    <div class="desc">这里添加图片文本描述</div>
  </div>
</div>


CSS3中属性的透明度是 opacity  0到1 越来越不透明

背景剪裁
#example1 { 
    border: 10px dotted black; 
    padding: 35px; 
    background: yellow; 
    background-clip: content-box; 
}

以下 div 容器内的文本无法完全显示，可以看到它被裁剪了。

div 使用 "text-overflow:ellipsis":
This is some long text that will not fit in the box

div 使用 "text-overflow:clip":
This is some long text that 

阴影  左 上 模糊度  颜色
text-shadow: 15px 25px 15px #FF0000;

文本不会换行，文本会在在同一行上继续，直到遇到 <br> 标签为止。//white-space: nowrap;

        white-space:nowrap; 
	width:100%; 
	overflow:hidden; 

或者换行
        width:100%; 
	border:1px solid #000000;
	word-break:break-all;

自定义喜欢的字体
@font-face
{
	font-family: myFirstFont;
	src: url('Sansation_Light.ttf')
               ,url(sansation_light.woff)
		,url('Sansation_Light.eot'); /* IE9 */
}

div
{
	font-family:myFirstFont;
}
















base.css应用

/*
 *描述： 公用css
*/
* {
	margin: 0;
	padding: 0;
}
body {
	font-family: 'Microsoft Yahei';
	color: #333333;
	font-size: 15px;
	background-color: #f7f7f7;
}
header a{ 
	color: #333333;
}
button, input[type=button]{
	border-radius: 0;
	border:none;
}
ul{
	list-style: none;
}
li{
	list-style-type: none;
}


input[type=color],
input[type=date],
input[type=datetime-local],
input[type=datetime],
input[type=email],
input[type=month],
input[type=number],
input[type=password],
input[type=search],
input[type=tel],
input[type=text],
input[type=time],
input[type=url],
input[type=week],
select,
textarea {
	margin-bottom: 0;
	font-size: 14px;
	font-family: "microsoft yahei";
}

li {
	list-style: none;
}

a {
	color: #333;
	text-decoration: none;
	font-size: 14px;
}

a:focus,
a:visited {
	text-underline: none;
	color: #333;
}
h1{
	font-size: 16px;
	color: #333333;
	font-weight: normal;
}
h2{
	font-size: 15px;
	color: #333333;
	font-weight: normal;
}
p {
	font-size: 15px;
	color: #333333;
}

div,
li,
a {
	box-sizing: border-box;
}


/*文字下划线*/
.linethrough{
	text-decoration: line-through;
}
/*阴影*/
.boxshadow{
	box-shadow: 1px 2px 10px #ccc
}


/*对齐*/

.textalign_c {
	text-align: center;
}

.textalign_l {
	text-align: left;
}

.textalign_r {
	text-align: right;
}

/*去浮动*/
/*父级div定义*/
.overflow_h{
	overflow: hidden;
}
.clear_b{
	clear:both;
}
.divh5,
.divh10,
.divh15,
.divh20,
.divh25,
.divh30,
.divh35,
.divh40 {
	width: 100%;
	overflow: hidden;/*去除浮动*/
}
/*对父级设置适合CSS高度也能清除浮动*/

/*字体颜色*/


/*标题，重要文字*/
.color_words_title{
	color:#CC9E68;
}
/*时间，文章内容文字信息*/
.color_words_title2 {
	color: #FF544B;
}
/*二级文字*/
.color_words_title3 {
	color: #FF544B;
}
/*失效文字*/
.color_words_title4 {
	color: #FF544B;
}
.color_words_title5 {
	color: #FF544B;
}
.color_price{
	color: #FF544B;
}


/*背景色*/
/*主背景色*/
.background_body{
	background: #CC9E68;
}
/*标题*/
.background_head{
	background: #CC9E68;
}

/*透明度 遮罩*/
.background_rgba{
	background: rgba(0,0,0,0.5);
}




/*字体*/

/*加粗*/
.fontwegit_b {
	font-weight: bold;
}
/*标准*/
.fontwegit_n {
	font-weight: normal;
}
.fontwegit_400 {
	/*400 等同于 normal，而 700 等同于 bold。*/
	font-weight: 400;
}

/*更粗*/
.fontwegit_n {
	font-weight: bolder;
}
/*更细*/
.fontwegit_n {
	font-weight: lighter;
}

/*字体样式*/

/*标准*/
.fontstyle_n {
	font-style:normal;
}

/*斜体*/
.fontstyle_i {
	font-style: italic;
}


/*字体大小*/

.fontsize_8 {
	font-size: 8px;
}
.fontsize_10 {
	font-size: 10px;
}
.fontsize_11 {
	font-size: 11px;
}
.fontsize_12 {
	font-size: 12px;
}
.fontsize_13 {
	font-size: 13px;
}
.fontsize_14 {
	font-size: 14px;
}
.fontsize_15 {
	font-size: 15px;
}
.fontsize_16 {
	font-size: 16px;
}
.fontsize_17 {
	font-size: 17px;
}
.fontsize_18 {
	font-size: 18px;
}
.fontsize_19 {
	font-size: 19px;
}
.fontsize_20 {
	font-size: 20px;
}
.fontsize_25 {
	font-size: 25px;
}
.fontsize_30 {
	font-size: 30px;
}


/*高度*/

.height1 {
	height: 1px;
}
.height5 {
	height: 5px;
}

.height8 {
	height: 8px;
}

.height10 {
	height: 10px;
}

.height15 {
	height: 15px;
}

.height20 {
	height: 20px;
}

.height25 {
	height: 25px;
}

.height30 {
	height: 30px;
}

.height40 {
	height: 40px;
}

.height44{
	height: 44px;
}

.height50 {
	height: 50px;
}

.height60 {
	height: 60px;
}


/*行高*/

.lineheight1 {
	line-height: 1px;
}

.lineheight10 {
	line-height: 10px;
}

.lineheight15 {
	line-height: 15px;
}

.lineheight18 {
	line-height: 18px;
}

.lineheight20 {
	line-height: 20px;
}

.lineheight25 {
	line-height: 25px;
}

.lineheight30 {
	line-height: 30px;
}

.lineheight35 {
	line-height: 35px;
}

.lineheight40 {
	line-height: 40px;
}

.lineheight44 {
	line-height: 44px;
}
.lineheight45{
	line-height: 45px;
}
.lineheight50{
	line-height: 50px;
}
/*绝对定位*/
.top0{top: 0px;}
.top5{top: 5px;}
.top10{top: 10px;}
.top15{top: 15px;}
.top20{top: 20px;}

.right0{right: 0px;}
.right5{right: 5px;}
.right10{right: 10px;}
.right15{right: 15px;}
.right20{right: 20px;}

.bottom0{bottom: 0px;}
.bottom5{bottom: 5px;}
.bottom10{bottom: 10px;}
.bottom15{bottom: 15px;}
.bottom20{bottom: 20px;}

.left0{left: 0px;}
.left5{left: 5px;}
.left10{left: 10px;}
.left15{left: 15px;}
.left20{left: 20px;}



/*外边距*/
.margin0{margin: 0;}
.margin5{margin: 5;}
.margin10{margin: 10;}
.margin15{margin: 15;}
.margin20{margin: 20;}

.margin_t0{margin-top: 0px;}
.margin_t5{margin-top: 5px;}
.margin_t10{margin-top: 10px;}
.margin_t15{margin-top: 15px;}
.margin_t20{margin-top: 20px;}

.margin_r0{margin-right: 0px;}
.margin_r5{margin-right: 5px;}
.margin_r10{margin-right: 10px;}
.margin_r15{margin-right: 15px;}
.margin_r20{margin-right: 20px;}

.margin_b0{margin-bottom: 0px;}
.margin_b5{margin-bottom: 5px;}
.margin_b10{margin-bottom: 10px;}
.margin_b15{margin-bottom: 15px;}
.margin_b20{margin-bottom: 20px;}

.margin_l0{margin-left: 0px;}
.margin_l5{margin-left: 5px;}
.margin_l10{margin-left: 10px;}
.margin_l15{margin-left: 15px;}
.margin_l20{margin-left: 20px;}

/*内边距*/
.padding0{padding: 0;}
.padding5{padding: 5px;}
.padding10{padding: 10px;}
.padding15{padding: 15px;}
.padding20{padding: 20px;}

.paddingtl{10px 15px}

.padding_t0{padding-top:0px ;}
.padding_t5{padding-top:5px ;}
.padding_t10{padding-top:10px ;}
.padding_t15{padding-top:15px ;}
.padding_t20{padding-top:20px ;}

.padding_r0{padding-right:0px ;}
.padding_r5{padding-right:5px ;}
.padding_r10{padding-right:10px ;}
.padding_r15{padding-right:15px ;}
.padding_r20{padding-right:20px ;}

.padding_b0{padding-bottom:0px ;}
.padding_b5{padding-bottom:5px ;}
.padding_b10{padding-bottom:10px ;}
.padding_b15{padding-bottom:15px ;}
.padding_b20{padding-bottom:20px ;}

.padding_l0{padding-left:0px ;}
.padding_l5{padding-left:5px ;}
.padding_l10{padding-left:10px ;}
.padding_l15{padding-left:15px ;}
.padding_l20{padding-left:20px ;}


/*定位*/
.position_f {
	position: fixed;
}
.position_r {
	position: relative;
}
.position_a{
	position: absolute;
}

/*按钮*/
.btn_main{
	width: 100%;
	font-size: 16px;
	color: white;
	background-color: #01C853;
	border: none;
	border-radius: 5px;
}

/*带边框的圆型图片*/

.img_thumbnail {
	display: inline-block;
	line-height: 1.42857143;
	background-color: #fff;
	border: 1px solid #ddd;
	border-radius: 30px;
}




/*遮罩层*/
.mask {
	position: fixed;
	left: 0;
	top: 0;
	background: rgba(0, 0, 0, 0.4);
	width: 100%;
	height: 100%;
	z-index: 999999;
	overflow: hidden;
    display: none;
}


/*圆角*/
.border_r0{
	border-radius: 0px;
	-webkit-border-radius: 0px;
}

/*动画*/

.bounceIn {
	-webkit-animation-name: bounceIn;
	animation-name: bounceIn;
}
.bounceOut {
	-webkit-animation-name: bounceOut;
	animation-name: bounceOut;
}
.animated {
	-webkit-animation-duration: 0.2s;
	animation-duration: 0.2s;
	-webkit-animation-fill-mode: both;
	animation-fill-mode: both
}

@-webkit-keyframes bounceIn {
	0% {
		opacity: 0;
		-webkit-transform: scale(.3);
		transform: scale(.3)
	}
	50% {
		opacity: 0;
		-webkit-transform: scale(.5);
		transform: scale(.5)
	}
	100% {
		opacity: 1;
		-webkit-transform: scale(1);
		transform: scale(1)
	}
}

@-webkit-keyframes bounceOut {
	0% {
		opacity: 1;
		-webkit-transform: scale(1);
		transform: scale(1)
	}
	50% {
		opacity: 0;
		-webkit-transform: scale(.5);
		transform: scale(.5)
	}
	100% {
		opacity: 0;
		-webkit-transform: scale(.3);
		transform: scale(.3)
	}
}

/*弹窗样式2*/
.scaleshow {
	visibility: visible;
}

.scale-effect {
	-webkit-transform: scale(0.7);
	-moz-transform: scale(0.7);
	-ms-transform: scale(0.7);
	transform: scale(0.7);
	opacity: 0;
	-webkit-transition: all 0.3s;
	-moz-transition: all 0.3s;
	transition: all 0.3s;
}

.scaleshow.scale-effect {
	-webkit-transform: scale(1);
	-moz-transform: scale(1);
	-ms-transform: scale(1);
	transform: scale(1);
	opacity: 1;
}
/*星级样式*/ 
.star-body {clear: both;position: relative;float: left;}
.star-contain {height: 20px;}
.star-contain label {font-size: 11px;float: left;margin-left: 10px;color: #333;}
.star-contain .icon-star {height: 10px;width: 10px;margin: 5px 1px;float: left;background: url(../images/star-empty@2x.png);background-position: center;background-size: contain;background-repeat: no-repeat;}
.star-contain .icon-star-red {height: 10px;width: 10px;margin: 5px 1px;float: left;background: url(../images/star-full@2x.png);background-position: center;background-size: contain;background-repeat: no-repeat;}
.star-contain .icon-star-half {height: 10px;width: 10px;margin: 5px 1px;float: left;background: url(../images/star-half@2x.png);background-position: center;background-size: contain;background-repeat: no-repeat;}

 

.line1{
	border-bottom: 0.5px solid #DBDBDB; 
	margin: 0;
	z-index: 9999999999;
	padding: 0;
	line-height: 0.5px;
	height: 0.5px; 
}

.zindex_m{
	z-index: 999999999;
}
.zindex_0{
	z-index: 999999999;
}
.zindex_1{
	z-index: 999999999;
}


常见列表样式：
左图右文
左边两行右边一行
上图下文
要求文字超过一行省略号显示。
图片自适应按照对应的图片比列。

