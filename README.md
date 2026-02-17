<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gaza Cola – Operations Flowcharts</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:'Segoe UI',Arial,sans-serif;background:#f5f6fa;color:#1a1a2e}
.page{max-width:860px;margin:0 auto;padding:36px 20px 60px}
.header{text-align:center;margin-bottom:48px}
.brand{font-size:30px;font-weight:900;letter-spacing:3px;color:#c41e3a}
.brand span{color:#1a1a2e}
.header p{color:#888;font-size:13px;margin-top:5px;text-transform:uppercase}
.section{background:#fff;border-radius:20px;padding:36px 40px 40px;margin-bottom:48px;box-shadow:0 6px 32px rgba(0,0,0,.07)}
.snum{display:inline-flex;align-items:center;justify-content:center;width:32px;height:32px;border-radius:50%;background:#c41e3a;color:#fff;font-weight:800;font-size:14px;margin-right:10px}
.stitle{font-size:18px;font-weight:800;display:flex;align-items:center;margin-bottom:4px}
.ssub{color:#999;font-size:12px;margin-bottom:28px;padding-left:42px}
.strack{display:flex;align-items:center;flex-wrap:wrap;gap:4px;margin-bottom:32px}
.st{background:#eef2ff;color:#3949ab;border-radius:16px;padding:5px 14px;font-size:11px;font-weight:700}
.sarr{color:#bbb}
.flow{display:flex;flex-direction:column;align-items:center}
.arr{width:2px;height:26px;background:#d8ddf5;margin:0 auto;position:relative}
.arr::after{content:'▼';position:absolute;bottom:-10px;left:50%;transform:translateX(-50%);color:#c0c5e8;font-size:10px}
.ag{height:18px}
.nd{width:100%;max-width:520px;text-align:center}
.pill{border-radius:40px;padding:13px 28px;font-size:14px;font-weight:700}
.rnd{border-radius:14px;padding:13px 22px;font-size:13.5px;font-weight:600}
.dmd{background:#fff8e1;border:2.5px solid #ffc107;color:#6d4c00;font-size:13px;font-weight:700;padding:13px 36px;border-radius:14px;width:100%;max-width:520px;text-align:center}
.ns{background:#1a1a2e;color:#fff}
.na{background:#eef2ff;color:#283593;border:2px solid #c5cbf5}
.nst{background:#e8f5e9;color:#1b5e20;border:2px solid #a5d6a7}
.np{background:#fce4ec;color:#880e4f;border:2px solid #f48fb1}
.nr{background:#e3f2fd;color:#0d47a1;border:2px solid #90caf9}
.ne{background:#c41e3a;color:#fff}
.nrj{background:#ffebee;color:#c62828;border:2px dashed #ef9a9a}
.ni{background:#f3e5f5;color:#4a148c;border:2px solid #ce93d8}
.nsh{background:#e0f7fa;color:#006064;border:2px solid #80deea}
small{font-weight:400;font-size:11.5px;opacity:.75;display:block;margin-top:3px}
.br{display:flex;width:100%;max-width:640px}
.bc{display:flex;flex-direction:column;align-items:center;flex:1}
.bv{width:2px;height:22px;background:#d8ddf5}
.bl{font-size:11px;font-weight:800;padding:3px 12px;border-radius:10px;margin-bottom:10px}
.by{background:#e8f5e9;color:#2e7d32}
.bn{background:#ffebee;color:#c62828}
.ig{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:8px 0;width:100%;max-width:520px}
.ic{background:#f8f9ff;border:1.5px solid #e0e4f8;border-radius:10px;padding:10px 14px;font-size:12.5px;font-weight:600;color:#3949ab}
.dg{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin-top:8px}
.dst{background:#e0f7fa;border:1.5px solid #80deea;color:#00838f;border-radius:20px;padding:5px 14px;font-size:12px;font-weight:600}
.sw{background:#fff;border-radius:20px;padding:36px 40px;box-shadow:0 6px 32px rgba(0,0,0,.07)}
.swt{font-size:17px;font-weight:800;margin-bottom:18px}
.swg{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.sc{border:2px solid #e8eaf0;border-radius:14px;padding:16px 18px}
.sc.top{border-color:#a5d6a7;background:#f1faf2}
.sn{font-weight:800;font-size:15px}
.stg{display:inline-block;font-size:10px;font-weight:700;border-radius:8px;padding:2px 9px;margin:4px 0 8px;background:#eef2ff;color:#3949ab;text-transform:uppercase}
.stg.rec{background:#e8f5e9;color:#2e7d32}
.sc p{font-size:12.5px;color:#555;line-height:1.55}
</style>
</head>
<body>
<div class="page">
<div class="header">
  <div class="brand">GAZA <span>COLA</span></div>
  <p>Operations Blueprint · Wholesale & Factory Flow</p>
</div>

<!-- CHART 1 -->
<div class="section">
  <div class="stitle"><div class="snum">1</div> Wholesale Client Ordering Flow (B2B Portal)</div>
  <div class="ssub">From client login → order → payment → production → shipment</div>
  <div class="strack">
    <div class="st">Draft</div><div class="sarr"> → </div>
    <div class="st">Authorised</div><div class="sarr"> → </div>
    <div class="st">In Production</div><div class="sarr"> → </div>
    <div class="st">Ready for Release</div><div class="sarr"> → </div>
    <div class="st">Shipped</div>
  </div>
  <div class="flow">
    <div class="nd"><div class="pill ns">🌐 Client Logs Into B2B Portal</div></div>
    <div class="arr"></div><div class="ag"></div>
    <div class="nd"><div class="rnd na">🛒 Builds Order — Minimum 1 Full Container</div></div>
    <div class="arr"></div><div class="ag"></div>
    <div style="width:100%;max-width:520px"><div class="dmd">◆ Does client accept Terms & Conditions?<small>CFR basis · 50% deposit + 50% before release</small></div></div>
    <div style="width:100%;max-width:600px">
      <div style="display:flex"><div style="flex:1;height:2px;background:#d8ddf5"></div><div style="flex:1;height:2px;background:#d8ddf5"></div></div>
      <div class="br">
        <div class="bc" style="padding-right:8px">
          <div class="bv"></div>
          <div class="bl by">✅ YES — Proceed</div>
          <div class="rnd nst" style="width:100%;text-align:center">📄 Status: DRAFT<small>Order saved · Awaiting 50% deposit</small></div>
          <div class="arr"></div><div class="ag"></div>
          <div class="rnd np" style="width:100%;text-align:center">💳 Client Pays 50% Deposit (CFR)</div>
          <div class="arr"></div><div class="ag"></div>
          <div class="rnd nst" style="width:100%;text-align:center">✅ Status: AUTHORISED / IN PRODUCTION<small>Production team notified · Stock reserved</small></div>
          <div class="arr"></div><div class="ag"></div>
          <div class="rnd na" style="width:100%;text-align:center">🏭 Manufacturing, Filling & Packing</div>
          <div class="arr"></div><div class="ag"></div>
          <div class="rnd na" style="width:100%;text-align:center">📦 Container Assigned ID · Packing Complete</div>
          <div class="arr"></div><div class="ag"></div>
          <div class="rnd nst" style="width:100%;text-align:center">🟡 Status: READY FOR RELEASE<small>System requests final 50% payment</small></div>
          <div class="arr"></div><div class="ag"></div>
          <div class="rnd np" style="width:100%;text-align:center">💳 Client Pays Final 50%</div>
          <div class="arr"></div><div class="ag"></div>
          <div class="rnd nr" style="width:100%;text-align:center">🚢 Container Released & Shipped<small>Tracking number sent to client</small></div>
          <div class="arr"></div><div class="ag"></div>
          <div class="pill ne" style="width:100%;text-align:center">✅ Status: SHIPPED</div>
        </div>
        <div class="bc" style="padding-left:8px;max-width:190px">
          <div class="bv"></div>
          <div class="bl bn">❌ NO — Blocked</div>
          <div class="rnd nrj" style="width:100%;text-align:center">⛔ Order Cannot Proceed<small>Must accept T&Cs to continue</small></div>
          <div class="arr"></div><div class="ag"></div>
          <div class="rnd na" style="width:100%;text-align:center;font-size:12px">↩ Redirect to T&Cs page</div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- CHART 2 -->
<div class="section">
  <div class="stitle"><div class="snum">2</div> Factory, Inventory & Logistics Flow (Internal)</div>
  <div class="ssub">From can printing → warehousing → production → packing → global shipment</div>
  <div class="strack">
    <div class="st">In Production</div><div class="sarr"> → </div>
    <div class="st">In Warehouse</div><div class="sarr"> → </div>
    <div class="st">Reserved</div><div class="sarr"> → </div>
    <div class="st">Packed</div><div class="sarr"> → </div>
    <div class="st">In Transit</div><div class="sarr"> → </div>
    <div class="st">Delivered</div>
  </div>
  <div class="flow">
    <div class="nd"><div class="pill ns">🏭 Can Supplier Prints Large Batch<small style="opacity:.75;font-weight:400">e.g. 1,000,000 cans per print run</small></div></div>
    <div class="arr"></div><div class="ag"></div>
    <div class="nd"><div class="rnd na">📦 Empty Cans → Warehouse A<small>Inventory updated: Empty Can Stock</small></div></div>
    <div class="arr"></div><div class="ag"></div>
    <div class="nd"><div class="rnd na">🏗 Production Run Triggered<small>e.g. 250,000 cans · Status: IN PRODUCTION</small></div></div>
    <div class="arr"></div><div class="ag"></div>
    <div class="nd"><div class="rnd nst">🥤 Cans Filled, Sealed & Finished</div></div>
    <div class="arr"></div><div class="ag"></div>
    <div class="nd"><div class="rnd na">📦 Filled Cans → Warehouse B<small>Status: IN WAREHOUSE · Inventory updated</small></div></div>
    <div class="arr"></div><div class="ag"></div>
    <div class="nd">
      <div class="rnd ni" style="margin-bottom:10px">📊 Inventory System — Live Tracking</div>
      <div class="ig">
        <div class="ic">📦 Empty Cans<small>Warehouse A</small></div>
        <div class="ic">🥤 Filled Cans<small>Warehouse B</small></div>
        <div class="ic">🏗 In Production<small>Active batches</small></div>
        <div class="ic">🔒 Reserved<small>Allocated to orders</small></div>
      </div>
    </div>
    <div class="arr"></div><div class="ag"></div>
    <div style="width:100%;max-width:520px"><div class="dmd">◆ Wholesale Order Authorised? (50% deposit paid)</div></div>
    <div style="width:100%;max-width:600px">
      <div style="display:flex"><div style="flex:1;height:2px;background:#d8ddf5"></div><div style="flex:1;height:2px;background:#d8ddf5"></div></div>
      <div class="br">
        <div class="bc" style="padding-right:8px">
          <div class="bv"></div>
          <div class="bl by">✅ YES</div>
          <div class="rnd ni" style="width:100%;text-align:center">🔒 Stock Reserved for Order<small>Status: RESERVED</small></div>
          <div class="arr"></div><div class="ag"></div>
          <div class="rnd na" style="width:100%;text-align:center">📦 Container Packed · Container ID Assigned<small>Status: PACKED</small></div>
          <div class="arr"></div><div class="ag"></div>
          <div class="rnd nsh" style="width:100%;text-align:center">🚢 Container Shipped<small>Status: IN TRANSIT</small></div>
          <div class="arr"></div><div class="ag"></div>
          <div class="pill ne" style="width:100%;text-align:center">✅ Status: DELIVERED</div>
          <div style="margin-top:16px;width:100%">
            <div style="font-size:11px;font-weight:700;color:#888;text-align:center;margin-bottom:8px;text-transform:uppercase">Shipping Destinations</div>
            <div class="dg">
              <div class="dst">UK</div><div class="dst">Italy</div><div class="dst">India</div>
              <div class="dst">Australia</div><div class="dst">New Zealand</div><div class="dst">USA</div>
              <div class="dst">Turkey</div><div class="dst">Kuwait</div><div class="dst">+ More</div>
            </div>
          </div>
        </div>
        <div class="bc" style="padding-left:8px;max-width:190px">
          <div class="bv"></div>
          <div class="bl bn">⏳ NOT YET</div>
          <div class="rnd na" style="width:100%;text-align:center;font-size:12px">Stock holds in Warehouse B<small>Awaiting authorisation</small></div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- SOFTWARE -->
<div class="sw">
  <div class="swt">💻 Recommended Software Stacks</div>
  <div class="swg">
    <div class="sc top"><div class="sn">Odoo</div><div class="stg rec">Top Pick</div><p>All-in-one ERP: B2B portal, inventory, manufacturing & logistics. Highly customisable and cost-effective for wholesale beverage ops.</p></div>
    <div class="sc top"><div class="sn">Zoho One</div><div class="stg rec">Top Pick</div><p>Zoho Inventory + CRM + Commerce covers your full flow. Easier to set up than Odoo, great for lean teams.</p></div>
    <div class="sc"><div class="sn">NetSuite (Oracle)</div><div class="stg">Enterprise</div><p>Powerful multi-country ERP. Handles complex inventory, container tracking & CFR payments natively. Higher cost, built for scale.</p></div>
    <div class="sc"><div class="sn">Microsoft Dynamics 365</div><div class="stg">Enterprise</div><p>Strong global wholesale + supply chain. Best if already in the Microsoft ecosystem.</p></div>
  </div>
</div>

</div>
</body>
</html>
