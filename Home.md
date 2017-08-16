````
<!doctype html>
<html>
	<head>
		<meta charset="utf-8">
		<title>拖拽练习</title>
		<style type="text/css">
		div{width: 400px;height: 280px;background: blue;position: absolute;}
		div p{width: 100%;height: 40px;cursor:pointer;}
		</style>
	</head>
	<body>
		<div id="box"><p id="top"></p></div>
		<script>
		window.onload = function(){
			var box = document.getElementById('box'),
			 	top = document.getElementById('top'),
			 	bw = box.clientWidth,
			 	bh = box.clientHeight;
			 
			top.onmousedown = function(e){
				var e = e || window.e,
					pl = e.clientX - box.offsetLeft,    //鼠标指针到盒子左上角的横向距离
					pt = e.clientY - box.offsetTop,     //鼠标指针到盒子左上角的纵向距离
					dw = document.body.clientWidth,   	//浏览器的宽度
					dh = window.innerHeight;  			//浏览器的高度
			 	window.onmousemove = function(event){
			 		var event = event || window.event;
			 			l = event.clientX-pl,
						t = event.clientY-pt;
			 		if(l >= 0 && l <= dw-bw)
			 		{
			 			box.style.left = l+"px";
			 		}
			 		else if(!l){
			 			box.style.left = 0
			 		}
			 		else if(event.clientX-pl == dw-bw)
			 		{
			 			box.style.left = dw-bw+"px";
			 		}
			 		if(event.clientY-pt >= 0 && event.clientY-pt <= dh-bh)
			 			box.style.top = event.clientY-pt+"px";
			 		else
			 			box.style.top = 0;
			 	}
			}
			top.onmouseup = function(){
				window.onmousemove = null;
			}
		}
		</script>
	</body>
</html>
````