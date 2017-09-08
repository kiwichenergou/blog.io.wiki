<title>计时器</title>
<script type="text/javascript">
function clock(){
var time = new Date();
document.getElementById("clock").value=time;
}
//每隔100毫秒调用clock函数，并将返回值赋给i
var i=setInterval("clock()",100);
</script>
<form>
<input type="text" id="clock" value="stop" onclick="clearInterval(i)"/>
</form>