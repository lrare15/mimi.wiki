Welcome to the mimi wiki!
``` css
@charset "utf-8";
/* CSS Document */

#father
{
	width:800px;
	height:auto;
	margin:auto;
	}
#header
{
	width:800px;
	height:200px;
	background-color:red;
	}
#left
{
	width:200px;
	height:400px;
	background-color:green;
	float:left;
	}
	#main{
	width:400px;
	height:400px;
	background-color:blue;
	float:left;
	}
#right{
	width:200px;
	height:400px;
	background-color:yellow;
	float:left;
	}
#footer
{
	width:800px;
	height:100px;
	background-color:red;
	clear:left;
	}
body{
	text-align:center;
	display:flex;
	
	}
```
``` html
<!DOCTYPE HTML>
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
<title>无标题文档</title>
<link href="css/style.css" rel="stylesheet" type="text/css">
</head>

<body>
<div id="father">
<div id="header"></div>
<div id="left"></div>
<div id="main"></div>
<div id="right"></div>
<div id="footer"></div>
</div>
</body>
</html>
```