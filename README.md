<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>List Nokos KKJI 2026</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --accent: #38bdf8;
      --text: #e2e8f0;
      --muted: #94a3b8;
      --green: #4ade80;
      --border: #334155;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Inter', 'Segoe UI', sans-serif;
      background: var(--bg);
      color: var(--text);
      padding: 16px;
      line-height: 1.5;
    }
   .container {
      max-width: 900px;
      margin: 0 auto;
    }
    header {
      text-align: center;
      margin: 20px 0 30px 0;
    }
    h1 {
      color: var(--accent);
      font-size: 28px;
      margin-bottom: 6px;
    }
   .subtitle {
      color: var(--muted);
      font-size: 14px;
    }
   .toolbar {
      display: flex;
      gap: 12px;
      margin-bottom: 20px;
      flex-wrap: wrap;
    }
    #search {
      flex: 1;
      padding: 12px 16px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 8px;
      color: var(--text);
      font-size: 15px;
      min-width: 200px;
    }
    #search:focus {
      outline: 2px solid var(--accent);
      border-color: transparent;
    }
   .sort-btn {
      padding: 12px 18px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 8px;
      color: var(--text);
      cursor: pointer;
    }
   .sort-btn:hover { background: #283447; }
    table {
      width: 100%;
      border-collapse: collapse;
      background: var(--card);
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 4px 20px rgba(0,0,0,0.25);
    }
    th, td {
      padding: 14px 16px;
      text-align: left;
      border-bottom: 1px solid var(--border);
    }
    th {
      background: #283447;
      color: var(--accent);
      font-weight: 600;
      font-size: 14px;
    }
    tbody tr:hover { background: #283447; }
   .bendera { font-size: 22px; margin-right: 8px; }
   .harga { color: var(--green); font-weight: 600; }
   .copy-btn {
      padding: 6px 10px;
      background: var(--border);
      border: none;
      border-radius: 6px;
      color: var(--text);
      cursor: pointer;
      font-size: 13px;
      margin-left: 8px;
    }
   .copy-btn:hover { background: var(--accent); color: var(--bg); }
   .kode-cell { display: flex; align-items: center; }
    footer {
      text-align: center;
      margin-top: 30px;
      color: var(--muted);
      font-size: 13px;
    }
    @media (max-width: 640px) {
      th, td { padding: 12px 10px; font-size: 14px; }
     .bendera { font-size: 18px; }
      h1 { font-size: 24px; }
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>LIST NOKOS KKJI</h1>
      <p class="subtitle">Update 2026 - Klik kode buat copy otomatis</p>
    </header>

    <div class="toolbar">
      <input type="text" id="search" placeholder="Cari negara... misal: Japan">
      <button class="sort-btn" onclick="sortByPrice()">Urut Harga ↓</button>
    </div>

    <table id="nokosTable">
      <thead>
        <tr>
          <th>Negara</th>
          <th>Kode</th>
          <th>Harga</th>
        </tr>
      </thead>
      <tbody>
        <tr><td><span class="bendera">🇦🇷</span>Argentina</td><td class="kode-cell">+54<button class="copy-btn" onclick="copyCode('+54')">Copy</button></td><td class="harga" data-price="10">10k</td></tr>
        <tr><td><span class="bendera">🇦🇺</span>Australia</td><td class="kode-cell">+61<button class="copy-btn" onclick="copyCode('+61')">Copy</button></td><td class="harga" data-price="25">25k</td></tr>
        <tr><td><span class="bendera">🇧🇷</span>Brasil</td><td class="kode-cell">+55<button class="copy-btn" onclick="copyCode('+55')">Copy</button></td><td class="harga" data-price="35">35k</td></tr>
        <tr><td><span class="bendera">🇨🇦</span>Canada</td><td class="kode-cell">+1<button class="copy-btn" onclick="copyCode('+1')">Copy</button></td><td class="harga" data-price="15">15k</td></tr>
        <tr><td><span class="bendera">🇨🇳</span>China</td><td class="kode-cell">+86<button class="copy-btn" onclick="copyCode('+86')">Copy</button></td><td class="harga" data-price="60">60k</td></tr>
        <tr><td><span class="bendera">🇪🇬</span>Egypt</td><td class="kode-cell">+20<button class="copy-btn" onclick="copyCode('+20')">Copy</button></td><td class="harga" data-price="20">20k</td></tr>
        <tr><td><span class="bendera">🇫🇷</span>France</td><td class="kode-cell">+33<button class="copy-btn" onclick="copyCode('+33')">Copy</button></td><td class="harga" data-price="55">55k</td></tr>
        <tr><td><span class="bendera">🇩🇪</span>Germany</td><td class="kode-cell">+49<button class="copy-btn" onclick="copyCode('+49')">Copy</button></td><td class="harga" data-price="10">10k</td></tr>
        <tr><td><span class="bendera">🇭🇰</span>Hong Kong</td><td class="kode-cell">+852<button class="copy-btn" onclick="copyCode('+852')">Copy</button></td><td class="harga" data-price="70">70k</td></tr>
        <tr><td><span class="bendera">🇮🇳</span>India</td><td class="kode-cell">+91<button class="copy-btn" onclick="copyCode('+91')">Copy</button></td><td class="harga" data-price="8">8k</td></tr>
        <tr><td><span class="bendera">🇮🇩</span>Indonesia</td><td class="kode-cell">+62<button class="copy-btn" onclick="copyCode('+62')">Copy</button></td><td class="harga" data-price="6">6k</td></tr>
        <tr><td><span class="bendera">🇮🇹</span>Italy</td><td class="kode-cell">+39<button class="copy-btn" onclick="copyCode('+39')">Copy</button></td><td class="harga" data-price="15">15k</td></tr>
        <tr><td><span class="bendera">🇯🇵</span>Japan</td><td class="kode-cell">+81<button class="copy-btn" onclick="copyCode('+81')">Copy</button></td><td class="harga" data-price="40">40k</td></tr>
        <tr><td><span class="bendera">🇲🇾</span>Malaysia</td><td class="kode-cell">+60<button class="copy-btn" onclick="copyCode('+60')">Copy</button></td><td class="harga" data-price="6">6k</td></tr>
        <tr><td><span class="bendera">🇲🇽</span>Mexico</td><td class="kode-cell">+52<button class="copy-btn" onclick="copyCode('+52')">Copy</button></td><td class="harga" data-price="30">30k</td></tr>
        <tr><td><span class="bendera">🇳🇱</span>Netherlands</td><td class="kode-cell">+31<button class="copy-btn" onclick="copyCode('+31')">Copy</button></td><td class="harga" data-price="30">30k</td></tr>
        <tr><td><span class="bendera">🇳🇬</span>Nigeria</td><td class="kode-cell">+234<button class="copy-btn" onclick="copyCode('+234')">Copy</button></td><td class="harga" data-price="15">15k</td></tr>
        <tr><td><span class="bendera">🇵🇭</span>Philippines</td><td class="kode-cell">+63<button class="copy-btn" onclick="copyCode('+63')">Copy</button></td><td class="harga" data-price="7">7k</td></tr>
        <tr><td><span class="bendera">🇵🇱</span>Poland</td><td class="kode-cell">+48<button class="copy-btn" onclick="copyCode('+48')">Copy</button></td><td class="harga" data-price="10">10k</td></tr>
        <tr><td><span class="bendera">🇷🇴</span>Romania</td><td class="kode-cell">+40<button class="copy-btn" onclick="copyCode('+40')">Copy</button></td><td class="harga" data-price="15">15k</td></tr>
        <tr><td><span class="bendera">🇷🇺</span>Russia</td><td class="kode-cell">+7<button class="copy-btn" onclick="copyCode('+7')">Copy</button></td><td class="harga" data-price="7">7k</td></tr>
        <tr><td><span class="bendera">🇸🇦</span>Saudi Arabia</td><td class="kode-cell">+966<button class="copy-btn" onclick="copyCode('+966')">Copy</button></td><td class="harga" data-price="10">10k</td></tr>
        <tr><td><span class="bendera">🇸🇬</span>Singapore</td><td class="kode-cell">+65<button class="copy-btn" onclick="copyCode('+65')">Copy</button></td><td class="harga" data-price="10">10k</td></tr>
        <tr><td><span class="bendera">🇿🇦</span>South Africa</td><td class="kode-cell">+27<button class="copy-btn" onclick="copyCode('+27')">Copy</button></td><td class="harga" data-price="10">10k</td></tr>
        <tr><td><span class="bendera">🇰🇷</span>South Korea</td><td class="kode-cell">+82<button class="copy-btn" onclick="copyCode('+82')">Copy</button></td><td class="harga" data-price="35">35k</td></tr>
        <tr><td><span class="bendera">🇪🇸</span>Spain</td><td class="kode-cell">+34<button class="copy-btn" onclick="copyCode('+34')">Copy</button></td><td class="harga" data-price="60">60k</td></tr>
        <tr><td><span class="bendera">🇹🇭</span>Thailand</td><td class="kode-cell">+66<button class="copy-btn" onclick="copyCode('+66')">Copy</button></td><td class="harga" data-price="6">6k</td></tr>
        <tr><td><span class="bendera">🇹🇷</span>Turkey</td><td class="kode-cell">+90<button class="copy-btn" onclick="copyCode('+90')">Copy</button></td><td class="harga" data-price="17">17k</td></tr>
        <tr><td><span class="bendera">🇦🇪</span>UAE</td><td class="kode-cell">+971<button class="copy-btn" onclick="copyCode('+971')">Copy</button></td><td class="harga" data-price="18">18k</td></tr>
        <tr><td><span class="bendera">🇺🇦</span>Ukraine</td><td class="kode-cell">+380<button class="copy-btn" onclick="copyCode('+380')">Copy</button></td><td class="harga" data-price="7">7k</td></tr>
        <tr><td><span class="bendera">🇬🇧</span>United Kingdom</td><td class="kode-cell">+44<button class="copy-btn" onclick="copyCode('+44')">Copy</button></td><td class="harga" data-price="20">20k</td></tr>
        <tr><td><span class="bendera">🇺🇸</span>United States</td><td class="kode-cell">+1<button class="copy-btn" onclick="copyCode('+1')">Copy</button></td><td class="harga" data-price="15">15k</td></tr>
        <tr><td><span class="bendera">🇻🇳</span>Vietnam</td><td class="kode-cell">+84<button class="copy-btn" onclick="copyCode('+84')">Copy</button></td><td class="harga" data-price="5">5k</td></tr>
      </tbody>
    </table>

    <footer>
      *Harga sewaktu-waktu bisa berubah. Generated 2026.
    </footer>
  </div>

  <script>
    // Fitur Search
    document.getElementById('search').addEventListener('input', function(e) {
      const keyword = e.target.value.toLowerCase();
      const rows = document.querySelectorAll('#nokosTable tbody tr');
      rows.forEach(row => {
        const negara = row.cells[0].textContent.toLowerCase();
        row.style.display = negara.includes(keyword)? '' : 'none';
      });
    });

    // Fitur Copy Kode
    function copyCode(kode) {
      navigator.clipboard.writeText(kode).then(() => {
        alert('Kode ' + kode + ' berhasil dicopy!');
      });
    }

    // Fitur Sort Harga
    let ascending = true;
    function sortByPrice() {
      const tbody = document.querySelector('#nokosTable tbody');
      const rows = Array.from(tbody.querySelectorAll('tr'));
      rows.sort((a, b) => {
        const priceA = parseInt(a.querySelector('.harga').dataset.price);
        const priceB = parseInt(b.querySelector('.harga').dataset.price);
        return ascending? priceA - priceB : priceB - priceA;
      });
      ascending =!ascending;
      document.querySelector('.sort-btn').textContent = ascending? 'Urut Harga ↓' : 'Urut Harga ↑';
      rows.forEach(row => tbody.appendChild(row));
    }
  </script>
</body>
</html>
