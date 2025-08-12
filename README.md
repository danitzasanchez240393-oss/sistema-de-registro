<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Amigos y Sorteo</title>
<style>
  body {
    font-family: Arial, sans-serif;
    margin: 40px;
  }
  h1 {
    text-align: center;
  }
  input[type="text"] {
    padding: 8px;
    width: 70%;
    margin-right: 10px;
  }
  button {
    padding: 8px 12px;
    margin-top: 10px;
    cursor: pointer;
  }
  #listaNombres {
    margin-top: 20px;
    list-style-type: none;
    padding: 0;
  }
  #listaNombres li {
    background-color: #f0f0f0;
    padding: 8px;
    margin-bottom: 4px;
  }
  #sorteoResultado {
    margin-top: 30px;
    font-size: 1.2em;
    font-weight: bold;
    text-align: center;
  }
</style>
</head>
<body>

<h1>Lista de Amigos y Sorteo</h1>

<input type="text" id="nombreAmigo" placeholder="Escribe el nombre de un amigo" />
<button onclick="adicionarNombre()">Adicionar</button>
<br />
<button onclick="sortearAmigo()">Sortear Amigo</button>

<ul id="listaNombres"></ul>

<div id="sorteoResultado"></div>

<script>
  const lista = [];
  
  function adicionarNombre() {
    const input = document.getElementById('nombreAmigo');
    const nombre = input.value.trim();
    
    if (nombre === "") {
      alert("Por favor, ingresa un nombre válido.");
      return;
    }
    
    lista.push(nombre);
    actualizarLista();
    input.value = "";
  }
  
  function actualizarLista() {
    const listaUl = document.getElementById('listaNombres');
    listaUl.innerHTML = "";
    for (let i = 0; i < lista.length; i++) {
      const li = document.createElement('li');
      li.textContent = lista[i];
      listaUl.appendChild(li);
    }
  }
  
  function sortearAmigo() {
    if (lista.length === 0) {
      alert("La lista está vacía. Agrega nombres primero.");
      return;
    }
    const indiceAleatorio = Math.floor(Math.random() * lista.length);
    const ganador = lista[indiceAleatorio];
    document.getElementById('sorteoResultado').textContent = "El amigo sorteado es: " + ganador;
  }
</script>

</body>
</html>
