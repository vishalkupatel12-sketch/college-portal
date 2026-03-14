<!DOCTYPE html>
<html>
<head>
<title>Jamuna Devi Inter College Portal</title>

<style>

body{
font-family:Arial;
margin:0;
background:#f2f2f2;
}

header{
background:#0b3d91;
color:white;
padding:20px;
text-align:center;
}

nav{
background:#e6e6e6;
padding:10px;
text-align:center;
}

nav a{
margin:10px;
font-weight:bold;
cursor:pointer;
}

.section{
display:none;
background:white;
margin:20px;
padding:20px;
}

</style>

<script>

function openPage(page){

let s=document.getElementsByClassName("section")

for(let i=0;i<s.length;i++){
s[i].style.display="none"
}

document.getElementById(page).style.display="block"

}

</script>

</head>

<body>

<header>

<h1>Jamuna Devi Inter College</h1>
<p>Saraibika Jaunpur Official Portal</p>

</header>

<nav>

<a onclick="openPage('home')">Home</a>
<a onclick="openPage('teachersignup')">Teacher Signup</a>
<a onclick="openPage('teacherlogin')">Teacher Login</a>
<a onclick="openPage('studentadmission')">Student Admission</a>
<a onclick="openPage('result')">Result</a>
<a onclick="openPage('admin')">Admin Panel</a>

</nav>

<div id="home" class="section" style="display:block">

<h2>Welcome to College Portal</h2>

<p>Select option from menu.</p>

</div>

<div id="teachersignup" class="section">

<h2>Teacher Signup</h2>

<input placeholder="Teacher Name"><br><br>
<input placeholder="Father Name"><br><br>
<input placeholder="Mobile"><br><br>
<input placeholder="Email"><br><br>
<input placeholder="Subject"><br><br>
<input placeholder="Qualification"><br><br>
<input placeholder="Address"><br><br>
<input placeholder="Create Password"><br><br>

<button>Submit</button>

</div>

<div id="teacherlogin" class="section">

<h2>Teacher Login</h2>

<input placeholder="Teacher ID"><br><br>
<input placeholder="Password"><br><br>

<button>Login</button>

<p>After login teacher can mark attendance.</p>

</div>

<div id="studentadmission" class="section">

<h2>Student Admission Form</h2>

<input placeholder="Student Name"><br><br>
<input placeholder="Father Name"><br><br>
<input placeholder="Class"><br><br>
<input placeholder="Mobile"><br><br>
<input placeholder="Address"><br><br>

<button>Submit</button>

</div>

<div id="result" class="section">

<h2>Check Result</h2>

<input placeholder="Enter Roll Number"><br><br>

<button>Search Result</button>

</div>

<div id="admin" class="section">

<h2>Admin Panel</h2>

<p>Admin: Arvind</p>

<p>Here admin will see attendance and manage data.</p>

</div>

</body>

</html>
