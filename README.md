# SITE-TORNO-MASTER---HTML
SITE TORNO MASTER - HTML


<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Torno Master | Tornearia Mecânica e Retífica em Umuarama – PR</title>
<meta name="description" content="Torno Master é especializada em tornearia mecânica, retífica, cardans, eixos e serviços metalúrgicos em Umuarama – PR. Mais de 10 anos de experiência.">

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>
:root {
    --cor-primaria: #2e3969;
    --cor-secundaria: #516b8c;
    --cor-destaque: #34a6bf;
    --cor-light: #4be2f2;
    --cor-fundo: #eef5f8;
    --cor-texto: #1f2b4d;
    --cor-branca: #ffffff;
}

/* RESET */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

img {
    max-width: 100%;
    height: auto;
    display: block;
}

body {
    font-family: Arial, Helvetica, sans-serif;
    background: var(--cor-fundo);
    color: var(--cor-texto);
    line-height: 1.7;
}

/* ================= HEADER ================= */
header {
    background: linear-gradient(135deg, var(--cor-primaria), var(--cor-secundaria));
    color: #fff;
    position: sticky;
    top: 0;
    z-index: 9999;
}



.slim {
    height: 4px;
    background: linear-gradient(
        90deg,
        var(--cor-light),
        var(--cor-destaque),
        var(--cor-light)
    );
}

.header-container {
    padding: 25px 40px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 20px;
}

.logo-area {
    display: flex;
    gap: 20px;
    align-items: center;
}

.logo-area img {
    max-width: 210px;
    background: transparent;
    margin: 0;
    padding: 0;
}

.contatos-header a,
.contatos-header span {
    display: block;
    font-size: 14px;
    color: #e8f9ff;
    text-decoration: none;
}

/* ================= MENU ================= */
nav ul {
    list-style: none;
    display: flex;
    gap: 25px;
}

nav ul li a {
    color: #fff;
    font-weight: bold;
    text-decoration: none;
    padding: 12px 18px;
}

nav ul li a:hover {
    color: var(--cor-light);
}

/* BOTÃO CONTATO */
.menu-contato {
    position: relative;
}


.submenu {
    position: absolute;
    top: calc(100% + 8px);
    left: 0;
    background: #fff;
    min-width: 220px;
    display: none;
    flex-direction: column;
    border-radius: 10px;
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
}

.submenu a {
    padding: 12px 18px;
    color: var(--cor-primaria);
    text-decoration: none;
    font-weight: bold;
}

.submenu a:hover {
    background: var(--cor-destaque);
    color: #fff;
}



/* REDES */
.redes a {
    font-size: 22px;
    margin-left: 15px;
    color: var(--cor-light);
}

/* ================= MAIN / HERO ================= */
/* Mantive a estrutura do main-layout intacta, só ajustei o #principal */
.main-layout {
    display: flex;
    height: 70vh;
    margin-top: -25px;
    gap: 20px;
}

#search {
    width: 20%;
    background: #fff;
    padding: 15px;
    box-sizing: border-box;
}

#search table {
    width: 100%;
    border-collapse: collapse;
}

#search th,
#search td {
    border: 1px solid #cddbe4;
    padding: 10px;
    font-size: 13px;
    text-align: center;
    font-weight: bold;
}

#search th {
    background: var(--cor-primaria);
    color: #fff;
}

/* ======= Mudança essencial: #principal é agora um flex container ======= */
#principal {
    width: 90%;
    display: flex;        /* imagens lado a lado */
    gap: 15px;
    align-items: stretch;
    box-sizing: border-box;
}

/* imagens dentro de #principal ocupam a coluna e são responsivas */
#principal img {
    flex: 1;              /* divide o espaço igualmente */
    min-width: 160px;     /* evita quebrar em telas estreitas */
    height: 100%;
    object-fit: cover;
    display: block;
    border-radius: 8px;
}

/* imagens do lado direito (se existir #ladoal) mantidas */
#ladoal img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

/* ================= SEÇÕES ================= */
section {
    background: #fff;
    padding: 70px 40px;
    box-sizing: border-box;
}

section.sobre {
    background: #2e3969;
}

section.sobre h2,
section.sobre p {
    color: #fff;
}

section h2 {
    color: var(--cor-primaria);
    margin-bottom: 25px;
    border-left: 6px solid var(--cor-destaque);
    padding-left: 14px;
    font-size: 28px;
}

section h3 {
    color: var(--cor-secundaria);
    margin: 25px 0 15px;
}

section p {
    margin-bottom: 14px;
    text-align: justify;
}

/* GALERIA */
.galeria {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 25px;
    margin-top: 30px;
}

/* SERVIÇOS */
.servicos {
    background: #f7fbfd;
}

.servicos-grid {
    display: flex;
    flex-wrap: wrap;
    gap: 25px;
    justify-content: center;
}

.box {
    width: 260px;
    height: 260px;
    background: linear-gradient(135deg, var(--cor-primaria), var(--cor-secundaria));
    color: #fff;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    border-radius: 16px;
    transition: transform 0.3s ease, background 0.3s ease;
}

.box:hover {
    background: linear-gradient(135deg, var(--cor-destaque), var(--cor-light));
    color: #003344;
    transform: translateY(-6px);
}

/* ================= FOOTER ================= */
footer {
    background: linear-gradient(135deg, var(--cor-primaria), #1f2b4d);
    color: #e6f7fb;
    padding: 50px 20px;
    text-align: center;
}

/* WHATSAPP */
.whatsapp-link {
    position: fixed;
    bottom: 30px;
    right: 30px;
    width: 60px;
    height: 60px;
    background: linear-gradient(135deg, #25d366, #1ebe5d);
    color: #fff;
    border-radius: 50%;
    font-size: 32px;
    display: flex;
    align-items: center;
    justify-content: center;
}

/* ================= RESPONSIVO ================= */
@media (max-width: 900px) {
    .header-container {
        flex-direction: column;
    }

    .main-layout {
        flex-direction: column;
        height: auto;
        gap: 10px;
    }

    #search,
    #principal,
    #ladoal {
        width: 100%;
        height: auto;
    }

    /* no celular as imagens empilham */
    #principal {
        display: flex;
        flex-direction: column;
    }

    #principal img {
    flex: 2;
    width: 120%;
    height: 100%;
    object-fit: cover;
    display: block;
    border-radius: 8px;
}

    .menu-contato:hover .submenu {
        display: none;
    }

    .menu-contato.open .submenu {
        display: flex;
    }
}

/* ================= ARROWS (corrigido para CSS puro) ================= */
.arrows {
    width: 70vw;
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -25%);
    display: flex;
    justify-content: space-between;
    pointer-events: none; /* evita captar cliques fora dos botões */
}

.arrows button {
    pointer-events: auto; /* reativa nos botões */
    top: 60%;
    width: 50px;
    height: 50px;
    border-radius: 50%;
    border: none;
    cursor: pointer;
    background: rgba(255,255,255,0.9);
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 6px 18px rgba(0,0,0,0.12);
    transition: background-color 0.2s ease, transform 0.12s ease;
}

.arrows button:hover {
    background-color: #beff1b;
    transform: scale(1.05);
}

/* ================= CORREÇÕES: section .list .item / .content ================= */
/* Antes havia SCSS aninhado inválido — aqui está em CSS válido */
section .list .item {
    transform: translateX(0);
    transition: transform 0.5s ease;
    box-sizing: border-box;
}

/* se quiser aplicar um estado inicial (fora da tela) use uma classe JS, por exemplo: .offscreen */
section .list .item.offscreen {
    transform: translateX(100vw);
}

section .list .item img {
    /* removi transform inválido; se quiser um efeito, altere aqui */
    transform: none;
}

/* Conteúdo textual dentro do card */
section .list .content .car-information,
section .list .content h2,
section .list .content .description,
section .list .content .information {
    transform: translateX(0);
    transition: transform 0.2s ease 0.3s;
}

/* exemplos de classes de entrada/efeito — usadas via JS se desejar animar */
section .list .content.enter .car-information,
section .list .content.enter h2,
section .list .content.enter .description,
section .list .content.enter .information {
    transform: translateX(0);
}

section .list .content.leave .car-information,
section .list .content.leave h2,
section .list .content.leave .description,
section .list .content.leave .information {
    transform: translateX(200px);
    transition-delay: 0.0s;
}

.list {
    display: flex;
    gap: 16px;
    align-items: stretch;
    flex-wrap: nowrap; /* se quiser permitir quebra, troque por wrap */
    overflow: hidden;
}

/* cada item ocupa espaço proporcional */
.list .item {
    flex: 1 1 0; /* cresce igualmente */
    min-width: 220px; /* evita colapsar muito */
    box-sizing: border-box;
}

/* certifica que a imagem dentro do card preencha */
.list .item .car-img img {
    width: 100%;
    height: 260px; /* ajuste a altura desejada */
    object-fit: cover;
    display: block;
    border-radius: 8px;
}

@media (max-width: 900px) {
    .list { flex-direction: column; }
    .list .item .car-img img { height: 180px; }
}

.menu .box-container {
    display: flex;
    flex-wrap: wrap;        /* permite quebrar linha */
    gap: 2px;              /* espaço menor entre imagens */
    justify-content: center;
    align-items: center;
}

.menu .box-container img {
    width: 260px;           /* 🔼 imagem maior */
    height: 190px;          /* 🔼 imagem mais alta */
    object-fit: cover;
    border-radius: 10px;
    transition: transform 0.15s ease;
}

/* efeito leve ao passar o mouse */
.menu .box-container img:hover {
    transform: scale(1.04);
}
/* controla o tamanho das fotos */
.sobre-imagem img {
    width: 375px;              /* largura fixa para não quebrar layout */
    height: 250px;
    object-fit: cover;
    border-radius: 8px;
    flex-shrink: 0;            /* impede a quebra de linha */
}


.menu-contato {
    position: relative;
}

.menu-contato:hover .submenu {
    display: flex;
}

/* ===== BOTÃO CONTATO (CORRETO E ÚNICO) ===== */
.menu-contato {
    position: relative;
}

.btn-contato {
    background: #ffffff;              /* branco padrão */
    color: #2e3969;                   /* azul do site */
    border: none;
    border-radius: 30px;
    padding: 12px 20px;
    font-weight: bold;
    cursor: pointer;
    font-family: inherit;
    transition: background 0.3s ease, color 0.3s ease;
}

/* HOVER → FICA VERMELHO */
.btn-contato:hover {
    background: #d60000;              /* vermelho */
    color: #ffffff;
}

/* SUBMENU */
.submenu {
    position: absolute;
    top: calc(100% + 8px);
    left: 0;
    background: #ffffff;
    min-width: 220px;
    display: none;
    flex-direction: column;
    border-radius: 10px;
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
    z-index: 999;
}

.submenu a {
    padding: 12px 18px;
    color: #2e3969;
    text-decoration: none;
    font-weight: bold;
}

.submenu a:hover {
    background: #d60000;
    color: #ffffff;
}

/* DESKTOP */
.menu-contato:hover .submenu {
    display: flex;
}

/* MOBILE / JS */
.menu-contato.open .submenu {
    display: flex;
}

html {
    font-size: 100%; /* base do navegador (16px) */
}

body {
    font-size: 1.15rem; /* aumenta tudo ~10% */
}

h1 {
    font-size: 2.4rem;
}

h2 {
    font-size: 1.8rem;
}

h3 {
    font-size: 1.3rem;
}

p {
    font-size: 1.30rem;
}


.sobre-imagem {
    display: flex;
    gap: 8px;                 /* menos espaço entre fotos */
    align-items: center;
    justify-content: flex-start;
    overflow-x: auto;
}

.sobre-imagem img {
    width: 550px;             /* imagens maiores */
    height: 500px;
    object-fit: cover;
    border-radius: 8px;
    flex-shrink: 0;
}

.box-container {
    display: flex;
    flex-wrap: nowrap;
    gap: 6px;                 /* menos espaço entre fotos */
    align-items: center;
    overflow-x: auto;
}

.box-container img {
    width: 350px;             /* imagens maiores */
    height: 300px;
    object-fit: cover;
    border-radius: 4px;
    flex-shrink: 0;
}


.car-information {
    font-size: 1.5rem;
    font-weight: 600;
    margin-top: 10px;
    padding-top: 12px;
    border-top: 2px solid #34a6bf; /* linha elegante */
}

/* ===== H1 + BOTÃO NA MESMA LINHA ===== */
.home-topo {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 25px;
}

/* limita largura do texto para não empurrar o botão */
.home-topo .titulo-principal {
    max-width: 70%;
}

/* botão não quebra linha */
.home-topo .input-link {
    white-space: nowrap;
}

/* RESPONSIVO */
@media (max-width: 900px) {
    .home-topo {
        flex-direction: column;
        text-align: center;
    }

    .home-topo .titulo-principal {
        max-width: 100%;
    }
}

/* ===== INPUT / BOTÃO COM LINK ===== */
.input-link {
    display: inline-block;
    margin-top: 25px;
    padding: 16px 36px;

    font-size: 1.2rem;
    font-weight: 700;
    text-decoration: none;
    text-align: center;

    color: var(--cor-branca);
    background: linear-gradient(
        135deg,
        var(--cor-destaque),
        var(--cor-light)
    );

    border-radius: 35px;

    /* sombra brilhante */
    box-shadow:
        0 0 12px rgba(52, 166, 191, 0.7),
        0 0 25px rgba(75, 226, 242, 0.6);

    transition: transform 0.25s ease,
                box-shadow 0.25s ease,
                background 0.25s ease;
}

/* efeito hover */
.input-link:hover {
    transform: scale(1.05);

    background: linear-gradient(
        135deg,
        var(--cor-primaria),
        var(--cor-secundaria)
    );

    box-shadow:
        0 0 18px rgba(46, 57, 105, 0.9),
        0 0 35px rgba(52, 166, 191, 0.8);
}

/* efeito clique */
.input-link:active {
    transform: scale(0.97);
}




</style>
</head>


<body>



    <header>
    <div class="slim"></div>
    <div class="header-container">
        <div class="logo-area">
            <img src="../imagem.html/logo101.PNG" alt="">
            <div class="contatos-header">
                <a href="tel:+554436227861">Tel: (44) 3622-7861</a>
                <a href="tel:+554499286407">Cel: (41) 9 9961-4421</a>
                <span>
                    <i class="fa fa-map-marker"></i>
                    Av. Angelo Moreira da Fonseca, 2679 – Parque Danielle<br>
                    Umuarama / PR – CEP 87506-370
                </span>
            </div>
        </div>

        
        
        <nav class="navbar">
  <ul>
    <li><a href="#home">Home</a></li>
    <li><a href="#about">Clientes</a></li>
    <li><a href="#menu">Galeria</a></li>
    <li><a href="#review">Soluçoes e Serviços</a></li>

    <li class="menu-contato">
      <button class="btn-contato" type="button">
        Contato ▾
      </button>

      <div class="submenu">
        <a href="../contatos/fale_conosco.html">Fale Conosco</a>
        <a href="../contatos/localizacao.html">Localização</a>
      </div>
    </li>
  </ul>
</nav>

        <div class="redes">
            <a href="https://www.instagram.com/tornomaster/"><i class="fa fa-instagram"></i></a>
            <a href=""><i class="fa fa-youtube"></i></a>
        </div>
    </div>
    
</header>

<main>
    <section id="home">
    <div class="content home-topo">
        
        <h1 class="titulo-principal">
            Tornearia Mecânica e Retífica em Umuarama – Torno Master
        </h1>

        <a href="../contatos/fale_conosco.html" class="input-link">
            Solicitar Orçamento
        </a>

    </div>
</section>

    <section class="conteiner">
        <div class="list">
            <div class="item">
                <div class="car-img">
                    <img src="../TORNO 27.jpg" alt="profissional  trabalhando com Maquina torno Umuarama PR">
                </div>
                <div class="content">
                    <p class="car-information">
                        Profissionais Capacitados
                    </p>
                    <button></button>
                </div>
            </div>

            <div class="item active">
                <div class="car-img">
                    <img src="../TORNO 40.jpg" alt="Torneamento e retifica de posta de eixo em Umuarama PR">
                </div>
                <div class="content">
                    <p class="car-information">
                       Retifica de Eixos Cubos  Campanas e Peças em Geral
                    </p>
                    
                </div>
            </div>

            <div class="item">
                <div class="car-img">
                    <img src="../imagem.html/dieferencial1.jpg" alt="Diferencial automotivo retificado para caminhão em Umuarama PR">
                </div>
                <div class="content">
                    <p class="car-information">
                    Alinhamento e Balanceamento de Cardans
                    </p>
                    <button></button>
                </div>
            </div>
        </div>
    </section>
  <section>
        
        <div class="arrows">
  <!---        <button id="prev"><img src="../imagem.html/fotoseta1.png" alt=""></button>
            <button id="next"><img src="../imagem.html/fotoseta2.png" alt=""></button>
        </div> --->

   <!---   <div class="indica">
            <div class="number">01</div>
            <ul>
                <li class="active"></li>
                <li></li>
                <li></li>
            </ul>
        </div>-->
        
    </section>
        

   <!--- <section class="main-layout">
        <div id="search"></div>
        <div id="principal">
             <img src="../imagem.html/TORNOCAPA48.png" alt="Foto principal da empresa"> 
        </div>
        <div id="ladoal"></div>
    </section>  -->
    
    

    <section class="sobre">
        <h2>A Torno Master – Tornearia Mecânica em Umuarama</h2>
        <div class="sobre-conteudo">
            <div class="sobre-texto">
                <p>
                    A Torno Master é referência em tornearia mecânica e serviços metalúrgicos em Umuarama – PR,
                    atuando há mais de uma década na fabricação, recuperação e usinagem de peças mecânicas.
                    Trabalhamos com precisão, tecnologia e compromisso com prazos, atendendo veículos pesados,
                    máquinas industriais e equipamentos agrícolas com alto padrão de qualidade.
                </p>
            </div>
            <div class="sobre-imagem">
                <img src="../imagem.html/fachadareal4.PNG" alt="A Torno Master">
                <img src="../imagem.html/serviçotorno71.PNG" alt="Torno Master ">
                <img src="../imagem.html/serviçotorno72.PNG" alt="Torno Master">
                <img src="../imagem.html/serviçotorno76.PNG" alt="Torno Master">
                <img src="../imagem.html/fotocapa74.PNG" alt="Torno Master">
            </div>
        </div>
    </section>

    <section class="menu" id="menu">
        <h2 class="title">Galeria</h2>
        <p>
            Na galeria da Torno Master, você confere alguns dos trabalhos realizados em tornearia mecânica,
            retífica e usinagem de peças sob medida. Cada projeto reflete nosso compromisso com qualidade,
            precisão e excelência técnica.
        </p>
        <h3>Peças Produzidas, Restauradas e Sob Encomenda</h3>
        <div class="box-container">
            <img src="../TORNO 35.jpg" alt="Peça em processo de retífica realizada pela Torno Master">
            <img src="../cardan 1.jpg" alt="Cardan automotivo usinado pela Torno Master em Umuarama PR">
            <img src="../cubo 2.jpg" alt="Cubo e peças usinadas pela Torno Master em Umuarama PR">
            <img src="../imagem.html/dieferencial1.jpg" alt="Diferencial usinado pela Torno Master em Umuarama PR">
            <img src="../imagem.html/eixo 1.jpg" alt="Ponta de eixo de caminhão usinada pela Torno Master">
            <img src="../imagem.html/eixo3.jpg" alt="Roda de caminhão em manutenção realizada pela Torno Master">
        </div>
    </section>

    <section class="servicos">
        <h3>Serviços Especializados</h3>
        <p>A Torno Master oferece uma ampla gama de serviços voltados à manutenção e fabricação de componentes mecânicos.</p>
        <div class="servicos-grid">
            <div class="box">Torneamento de Peças<br>Pesadas e Leves</div>
            <div class="box">Retífica de Campanas<br>e Componentes</div>
            <div class="box">Alinhamento e<br>Balanceamento de Cardans</div>
            <div class="box">Restauração de Eixos<br>e Diferenciais</div>
            <div class="box">Soldas Técnicas e<br>Enchimentos</div>
            <div class="box">Metalúrgica e<br>Serralheria</div>
        </div>
        </section>

        <!--<section class="main-layout">
            <div id="search">
                 tabela comentada mantida 
            </div>
        </section>-->
    
</main>
<a class="whatsapp-link"
   href="https://wa.me/554499286407?text=Olá%20gostaria%20de%20um%20orçamento"
   target="_blank">
   <i class="fa fa-whatsapp"></i>
</a>

<section class="about" id="about"> 
    <h2 class="title">- Clientes atendidos pela Torno Master -</h2>

    <div class="row"></div>

    <div class="content">
        <p>
            Com mais de 10 anos de experiência no mercado, a Torno Master atua no segmento de tornearia mecânica,
            retífica e usinagem de peças sob medida. Localizada em Umuarama – PR, nossa empresa se destaca pela
            qualidade dos serviços, mão de obra especializada e equipamentos modernos, garantindo soluções
            eficientes para clientes de toda a região.
        </p>
    </div>
</section>

   <!-- SEPARADOR VISUAL -->
<div class="separador">
    <span></span>
    <i class="fa-solid fa-gears"></i>
    <span></span>
</div>

<section class="review" id="review">
    <h2 class="title">Soluções e Serviços</h2>

    <div class="box-container">
        <div class="texto-servicos">
            <p>
                Oferecemos serviços completos de tornearia mecânica, incluindo usinagem de eixos, buchas,
                flanges, pinos e peças especiais. Atendemos demandas industriais, automotivas e agrícolas,
                sempre com rigor técnico, precisão dimensional e acabamento de alto nível, assegurando
                durabilidade e desempenho das peças produzidas.
            </p>
        </div>
    </div>

   
</section>

<video src="../video.html/videotorno3.mp4" controls
height="500" width="700px"muded>
<source src="../video.html/videotorno3.mp4">
<source src="../video.html/videotorno3.mkv">
<source src="../video.html/videotorno3.mov">
</video>
<video src="../video.html/videotorno 01.mp4" controls
height="400" width="600px"muded>
<source src="../video.html/videotorno 01.mp4">

<source src="../video.html/videotorno 01.mkv">
<source src="../video.html/videotorno 01.mov">
</video>
<video src="../video.html/videotorno5.mp4" controls
height="500" width="600px"muded>
<source src="../video.html/videotorno5.mp4">
<source src="../video.html/videotorno5.mkv">
<source src="../video.html/videotorno5.mov">
</video>
<h3 class="subtitulo">
        Mais de 10 anos de experiência em usinagem, retífica e fabricação de peças sob medida
    </h3>

<footer>
    <address>
Av. Angelo Moreira da Fonseca, 2679 – Parque Danielle<br>
Umuarama – PR – CEP 87506-370<br>
Telefone: (44) 3622-7861
</address>
</footer>



    

<script>
document.addEventListener("DOMContentLoaded", function () {

    /* ===== SLIDER ===== */
    const prevButton = document.getElementById("prev");
    const nextButton = document.getElementById("next");
    const conteiner = document.querySelector(".conteiner");

    if (conteiner && prevButton && nextButton) {
        const items = conteiner.querySelectorAll(".list .item");
        let active = 0;
        const lastPosition = items.length - 1;

        nextButton.addEventListener("click", function () {
            items[active].classList.remove("active");
            active = active + 1 > lastPosition ? 0 : active + 1;
            items[active].classList.add("active");
        });

        prevButton.addEventListener("click", function () {
            items[active].classList.remove("active");
            active = active - 1 < 0 ? lastPosition : active - 1;
            items[active].classList.add("active");
        });
    }

    /* ===== BOTÃO CONTATO (SEM CSS HOVER) ===== */
    const menuContato = document.querySelector(".menu-contato");
    const botaoContato = document.querySelector(".btn-contato");

    if (menuContato && botaoContato) {
        botaoContato.addEventListener("click", function (e) {
            e.stopPropagation();
            menuContato.classList.toggle("open");
        });

        document.addEventListener("click", function () {
            menuContato.classList.remove("open");
        });
    }

});


</script>

</body>
</html>


------------

FALE CONOSCO


<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fale Conosco | Torno Master</title>
<link
  rel="stylesheet"
  href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css"
  integrity="sha512-DTOQO9RWCH3ppGqcWaEA1BIZOC6xxalwEsw9c2QQeAIftl+Vegovlnee1c9QX4TctnWMn13TZye+giMm8e2LwA=="
  crossorigin="anonymous"
  referrerpolicy="no-referrer"/>





<style>
:root{
    --cor-primaria:#2e3969;
    --cor-secundaria:#516b8c;
    --cor-destaque:#34a6bf;
    --cor-light:#4be2f2;
}

/* RESET */
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family: Arial, Helvetica, sans-serif;
    background:#0f0f1e;
    color:#fff;
    min-height:100vh;
    display:flex;
    flex-direction:column;
}

/* ================= HEADER ================= */
header{
    background:linear-gradient(135deg,var(--cor-primaria),var(--cor-secundaria));
    position:sticky;
    top:0;
    z-index:10;
}

.slim{
    height:4px;
    background:linear-gradient(90deg,
        var(--cor-primaria),
        blue,
        var(--cor-destaque),
        aqua,
        green,
        var(--cor-light)
    );
}

.header-container{
    padding:20px 30px;
    display:flex;
    justify-content:space-between;
    align-items:center;
    gap:30px;
}

.logo-area{
    display:flex;
    gap:20px;
    align-items:center;
}

.logo-area img{
    max-height:110px;
}

.contatos-header{
    display:flex;
    flex-direction:column;
    gap:4px;
}

.contatos-header a,
.contatos-header span{
    font-size:14px;
    color:#e8f9ff;
    text-decoration:none;
}

/* MENU */
.menu-redes{
    display:flex;
    align-items:center;
    gap:25px;
}

nav ul{
    list-style:none;
    display:flex;
    gap:18px;
}

nav ul li a{
    color:#fff;
    font-weight:bold;
    text-decoration:none;
    padding:10px 18px;
    border-radius:25px;
}

nav ul li a:hover{
    background:rgba(255,255,255,.15);
}

/* BOTÃO CONTATO */
.menu-contato{
    position:relative;
}

.btn-contato{
    background:linear-gradient(135deg,var(--cor-destaque),var(--cor-light));
    color:#003344;
    border:none;
    border-radius:30px;
    padding:12px 20px;
    font-weight:bold;
    cursor:pointer;
}

.btn-contato:hover{
    background:#fff;
    color:var(--cor-primaria);
}

/* SUBMENU */
.submenu{
    position:absolute;
    top:calc(100% + 8px);
    left:0;
    background:#fff;
    min-width:220px;
    display:none;
    flex-direction:column;
    border-radius:10px;
    box-shadow:0 10px 25px rgba(0,0,0,.2);
    z-index:999;
}

.submenu a{
    padding:12px 18px;
    text-decoration:none;
    color:var(--cor-primaria);
    font-weight:bold;
}

.submenu a:hover{
    background:var(--cor-destaque);
    color:#fff;
}

.menu-contato.open .submenu{
    display:flex;
}



.redes a{
    color:var(--cor-light);
    font-size:20px;
}

/* ================= FUNDO COM CÍRCULOS ================= */
.tech-circle{
    position:fixed;
    inset:0;
    z-index:1;
    pointer-events:none;
    overflow:hidden;
}

.circle{
    position:absolute;
    border-radius:50%;
    border:2px solid rgba(0,247,255,0.35);
    box-shadow:0 0 25px rgba(0,247,255,0.25);
}

/* posições espalhadas */
.circle:nth-child(1){
    width:220px;
    height:220px;
    top:8%;
    left:6%;
}

.circle:nth-child(2){
    width:300px;
    height:300px;
    top:55%;
    left:12%;
}

.circle:nth-child(3){
    width:200px;
    height:200px;
    top:12%;
    right:8%;
}

.circle:nth-child(4){
    width:340px;
    height:340px;
    bottom:6%;
    right:5%;
}

/* ================= MAIN ================= */
main{
    flex:1;
    max-width:1200px;
    margin:80px auto;
    padding:20px;
    position:relative;
    z-index:2;
}

/* ================= FOOTER ================= */
footer{
    background:linear-gradient(135deg,var(--cor-primaria),#1f2b4d);
    color:#e6f7fb;
    padding:50px 20px;
    text-align:center;
    position:relative;
    z-index:2;
}

footer ul{
    list-style:none;
    display:flex;
    justify-content:center;
    gap:20px;
    flex-wrap:wrap;
    margin-top:20px;
}

/* RESPONSIVO */
@media(max-width:900px){
    .header-container{
        flex-direction:column;
    }
    nav ul{
        flex-wrap:wrap;
        justify-content:center;
    }
}

/* ================= CONTATO ================= */
#contato {
    padding: 80px 20px;
    background: linear-gradient(
        180deg,
        #eef5f8 0%,
        #ffffff 100%
    );
    display: flex;
    justify-content: center;
}

/* FORMULÁRIO */
#form-contato {
    width: 100%;
    max-width: 680px;
    background: #ffffff;
    padding: 45px 50px;
    border-radius: 22px;

    box-shadow:
        0 15px 35px rgba(46, 57, 105, 0.18),
        0 0 30px rgba(52, 166, 191, 0.25);

    position: relative;
    overflow: hidden;
}

/* detalhe decorativo superior */
#form-contato::before {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 6px;
    background: linear-gradient(
        90deg,
        #34a6bf,
        #4be2f2,
        #34a6bf
    );
}

/* ================= TÍTULO ================= */
#titulo-formulario {
    text-align: center;
    font-size: 1.6rem;
    line-height: 1.5;
    color: #2e3969;
    margin-bottom: 45px;
    font-weight: 700;
    position: relative;
    padding-bottom: 22px;
}

/* linha decorativa abaixo do título */
#titulo-formulario::after {
    content: "";
    position: absolute;
    bottom: 0;
    left: 50%;
    width: 120px;
    height: 4px;
    background: #34a6bf;
    transform: translateX(-50%);
    border-radius: 4px;
}

/* ================= LABELS ================= */
#form-contato label,
#form-contato legend {
    display: block;
    font-weight: 600;
    color: #516b8c;
    margin-bottom: 6px;
}

/* ================= INPUTS ================= */
#form-contato input[type="text"],
#form-contato input[type="email"],
#form-contato input[type="tel"],
#form-contato textarea {
    width: 100%;
    padding: 14px 16px;
    margin-bottom: 22px;
    border-radius: 12px;
    border: 1px solid #cddbe4;
    font-size: 1.05rem;
    font-family: inherit;
    background: #f9fcfd;

    transition: border-color 0.25s ease, box-shadow 0.25s ease;
}

/* foco */
#form-contato input:focus,
#form-contato textarea:focus {
    outline: none;
    border-color: #34a6bf;
    box-shadow: 0 0 0 3px rgba(52, 166, 191, 0.25);
    background: #ffffff;
}

/* ================= TEXTAREA ================= */
#form-contato textarea {
    min-height: 150px;
    resize: vertical;
}

/* ================= RADIO ================= */
#radio-cliente {
    border: none;
    margin-bottom: 30px;
    padding: 0;
}

#radio-cliente legend {
    margin-bottom: 12px;
}

#radio-cliente input[type="radio"] {
    margin-right: 6px;
    accent-color: #34a6bf;
}

#radio-cliente label {
    display: inline-block;
    margin-right: 20px;
    font-weight: 500;
    color: #2e3969;
}

/* ================= BOTÃO ================= */
#btn-enviar {
    width: 100%;
    padding: 18px;
    margin-top: 10px;

    border: none;
    border-radius: 40px;

    background: linear-gradient(
        135deg,
        #34a6bf,
        #4be2f2
    );

    color: #ffffff;
    font-size: 1.25rem;
    font-weight: 700;
    letter-spacing: 0.5px;
    cursor: pointer;

    box-shadow:
        0 0 18px rgba(52, 166, 191, 0.7),
        0 0 40px rgba(75, 226, 242, 0.6);

    transition:
        transform 0.25s ease,
        box-shadow 0.25s ease,
        background 0.25s ease;
}

/* hover */
#btn-enviar:hover {
    transform: translateY(-2px);

    background: linear-gradient(
        135deg,
        #2e3969,
        #516b8c
    );

    box-shadow:
        0 0 22px rgba(46, 57, 105, 0.8),
        0 0 45px rgba(52, 166, 191, 0.9);
}

/* clique */
#btn-enviar:active {
    transform: scale(0.97);
}

/* ================= RESPONSIVO ================= */
@media (max-width: 600px) {
    #form-contato {
        padding: 35px 25px;
    }

    #titulo-formulario {
        font-size: 1.35rem;
    }
}

.menu-redes {
    display: flex;
    align-items: center;
    gap: 25px;
    margin: 0 auto;

}    


.whatsapp-float {
    position: fixed;
    bottom: 25px;
    right: 25px;
    width: 64px;
    height: 64px;
    background: #25D366;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #fff;
    font-size: 34px;
    text-decoration: none;
    box-shadow: 0 0 18px rgba(37, 211, 102, 0.8);
    z-index: 9999;
    animation: pulse 1.8s infinite;
}

.whatsapp-float:hover {
    background: #1ebe5d;
    transform: scale(1.08);
}

@keyframes pulse {
    0% {
        box-shadow: 0 0 0 0 rgba(37, 211, 102, 0.7);
    }
    70% {
        box-shadow: 0 0 0 25px rgba(37, 211, 102, 0);
    }
    100% {
        box-shadow: 0 0 0 0 rgba(37, 211, 102, 0);
    }
}


</style>
</head>

<body>

<header>
    <div class="slim"></div>
    <div class="header-container">
        <div class="logo-area">
            <img src="../imagem.html/logo101.PNG" alt="Torno Master">
            <div class="contatos-header">
                <a href="tel:+554436227861">Tel: (44) 3622-7861</a>
                <a href="tel:+5541999614421">Cel: (41) 9 99286-407</a>
                <span><i class="fa-solid fa-location-dot"></i></i> Av. Angelo Moreira da Fonseca, 2679 – Umuarama/PR</span>
            </div>
        </div>

        <div class="menu-redes">
            <nav>
                <ul>
                    <li><a href="../index.html">Home</a></li>
                    <li><a href="#">Sobre Nós</a></li>
                    <li><a href="#">Galeria</a></li>
                    <li><a href="#">Serviços</a></li>
                    <li class="menu-contato">
                        <button class="btn-contato">Contato ▾</button>
                        <div class="submenu">
                            <a href="../contatos/fale_conosco.html">Fale Conosco</a>
                            <a href="../contatos/localizacao.html">Localização</a>
                            <a href="../index.html">Voltar ao início</a>
                        </div>
                    </li>
                </ul>
            </nav>
            <div class="redes">
                <i class="fa-brands fa-instagram"></i>
                <i class="fa-brands fa-youtube"></i>
            </div>
        </div>
    </div>
</header>

<!-- FUNDO -->
<div class="tech-circle">
    <div class="circle"></div>
    <div class="circle"></div>
    <div class="circle"></div>
    <div class="circle"></div>
</div>

<main>
    <section id="contato">
        <form id="form-contato">

            <h2 id="titulo-formulario">
                 Envie sua mensagem aqui em nosso Whatsap e um de nossos especialistas entrará em contato.<br>
                 Whats - (44) 99286-407
            </h2>

            <!-- NOME -->
            <label for="nome">Nome *</label>
            <input 
                type="text"
                id="nome"
                name="nome"
                placeholder="Digite seu nome"
                required
            >

            <!-- SOBRENOME -->
            <label for="sobrenome">Sobrenome *</label>
            <input 
                type="text"
                id="sobrenome"
                name="sobrenome"
                placeholder="Digite seu sobrenome"
                required
            >

            <!-- TELEFONE -->
            <label for="telefone">Telefone *</label>
            <input 
                type="tel"
                id="telefone"
                name="telefone"
                placeholder="(44) 99999-9999"
                required
            >

            <!-- EMAIL -->
            <label for="email">E-mail *</label>
            <input 
                type="email"
                id="email"
                name="email"
                placeholder="Digite seu e-mail"
                required
            >

            <!-- RADIO -->
            <fieldset id="radio-cliente">
                <legend>Você já conhece nossos serviços?</legend>

                <input 
                    type="radio"
                    id="cliente_sim"
                    name="cliente"
                    value="ja_conhece"
                    required
                >
                <label for="cliente_sim">Já conheço os serviços</label>

                <br>

                <input 
                    type="radio"
                    id="cliente_nao"
                    name="cliente"
                    value="nao_conhece"
                >
                <label for="cliente_nao">Ainda não conheço a Torno Master</label>
            </fieldset>

            <!-- MENSAGEM -->
            <label for="mensagem">Deixe-nos uma mensagem *</label>
            <textarea 
                id="mensagem"
                name="mensagem"
                placeholder="Escreva sua mensagem aqui..."
                required
            ></textarea>

            <!-- BOTÃO -->
            <button type="submit" id="btn-enviar">
                <i class="fa-brands fa-whatsapp"></i>
                Enviar Mensagem
            </button>

        </form>
    </section>
</main>



<footer>
    <div class="slim"></div>
    <p>Torno Master Ltda – Engenharia e Tornearia</p>
    <ul>
        <li>Tornearia Mecânica</li>
        <li>Retífica</li>
        <li>Metalúrgica</li>
        <li>Soldas</li>
        <li>Serviços Sob Encomenda</li>
    </ul>
</footer>

<!-- ================= MENU CONTATO ================= -->
<script>
document.addEventListener("DOMContentLoaded", function () {
    const menuContato = document.querySelector(".menu-contato");
    const btnContato = document.querySelector(".btn-contato");

    if (menuContato && btnContato) {
        btnContato.addEventListener("click", function (e) {
            e.stopPropagation();
            menuContato.classList.toggle("open");
        });

        document.addEventListener("click", function () {
            menuContato.classList.remove("open");
        });
    }
});
</script>

<!-- ================= ENVIO PARA WHATSAPP ================= -->
<script>
document.getElementById("form-contato").addEventListener("submit", function(e) {
    e.preventDefault();

    const nome = document.getElementById("nome").value;
    const sobrenome = document.getElementById("sobrenome").value;
    const telefone = document.getElementById("telefone").value;
    const email = document.getElementById("email").value;
    const mensagem = document.getElementById("mensagem").value;

    const clienteSelecionado = document.querySelector('input[name="cliente"]:checked');
    const cliente = clienteSelecionado ? clienteSelecionado.value : "Não informado";

    const texto =
`📌 *Novo contato - Torno Master*

👤 Nome: ${nome} ${sobrenome}
📞 Telefone: ${telefone}
📧 Email: ${email}
🛠️ Conhece os serviços?: ${cliente === "ja_conhece" ? "Já conhece" : "Ainda não conhece"}

💬 Mensagem:
${mensagem}`;

    const numeroWhats = "554499286407";
    const url = `https://wa.me/${numeroWhats}?text=${encodeURIComponent(texto)}`;

    window.open(url, "_blank");
});
</script>

<!-- ================= ANIMAÇÃO AO SCROLL ================= -->
<script>
const form = document.getElementById("form-contato");

function animarFormulario() {
    if (!form) return;

    const posicao = form.getBoundingClientRect().top;
    const tela = window.innerHeight * 0.85;

    if (posicao < tela) {
        form.classList.add("ativo");
    }
}

window.addEventListener("scroll", animarFormulario);
animarFormulario();
</script>
<a
    href="https://wa.me/554499286407?text=Olá! Gostaria de um orçamento."
    class="whatsapp-float"
    target="_blank"
    aria-label="Fale conosco no WhatsApp"
>
    <i class="fa-brands fa-whatsapp"></i>
</a>
</body>
</html>


-----------

LOCALOIZAÇÃO


<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Localização | Torno Master</title>

<link rel="stylesheet"
href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css"
crossorigin="anonymous" referrerpolicy="no-referrer"/>

<style>
/* ================= VARIÁVEIS ================= */
:root{
    --cor-primaria:#2e3969;
    --cor-secundaria:#516b8c;
    --cor-destaque:#34a6bf;
    --cor-light:#4be2f2;
}

/* RESET */
*{margin:0;padding:0;box-sizing:border-box;}

body{
    font-family:Arial, Helvetica, sans-serif;
    background:#0f0f1e;
    color:#fff;
    min-height:100vh;
    display:flex;
    flex-direction:column;
}

/* ================= HEADER ================= */
header{
    background:linear-gradient(135deg,var(--cor-primaria),var(--cor-secundaria));
    position:sticky;
    top:0;
    z-index:10;
}

.slim{
    height:4px;
    background:linear-gradient(90deg,
        var(--cor-primaria),
        blue,
        var(--cor-destaque),
        aqua,
        green,
        var(--cor-light)
    );
}

.header-container{
    padding:20px 30px;
    display:flex;
    justify-content:space-between;
    align-items:center;
    gap:30px;
    flex-wrap:wrap;
}

.logo-area{
    display:flex;
    gap:20px;
    align-items:center;
}

.logo-area img{max-height:110px;}

.contatos-header{
    display:flex;
    flex-direction:column;
    gap:4px;
}

.contatos-header a,
.contatos-header span{
    font-size:14px;
    color:#e8f9ff;
    text-decoration:none;
}

/* MENU */
.menu-redes{
    display:flex;
    align-items:center;
    gap:25px;
    margin:0 auto;
}

nav ul{
    list-style:none;
    display:flex;
    gap:18px;
    flex-wrap:wrap;
}

nav ul li a{
    color:#fff;
    font-weight:bold;
    text-decoration:none;
    padding:10px 18px;
    border-radius:25px;
}

nav ul li a:hover{background:rgba(255,255,255,.15);}

/* CONTATO */
.menu-contato{position:relative;}

.btn-contato{
    background:linear-gradient(135deg,var(--cor-destaque),var(--cor-light));
    color:#003344;
    border:none;
    border-radius:30px;
    padding:12px 20px;
    font-weight:bold;
    cursor:pointer;
}

.btn-contato:hover{background:#fff;color:var(--cor-primaria);}

.submenu{
    position:absolute;
    top:calc(100% + 8px);
    left:0;
    background:#fff;
    min-width:220px;
    display:none;
    flex-direction:column;
    border-radius:10px;
    box-shadow:0 10px 25px rgba(0,0,0,.2);
    z-index:999;
}

.submenu a{
    padding:12px 18px;
    text-decoration:none;
    color:var(--cor-primaria);
    font-weight:bold;
}

.submenu a:hover{background:var(--cor-destaque);color:#fff;}

.menu-contato.open .submenu{display:flex;}

.redes a{color:var(--cor-light);font-size:20px;}

/* ================= FUNDO ================= */
.tech-circle{
    position:fixed;
    inset:0;
    z-index:1;
    pointer-events:none;
}

.circle{
    position:absolute;
    border-radius:50%;
    border:2px solid rgba(0,247,255,.35);
    box-shadow:0 0 25px rgba(0,247,255,.25);
}

.circle:nth-child(1){width:220px;height:220px;top:8%;left:6%;}
.circle:nth-child(2){width:300px;height:300px;top:55%;left:12%;}
.circle:nth-child(3){width:200px;height:200px;top:12%;right:8%;}
.circle:nth-child(4){width:340px;height:340px;bottom:6%;right:5%;}

/* ================= MAIN ================= */
main{
    flex:1;
    max-width:1200px;
    margin:80px auto;
    padding:20px;
    position:relative;
    z-index:2;
}

/* ================= CARDS ================= */
.info-section{
    display:flex;
    gap:40px;
    justify-content:center;
    flex-wrap:wrap;
}

.info-card{
    width:360px;
    padding:30px;
    border-radius:20px;
    background:linear-gradient(135deg,rgba(46,57,105,.9),rgba(81,107,140,.9));
    box-shadow:0 10px 30px rgba(0,0,0,.5);
    transition:.4s;
}

.info-card:hover{
    transform:translateY(-10px);
    box-shadow:0 20px 45px rgba(75,226,242,.6);
}

.info-card h2{
    color:var(--cor-light);
    margin-bottom:15px;
    display:flex;
    gap:10px;
}

.info-card a{
    color:var(--cor-light);
    text-decoration:none;
}

/* ================= FORMULÁRIO ================= */
#localizacao-contato{
    margin-top:80px;
    display:flex;
    justify-content:center;
}

#form-localizacao{
    max-width:600px;
    width:100%;
    padding:35px;
    border-radius:18px;
    background:linear-gradient(145deg,var(--cor-primaria),#1b254d);
}

#form-localizacao h2{text-align:center;color:var(--cor-light);}
#form-localizacao label{margin-top:12px;}
#form-localizacao input,
#form-localizacao textarea{
    width:100%;
    padding:12px;
    border-radius:10px;
    border:none;
    margin-top:5px;
}

#form-localizacao button{
    margin-top:20px;
    width:100%;
    padding:14px;
    border-radius:30px;
    border:none;
    font-weight:bold;
    cursor:pointer;
}

/* ================= FOOTER ================= */
footer{
    background:linear-gradient(135deg,var(--cor-primaria),#1f2b4d);
    padding:50px 20px;
    text-align:center;
}

/* ================= BOTÃO WHATSAPP FLUTUANTE ================= */
.whatsapp-float{
    position:fixed;
    bottom:25px;
    right:25px;
    width:64px;
    height:64px;
    background:#25D366;
    border-radius:50%;
    display:flex;
    align-items:center;
    justify-content:center;
    color:#fff;
    font-size:34px;
    text-decoration:none;
    z-index:9999;

    box-shadow:
        0 0 0 rgba(37,211,102,.7);

    animation:pulse-whats 1.8s infinite;
}

/* HOVER */
.whatsapp-float:hover{
    transform:scale(1.08);
    box-shadow:0 0 25px rgba(37,211,102,.9);
}

/* ANIMAÇÃO PULSANTE */
@keyframes pulse-whats{
    0%{
        box-shadow:0 0 0 0 rgba(37,211,102,.7);
    }
    70%{
        box-shadow:0 0 0 25px rgba(37,211,102,0);
    }
    100%{
        box-shadow:0 0 0 0 rgba(37,211,102,0);
    }
}


</style>
</head>

<body>

<header>
    <div class="slim"></div>
    <div class="header-container">
        <div class="logo-area">
            <img src="../imagem.html/logo101.PNG" alt="Torno Master">
            <div class="contatos-header">
                <a href="tel:+554436227861">Tel: (44) 3622-7861</a>
                <a href="tel:+5541999614421">Cel: (41) 9 9961-4421</a>
                <span><i class="fa-solid fa-location-dot"></i>Av. Angelo Moreira da Fonseca, 2679 – Umuarama/PR</span>
            </div>
        </div>

        <div class="menu-redes">
            <nav>
                <ul>
                    <li><a href="../index.html">Home</a></li>
                    <li><a href="#">Sobre Nós</a></li>
                    <li><a href="#">Galeria</a></li>
                    <li><a href="#">Serviços</a></li>
                    <li class="menu-contato">
                        <button class="btn-contato">Contato ▾</button>
                        <div class="submenu">
                            <a href="../contatos/fale_conosco.html">Fale Conosco</a>
                            <a href="../contatos/localizacao.html">Localização</a>
                            <a href="../index.html">Voltar ao início</a>
                        </div>
                    </li>
                </ul>
            </nav>
           <div class="redes">
              <a href="#"><i class="fa-brands fa-instagram"></i></a>
              <a href="#"><i class="fa-brands fa-youtube"></i></a>
           </div>
        </div>
    </div>
</header>

<!-- FUNDO -->
<div class="tech-circle">
    <div class="circle"></div>
    <div class="circle"></div>
    <div class="circle"></div>
    <div class="circle"></div>
</div>

<main>
    <section class="info-section">

    <div class="info-card endereco">
        <h2><i class="fa-solid fa-location-dot"></i> Endereço</h2>

        <address>
            Av. Angelo Moreira da Fonseca, 2679 – Parque Danielle<br>
            Umuarama – PR – CEP 87506-370<br><br>
            <strong>Telefone:</strong> (44) 3622-7861
        </address>
    </div>

    <div class="info-card contato">
        <h2><i class="fa-solid fa-phone"></i> Matriz Umuarama</h2>

        <p>(44) 3622-7861</p>
        <p>whats - (44) - 99286-407</p>
        <p>
            <i class="fa-solid fa-envelope"></i>
            <a href="tornomaster@gmail.com">
                contato@tornomaster.com
            </a>
        </p>
    </div>

</section>

<section id="localizacao-contato">

    <form id="form-localizacao">

        <h2>
            <i class="fa-brands fa-whatsapp"></i>
            Fale Conosco – Localização
        </h2>

        <p class="descricao-form">
            Não encontrou o que procurava? Envie sua mensagem pelo WhatsApp e nossa equipe entrará em contato
            <br>
            <strong>WhatsApp: (44) 99286-407</strong>
        </p>

        <div class="campo">
            <label for="nome">Nome *</label>
            <input type="text" id="nome" placeholder="Digite seu nome" required>
        </div>

        <div class="campo">
            <label for="sobrenome">Sobrenome *</label>
            <input type="text" id="sobrenome" placeholder="Digite seu sobrenome" required>
        </div>

        <div class="campo">
            <label for="telefone">Telefone *</label>
            <input type="tel" id="telefone" placeholder="(44) 99999-9999" required>
        </div>

        <div class="campo">
            <label for="email">E-mail *</label>
            <input type="email" id="email" placeholder="Digite seu e-mail" required>
        </div>

        <div class="campo">
            <label for="mensagem">Mensagem *</label>
            <textarea id="mensagem" placeholder="Escreva sua mensagem..." required></textarea>
        </div>

        <button type="submit">
            <i class="fa-brands fa-whatsapp"></i>
            Enviar Mensagem
        </button>

    </form>

</section>
    
    
</main>

<footer>
    <div class="slim"></div>
    <p>Torno Master Ltda – Engenharia e Tornearia</p>
    <ul>
        <li>Tornearia Mecânica</li>
        <li>Retífica</li>
        <li>Metalúrgica</li>
        <li>Soldas</li>
        <li>Serviços Sob Encomenda</li>
    </ul>
</footer>

<script>
document.addEventListener("DOMContentLoaded", function () {
    const menuContato = document.querySelector(".menu-contato");
    const btnContato = document.querySelector(".btn-contato");

    btnContato.addEventListener("click", function (e) {
        e.stopPropagation();
        menuContato.classList.toggle("open");
    });

    document.addEventListener("click", function () {
        menuContato.classList.remove("open");
    });
});
</script>


<script>
document.querySelectorAll('.info-card').forEach(card=>{
    card.addEventListener('mousemove', e=>{
        const rect = card.getBoundingClientRect();
        const x = e.clientX - rect.left;
        const y = e.clientY - rect.top;

        card.style.setProperty(
            '--glow',
            `radial-gradient(circle at ${x}px ${y}px,
            rgba(75,226,242,.35), transparent 60%)`
        );
    });
});
</script>

<script>
document.getElementById("form-localizacao").addEventListener("submit", function(e){
    e.preventDefault();

    const nome = document.getElementById("nome").value;
    const sobrenome = document.getElementById("sobrenome").value;
    const telefone = document.getElementById("telefone").value;
    const email = document.getElementById("email").value;
    const mensagem = document.getElementById("mensagem").value;

    const texto = `Olá! Gostaria de informações.\n\nNome: ${nome} ${sobrenome}\nTelefone: ${telefone}\nE-mail: ${email}\nMensagem: ${mensagem}`;

    const url = `https://wa.me/554499286407?text=${encodeURIComponent(texto)}`;
    window.open(url, "_blank");
});
</script>


<a
  href="https://wa.me/554499286407?text=Olá! Gostaria de um orçamento."
  class="whatsapp-float"
  target="_blank"
  aria-label="Fale conosco no WhatsApp"
>
  <i class="fa-brands fa-whatsapp"></i>
</a> 
 <a
  href="https://wa.me/554499286407?text=Olá! Gostaria de um orçamento."
  class="whatsapp-float"
  target="_blank"
  aria-label="Fale conosco no WhatsApp"
>
  <i class="fa-brands fa-whatsapp"></i>
</a>

</body>
</html>
-------------

