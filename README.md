[index.html](https://github.com/user-attachments/files/28079889/index.html)

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rádio Campos Belos Digital</title>
    <style>
        * {margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif;}
        body {background-color:#eaeaea;}
        .estudio-radio, .player-radio, .programacao, .noticias-regionais, .rodape-radio {
            background:#f8f8f8; border-radius:8px; padding:20px; margin:20px auto; max-width:1100px;
            box-shadow:0 2px 5px rgba(0,0,0,0.1);
        }
        h2, h3 {color:#222;text-align:center;margin-bottom:15px;border-bottom:2px solid #e00000;padding-bottom:8px;}
        h3 {color:#e00000;font-size:18px;}
        .estudio-radio img {border-radius:6px;display:block;margin:0 auto;width:100%;height:auto;}
        .audio-player {text-align:center;margin:15px 0;padding:15px;background:#fff;border-radius:6px;border:1px solid #ddd;}
        .audio-player p {font-weight:bold;margin-bottom:10px;font-size:16px;color:#e00000;}
        iframe, audio {width:100%;max-width:450px;border-radius:4px;}
        .lista-programacao {list-style:none;padding-left:10px;}
        .lista-programacao li {padding:10px 0;border-bottom:1px solid #ddd;text-align:center;font-size:15px;}
        .lista-programacao li strong {color:#e00000;}
        .estado {margin-bottom:20px;}
        .estado ul {list-style:none;padding-left:10px;}
        .estado ul li {margin:8px 0;text-align:center;}
        .estado ul li a {color:#222;text-decoration:none;}
        .estado ul li a:hover {color:#e00000;}
        .rodape-radio {background:#222;color:#fff;text-align:center;}
        .rodape-radio h3 {color:#fff;border-bottom-color:#e00000;}
        .rodape-radio a {color:#e00000;text-decoration:none;}
    </style>
</head>
<body>

<div class="estudio-radio">
    <h2>Nosso Estúdio</h2>
    <img src="https://images.unsplash.com/photo-1598488035139-bdbb2231ce04?ixlib=rb-4.0.3&auto=format&fit=crop&w=1200&q=80" alt="Estúdio Rádio">
</div>

<div class="player-radio">
    <h2>🎧 Ouça Ao Vivo</h2>

    <!-- ✅ PLAYER 1: LINK DIRETO DA SUA HOSPEDAGEM - O QUE REALMENTE TOCA -->
    <div class="audio-player">
        <p>🔴 AO VIVO - Transmissão Oficial</p>
        <iframe 
            src="https://camposbelosdigital.wshost.com.br/player" 
            width="100%" 
            height="80" 
            frameborder="0" 
            allow="autoplay; encrypted-media">
        </iframe>
    </div>

    <!-- ✅ PLAYER 2: ÁUDIO DIRETO - LINK DE STREAM DA SUA HOST -->
    <div class="audio-player">
        <p>📻 Áudio Direto - Clique para Ouvir</p>
        <audio controls preload="auto">
            <source src="https://camposbelosdigital.wshost.com.br/stream" type="audio/mpeg">
            <source src="https://camposbelosdigital.wshost.com.br/" type="audio/mpeg">
            Seu navegador não suporta áudio.
        
        <p style="font-size:13px; margin-top:8px;">Endereço da transmissão: camposbelosdigital.wshost.com.br</p>
    </div>
</div>

<div class="programacao">
    <h2>📅 Programação</h2>
    <ul class="lista-programacao">
        <li><strong>06h às 09h</strong> | Manhã da Gente - Notícias e Músicas</li>
        <li><strong>09h às 12h</strong> | Variedades - Regional e Nacional</li>
        <li><strong>12h às 14h</strong> | Almoço com Sucesso - Entrevistas</li>
        <li><strong>14h às 18h</strong> | Tarde da Nossa Terra - Sertanejo e Forró</li>
        <li><strong>18h às 22h</strong> | Noite de Sucessos - Hits</li>
        <li><strong>22h às 00h</strong> | Serenata - Românticas</li>
    </ul>
</div>

<section class="noticias-regionais">
    <h2>📰 Notícias da Região</h2>
    <div class="estado">
        <h3>📍 Goiás</h3>
        <ul><li><a href="https://g1.globo.com/go/goias/" target="_blank">G1 Goiás</a></li></ul>
    </div>
    <div class="estado">
        <h3>📍 Tocantins</h3>
        <ul><li><a href="https://g1.globo.com/to/tocantins/" target="_blank">G1 Tocantins</a></li></ul>
    </div>
    <div class="estado">
        <h3>📍 Bahia</h3>
        <ul><li><a href="https://g1.globo.com/ba/bahia/" target="_blank">G1 Bahia</a></li></ul>
    </div>
</section>

<footer class="rodape-radio">
    <h3>Rádio Campos Belos Digital</h3>
    <p>📞 (62) 99156-6910 | 📧 edimarcardoso863@gmail.com</p>
    <p>🌐 Site oficial: https://camposbelosdigital.wshost.com.br/</p>
    <p>© 2026 | Campos Belos - Goiás</p>
</footer>

</body>
</html>
