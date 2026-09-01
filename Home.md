Welcome to the Eva-calculator-september- wiki!
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>EVA Points Calculator</title>
<style>
  body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; background: #f4f6f9; padding: 20px; }
  .container { max-width: 800px; margin: auto; background: #fff; padding: 25px; border-radius: 10px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); }
  h2 { text-align: center; color: #5a287d; margin-top: 0; }
  .section-title { background: #5a287d; color: #fff; padding: 8px 12px; font-weight: bold; border-radius: 4px; margin-top: 20px; margin-bottom: 10px; }
  table { width: 100%; border-collapse: collapse; }
  th, td { padding: 10px; text-align: left; border-bottom: 1px solid #e0e0e0; }
  th { color: #555; font-size: 14px; }
  .points-badge { display: inline-block; padding: 3px 8px; border-radius: 4px; font-weight: bold; font-size: 13px; }
  .pos { background: #e6f9ed; color: #1e7e34; }
  .neg { background: #fde8e8; color: #d92525; }
  input[type="number"] { width: 80px; padding: 6px; border: 1px solid #ccc; border-radius: 4px; font-size: 14px; text-align: center; }
  .total-card { position: sticky; bottom: 20px; background: #5a287d; color: white; padding: 15px 25px; border-radius: 8px; display: flex; justify-content: space-between; align-items: center; margin-top: 25px; font-size: 20px; font-weight: bold; }
  .subtotal { font-size: 14px; color: #666; }
</style>
</head>
<body>

<div class="container">
  <h2>EVA Points Calculator</h2>

  <div class="section-title">Deployment</div>
  <table>
    <thead><tr><th>KPI Parameter</th><th>EVA Points</th><th>Achievement (Count)</th><th>Total</th></tr></thead>
    <tbody>
      <tr><td>>=3499 Dep (Non OMC, Non-Lead)</td><td><span class="points-badge pos">+18</span></td><td><input type="number" min="0" value="0" data-eva="18" oninput="calculateTotal()"></td><td class="subtotal">0</td></tr>
      <tr><td>Preferred Deployment (Non OMC, Non Lead)</td><td><span class="points-badge pos">+15</span></td><td><input type="number" min="0" value="0" data-eva="15" oninput="calculateTotal()"></td><td class="subtotal">0</td></tr>
      <tr><td>OMC / Other Base Dep (Non Lead)</td><td><span class="points-badge pos">+10</span></td><td><input type="number" min="0" value="0" data-eva="10" oninput="calculateTotal()"></td><td class="subtotal">0</td></tr>
      <tr><td>Deployment on Leads (High Conversion Only)</td><td><span class="points-badge pos">+10</span></td><td><input type="number" min="0" value="0" data-eva="10" oninput="calculateTotal()"></td><td class="subtotal">0</td></tr>
      <tr><td>High Conversion Leads Actioning</td><td><span class="points-badge pos">+3</span></td><td><input type="number" min="0" value="0" data-eva="3" oninput="calculateTotal()"></td><td class="subtotal">0</td></tr>
      <tr><td>Dep with 1L M0 TPV</td><td><span class="points-badge pos">+3</span></td><td><input type="number" min="0" value="0" data-eva="3" oninput="calculateTotal()"></td><td class="subtotal">0</td></tr>
      <tr><td>Dep with 2L M0 TPV</td><td><span class="points-badge pos">+6</span></td><td><input type="number" min="0" value="0" data-eva="6" oninput="calculateTotal()"></td><td class="subtotal">0</td></tr>
      <tr><td>SS Deployment on Festive Special Base</td><td><span class="points-badge pos">+2</span></td><td><input type="number" min="0" value="0" data-eva="2" oninput="calculateTotal()"></td><td class="subtotal">0</td></tr>
    </tbody>
  </table>

  <div class="section-title">Acquisition</div>
  <table>
    <thead><tr><th>KPI Parameter</th><th>EVA Points</th><th>Achievement (Count)</th><th>Total</th></tr></thead>
    <tbody>
      <tr><td>Premium Acq (Individual)</td><td><span class="points-badge pos">+3</span></td><td><input type="number" min="0" value="0" data-eva="3" oninput="calculateTotal()"></td><td class="subtotal">0</td></tr>
      <tr><td>Premium Acq (Non-Individual)</td><td><span class="points-badge pos">+8</span></td><td><input type="number" min="0" value="0" data-eva="8" oninput="calculateTotal()"></td><td class="subtotal">0</td></tr>
    </tbody>
  </table>

  <div class="section-title">Base Management</div>
  <table>
    <thead><tr><th>KPI Parameter</th><th>EVA Points</th><th>Achievement (Count)</th><th>Total</th></tr></thead>
    <tbody>
      <tr><td>M1 >= 50K</td><td><span class="points-badge pos">+2</span></td><td><input type="number" min="0" value="0" data-eva="2" oninput="calculateTotal()"></td><td class="subtotal">0</td></tr>
      <tr><td>M1 < 50K</td><td><span class="points-badge neg">-2</span></td><td><input type="number" min="0" value="0" data-eva="-2" oninput="calculateTotal()"></td><td class="subtotal">0</td></tr>
      <tr><td>50K Net Adds (Positive)</td><td><span class="points-badge pos">+2</span></td><td><input type="number" min="0" value="0" data-eva="2" oninput="calculateTotal()"></td><td class="subtotal">0</td></tr>
      <tr><td>50K Net Adds (Negative)</td><td><span class="points-badge neg">-2</span></td><td><input type="number" min="0" value="0" data-eva="-2" oninput="calculateTotal()"></td><td class="subtotal">0</td></tr>
      <tr><td>Droppers Actioned to Growth</td><td><span class="points-badge pos">+3</span></td><td><input type="number" min="0" value="0" data-eva="3" oninput="calculateTotal()"></td><td class="subtotal">0</td></tr>
    </tbody>
  </table>

  <div class="section-title">Re-KYC</div>
  <table>
    <thead><tr><th>KPI Parameter</th><th>EVA Points</th><th>Achievement (Count)</th><th>Total</th></tr></thead>
    <tbody>
      <tr><td>Re-KYC (Individual, excl. M0 Dep)</td><td><span class="points-badge pos">+2</span></td><td><input type="number" min="0" value="0" data-eva="2" oninput="calculateTotal()"></td><td class="subtotal">0</td></tr>
      <tr><td><10L - ReKYC (Non Individual, excl. M0 Dep)</td><td><span class="points-badge pos">+5</span></td><td><input type="number" min="0" value="0" data-eva="5" oninput="calculateTotal()"></td><td class="subtotal">0</td></tr>
      <tr><td>>10L - ReKYC (Non Individual, excl. M0 Dep)</td><td><span class="points-badge pos">+8</span></td><td><input type="number" min="0" value="0" data-eva="8" oninput="calculateTotal()"></td><td class="subtotal">0</td></tr>
    </tbody>
  </table>

  <div class="total-card">
    <span>Total EVA Points:</span>
    <span id="grandTotal">0</span>
  </div>
</div>

<script>
function calculateTotal() {
  let total = 0;
  const inputs = document.querySelectorAll('input[type="number"]');
  inputs.forEach(input => {
    const eva = parseFloat(input.getAttribute('data-eva')) || 0;
    const count = parseFloat(input.value) || 0;
    const rowTotal = eva * count;
    input.closest('tr').querySelector('.subtotal').textContent = rowTotal;
    total += rowTotal;
  });
  document.getElementById('grandTotal').textContent = total;
}
</script>

</body>
</html>