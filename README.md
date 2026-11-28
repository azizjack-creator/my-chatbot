<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Free Chatbot Login</title>
<style>
body {
font-family: Arial, sans-serif;
display: flex;
justify-content: center;
align-items: center;
height: 100vh;
background-color: #f5f5f5;
margin: 0;
}
.container {
background: white;
padding: 20px;
border-radius: 10px;
box-shadow: 0 0 10px rgba(0,0,0,0.1);
width: 350px;
text-align: center;
}
h2 {
color: #333;
}
input {
width: 90%;
padding: 10px;
margin: 10px 0;
border: 1px solid #ddd;
border-radius: 5px;
}
button {
width: 95%;
padding: 10px;
background-color: #007BFF;
color: white;
border: none;
border-radius: 5px;
cursor: pointer;
margin-bottom: 10px;
}
button:hover {
background-color: #0056b3;
}
.toggle {
color: #007BFF;
cursor: pointer;
font-size: 12px;
text-decoration: underline;
}
#chat-screen {
display: none;
text-align: left;
}
.chat-box {
height: 300px;
overflow-y: auto;
border: 1px solid #ddd;
padding: 10px;
margin-bottom: 10px;
background: #f9f9f9;
}
.message {
margin: 5px 0;
padding: 8px;
border-radius: 5px;
}
.user-msg {
background-color: #007BFF;
color: white;
align-self: flex-end;
}
.bot-msg {
background-color: #e0e0e0;
color: black;
align-self: flex-start;
}
.input-group {
display: flex;
}
.input-group input {
flex: 1;
margin-right: 5px;
}
</style>
</head>
<body>
<div class="container">
<!-- Login/Signup Screen -->
<div id="auth-screen">
<h2>Welcome</h2>
<p id="auth-message"></p>
<input type="email" id="email" placeholder="Email">
<input type="password" id="password" placeholder="Password">
<button id="login-btn">Login</button>
<button id="signup-btn">Sign Up</button>
<p class="toggle" id="toggle-auth">New here? Sign Up</p>
</div>
<!-- Chat Screen -->
<div id="chat-screen">
<h2>Chat with Bot</h2>
<p id="user-display"></p>
<div class="chat-box" id="chat-box"></div>
<div class="input-group">
<input type="text" id="user-input" placeholder="Type a message...">
<button id="send-btn">Send</button>
</div>
<button id="logout-btn" style="background-color: #dc3545;">Logout</button>
</div>
</div>
<!-- Firebase SDKs -->
<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/9.22.0/firebase-app.js";
import { getAuth, createUserWithEmailAndPassword, signInWithEmailAndPassword, onAuthStateChanged, signOut } from "https://www.gstatic.com/firebasejs/9.22.0/firebase-auth.js";
// ⚠️ REPLACE WITH YOUR FIREBASE CONFIG FROM STEP 1
const firebaseConfig = {
apiKey: "YOUR_API_KEY",
authDomain: "YOUR_PROJECT.firebaseapp.com",
projectId: "YOUR_PROJECT_ID",
storageBucket: "YOUR_PROJECT.appspot.com",
messagingSenderId: "SENDER_ID",
appId: "APP_ID"
};
// Initialize Firebase
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
// DOM Elements
const authScreen = document.getElementById('auth-screen');
const chatScreen = document.getElementById('chat-screen');
const emailInput = document.getElementById('email');
const passwordInput = document.getElementById('password');
const loginBtn = document.getElementById('login-btn');
const signupBtn = document.getElementById('signup-btn');
const toggleAuthBtn = document.getElementById('toggle-auth');
const logoutBtn = document.getElementById('logout-btn');
const chatBox = document.getElementById('chat-box');
const userInput = document.getElementById('user-input');
const sendBtn = document.getElementById('send-btn');
const userDisplay = document.getElementById('user-display');
const authMessage = document.getElementById('auth-message');
let isLoginMode = true;
// Listen for auth state changes
onAuthStateChanged(auth, (user) => {
if (user) {
authScreen.style.display = 'none';
chatScreen.style.display = 'block';
userDisplay.textContent = Logged in as: ${user.email}`;
addBotMessage("Welcome! I'm your free chatbot. How can I help?");
} else {
authScreen.style.display = 'block';
chatScreen.style.display = 'none';
}
});
// Signup
signupBtn.addEventListener('click', () => {
const email = emailInput.value;
const password = passwordInput.value;
createUserWithEmailAndPassword(auth, email, password)
.then((userCredential) => {
authMessage.textContent = "Account created! Logging you in...";
authMessage.style.color = "green";
})
.catch((error) => {
authMessage.textContent = error.message;
authMessage.style.color = "red";
});
});
// Login
loginBtn.addEventListener('click', () => {
const email = emailInput.value;
const password = passwordInput.value;
signInWithEmailAndPassword(auth, email, password)
.then((userCredential) => {
authMessage.textContent = "Login successful!";
authMessage.style.color = "green";
})
.catch((error) => {
authMessage.textContent = error.message;
authMessage.style.color = "red";
});
});
 Used 100 tokens
