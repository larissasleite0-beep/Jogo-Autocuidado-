# Jogo-Autocuidado-<!DOCTYPE html><html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <title>Jogo do Autocuidado</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #fbc2eb, #a6c1ee);
      min-height: 100vh;
      margin: 0;
      display: flex;
      align-items: center;
      justify-content: center;
    }.container {
  background: #ffffff;
  border-radius: 16px;
  padding: 24px;
  max-width: 600px;
  width: 100%;
  box-shadow: 0 10px 25px rgba(0,0,0,0.15);
  text-align: center;
}

h1 {
  color: #6a4c93;
}

p {
  color: #444;
}

.card {
  margin: 30px 0;
  padding: 30px;
  border-radius: 16px;
  background: #f3e8ff;
  font-size: 1.2em;
  min-height: 100px;
  display: flex;
  align-items: center;
  justify-content: center;
}

button {
  background: #6a4c93;
  color: white;
  border: none;
  padding: 12px 20px;
  font-size: 1em;
  border-radius: 12px;
  cursor: pointer;
  margin: 5px;
}

button:hover {
  background: #563d7c;
}

footer {
  margin-top: 20px;
  font-size: 0.85em;
  color: #777;
}

  </style>
</head>
<body>
  <div class="container">
    <h1>🌸 Jogo do Autocuidado 🌸</h1>
    <p>Vire uma carta e pratique o amor-próprio hoje.</p><div class="card" id="card">
  Clique no botão para tirar uma carta
</div>

<button onclick="novaCarta()">Tirar uma carta</button>
<button onclick="resetar()">Reiniciar</button>

<footer>
  <p>Cuide de você com gentileza 💜</p>
</footer>

  </div>  <script>
    const cartas = [
      "Respire fundo por 1 minuto e perceba seu corpo.",
      "Escreva 3 coisas pelas quais você é grato hoje.",
      "Beba um copo de água agora.",
      "Diga algo gentil para si mesmo.",
      "Faça uma pausa de 5 minutos longe das telas.",
      "Alongue seu corpo suavemente.",
      "Lembre-se: você está fazendo o melhor que pode.",
      "Ouça uma música que te traga boas sensações.",
      "Reconheça uma conquista sua, por menor que seja.",
      "Permita-se descansar sem culpa."
    ];

    function novaCarta() {
      const indice = Math.floor(Math.random() * cartas.length);
      document.getElementById("card").innerText = cartas[indice];
    }

    function resetar() {
      document.getElementById("card").innerText = "Clique no botão para tirar uma carta";
    }
  </script></body>
</html>
