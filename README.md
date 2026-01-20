<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>أسلحة ببجي</title>
    <style>
        /* إعدادات الصفحة والتصميم الأساسي */
        body {
            background-color: #0b0e14;
            color: #ecf0f1;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 20px;
        }

        .container {
            max-width: 1100px;
            margin: auto;
        }

        /* العنوان المعدل */
        h1 {
            color: #f39c12;
            text-align: center;
            font-size: 3em; /* تكبير الخط قليلاً */
            text-transform: uppercase;
            letter-spacing: 2px;
            text-shadow: 0 0 15px rgba(243, 156, 18, 0.4);
            margin-bottom: 30px;
        }

        /* شريط البحث */
        .search-box {
            width: 100%;
            padding: 15px;
            font-size: 1.2em;
            background-color: #1a1f29;
            border: 2px solid #30363d;
            border-radius: 8px;
            color: #fff;
            margin-bottom: 25px;
            outline: none;
            transition: 0.3s;
            box-sizing: border-box;
        }

        .search-box:focus {
            border-color: #f39c12;
            box-shadow: 0 0 10px rgba(243, 156, 18, 0.3);
        }

        /* تصميم الجدول */
        .table-container {
            overflow-x: auto;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.5);
        }

        table {
            width: 100%;
            border-collapse: collapse;
            background-color: #161b22;
            min-width: 600px;
        }

        thead {
            background: linear-gradient(180deg, #f39c12 0%, #d35400 100%);
        }

        th {
            color: #000;
            font-weight: 800;
            padding: 15px;
            text-align: right;
            border-bottom: 3px solid #b94a00;
        }

        td {
            padding: 14px 15px;
            border-bottom: 1px solid #30363d;
            font-size: 1.05em;
        }

        /* ألوان الفئات */
        .cat-tag {
            padding: 5px 10px;
            border-radius: 4px;
            font-size: 0.85em;
            font-weight: bold;
            display: inline-block;
            min-width: 50px;
            text-align: center;
        }
        .cat-AR { background: #e74c3c; color: white; }
        .cat-SMG { background: #3498db; color: white; }
        .cat-Sniper { background: #9b59b6; color: white; }
        .cat-DMR { background: #2ecc71; color: #000; }
        .cat-LMG { background: #e67e22; color: white; }
        .cat-Shotgun { background: #7f8c8d; color: white; }

        tr:hover {
            background-color: #21262d;
            cursor: default;
        }
        
        .no-result {
            text-align: center;
            padding: 20px;
            color: #7f8c8d;
            display: none;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>أسلحة ببجي</h1>

    <input type="text" id="searchInput" class="search-box" placeholder="ابحث عن اسم السلاح أو نوعه...">

    <div class="table-container">
        <table>
            <thead>
                <tr>
                    <th>النوع</th>
                    <th>السلاح</th>
                    <th>الذخيرة</th>
                    <th>سرعة الطلق</th>
                    <th>التلقيم (ثانية)</th>
                    <th>الضرر (تقريبي)</th>
                </tr>
            </thead>
            <tbody id="weaponTableBody">
                </tbody>
        </table>
        <div id="noResult" class="no-result">لا يوجد سلاح بهذا الاسم</div>
    </div>
</div>

<script>
    const weaponsDB = [
        { name: "M416", cat: "AR", ammo: "5.56", rate: "0.086s", reload: "2.1s", dmg: "41" },
        { name: "AKM", cat: "AR", ammo: "7.62", rate: "0.100s", reload: "2.9s", dmg: "47" },
        { name: "SCAR-L", cat: "AR", ammo: "5.56", rate: "0.096s", reload: "2.2s", dmg: "41" },
        { name: "M16A4", cat: "AR", ammo: "5.56", rate: "0.075s", reload: "2.2s", dmg: "43" },
        { name: "Beryl M762", cat: "AR", ammo: "7.62", rate: "0.086s", reload: "2.9s", dmg: "44" },
        { name: "Groza", cat: "AR", ammo: "7.62", rate: "0.080s", reload: "3.0s", dmg: "47" },
        { name: "Kar98k", cat: "Sniper", ammo: "7.62", rate: "1.90s", reload: "4.0s", dmg: "79" },
        { name: "M24", cat: "Sniper", ammo: "7.62", rate: "1.80s", reload: "4.2s", dmg: "75" },
        { name: "AWM", cat: "Sniper", ammo: ".300", rate: "1.85s", reload: "4.6s", dmg: "105" },
        { name: "SKS", cat: "DMR", ammo: "7.62", rate: "0.090s", reload: "2.9s", dmg: "53" },
        { name: "Mini14", cat: "DMR", ammo: "5.56", rate: "0.100s", reload: "3.6s", dmg: "46" },
        { name: "UMP45", cat: "SMG", ammo: ".45", rate: "0.092s", reload: "3.1s", dmg: "41" },
        { name: "Vector", cat: "SMG", ammo: "9mm", rate: "0.055s", reload: "2.2s", dmg: "31" },
        { name: "DBS", cat: "Shotgun", ammo: "12G", rate: "متغير", reload: "متغير", dmg: "26x9" }
        // يمكنك إضافة باقي القائمة التي كانت في الكود السابق هنا
    ];

    const tableBody = document.getElementById('weaponTableBody');
    const searchInput = document.getElementById('searchInput');
    const noResultMsg = document.getElementById('noResult');

    function renderTable(data) {
        tableBody.innerHTML = '';
        if (data.length === 0) {
            noResultMsg.style.display = 'block';
            return;
        }
        noResultMsg.style.display = 'none';

        data.forEach(w => {
            const row = `
                <tr>
                    <td><span class="cat-tag cat-${w.cat}">${w.cat}</span></td>
                    <td style="font-weight: bold; color: #f39c12;">${w.name}</td>
                    <td>${w.ammo}</td>
                    <td>${w.rate}</td>
                    <td>${w.reload}</td>
                    <td>${w.dmg}</td>
                </tr>
            `;
            tableBody.innerHTML += row;
        });
    }

    renderTable(weaponsDB);

    searchInput.addEventListener('keyup', (e) => {
        const term = e.target.value.toLowerCase();
        const filteredWeapons = weaponsDB.filter(weapon => 
            weapon.name.toLowerCase().includes(term) || 
            weapon.cat.toLowerCase().includes(term) ||
            weapon.ammo.toLowerCase().includes(term)
        );
        renderTable(filteredWeapons);
    });
</script>

</body>
</html>
