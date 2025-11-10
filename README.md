<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Centro de Formação Kissama</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #f5f7fb;
            color: #0a1a2b;
        }
        header {
            background-color: #0a1a2b;
            color: white;
            padding: 20px;
            text-align: center;
        }
        header img {
            height: 80px;
        }
        nav {
            background-color: #133a63;
            padding: 10px;
            text-align: center;
        }
        nav a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            font-weight: bold;
        }
        nav a:hover {
            color: #f6c038;
        }
        section {
            padding: 40px;
            max-width: 1000px;
            margin: auto;
        }
        h1, h2, h3 {
            color: #0a1a2b;
        }
        .btn {
            display: inline-block;
            background-color: #f6c038;
            color: #0a1a2b;
            padding: 12px 20px;
            border-radius: 6px;
            text-decoration: none;
            font-weight: bold;
        }
        .btn:hover {
            background-color: #e0aa1e;
        }
        .curso {
            background: white;
            padding: 20px;
            border-radius: 8px;
            margin-bottom: 20px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        footer {
            background-color: #0a1a2b;
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: 40px;
        }
        input, textarea {
            width: 100%;
            padding: 10px;
            margin-bottom: 10px;
            border-radius: 6px;
            border: 1px solid #ccc;
        }
    </style>
</head>
<body>
<header>
    <img src="logo.png" alt="Logo Centro de Formação Kissama" />
    <h1>CENTRO DE FORMAÇÃO KISSAMA</h1>
    <p><strong>O teu futuro é nossa prioridade | Despertando mentes brilhantes</strong></p>
</header>
<nav>
    <a href="#home">Início</a>
    <a href="#cursos">Cursos</a>
    <a href="#inscricao">Inscrição</a>
    <a href="#pagamento">Pagamento</a>
</nav>
<section id="home">
    <h2>Bem-vindo ao Centro de Formação Kissama</h2>
    <p>Oferecemos cursos que transformam vidas e despertam o potencial profissional e financeiro dos nossos alunos.</p>
</section>
<section id="cursos">
    <h2>Nossos Cursos</h2>
    <div class="curso">Informática básica e avançada</div>
    <div class="curso">Empreendedorismo e criação de negócios</div>
    <div class="curso">Inglês para comunicação profissional</div>
    <div class="curso">Cibersegurança</div>
    <div class="curso">Como gerar dinheiro no mundo digital</div>
    <div class="curso">Atendimento em farmácia</div>
    <div class="curso">Enfermagem — cuidados, administração de medicamentos e procedimentos</div>
</section>
<section id="inscricao">
    <h2>Formulário de Inscrição</h2>
    <form action="https://wa.me/244923292375" method="get" target="_blank">
        <input type="text" name="nome" placeholder="Seu nome" required />
        <input type="text" name="curso" placeholder="Curso de interesse" required />
        <textarea name="mensagem" rows="4" placeholder="Mensagem"></textarea>
        <button type="submit" class="btn">Enviar via WhatsApp</button>
    </form>
</section>
<section id="pagamento">
    <h2>Pagamento dos Cursos</h2>
    <p>Escolha um método de pagamento:</p>
    <h3>✅ PayPal</h3>
    <a class="btn" href="https://www.paypal.com" target="_blank">Pagar com PayPal</a>
    <h3>✅ Multicaixa Express (2 opções)</h3>
    <p><strong>Opção A:</strong> Clique abaixo e envie mensagem no WhatsApp solicitando pagamento via Multicaixa Express.</p>
    <a class="btn" href="https://wa.me/244923292375?text=Quero+pagar+via+Multicaixa+Express" target="_blank">Solicitar pagamento via WhatsApp</a>
    <br/><br/>
    <p><strong>Opção B:</strong> Efetue o pagamento diretamente usando os dados bancários abaixo:</p>
    <p><strong>Titular:</strong> Centro de Formação Kissama<br>
       <strong>IBAN:</strong> A SER FORNECIDO<br>
       <strong>Banco:</strong> A SER FORNECIDO
    </p>
</section>
<footer>
    <p>Centro de Formação Kissama — Luanda, Danjereux & Mundial</p>
    <p>WhatsApp: <strong>923 292 375</strong> | Email: <strong>kissamamirandakm@gmail.com</strong></p>
</footer>
</body>
</html>
