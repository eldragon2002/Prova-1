# Prova-1
Prova prova prova prova
<!doctype html>
<html lang="it">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Negozio di Vale</title>
<style>
  body{font-family:system-ui,Arial;margin:0;padding:16px;background:#f6f6f6;color:#111}
  header{display:flex;align-items:center;gap:12px}
  h1{margin:0;font-size:20px}
  .prod{background:#fff;padding:12px;border-radius:8px;margin:12px 0;box-shadow:0 1px 4px rgba(0,0,0,0.06)}
  .prod img{max-width:100%;height:auto;border-radius:6px}
  .row{display:flex;gap:12px;flex-wrap:wrap;align-items:center}
  .info{flex:1}
  .price{font-weight:700;margin-top:8px}
  .btn{display:inline-block;padding:10px 14px;border-radius:6px;text-decoration:none;background:#111;color:#fff;margin-top:8px}
  footer{font-size:13px;color:#666;margin-top:18px}
</style>
</head>
<body>
<header>
  <img src="https://via.placeholder.com/64" alt="logo" style="border-radius:8px">
  <div>
    <h1>Negozio di Vale</h1>
    <div>Contatto rapido: <a href="https://wa.me/39TUA_NUMERO">WhatsApp</a> • Pagamenti: PayPal</div>
  </div>
</header>

<section id="products">
  <!-- PRODOTTO 1 -->
  <article class="prod">
    <div class="row">
      <img src="https://via.placeholder.com/300x200" alt="Prodotto 1" style="width:200px">
      <div class="info">
        <h2>Nome Prodotto 1</h2>
        <div>Condizioni: usato/buono. Breve descrizione: cosa include, stato, dimensioni.</div>
        <div class="price">Prezzo: €30</div>
        <a class="btn" href="https://www.paypal.me/LeonardoZorzi297" target="_blank" rel="noopener">Compra con PayPal</a>
        <div style="margin-top:8px;font-size:13px;color:#666">Spedizione: +€8 o ritiro a mano.</div>
      </div>
    </div>
  </article>

  <!-- DUPLICA QUESTO BLOCCO PER OGNI PRODOTTO -->
</section>

<footer>
  <div>Venditore occasionale — mantieni traccia delle vendite. Contatto: <a href="v92150@gmail.com">email</a></div>
</footer>
</body>
</html>
