<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Flip Coin</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#111;
    color:white;
    display:flex;
    justify-content:center;
    align-items:center;
    min-height:100vh;
}

.container{
    text-align:center;
    background:#1c1c1c;
    padding:30px;
    border-radius:20px;
    box-shadow:0 0 20px rgba(255,215,0,0.4);
    width:350px;
}

h1{
    margin-bottom:20px;
    color:gold;
}

.coin{
    width:150px;
    height:150px;
    border-radius:50%;
    background:gold;
    color:black;
    font-size:28px;
    font-weight:bold;
    display:flex;
    justify-content:center;
    align-items:center;
    margin:20px auto;
    transition:transform 1s ease;
}

.flip{
    transform:rotateY(1080deg);
}

button{
    padding:12px 25px;
    border:none;
    border-radius:10px;
    background:gold;
    color:black;
    font-size:18px;
    cursor:pointer;
}

button:hover{
    opacity:0.9;
}

.result{
    margin-top:20px;
    font-size:24px;
    font-weight:bold;
}
</style>
</head>

<body>

<div class="container">
    <h1>🪙 Flip Coin</h1>

    <div id="coin" class="coin">?</div>

    <button onclick="flipCoin()">Flip Coin</button>

    <div id="result" class="result"></div>
</div>

<script>
function flipCoin() {
    let coin = document.getElementById("coin");
    let result = document.getElementById("result");

    coin.classList.add("flip");
    result.innerHTML = "Flipping...";

    setTimeout(() => {
        let toss = Math.random() < 0.5 ? "Heads" : "Tails";

        coin.innerHTML = toss === "Heads" ? "H" : "T";
        result.innerHTML = toss;

        coin.classList.remove("flip");
    }, 1000);
}
</script>

</body>
</html>
