# Clonar-free
Free!
<!DOCTYPE html><html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Clonar Free</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background: #f2f2f2;
      color: #222;
    }
    header {
      background: #4a00e0;
      color: white;
      padding: 30px;
      text-align: center;
    }
    h1 { margin: 0; }
    .container {
      max-width: 900px;
      margin: auto;
      padding: 20px;
    }
    .ebook {
      background: white;
      padding: 20px;
      margin: 15px 0;
      border-radius: 10px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    .ebook h2 { margin-top: 0; }
    .btn {
      display: inline-block;
      padding: 10px 16px;
      background: #4a00e0;
      color: white;
      text-decoration: none;
      border-radius: 6px;
      margin-top: 10px;
    }
    footer {
      text-align: center;
      padding: 20px;
      background: #ddd;
      margin-top: 40px;
    }
  </style>
</head>
<body>
  <header>
    <h1>E‑Books 100% Grátis Criados por ChatGPT</h1>
    <p>Conteúdo gratuito para todo mundo aprender e crescer!</p>
  </header>  <div class="container">
    <h2>Agora você pode salvar e compartilhar os e‑books em outras plataformas!</h2>
    <p>Links adicionados para download direto, compartilhamento e uso em outras plataformas digitais.</p>
    <h2>Faturamento Total: R$ 0,00 (Tudo de Graça!)</h2><div class="ebook">
  <div style="text-align:right; font-size:14px; opacity:0.7;">Compatível com Kindle, Wattpad e Google Drive</div>
  <h2>1. Guia Completo de Programação para Iniciantes</h2>
  <p>Um e‑book explicando os conceitos básicos de lógica, variáveis, loops e funções para quem está começando.</p>
  <a class="btn" href="#">Baixar PDF
  </a>
  <a class="btn" style="background:#028a0f;" href="#">Salvar no Drive</a>
  <a class="btn" style="background:#ff8800;" href="#">Enviar para Kindle</a></a>
</div>

<div class="ebook">
  <div style="text-align:right; font-size:14px; opacity:0.7;">Compatível com Kindle, Wattpad e Google Drive</div>
  <h2>2. Aprenda Inteligência Artificial do Zero</h2>
  <p>Introdução simples e amigável ao mundo da IA, redes neurais e machine learning.</p>
  <a class="btn" href="#">Baixar PDF
  </a>
  <a class="btn" style="background:#028a0f;" href="#">Salvar no Drive</a>
  <a class="btn" style="background:#ff8800;" href="#">Enviar para Kindle</a></a>
</div>

<div class="ebook">
  <div style="text-align:right; font-size:14px; opacity:0.7;">Compatível com Kindle, Wattpad e Google Drive</div>
  <h2>3. Como Criar Negócios Online</h2>
  <p>Um guia prático sobre criar conteúdo, atrair audiência e monetizar — mesmo que aqui tudo seja grátis!</p>
  <a class="btn" href="#">Baixar PDF
  </a>
  <a class="btn" style="background:#028a0f;" href="#">Salvar no Drive</a>
  <a class="btn" style="background:#ff8800;" href="#">Enviar para Kindle</a></a>
</div>

<div class="ebook">
  <div style="text-align:right; font-size:14px; opacity:0.7;">Compatível com Kindle, Wattpad e Google Drive</div>
  <h2>4. Criando Seus Primeiros Sites</h2>
  <p>HTML, CSS e práticas essenciais para montar páginas profissionais na internet.</p>
  <a class="btn" href="#">Baixar PDF
  </a>
  <a class="btn" style="background:#028a0f;" href="#">Salvar no Drive</a>
  <a class="btn" style="background:#ff8800;" href="#">Enviar para Kindle</a></a>

<!-- Mini IA Criadora de E‑Books -->
<div class="ebook" style="border: 2px solid #4a00e0;">
  <h2>🤖 Mini IA Criadora de E‑Books</h2>
  <p>Digite um tema e a IA cria automaticamente um mini e‑book com título, capítulos e conteúdo básico.</p>

  <label for="temaIA"><strong>Tema do e‑book:</strong></label><br>
  <input id="temaIA" type="text" placeholder="Ex: Como ganhar dinheiro online" style="width:100%; padding:10px; margin-top:10px; border-radius:8px; border:1px solid #aaa;">

  <button onclick="gerarEbookIA()" style="margin-top:15px; padding:10px 20px; background:#4a00e0; color:white; border:none; border-radius:8px; cursor:pointer;">Gerar E‑Book</button>

  <div id="resultadoIA" style="margin-top:20px; background:#f9f9f9; padding:15px; border-radius:8px; display:none;"></div>
</div>

<script>
  function gerarEbookIA() {
    let tema = document.getElementById('temaIA').value.trim();
    if (!tema) {
      alert('Por favor, digite um tema!');
      return;
    }

    let ebook = `
      <h3>Título: ${tema}</h3>
      <p><strong>Capítulo 1:</strong> Introdução ao tema</p>
      <p>Neste capítulo explicamos os conceitos principais sobre ${tema.toLowerCase()}.</p>

      <p><strong>Capítulo 2:</strong> Estratégias práticas</p>
      <p>Aqui mostramos técnicas que funcionam no mundo real.</p>

      <p><strong>Capítulo 3:</strong> Como aplicar hoje mesmo</p>
      <p>Dicas rápidas e práticas para começar agora.</p>
    `;

    let box = document.getElementById('resultadoIA');
    box.innerHTML = ebook;
    box.style.display = 'block';
  }
</script>

</div>
  </div>  <footer>
    <p>Plataforma Clonar Free | Tudo livre e gratuito ❤️</p>
  </footer>
</body>
</html>
