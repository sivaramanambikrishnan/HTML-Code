<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Insurance Management System</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:"Segoe UI",Tahoma,sans-serif;min-height:100vh;background:linear-gradient(135deg,#2563eb,#1e40af);display:flex;align-items:center;justify-content:center;}
.hidden{display:none}
button{cursor:pointer;border:none;border-radius:8px;padding:10px 14px;font-size:14px}
input,select{width:100%;padding:10px;border-radius:8px;border:1px solid #cbd5e1;font-size:14px}

/* LOGIN */
.login-card{width:380px;background:#fff;padding:30px;border-radius:16px;box-shadow:0 20px 40px rgba(0,0,0,.25)}
.login-card h2{text-align:center;margin-bottom:20px}
.login-card button{width:100%;background:#2563eb;color:white}

/* DASHBOARD */
.container{width:90%;background:#fff;padding:25px;border-radius:16px;box-shadow:0 20px 40px rgba(0,0,0,.15)}
h2{text-align:center;margin-bottom:20px}
.top-bar{display:flex;justify-content:space-between;align-items:center;margin-bottom:15px}
.search-box{width:280px}
.logout{background:#dc2626;color:white}

/* TABLE */
table{width:100%;border-collapse:collapse;margin-top:10px}
th{background:#2563eb;color:white;padding:10px}
td{padding:10px;border-bottom:1px solid #e5e7eb;text-align:center}
tr:hover{background:#f1f5f9}

/* ACTION MENU */
.action-menu{position:relative}
.action-btn{background:none;font-size:22px;font-weight:bold}
.menu{position:absolute;right:0;top:28px;background:#fff;border:1px solid #e5e7eb;border-radius:10px;box-shadow:0 10px 25px rgba(0,0,0,.15);display:none;z-index:10}
.menu div{padding:10px 16px;cursor:pointer}
.menu div:hover{background:#f1f5f9}

/* REGISTER / POLICY FORMS */
.form-card{width:420px;background:#fff;padding:25px;border-radius:16px;box-shadow:0 20px 40px rgba(0,0,0,.2)}
.form-card button{background:#2563eb;color:white;width:100%}
.back{background:#6b7280;margin-top:8px}
</style>
</head>
<body>

<!-- LOGIN -->
<div class="login-card" id="loginDiv">
<h2>Insurance Login</h2>
<select id="role">
  <option value="admin">Admin</option>
  <option value="underwriter">UnderWriter</option>
</select><br><br>
<input id="userId" placeholder="User ID"><br><br>
<input type="password" id="password" placeholder="Password"><br><br>
<button onclick="login()">Login</button>
</div>

<!-- ADMIN HOME -->
<div class="container hidden" id="adminHome">
<h2>Admin Dashboard</h2>
<div class="top-bar">
  <input class="search-box" id="searchInput" placeholder="Search UnderWriter ID" onkeyup="searchUW()">
  <button onclick="show('registerUW')">+ Register UnderWriter</button>
  <button class="logout" onclick="logout()">Logout</button>
</div>
<table>
<thead>
<tr><th>ID</th><th>Name</th><th>DOB</th><th>Joining Date</th><th>Actions</th></tr>
</thead>
<tbody id="uwTable"></tbody>
</table>
</div>

<!-- REGISTER UNDERWRITER -->
<div class="form-card hidden" id="registerUW">
<h2>Register UnderWriter</h2>
<input id="uwName" maxlength="50" placeholder="Name"><br><br>
<input type="date" id="dob"><br><br>
<input type="date" id="joinDate"><br><br>
<input id="uwPass" placeholder="Default Password"><br><br>
<button onclick="registerUW()">Register</button>
<button class="back" onclick="show('adminHome')">Back</button>
</div>

<!-- UNDERWRITER DASHBOARD -->
<div class="container hidden" id="uwHome">
<h2>UnderWriter Dashboard</h2>
<div id="uwAction"></div>
<div id="policySection"></div>
<button class="logout" onclick="logout()">Logout</button>
</div>

<!-- CREATE POLICY -->
<div class="form-card hidden" id="createPolicy">
<h2>Create Vehicle Insurance Policy</h2>
<input id="vehicleNo" maxlength="10" placeholder="Vehicle No"><br><br>
<select id="vehicleType">
  <option>2-wheeler</option>
  <option>4-wheeler</option>
</select><br><br>
<input id="custName" maxlength="50" placeholder="Customer Name"><br><br>
<input id="engineNo" placeholder="Engine No"><br><br>
<input id="chassisNo" placeholder="Chassis No"><br><br>
<input id="phoneNo" maxlength="10" placeholder="Phone No"><br><br>
<input id="premium" placeholder="Premium Amount"><br><br>
<select id="insType">
  <option>Full Insurance</option>
  <option>Third Party</option>
</select><br><br>
<input type="date" id="fromDate"><br><br>
<input type="date" id="toDate"><br><br>
<button onclick="createPolicy()">Create Policy</button>
<button class="back" onclick="show('uwHome')">Back</button>
</div>

<script>
// Admin
let adminUser="admin", adminPass="admin123";
let uwDB = JSON.parse(localStorage.getItem("uwDB")) || {};
let uwCounter = Number(localStorage.getItem("uwCounter")) || 1001;
let policyDB = JSON.parse(localStorage.getItem("policyDB")) || {};

// NAVIGATION
function show(id){
  document.querySelectorAll("body > div").forEach(d=>d.classList.add("hidden"));
  document.getElementById(id).classList.remove("hidden");
}

// LOGIN
function login(){
  let uid = userId.value.trim();
  let pw = password.value.trim();
  if(role.value==="admin" && uid===adminUser && pw===adminPass){
    show("adminHome"); loadTable();
  }
  else if(role.value==="underwriter" && uwDB[uid] && uwDB[uid].pass===pw){
    currentUW = uid;
    showUnderwriterHome();
  }
  else{ alert("Invalid Credentials"); }
}

// REGISTER
function registerUW(){
  let id="UW"+uwCounter++;
  uwDB[id] = {name:uwName.value,dob:dob.value,join:joinDate.value,pass:uwPass.value};
  localStorage.setItem("uwDB",JSON.stringify(uwDB));
  localStorage.setItem("uwCounter",uwCounter);
  alert("UnderWriter Created: "+id);
  show("adminHome"); loadTable();
}

// ADMIN TABLE
function loadTable(){
  let rows="";
  for(let id in uwDB){
    rows+=`<tr>
      <td>${id}</td>
      <td>${uwDB[id].name}</td>
      <td>${uwDB[id].dob}</td>
      <td>${uwDB[id].join}</td>
      <td>
        <div class="action-menu">
          <button class="action-btn" onclick="toggleMenu('${id}')">...</button>
          <div class="menu" id="menu-${id}">
            <div onclick="updatePass('${id}')">Update Password</div>
            <div onclick="deleteUW('${id}')">Delete</div>
          </div>
        </div>
      </td>
    </tr>`;
  }
  uwTable.innerHTML = rows || "<tr><td colspan='5'>No Records</td></tr>";
}

function searchUW(){
  let key=searchInput.value.toUpperCase();
  let rows="";
  for(let id in uwDB){
    if(id.includes(key)){
      rows+=`<tr>
        <td>${id}</td>
        <td>${uwDB[id].name}</td>
        <td>${uwDB[id].dob}</td>
        <td>${uwDB[id].join}</td>
        <td>
          <div class="action-menu">
            <button class="action-btn" onclick="toggleMenu('${id}')">...</button>
            <div class="menu" id="menu-${id}">
              <div onclick="updatePass('${id}')">Update Password</div>
              <div onclick="deleteUW('${id}')">Delete</div>
            </div>
          </div>
        </td>
      </tr>`;
    }
  }
  uwTable.innerHTML = rows || "<tr><td colspan='5'>No Match</td></tr>";
}

function toggleMenu(id){
  document.querySelectorAll(".menu").forEach(m=>m.style.display="none");
  document.getElementById("menu-"+id).style.display="block";
}

function updatePass(id){
  let np=prompt("Enter New Password");
  if(np){uwDB[id].pass=np;localStorage.setItem("uwDB",JSON.stringify(uwDB)); alert("Password Updated");}
}

function deleteUW(id){
  if(confirm("Delete "+id+" ?")){delete uwDB[id]; localStorage.setItem("uwDB",JSON.stringify(uwDB)); loadTable();}
}

// UNDERWRITER DASHBOARD
let currentUW = null;
function showUnderwriterHome(){
  show("uwHome");
  let actionDiv = document.getElementById("uwAction");
  let policyDiv = document.getElementById("policySection");
  actionDiv.innerHTML="";
  policyDiv.innerHTML="";

  let existingPolicy = policyDB[currentUW];
  if(!existingPolicy){
    let createBtn = document.createElement("button");
    createBtn.textContent = "+ Create Policy";
    createBtn.onclick = ()=>show("createPolicy");
    actionDiv.appendChild(createBtn);
  } else {
    policyDiv.innerHTML = `<h3>My Policy</h3>
      <table>
      <tr><th>Vehicle No</th><th>Type</th><th>Customer</th><th>Engine No</th><th>Chassis No</th><th>Phone</th><th>Premium</th><th>Insurance Type</th><th>From</th><th>To</th></tr>
      <tr>
      <td>${existingPolicy.vehicleNo}</td>
      <td>${existingPolicy.vehicleType}</td>
      <td>${existingPolicy.custName}</td>
      <td>${existingPolicy.engineNo}</td>
      <td>${existingPolicy.chassisNo}</td>
      <td>${existingPolicy.phoneNo}</td>
      <td>${existingPolicy.premium}</td>
      <td>${existingPolicy.insType}</td>
      <td>${existingPolicy.fromDate}</td>
      <td>${existingPolicy.toDate}</td>
      </tr>
      </table>`;
  }
}

// CREATE POLICY
function createPolicy(){
  let policy = {
    vehicleNo:vehicleNo.value, vehicleType:vehicleType.value, custName:custName.value,
    engineNo:engineNo.value, chassisNo:chassisNo.value, phoneNo:phoneNo.value,
    premium:premium.value, insType:insType.value, fromDate:fromDate.value, toDate:toDate.value
  };
  policyDB[currentUW] = policy;
  localStorage.setItem("policyDB",JSON.stringify(policyDB));
  alert("Policy Created Successfully");
  showUnderwriterHome();
  show("uwHome");
}

// LOGOUT
function logout(){userId.value="";password.value="";currentUW=null;show("loginDiv");}
</script>
</body>
</html>
