Documentação do Projeto Instagram
 index.html
 Estrutura Geral  
Este arquivo define a estrutura HTML principal da página de login do Instagram.
 Ele carrega estilos externos e ícones, e organiza conteúdo em seções semânticas.
 Cabeçalho (head) 
O 
<head> inclui metadados essenciais e links de recursos.
 Ele garante compatibilidade, responsividade e adiciona título e favicon.
 <head>
 <meta charset="UTF-8" />
 <meta http-equiv="X-UA-Compatible" content="IE=edge" />
 <meta name="viewport" content="width=device-width, initial-scale=1.0" />
 <title>Instagram</title>
 <link rel="stylesheet" href="css/style.css" />
 <link rel="shortcut icon" href="img/favicon.png" type="image/x-icon" />
 </head>
 <meta charset> : define codificação UTF-8
 X-UA-Compatible : força modo IE Edge
 viewport : ativa responsividade mobile
 <link rel="stylesheet"> : carrega CSS externo
 <link rel="shortcut icon"> : adiciona favicon
 Estrutura do Corpo 
O 
<body> contém 
<main> e 
<footer> .
 <main> agrupa banner e formulário de login/registro.
 <footer> exibe links institucionais e créditos.
 Banner de Apresentação 
Apresenta imagem promocional que convida ao cadastro.
 Mantém responsividade com largura máxima de 380px.
 <div id="banner-container">
 <img src="img/banner2.png" alt="Crie uma conta no Instagram" />
</div>
 Formulário de Login 
Permite autenticar usuário via telefone, usuário ou e-mail.
 <div id="form-box">
  <img id="logo-insta" src="img/logo_instagram.png" alt="Instagram" />
  <form id="login-form">
    <input type="text" name="username" placeholder="Número de telefone, usuário ou e-mail" />
    <input type="password" name="password" placeholder="Senha" />
    <input type="submit" value="Entrar" />
  </form>
  <div class="separator">
    <div class="line"></div>
    <span>Ou</span>
  </div>
  <div id="other-links">
    <div id="facebook-login">
      <a href="#">
        <img src="img/logo_facebook.svg" alt="Facebook Login" />
        <span>Entrar com o Facebook</span>
      </a>
    </div>
    <div id="forgot-pass">
      <a href="#">Esqueceu a senha?</a>
    </div>
  </div>
 </div>
 Campos de texto e senha
 Botão de envio estilizado
 Separador visual com "Ou"
 Link para login via Facebook
 Link de recuperação de senha
 Seções de Registro e App 
Convida novos usuários a se registrar e baixar o app.
 <div id="register-container">
  <p>Não tem uma conta? <a href="#">Cadastre-se</a></p>
 </div>
 <div id="get-app-container">
  <p>Obtenha o aplicativo.</p>
  <a href="#"><img src="img/apple_btn.png" alt="Apple Store" /></a>
<a href="#"><img src="img/gplay_btn.png" alt="Google Play" /></a>
 </div>
 #register-container: link para cadastro
 #get-app-container: botões para Apple Store e Google Play
 Rodapé (footer) 
Exibe navegação secundária e direitos autorais.
 <footer>
 <nav>
 <ul id="footer-links">
 <li><a href="#">Meta</a></li>
 <li><a href="#">Sobre</a></li>
 <li><a href="#">Blog</a></li>
 <li><a href="#">Ajuda</a></li>
 <li><a href="#">API</a></li>
 <li><a href="#">Privacidade</a></li>
 <li><a href="#">Termos</a></li>
 <li><a href="#">Principais Contas</a></li>
 <li><a href="#">Hashtags</a></li>
 <li><a href="#">Localização</a></li>
 <li><a href="#">Instagram Lite</a></li>
 </ul>
 </nav>
 <p id="copyright">
 &copy;2022 Instagram from Meta
 </p>
 </footer>
 Lista de links institucionais
 Texto de ©2022 Instagram from Meta
 style.css
 Estilos Gerais 
Aplica reset e define fonte padrão.
 Define cor de fundo neutra para a página.
 * {
 margin: 0;
 padding: 0;
 box-sizing: border-box;
font-family: Helvetica;
 }
 body {
 background-color: #fafafa;
 }
 Layout de Contêineres 
Organiza container principal em duas colunas flexíveis.
 #main-container {
 display: flex;
 margin-top: 30px;
 }
 #banner-container,
 #form-container {
 flex: 1 1 0;
 width: 50%;
 }
 #banner-container {
 text-align: right;
 }
 #form-container {
 text-align: center;
 }
 display: flex em 
#main-container
 Divisão proporcional em 50% cada
 Formulário de Login  
Estiliza caixa, logo e campos de entrada.
 #form-box {
 background-color: #fff;
 border: 1px solid #dbdbdb;
 width: 350px;
 margin-top: 30px;
 }
 #logo-insta {
 width: 175px;
 height: 51px;
 margin: 30px auto 12px;
 }
 #login-form input {
 display: block;
 font-size: 12px;
 padding: 12px 9px;
background-color: #fafafa;
 border: 1px solid #dbdbdb;
 border-radius: 3px;
 width: 268px;
 margin: 5px auto;
 }
 #login-form input[type="submit"] {
 background-color: #82dffc;
 color: #fff;
 margin-top: 15px;
 border-radius: 5px;
 height: 30px;
 font-size: 13px;
 padding: 0;
 font-weight: bold;
 }
 #form-box: caixa branca com borda sutil
 inputs: fundo claro e bordas arredondadas
 submit: botão azul-claro com texto em negrito
 Separador 
Cria linha horizontal com texto centralizado.
 .separator .line {
 border-top: 1px solid #dbdbdb;
 width: 268px;
 margin: 25px auto 35px;
 }
 .separator span {
 position: absolute;
 text-transform: uppercase;
 color: #dbdbdb;
 background-color: #fff;
 top: -6px;
 width: 50px;
 margin-left: -25px;
 font-size: 14px;
 }
 .line: linha fina cinza
 span: texto “Ou” sobre a linha
 Login com Facebook 
Alinha ícone e texto para acesso via Facebook.
#facebook-login a {
 text-decoration: none;
 color: #385185;
 display: flex;
 align-self: center;
 justify-content: center;
 }
 #facebook-login img {
 width: 16px;
 height: 16px;
 margin-right: 8px;
 }
 #facebook-login span {
 font-weight: bold;
 font-size: 13px;
 margin-top: 1px;
 }
 Flex para ícone e texto
 Cor #385185 para texto
 Recuperação de Senha 
Define estilo simples para link de senha esquecida.
 #forgot-pass a {
 text-decoration: none;
 color: #373799;
 font-size: 12px;
 }
 Cor #373799 para destaque leve
 Registro 
✍
 
Estiliza caixa de convite ao cadastro.
 #register-container {
 background-color: #fff;
 border: 1px solid #dbdbdb;
 width: 350px;
 margin-top: 10px;
 padding: 25px;
 }
 #register-container p {
 font-size: 14px;
 color: #262626;
}
 #register-container a {
 color: #4a95f6;
 font-weight: bold;
 text-decoration: none;
 }
 Borda cinza clara e fundo branco
 Link em tom azul #4a95f6
 Obter o App 
Posiciona botões de download do aplicativo.
 #get-app-container {
 text-align: center;
 width: 350px;
 }
 #get-app-container p {
 margin: 20px 0;
 font-size: 13px;
 }
 #get-app-container img {
 width: 136px;
 height: 40px;
 }
 Botões com largura fixa e altura definida
 Margens para espaçamento
 Rodapé 
Centraliza links e define tipografia discreta.
 footer {
 text-align: left;
 width: 1000px;
 margin: 50px auto;
 display: flex;
 flex-direction: column;
 justify-content: center;
 align-items: center;
 }
 #footer-links {
 display: flex;
 list-style: none;
 }
 #footer-links a,
#copyright {
  text-decoration: none;
  color: #8e8e8e;
  font-size: 12px;
 }
 #footer-links li {
  margin-right: 10px;
 }
 Flex vertical para centrar conteúdo
 Links em #8e8e8e para tom neutro
 Responsividade Móvel 
Adapta layout para telas ≤ 450px.
 @media (max-width: 450px) {
  body {
    background-color: #fff;
  }
  #banner-container {
    display: none;
  }
  #main-container,
  #form-box {
    margin-top: 0;
  }
  #form-container,
  #form-box,
  #register-container,
  #get-app-container {
    width: 100%;
    border: none;
  }
  footer {
    width: 90%;
  }
  #footer-links {
    flex-wrap: wrap;
    justify-content: center;
    margin-bottom: 10px;
  }
 }
 Remove banner para economizar espaço
 Contêineres ocupam 100% de largura
 Flex-wrap e centralização no rodapé
Paleta de Cores 
Propósito
 Cor
 #fafafa
 Fundo geral
 #dbdbdb
 Bordas e separadores
 #82dffc
 #385185
 #373799
 #4a95f6
 #8e8e8e
 Botão de login
 Texto do link do Facebook
 Link de recuperação de senha
 Link de cadastro
 Texto do rodap
