<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Nidhi QR Page</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f5f6fa;
    }
    header {
      background: #2563eb;
      color: white;
      padding: 15px 20px;
    }
    header h1 {
      margin: 0;
      font-size: 22px;
    }
    main {
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 80vh;
    }
    .card {
      background: white;
      padding: 25px;
      width: 320px;
      border-radius: 12px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.1);
      text-align: center;
    }
    .card h2 {
      margin-top: 0;
      color: #111827;
    }
    input {
      width: 100%;
      padding: 10px;
      margin: 10px 0;
      border-radius: 6px;
      border: 1px solid #ccc;
      font-size: 16px;
    }
    button {
      width: 100%;
      padding: 10px;
      background: #2563eb;
      color: white;
      border: none;
      border-radius: 6px;
      font-size: 16px;
      cursor: pointer;
    }
    button:hover {
      background: #1e40af;
    }
    #qr {
      margin-top: 20px;
    }
    footer {
      text-align: center;
      padding: 10px;
      color: #6b7280;
      font-size: 14px;
    }
  </style>
</head>
<body>
  <header>
    <h1>Nidhi</h1>
  </header>  <main>
    <div class="card">
      <h2>Nidhi QR Page</h2>
      <p>Enter text or link to generate QR</p>
      <input type="text" id="text" placeholder="Enter text or URL" />
      <button onclick="generateQR()">Generate QR</button>
      <div id="qr"></div>
    </div>
  </main>  <footer>
    Created for Nidhi
  </footer>  <script src="https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js"></script>  <script>
    function generateQR() {
      const qrDiv = document.getElementById('qr');
      qrDiv.innerHTML = '';
      const text = document.getElementById('text').value;
      if (!text) return;
      new QRCode(qrDiv, {
        text: text,
        width: 180,
        height: 180
      });
    }
  </script></body>
</html>
