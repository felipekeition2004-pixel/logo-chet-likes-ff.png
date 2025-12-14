<!DOCTYPE html><html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>LIKEBOOST FF</title>
  <style>
    :root{--ff-orange:#ff6a00;--ff-yellow:#ffd100;--ff-red:#ff2e2e;--ff-dark:#0b0b0b}
    body{margin:0;font-family:Arial,Helvetica,sans-serif;background:radial-gradient(1200px 600px at 50% -10%, #1a1a1a, #000);color:#fff}
    .container{max-width:420px;margin:0 auto;padding:16px}
    .card{background:linear-gradient(180deg,#0e0e0e,#070707);border:1px solid #1f1f1f;border-radius:18px;padding:16px;margin-bottom:12px;box-shadow:0 0 0 rgba(0,0,0,0)}
    h1{text-align:center;margin:10px 0;letter-spacing:1px}
    p{color:#b9b9b9;font-size:14px}
    input,button{width:100%;padding:12px;border-radius:14px;border:1px solid #2a2a2a;background:#111;color:#fff}
    input::placeholder{color:#777}
    button{cursor:pointer;margin-top:8px;background:linear-gradient(135deg,var(--ff-orange),var(--ff-yellow));border:none;color:#000;font-weight:700}
    button.secondary{background:#151515;color:#fff;border:1px solid #2a2a2a}
    button:active{transform:translateY(1px)}
    .tabs{display:flex;gap:8px;margin-bottom:12px}
    .tab{flex:1;text-align:center;padding:10px;border-radius:14px;background:#121212;border:1px solid #242424;cursor:pointer;font-weight:700}
    .tab.active{background:linear-gradient(135deg,var(--ff-red),var(--ff-orange));color:#000}
    .hidden{display:none}
    .mono{font-family:monospace;word-break:break-all}
    small{color:#8a8a8a}
    .badge{display:inline-block;padding:6px 10px;border-radius:999px;background:linear-gradient(135deg,var(--ff-red),var(--ff-orange));color:#000;font-weight:800;font-size:11px}
    .likes-box{background:radial-gradient(200px 80px at 50% 0%, #2a2a2a, #0f0f0f);border:1px dashed #2a2a2a}
      .vip{border:1px solid #5a4200;background:linear-gradient(180deg,#2a1f00,#0f0a00);box-shadow:0 0 24px rgba(255,209,0,.15)}
    .vip h2,.vip h3{color:#ffd100}
    .vip .badge{background:linear-gradient(135deg,#ffd100,#ff8c00)}
    .vip-glow{animation:vipGlow 2.2s ease-in-out infinite}
    @keyframes vipGlow{0%,100%{box-shadow:0 0 0 rgba(255,209,0,.0)}50%{box-shadow:0 0 28px rgba(255,209,0,.35)}}
  </style>
</head>
<body>
  <div class="container">
    <div style="text-align:center;margin-bottom:8px">
      <img src="logo-chet-likes-ff.png" alt="CHET LIKES FF" style="max-width:160px;width:100%;margin:0 auto" />
    </div>
    <h1>CHET LIKES FF</h1>
    <p style="text-align:center">Status, marketing e destaque para jogadores</p><div class="tabs">
  <div class="tab active" onclick="openTab('enviar')">Enviar</div>
  <div class="tab" onclick="openTab('planos')">Planos</div>
  <div class="tab" onclick="openTab('pagamento')">Pagamento</div>
  <div class="tab" onclick="openTab('admin')">Admin</div>
</div>

<div id="enviar" class="card vip vip-glow">
  <span class="badge">VIP ATIVO</span>
  <input placeholder="ID do Free Fire" />
  <div class="card" style="text-align:center;margin-top:8px">
    <p>Likes disponíveis hoje</p>
    <h2>220</h2>
  </div>
  <button onclick="alert('Likes simulados aplicados!')">Aplicar Likes</button>
</div>

<div id="planos" class="card hidden">
  <p><b>VIP Bronze</b><br/>220 likes/dia</p>
  <button>Comprar</button>
  <hr style="border-color:#222" />
  <p><b>VIP Gold</b><br/>500 likes/dia + ranking</p>
  <button>Comprar</button>
</div>

<div id="pagamento" class="card hidden">
  <p><b>Pagamento via PIX</b></p>
  <small>Chave PIX (E-mail)</small>
  <div class="card mono">felipekeition2004@gmail.com</div>
  <button onclick="copyPix()">Copiar Chave PIX</button>
  <p style="margin-top:8px"><small>Enviar comprovante</small></p>
  <input type="file" accept="image/*,.pdf" />
  <small>Ativação manual após conferência.</small>
</div>

<div id="admin" class="card hidden">
  <p><b>Login Admin</b></p>
  <input type="password" placeholder="Senha" />
  <button>Entrar</button>
  <hr style="border-color:#222" />
  <p><b>Painel Admin</b></p>
  <input placeholder="ID do Jogador" />
  <input placeholder="Plano (Bronze / Gold / Elite)" />
  <button>Ativar VIP</button>
</div>

<p style="text-align:center;margin-top:12px"><small>Likes simulados para marketing e entretenimento. Não envia likes reais no Free Fire.</small></p>

<p style="text-align:center"><small><a href="#termos" style="color:#777">Termos de Uso</a> | <a href="#politica" style="color:#777">Política de Privacidade</a></small></p>

<div id="termos" class="card">
  <h3>Termos de Uso</h3>
  <p>Ao acessar o site <b>CHET LIKES FF</b>, você concorda com os termos abaixo.</p>
  <p><b>1.</b> O serviço oferece <b>likes simulados</b>, exibidos apenas dentro desta plataforma, para fins de marketing, entretenimento e status visual.</p>
  <p><b>2.</b> Não enviamos likes reais, não acessamos contas e não interferimos no jogo Free Fire.</p>
  <p><b>3.</b> Este site não possui vínculo com a Garena.</p>
  <p><b>4.</b> Pagamentos via PIX são analisados manualmente antes da liberação de planos VIP.</p>
  <p><b>5.</b> Não há reembolso após a ativação do plano, por se tratar de serviço digital.</p>
  <p><b>6.</b> O uso indevido da plataforma pode resultar em bloqueio interno.</p>
</div>

<div id="politica" class="card">
  <h3>Política de Privacidade</h3>
  <p>O <b>CHET LIKES FF</b> respeita a sua privacidade.</p>
  <p><b>1.</b> Coletamos apenas o ID do jogador para exibição interna de status e likes simulados.</p>
  <p><b>2.</b> Comprovantes de pagamento são utilizados apenas para verificação manual.</p>
  <p><b>3.</b> Nenhuma informação é compartilhada com terceiros.</p>
  <p><b>4.</b> Não solicitamos senha de contas de jogos.</p>
  <p><b>5.</b> Os dados são armazenados apenas pelo tempo necessário para operação do serviço.</p>
</div>

  </div>  <script>
    function openTab(id){
      document.querySelectorAll('.card').forEach(c=>c.classList.add('hidden'));
      document.getElementById(id).classList.remove('hidden');
      document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));
      event.target.classList.add('active');
    }
    function copyPix(){
      navigator.clipboard.writeText('felipekeition2004@gmail.com');
      alert('Chave PIX copiada');
    }
  </script></body>
</html>
