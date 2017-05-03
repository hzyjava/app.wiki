# javascript

base.js应用

/*url*/
var isEventment = true;
var TIMEOUT = 10000;
var SERVER_URL,IMG_URL;
var MBC_URL = '/api/mall/';
if(isEventment){
	SERVER_URL = 'https://591364612.cn'+MBC_URL;
}else{
	SERVER_URL = 'https://591364612.cn'+MBC_URL;
}
//待接单列表接口
var ORDERLIST_URL = 'YY_orderListWaitRecv';
//本地缓存KEY
var ORDERLIST_KEY = 'ORDERLIST_KEY';

var ObjFun = {
	setShareInfo:function(){
		wx.ready(function() {
			ObjFun.ShareInfo(shareTitle, shareContent, shareimageUrl, shareUrl);
		});
	},
	/*title:标题；content:内容；imgUrl:分享的图片；url:分享的路径*/
	 ShareInfo:function(title, content, imgurl, linkurl) {
		wx.onMenuShareTimeline({
		    title: title, // 分享标题
			link: linkurl, // 分享链接
			imgUrl: imgurl, // 分享图标
			success: function (data) { 
			    // 用户确认分享后执行的回调函数
			    console.log("success:"+JSON.stringify(data))
			    if(data.errMsg=='onMenuShareTimeline:ok'){
						mui.toast("分享成功!");
				}
			},
			cancel: function (data) { 
			 // 用户取消分享后执行的回调函数 
			 console.log("success:"+JSON.stringify(data))
			 mui.toast("分享失败!");
			}
		});
	},
	 removeLoCal:function(keyStr){
		if(localStorage.getItem(keyStr)) {
			localStorage.removeItem(keyStr);
		}
	},
	 SetLoCal:function(keyStr,data){
		//数组，对象，字符串
		localStorage.setItem(keyStr, JSON.stringify(data));
	},
	GetLoCal:function(keyStr){
		//数组，对象，字符串
		if (localStorage.getItem(keyStr)) {
			try {
				var objkey = JSON.parse(localStorage.getItem(keyStr));
				return objkey;
			} catch (oException) {
				console.log('获取缓存错误');
				return null;
			}
		} else {
			return null;
		}
	},
	 IsNull:function(obj){
		//typeof 返回的是字符串，有六种可能："number"、"string"、"boolean"、"object"、"function"、"undefined"
		if(typeof(obj)=="undefined"||obj==null||obj==''||obj=='null'){
		  return true;
		}
		return false;
	},
	 openWindow:function(openURL,openID,datas){
	//	localStorage.setItem(openID,JSON.stringify(datas))
		var duration = 300;
		var slidein = 'slide-in-right';
		var popin = 'pop-in';
		console.log('跳转:'+openURL);
		console.log('跳转参数:'+JSON.stringify(datas));
		mui.openWindow({
			url: openURL,
			id: openID,
			extras: datas,
			show: {
				autoShow: true,
				aniShow: slidein,
				duration: duration
			},
			createNew: false,
			waiting:{
				autoShow: false,
				duration: duration,
				title: '正在加载....'
			}
		});
	},
	/*切割图片 取第一个*/
	 splitString:function(str,Symbol) {
		if(str){
			if (str.indexOf(Symbol) > 0) {
				var strArray = new Array(); 
				strArray = str.split(Symbol); 
				for (i = 0; i < strArray.length; i++) {
					return strArray[0];
				}
			} 
			return str;
		}
		return null;
	},
	/*字符串中包含某个字符*/
	 isContainStr:function(str,Symbol) {
		if(str){
			if(str.indexOf(Symbol) != -1) {
				return true;
			}
			return false;
		}
		return false;
	},
	//手机号码检查
	 isPhone:function(phone) {
		if(typeof(phone)=="undefined"||phone==null||phone==''||phone=='null'){
			return false;
		}
		var re = /^13[0-9]{9}$|14[0-9]{9}|15[0-9]{9}$|17[0-9]{9}$|18[0-9]{9}$/;
		if (!(re.test(phone))) {
			return false;
		}
		return true;
	},
	//密码位数检查
	 checkPwd:function(val) {
		if(!(/^[\w.]{6,20}$/.test(val))) {
			return false;
		}
		return true;
	},
	/*文字表情*/
	 replace_em:function(str) {
		str = str.replace(/\</g, '&lt;');
		str = str.replace(/\>/g, '&gt;');
		str = str.replace(/\n/g, '<br/>');
		str = str.replace(/\[\/emoji_([0-9]*)\]/g, '<img src="../../face/$01.gif" border="0" style="width:26px;height:26px;"/>');
		return str;
	},
	/*最多能显示几个数字*/
	 SetMaxLength:function(obj,len){
		var objs;
		var objsmax;
		if(obj!=null){
			objs = obj.toString();
			if(objs.length>len){
				objsmax = objs.substr(0,len);
				return objsmax+'...'; 
			}
		}
		return obj;
	},
	//formatdate(item.CustomerDate, 'yyyy-MM-dd HH:mm')
	/*date日期转换成指定的格式*/
	formatdate:function(time, format) {
		var t = new Date(time);
		var tf = function(i) {
			return(i < 10 ? '0' : '') + i
		};
		return format.replace(/yyyy|MM|dd|HH|mm|ss/g, function(a) {
			switch(a) {
				case 'yyyy':
					return tf(t.getFullYear());
					break;
				case 'MM':
					return tf(t.getMonth() + 1);
					break;
				case 'mm':
					return tf(t.getMinutes());
					break;
				case 'dd':
					return tf(t.getDate());
					break;
				case 'HH':
					return tf(t.getHours());
					break;
				case 'ss':
					return tf(t.getSeconds());
					break;
			}
		});
	},
	/*价格保留两位小数*/
	NumberFixed:function(value,nuber) {
		/*可能需要转换成数字类型*/
		if(typeof(value)=="undefined"||value==null||value==''||value=='null'){
			return null;
		}
		return parseFloat(value).toFixed(nuber);
	},
	 getBase64Image:function(img) {
		console.log("转64")
		var canvas = document.createElement("canvas");
		var width = img.width;
		var height = img.height;
		var maxLength = 100;
		if(width > height) {
			if(width > maxLength) {
				height = Math.round(height *= maxLength / width);
				width = maxLength;
			}
		} else {
			if(height > maxLength) {
				width = Math.round(width *= maxLength / height);
				height = maxLength;
			}
		}
		canvas.width = width;
		canvas.height = height;
		var ctx = canvas.getContext("2d");
		ctx.drawImage(img, 0, 0, width, height);
		var dataURL = canvas.toDataURL("image/png", 0.8);
		return dataURL.replace("data:image/png;base64,", "");
	},
	uploadImage:function(filePath,filetype, successFunction) {
		// 设置新的图片路径
		//filetype :'jpg'
		var img = new Image();
		img.src = filePath;
		img.onload = function() {
			// 获取新图片的字符串数据
			var imgData = ObjFun.getBase64Image(img);
			var upimgloadurl = 'http://591364612.com/upload_ydm/mobileImageUpload.do';
			mui.ajax(upimgloadurl, {
				data: {
					data: imgData,
					filetype: filetype,
					userid: localStorage.getItem('USERID')
				},
				dataType: 'json',
				type: 'post',
				timeout: 10000,
				success: successFunction,
				error: function() {
					
				}
			});
		}
	}
}

//邮箱

//姓名

/*星期*/

/*日历*/

/*遮罩*/

/*弹窗*/

/*获取数据*/

/*无网络提示*/

/*无数据提示*/

/*日期处理*/

/*时间戳 转化 日期*/

/* 日期 转化 时间戳 */

/*页面跳转*/

/*分享*/

/*微信授权调用*/
/*
 * <script src="http://res.wx.qq.com/open/js/jweixin-1.0.0.js"></script>
 */
