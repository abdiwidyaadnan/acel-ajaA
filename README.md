<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website Saya</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>HAI NORAA</h1>
        <p>apa kabar hari ini!</p>
    </header>

    <main>
        <section id="konten">
            <h2>semoga tahun baru,rasa sayang baru yaaa</h2>
            <p>pepatah mengatakan tak sayang maka sayangi aku (acelll))</p>
            <button onclick="sapaan(halooo)">Klik Saya!</button>
        </section>
    </main>

    <script src="script.js"></script>
</body>
</html>
body {
    font-family: Arial, sans-serif;
    line-height: 1.6;
    margin: 0;
    padding: 0;
    background-color: #f4f4f4;
    text-align: center;
}

header {
    background: #333;
    color: #fff;
    padding: 2rem 0;
}

main {
    padding: 20px;
}

button {
    padding: 10px 20px;
    background-color: #28a745;
    color: white;
    border: none;
    cursor: pointer;
    border-radius: 5px;
}

button:hover {
    background-color: #218838;
}
function sapaan() {
    alert("Halo! Terima kasih sudah berkunjung ke website saya.");
}
