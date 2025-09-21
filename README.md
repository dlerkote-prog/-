<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>محطة محروقات Rojava</title>
<style>
body { font-family: Arial; direction: rtl; margin: 20px; background:#f8f8f8; }
input, select, button { margin: 5px 0; padding: 8px; width: 100%; }
.summary, table { margin-top: 20px; width: 100%; border-collapse: collapse; }
table, th, td { border:1px solid #ccc; }
th, td { padding:8px; text-align:center; }
.section { margin-top: 30px; background:#fff; padding:15px; border-radius:8px; }
.hidden { display:none; }
button { background:#333; color:white; border:none; border-radius:5px; cursor:pointer; }
button:hover { background:#555; }
</style>
</head>
<body>
<h1>محطة محروقات Rojava</h1>
<h3>إدارة: OCALANKUTI</h3>

<!-- أزرار التحكم -->
<button onclick="showSection('clientSection')">واجهة العميل</button>
<button onclick="showSection('adminLogin')">لوحة الإدارة</button>

<!-- واجهة العميل -->
<div id="clientSection" class="section">
  <h2>طلب وقود</h2>
  <label>الكمية (لتر):</label>
  <input type="number" id="quantity" value="1" min="1">

  <label>نوع الوقود:</label>
  <select id="fuelType">
    <option value="بنزين">بنزين</option>
    <option value="مازوت">مازوت</option>
  </select>

  <label>التوصيل (+150 ليرة لكل لتر):</label>
  <select id="delivery">
    <option value="لا">لا</option>
    <option value="نعم">نعم</option>
  </select>

  <label>العنوان:</label>
  <input type="text" id="address" placeholder="شارع، مبنى، مدينة">

  <button onclick="getLocation()">أرسل موقعي الحالي</button>

  <div class="summary">
    <h4>ملخص الطلب:</h4>
    <p id="orderSummary">الكمية: - , النوع: - , التوصيل: - , العنوان: - , المجموع: - ليرة</p>
    <button onclick="sendWhatsApp()">إرسال الطلب عبر واتساب</button>
  </div>
</div>

<!-- تسجيل الدخول لوحة الإدارة -->
<div id="adminLogin" class="section hidden">
  <h2>تسجيل الدخول للإدارة</h2>
  <label>ادخل المفتاح السري:</label>
  <input type="password" id="adminKey">
  <button onclick="checkAdmin()">دخول</button>
</div>

<!-- لوحة الإدارة -->
<div id="adminSection" class="section hidden">
  <h2>لوحة الإدارة</h2>

  <h3>الأرشيف والفواتير</h3>
  <table id="ordersTable">
    <tr>
      <th>العميل</th>
      <th>الكمية</th>
      <th>نوع الوقود</th>
      <th>التوصيل</th>
      <th>العنوان</th>
      <th>الموقع</th>
      <th>المجموع</th>
    </tr>
  </table>

  <h3>تسجيل الديون</h3>
  <label>اسم العميل:</label><input type="text" id="debtName">
  <label>المبلغ (ليرة):</label><input type="number" id="debtAmount">
  <label>تاريخ الدين:</label><input type="date" id="debtDate">
  <label>موعد الاسترجاع:</label><input type="date" id="dueDate">
  <button onclick="addDebt()">تسجيل الدين</button>

  <table id="debtsTable">
    <tr>
      <th>العميل</th>
      <th>المبلغ</th>
      <th>تاريخ الدين</th>
      <th>موعد الاسترجاع</th>
      <th>الحالة</th>
    </tr>
  </table>

  <h3>خريطة مواقع العملاء</h3>
  <div id="map" style="width:100%;height:300px;background:#eee;"></div>
</div>

<script>
const pricePerLiter = 5650;
const deliveryPerLiter = 150;
let lat='', long='';
let orders=[], debts=[];
const ADMIN_SECRET = "OCALANKUTI123"; // غيرها بالمفتاح السري الخاص بك

// عرض الأقسام
function showSection(id){
  document.getElementById('clientSection').classList.add('hidden');
  document.getElementById('adminLogin').classList.add('hidden');
  document.getElementById('adminSection').classList.add('hidden');
  document.getElementById(id).classList.remove('hidden');
}

// تحديث ملخص الطلب
function updateSummary(){
  const qty=parseInt(document.getElementById('quantity').value);
  const fuel=document.getElementById('fuelType').value;
  const delivery=document.getElementById('delivery').value;
  const addr=document.getElementById('address').value;
  let total=qty*pricePerLiter;
  if(delivery==='نعم') total += qty*deliveryPerLiter;
  document.getElementById('orderSummary').innerText=`الكمية: ${qty}, النوع: ${fuel}, التوصيل: ${delivery}, العنوان: ${addr}, المجموع: ${total} ليرة`;
}
document.querySelectorAll('input, select').forEach(el=>el.addEventListener('change', updateSummary));
updateSummary();

// تحديد الموقع
function getLocation(){
  if(navigator.geolocation){
    navigator.geolocation.getCurrentPosition(pos=>{
      lat=pos.coords.latitude.toFixed(5);
      long=pos.coords.longitude.toFixed(5);
      alert(`تم تحديد موقعك: ${lat}, ${long}`);
      updateSummary();
    });
  }else alert('متصفحك لا يدعم تحديد الموقع');
}

// إرسال عبر واتساب
function sendWhatsApp(){
  const qty=document.getElementById('quantity').value;
  const fuel=document.getElementById('fuelType').value;
  const delivery=document.getElementById('delivery').value;
  const addr=document.getElementById('address').value;
  let total=qty*pricePerLiter;
  if(delivery==='نعم') total += qty*deliveryPerLiter;
  const text=`طلب وقود%0Aالكمية: ${qty} لتر%0Aنوع: ${fuel}%0Aالتوصيل: ${delivery}%0Aالعنوان: ${addr}%0Aالموقع: ${lat},${long}%0Aالمجموع: ${total} ليرة`;
  window.open(`https://wa.me/963997200165?text=${text}`,'_blank');

  // إضافة الطلب للأرشيف
  orders.push({client:'عميل', quantity:qty, fuel, delivery, address:addr, lat,long,total});
  renderOrders();
}

// الدخول لوحة الإدارة
function checkAdmin(){
  const key=document.getElementById('adminKey').value;
  if(key===ADMIN_SECRET){
    showSection('adminSection');
  } else {
    alert("المفتاح غير صحيح!");
  }
}

// عرض الطلبات
function renderOrders(){
  const table=document.getElementById('ordersTable');
  table.innerHTML=`<tr>
    <th>العميل</th><th>الكمية</th><th>نوع الوقود</th><th>التوصيل</th><th>العنوان</th><th>الموقع</th><th>المجموع</th>
  </tr>`;
  orders.forEach(o=>{
    const row=table.insertRow();
    row.insertCell().innerText=o.client;
    row.insertCell().innerText=o.quantity;
    row.insertCell().innerText=o.fuel;
    row.insertCell().innerText=o.delivery;
    row.insertCell().innerText=o.address;
    row.insertCell().innerText=`${o.lat},${o.long}`;
    row.insertCell().innerText=o.total;
  });
}

// تسجيل ديون
function addDebt(){
  const name=document.getElementById('debtName').value;
  const amount=document.getElementById('debtAmount').value;
  const date=document.getElementById('debtDate').value;
  const due=document.getElementById('dueDate').value;
  if(!name||!amount||!date||!due){alert("املأ كل الحقول"); return;}
  debts.push({name, amount, date, due, status:"معلق"});
  renderDebts();
}

function renderDebts(){
  const table=document.getElementById('debtsTable');
  table.innerHTML=`<tr>
    <th>العميل</th><th>المبلغ</th><th>تاريخ الدين</th><th>موعد الاسترجاع</th><th>الحالة</th>
  </tr>`;
  debts.forEach(d=>{
    const row=table.insertRow();
    row.insertCell().innerText=d.name;
    row.insertCell().innerText=d.amount;
    row.insertCell().innerText=d.date;
    row.insertCell().innerText=d.due;
    row.insertCell().innerText=d.status;
  });
}
</script>
</body>
</html>
