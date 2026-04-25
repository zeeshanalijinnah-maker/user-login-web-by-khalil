# user-login-web-by-khalil
A simple user login system with signup, login and data storage using HTML, CSS and JavaScript.
<!DOCTYPE html>
<html>
<head>
<title>Powerful System</title>
<style>
body {
    font-family: Arial;
    background: linear-gradient(135deg,#667eea,#764ba2);
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}
.box {
    background: rgba(255,255,255,0.15);
    backdrop-filter: blur(10px);
    padding:20px;
    border-radius:15px;
    width:320px;
    color:white;
}
input,button {
    width:100%;
    padding:10px;
    margin:5px 0;
    border:none;
}
button {
    background:#00c6ff;
    color:white;
    cursor:pointer;
}
.hidden{display:none;}
</style>
</head>

<body>

<div class="box">

<!-- Signup -->
<div id="signup">
<h3>Signup</h3>
<input id="name" placeholder="Name">
<input id="email" placeholder="Email">
<input id="password" type="password" placeholder="Password">
<button onclick="signup()">Signup</button>
<p onclick="showLogin()">Login</p>
</div>

<!-- Login -->
<div id="login" class="hidden">
<h3>Login</h3>
<input id="loginEmail" placeholder="Email">
<input id="loginPass" type="password" placeholder="Password">
<button onclick="login()">Login</button>
<p onclick="showSignup()">Signup</p>
</div>

<!-- User Dashboard -->
<div id="userDash" class="hidden">
<h3>User Dashboard</h3>
<p id="userInfo"></p>
<button onclick="logout()">Logout</button>
</div>

<!-- Admin Dashboard -->
<div id="adminDash" class="hidden">
<h3>Admin Panel</h3>
<div id="allUsers"></div>
<button onclick="logout()">Logout</button>
</div>

</div>

<script>

let adminEmail="admin@gmail.com";
let adminPass="12345";

function signup(){
let users=JSON.parse(localStorage.getItem("users"))||[];

let user={
name:document.getElementById("name").value,
email:document.getElementById("email").value,
pass:document.getElementById("password").value
};

users.push(user);
localStorage.setItem("users",JSON.stringify(users));
alert("Signup Done");
showLogin();
}

function login(){
let email=document.getElementById("loginEmail").value;
let pass=document.getElementById("loginPass").value;

if(email===adminEmail && pass===adminPass){
showAdmin();
return;
}

let users=JSON.parse(localStorage.getItem("users"))||[];
let found=users.find(u=>u.email===email && u.pass===pass);

if(found){
localStorage.setItem("session",email);
showUser(found);
}else{
alert("Wrong login");
}
}

function showUser(user){
hideAll();
document.getElementById("userDash").classList.remove("hidden");
document.getElementById("userInfo").innerText=
"Name: "+user.name+" | Email: "+user.email;
}

function showAdmin(){
hideAll();
document.getElementById("adminDash").classList.remove("hidden");

let users=JSON.parse(localStorage.getItem("users"))||[];
let html="";
users.forEach(u=>{
html+="<p>"+u.name+" - "+u.email+"</p>";
});
document.getElementById("allUsers").innerHTML=html;
}

function logout(){
localStorage.removeItem("session");
location.reload();
}

function hideAll(){
document.querySelectorAll(".box div").forEach(d=>d.classList.add("hidden"));
}

function showLogin(){
hideAll();
document.getElementById("login").classList.remove("hidden");
}

function showSignup(){
hideAll();
document.getElementById("signup").classList.remove("hidden");
}

</script>

</body>
</html>
