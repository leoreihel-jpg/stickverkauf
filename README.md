# stickverkauf
Stickverkauf
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bestellformular</title>
<style>
  * { box-sizing: border-box; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    background: #F4F1EA;
    margin: 0;
    padding: 24px 16px;
    color: #2C2C2A;
  }
  .card {
    max-width: 420px;
    margin: 0 auto;
    background: #ffffff;
    border-radius: 12px;
    border: 1px solid #E3E0D6;
    padding: 20px;
  }
  h1 {
    font-size: 20px;
    font-weight: 600;
    margin: 0 0 16px;
  }
  .row {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 12px 0;
    border-bottom: 1px solid #EDEAE0;
  }
  .row:last-of-type { border-bottom: none; }
  .info { flex: 1; min-width: 0; }
  .name { font-size: 14px; font-weight: 500; }
  .desc { font-size: 12px; color: #6B6A63; margin-top: 1px; }
  .price { font-size: 13px; color: #6B6A63; margin-top: 2px; }
  .qty-controls {
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .qty-controls button {
    width: 30px;
    height: 30px;
    border-radius: 6px;
    border: 1px solid #D3D1C7;
    background: #fff;
    font-size: 16px;
    cursor: pointer;
  }
  .qty-controls button:active { background: #F1EFE8; }
  .qty-val { min-width: 18px; text-align: center; font-size: 14px; }
  .total-row {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    margin-top: 16px;
    padding-top: 16px;
    border-top: 1px solid #E3E0D6;
  }
  .total-label { font-size: 14px; color: #6B6A63; }
  .total-value { font-size: 24px; font-weight: 600; }
  #orderBtn {
    display: block;
    width: 100%;
    margin-top: 16px;
    padding: 12px;
    background: #D97757;
    color: #fff;
    border: none;
    border-radius: 8px;
    font-size: 15px;
    font-weight: 500;
    text-align: center;
    text-decoration: none;
    cursor: pointer;
  }
  #orderBtn:active { opacity: 0.9; }
  #err {
    font-size: 13px;
    color: #C0392B;
    display: none;
    margin-top: 8px;
    text-align: center;
  }
  #thanks {
    display: none;
    text-align: center;
    margin-top: 16px;
    padding: 14px;
    background: #EAF3DE;
    border-radius: 8px;
    font-size: 14px;
    color: #27500A;
  }
  .questions {
    max-width: 420px;
    margin: 16px auto 0;
    background: #ffffff;
    border-radius: 12px;
    border: 1px solid #E3E0D6;
    padding: 20px;
    text-align: center;
  }
  .questions p {
    font-size: 14px;
    color: #6B6A63;
    margin: 0 0 12px;
  }
  #questionBtn {
    display: block;
    width: 100%;
    padding: 12px;
    background: #fff;
    color: #2C2C2A;
    border: 1px solid #D3D1C7;
    border-radius: 8px;
    font-size: 15px;
    font-weight: 500;
    text-align: center;
    text-decoration: none;
    box-sizing: border-box;
  }
  #questionBtn:active { background: #F1EFE8; }
</style>
</head>
<body>
<div class="card">
  <h1>Bestellung</h1>
  <div id="shop">
    <div class="row" data-id="stick_iphone">
      <div class="info">
        <div class="name">Stick für iPhone Anschluss</div>
        <div class="desc">Lightning-Anschluss</div>
        <div class="price">20,00 €</div>
      </div>
      <div class="qty-controls">
        <button data-act="minus" data-id="stick_iphone" aria-label="Weniger Stick für iPhone Anschluss">-</button>
        <span class="qty-val" id="qty-stick_iphone">0</span>
        <button data-act="plus" data-id="stick_iphone" aria-label="Mehr Stick für iPhone Anschluss">+</button>
      </div>
    </div>
    <div class="row" data-id="stick_usbc">
      <div class="info">
        <div class="name">Stick USB-C Anschluss</div>
        <div class="desc">USB-C-Anschluss</div>
        <div class="price">25,00 €</div>
      </div>
      <div class="qty-controls">
        <button data-act="minus" data-id="stick_usbc" aria-label="Weniger Stick USB-C Anschluss">-</button>
        <span class="qty-val" id="qty-stick_usbc">0</span>
        <button data-act="plus" data-id="stick_usbc" aria-label="Mehr Stick USB-C Anschluss">+</button>
      </div>
    </div>
  </div>
  <div class="total-row">
    <span class="total-label">Gesamt</span>
    <span id="total" class="total-value">0,00 €</span>
  </div>
  <a id="orderBtn" href="mailto:stickverkauf@gmail.com">Bestellung per E-Mail senden</a>
  <p id="err">Bitte wähle mindestens ein Produkt aus.</p>
  <p id="thanks">Danke für Ihren Kauf!</p>
</div>

<div class="questions">
  <p>Haben Sie Fragen zu Ihrer Bestellung?</p>
  <a id="questionBtn" href="mailto:stickverkauf@gmail.com?subject=Frage%20zur%20Bestellung">Frage per E-Mail senden</a>
</div>

<script>
const products = [
  {id:'stick_iphone', name:'Stick für iPhone Anschluss', desc:'Lightning-Anschluss', price:20.00},
  {id:'stick_usbc', name:'Stick USB-C Anschluss', desc:'USB-C-Anschluss', price:25.00}
];
const qty = {};
products.forEach(p => qty[p.id] = 0);

function fmt(n) {
  return n.toLocaleString('de-DE', {minimumFractionDigits:2, maximumFractionDigits:2}) + ' €';
}

function attachHandlers() {
  document.querySelectorAll('#shop button').forEach(b => {
    b.addEventListener('click', () => {
      const id = b.dataset.id;
      if (b.dataset.act === 'plus') qty[id]++;
      else qty[id] = Math.max(0, qty[id] - 1);
      document.getElementById('qty-' + id).textContent = qty[id];
      updateMail();
      document.getElementById('err').style.display = 'none';
    });
  });
}

function updateMail() {
  const chosen = products.filter(p => qty[p.id] > 0);
  const total = chosen.reduce((s, p) => s + p.price * qty[p.id], 0);
  document.getElementById('total').textContent = fmt(total);
  const link = document.getElementById('orderBtn');
  if (chosen.length === 0) {
    link.setAttribute('href', 'mailto:stickverkauf@gmail.com');
    return;
  }
  const bodyLines = chosen.map(p => `${qty[p.id]}x ${p.name} - ${fmt(p.price * qty[p.id])}`);
  bodyLines.push('');
  bodyLines.push(`Gesamt: ${fmt(total)}`);
  const subject = encodeURIComponent('Meine Bestellung');
  const body = encodeURIComponent(bodyLines.join('\n'));
  link.setAttribute('href', `mailto:stickverkauf@gmail.com?subject=${subject}&body=${body}`);
}

document.getElementById('orderBtn').addEventListener('click', (e) => {
  const chosen = products.filter(p => qty[p.id] > 0);
  if (chosen.length === 0) {
    e.preventDefault();
    document.getElementById('err').style.display = 'block';
    return;
  }
  document.getElementById('thanks').style.display = 'block';
});

attachHandlers();
updateMail();
</script>
</body>
</html>

  
  
  
    
    
    
