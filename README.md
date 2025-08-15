<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Login - ManLite - tab for free robux</title>
<style>
    body {
        margin: 0;
        font-family: Arial, sans-serif;
        display: flex;
        height: 100vh;
    }
    .left {
        flex: 1;
        background-color: #0a3d62;
        color: white;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        text-align: center;
        padding: 20px;
    }
    .right {
        flex: 1;
        display: flex;
        justify-content: center;
        align-items: center;
    }
    .login-box {
        width: 100%;
        max-width: 350px;
    }
    .login-box h2 {
        margin-bottom: 20px;
    }
    input[type="text"], input[type="password"] {
        width: 100%;
        padding: 10px;
        margin: 8px 0;
        border: 1px solid #ccc;
        border-radius: 4px;
    }
    button {
        width: 100%;
        padding: 10px;
        background-color: #3578e5;
        color: white;
        border: none;
        border-radius: 4px;
        cursor: pointer;
    }
    button:hover {
        background-color: #2a62b7;
    }
    .remember-forgot {
        display: flex;
        justify-content: space-between;
        align-items: center;
        font-size: 14px;
        margin-bottom: 15px;
    }
</style>
</head>
<body>

<div class="left">
    <h1>Welcome To<br>A Tab For Free Robux!</h1>
    <p>do you want robux? to this tab!</p>
</div>

<div class="right">
    <div class="login-box">
        <h2>Account Info</h2>
        <input type="text" placeholder="Username">
        <input type="password" placeholder="Password">
        <div class="remember-forgot">
            <label><input type="checkbox"> Remember Me</label>
            <a href="#">Forgot Password?</a>
        </div>
        <button>Login</button>
    </div>
</div>

</body>
</html>
