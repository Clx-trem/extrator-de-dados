<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Extrator de Dados CLX</title>

  <style>
    body{
      font-family: Arial, sans-serif;
      background: #0d1117;
      color: #fff;
      padding:20px;
    }
    h1{
      text-align:center;
      margin-bottom:20px;
    }
    input, button{
      width:100%;
      padding:10px;
      margin-top:10px;
      border-radius:8px;
      border:none;
      font-size:16px;
    }
    input{
      background:#111827;
      color:white;
    }
    button{
      cursor:pointer;
      background:#00b4d8;
      color:#000;
      font-weight:bold;
    }
    pre{
      background:#111827;
      padding:15px;
      border-radius:10px;
      overflow-x:auto;
      margin-top:20px;
      white-space:pre-wrap;
    }
    .card{
      background:#111827;
      padding:15px;
      border-radius:10px;
      margin-top:20px;
    }
  </style>
</head>
<body>

  <h1>Extrator de Dados CLX</h1>

  <input id="urlInput" type="text" placeholder="Cole a URL do site aqui...">

  <button onclick="extrairDados()">Extrair Dados</button>
  <button onclick="gerarExcel()">Gerar Planilha Excel</button>

  <div id="resultado" class="card"></div>

  <!-- Biblioteca Excel -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>

  <script>
    let dados = {};

    async function extrairDados() {
      const url = document.getElementById("urlInput").value;
      const res = document.getElementById("resultado");

      if (!url) {
        alert("Cole uma URL!");
        return;
      }

      res.innerHTML = "Buscando dados...";

      try {
        // Proxy público para evitar CORS
        const proxy = "https://api.allorigins.win/raw?url=";
        const resposta = await fetch(proxy + encodeURIComponent(url));
        const html = await resposta.text();

        const parser = new DOMParser();
        const doc = parser.parseFromString(html, "text/html");

        const titulo = doc.querySelector("title")?.innerText || "Sem título";
        const links = [...doc.querySelectorAll("a")].map(a => a.href);
        const imagens = [...doc.querySelectorAll("img")].map(img => img.src);
        const textos = doc.body.innerText.trim().slice(0, 3000);

        dados = { titulo, links, imagens, textos };

        res.innerHTML = `
          <h3>Título:</h3>
          <pre>${titulo}</pre>

          <h3>Links:</h3>
          <pre>${JSON.stringify(links, null, 2)}</pre>

          <h3>Imagens:</h3>
          <pre>${JSON.stringify(imagens, null, 2)}</pre>

          <h3>Texto da Página:</h3>
          <pre>${textos}</pre>
        `;
      } catch (err) {
        res.innerHTML = "Erro ao acessar esse site. Alguns sites bloqueiam dados externos.";
      }
    }

    function gerarExcel() {
      if (!dados.titulo) {
        alert("Extraia os dados primeiro!");
        return;
      }

      const wb = XLSX.utils.book_new();

      XLSX.utils.book_append_sheet(
        wb,
        XLSX.utils.json_to_sheet([{ Titulo: dados.titulo }]),
        "Título"
      );

      XLSX.utils.book_append_sheet(
        wb,
        XLSX.utils.json_to_sheet(dados.links.map(l => ({ Link: l }))),
        "Links"
      );

      XLSX.utils.book_append_sheet(
        wb,
        XLSX.utils.json_to_sheet(dados.imagens.map(i => ({ Imagem: i }))),
        "Imagens"
      );

      XLSX.utils.book_append_sheet(
        wb,
        XLSX.utils.json_to_sheet([{ Texto: dados.textos }]),
        "Texto"
      );

      XLSX.writeFile(wb, "dados_extraidos.xlsx");
    }
  </script>

</body>
</html>
