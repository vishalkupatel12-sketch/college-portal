<!DOCTYPE html>
<html>
<head>
<title>Jamuna Devi Inter College Result</title>

<style>

body{
font-family:Arial;
margin:0;
background:#f5f5f5;
}

.header{
background:#0b3d91;
color:white;
padding:15px;
text-align:center;
}

.header h1{
margin:0;
}

.nav{
background:#e6e6e6;
padding:10px;
text-align:center;
}

.nav a{
margin:10px;
text-decoration:none;
font-weight:bold;
color:#333;
}

.container{
width:90%;
margin:auto;
margin-top:30px;
background:white;
padding:30px;
border-radius:5px;
box-shadow:0 0 5px gray;
}

input{
padding:10px;
width:250px;
}

button{
padding:10px 20px;
background:#0b3d91;
color:white;
border:none;
}

.notice{
background:#fff3cd;
padding:10px;
margin-bottom:20px;
}

.footer{
margin-top:40px;
background:#0b3d91;
color:white;
text-align:center;
padding:10px;
}

</style>

</head>

<body>

<div class="header">
<h1>Jamuna Devi Inter College</h1>
<p>Saraibika Jaunpur</p>
</div>

<div class="nav">

<a href="#">Home</a>
<a href="#">Admission</a>
<a href="#">Teacher List</a>
<a href="#">Admit Card</a>
<a href="#">Result</a>
<a href="#">Fee</a>
<a href="#">Inquiry</a>

</div>

<div class="container">

<div class="notice">
<b>Latest Notice:</b> Annual examination result 2026 declared.
</div>

<h2>Check Examination Result</h2>

<p>Enter your Roll Number</p>

<input type="text" placeholder="Roll Number">

<button>Submit</button>

<br><br>

<h3>Other Links</h3>

<ul>
<!DOCTYPE html><html>
<head>
<title>Jamuna Devi Inter College - Teacher Attendance</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body{font-family:Arial;margin:0;background:#f2f2f2}
header{background:#0b3d91;color:white;padding:15px;text-align:center}
nav{background:#e6e6e6;padding:10px;text-align:center}
nav a{margin:10px;text-decoration:none;font-weight:bold;color:black}
.container{width:90%;margin:auto;margin-top:25px;background:white;padding:20px;border-radius:6px}
input{padding:10px;width:90%;max-width:300px}
button{padding:10px 18px;background:#0b3d91;color:white;border:none;margin-top:10px}
.footer{background:#0b3d91;color:white;text-align:center;padding:10px;margin-top:30px}
.success{color:green;font-weight:bold}
.error{color:red;font-weight:bold}
</style>
</head>
<body><header>
<h1>Jamuna Devi Inter College</h1>
<p>Saraibika Jaunpur</p>
</header><nav>
<a href="#">Home</a>
<a href="#">Admission</a>
<a href="#">Teacher Portal</a>
<a href="#">Result</a>
<a href="#">Admit Card</a>
<a href="#">Inquiry</a>
</nav><div class="container"><h2>Teacher Login</h2><input type="text" id="username" placeholder="Teacher ID"><br><br> <input type="password" id="password" placeholder="Password"><br>

<button onclick="login()">Login</button>

<p id="loginStatus"></p><div id="attendanceSection" style="display:none"><h3>Mark Attendance</h3><p>Click button after reaching college.</p><button onclick="markAttendance()">Mark Attendance</button>

<p id="attendanceStatus"></p></div></div><div class="footer">
© Jamuna Devi Inter College Portal
</div><script>

function login(){

var user=document.getElementById("username").value;
var pass=document.getElementById("password").value;

if(user=="teacher" && pass=="1234"){

document.getElementById("loginStatus").innerHTML="Login Successful";
document.getElementById("loginStatus").className="success";

document.getElementById("attendanceSection").style.display="block";

}else{

document.getElementById("loginStatus").innerHTML="Invalid ID or Password";
document.getElementById("loginStatus").className="error";

}

}

function markAttendance(){

if(navigator.geolocation){

navigator.geolocation.getCurrentPosition(function(position){

var lat=position.coords.latitude;
var lon=position.coords.longitude;

document.getElementById("attendanceStatus").innerHTML=
"Attendance Marked ✔ Location: "+lat+", "+lon;

document.getElementById("attendanceStatus").className="success";

});

}else{

document.getElementById("attendanceStatus").innerHTML="Location not supported";

}

}

</script></body>
</html>
<li>Download Admit Card</li>
<li>Student Admission Form</li>
<li>Teacher Login</li>
<li>Fee Payment</li>

</ul>

</div>

<div class="footer">

© Jamuna Devi Inter College | Official Website

</div>

</body>
</html>
