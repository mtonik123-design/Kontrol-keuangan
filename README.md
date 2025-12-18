<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KeuanganKu Web - Prioritas & Grafik</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;800&display=swap');
        body { font-family: 'Plus Jakarta Sans', sans-serif; -webkit-tap-highlight-color: transparent; }
        .active-tab { background-color: white; color: #2563eb; box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1); }
        .custom-shadow { box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.05); }
    </style>
</head>
<body class="bg-[#F8FAFC] min-h-screen pb-24">

    <!-- Hero Section -->
    <header class="bg-blue-600 text-white pt-8 pb-12 px-6 rounded-b-[3rem] shadow-2xl relative overflow-hidden">
        <div class="absolute top-0 right-0 -mr-16 -mt-16 w-64 h-64 bg-white/10 rounded-full blur-3xl"></div>
        <div class="max-w-md mx-auto relative z-10">
            <h1 class="text-xl font-bold opacity-90">Dashboard Keuangan</h1>
            <p class="text-xs opacity-75 mb-6">Analisis Pengeluaran Pokok & Lainnya</p>
            
            <div class="bg-white/10 backdrop-blur-md p-6 rounded-3xl border border-white/20">
                <span class="text-[10px] uppercase tracking-widest font-bold opacity-70">Sisa Saldo</span>
                <div class="flex items-baseline gap-2">
                    <span class="text-sm font-semibold">Rp</span>
                    <h2 id="total-balance" class="text-3xl font-extrabold tracking-tight">0</h2>
                </div>
            </div>
        </div>
    </header>

    <main class="max-w-md mx-auto px-4 -mt-8 relative z-20">
        <!-- Navigation -->
        <nav class="bg-gray-100 p-1.5 rounded-2xl flex gap-1 mb-6 custom-shadow">
            <button onclick="changeTab('input')" id="nav-input" class="flex-1 py-3 text-xs font-bold rounded-xl transition-all active-tab">CATAT</button>
            <button onclick="changeTab('stat')" id="nav-stat" class="flex-1 py-3 text-xs font-bold rounded-xl transition-all text-gray-500">GRAFIK</button>
            <button onclick="changeTab('list')" id="nav-list" class="flex-1 py-3 text-xs font-bold rounded-xl transition-all text-gray-500">RIWAYAT</button>
        </nav>

        <!-- View: Input -->
        <section id="view-input" class="space-y-4">
            <div class="bg-white p-6 rounded-[2rem] custom-shadow border border-gray-100">
                <form id="finance-form" class="space-y-5">
                    <!-- Type Toggle -->
                    <div class="flex bg-gray-50 p-1 rounded-2xl border border-gray-100">
                        <button type="button" onclick="setType('pemasukan')" id="type-inc" class="flex-1 py-3 rounded-xl bg-blue-600 text-white text-xs font-bold transition-all shadow-lg">PEMASUKAN</button>
                        <button type="button" onclick="setType('pengeluaran')" id="type-exp" class="flex-1 py-3 rounded-xl text-gray-400 text-xs font-bold transition-all">PENGELUARAN</button>
                    </div>

                    <!-- Nominal -->
                    <div>
                        <label class="block text-[10px] font-extrabold text-gray-400 uppercase mb-2 ml-1">Nominal (Rp)</label>
                        <input type="text" id="disp-amount" required placeholder="0" class="w-full p-4 bg-gray-50 border-2 border-transparent focus:border-blue-500 rounded-2xl outline-none font-extrabold text-2xl text-gray-800 transition-all">
                        <input type="hidden" id="raw-amount">
                    </div>

                    <div class="grid grid-cols-2 gap-4">
                        <div>
                            <label class="block text-[10px] font-extrabold text-gray-400 uppercase mb-2 ml-1">Kategori</label>
                            <select id="category" class="w-full p-3 bg-gray-50 border border-gray-100 rounded-xl font-bold text-sm text-gray-700 outline-none">
                                <optgroup label="Primer (Kebutuhan Pokok)">
                                    <option value="Makan Sembako">Makan/Sembako</option>
                                    <option value="Sewa Cicilan">Sewa/Cicilan</option>
                                    <option value="Listrik Air">Listrik & Air</option>
                                    <option value="Kesehatan">Kesehatan</option>
                                </optgroup>
                                <optgroup label="Sekunder (Gizi & Rutin)">
                                    <option value="Transportasi">Transportasi</option>
                                    <option value="Gizi Buah">Gizi/Buah/Susu</option>
                                    <option value="Internet">Internet/Pulsa</option>
                                </optgroup>
                                <optgroup label="Lainnya (Hiburan/Keinginan)">
                                    <option value="Hiburan">Hiburan/Film</option>
                                    <option value="Hobi">Hobi/Belanja</option>
                                    <option value="Sosial">Sosial/Sedekah</option>
                                    <option value="Lain-lain">Lain-lain</option>
                                </optgroup>
                                <optgroup label="Pemasukan">
                                    <option value="Gaji Bulanan">Gaji Bulanan</option>
                                    <option value="Bonus Usaha">Bonus/Usaha</option>
                                </optgroup>
                            </select>
                        </div>
                        <div>
                            <label class="block text-[10px] font-extrabold text-gray-400 uppercase mb-2 ml-1">Tanggal</label>
                            <input type="date" id="date" required class="w-full p-3 bg-gray-50 border border-gray-100 rounded-xl font-bold text-sm text-gray-700 outline-none">
                        </div>
                    </div>

                    <button type="submit" class="w-full bg-blue-600 text-white py-5 rounded-2xl font-extrabold text-sm tracking-widest shadow-xl shadow-blue-200 active:scale-[0.98] transition-all">SIMPAN DATA</button>
                </form>
            </div>
        </section>

        <!-- View: Grafik -->
        <section id="view-stat" class="hidden space-y-6">
            <div class="bg-white p-6 rounded-[2rem] custom-shadow">
                <h3 class="text-xs font-extrabold text-gray-400 uppercase mb-4">Analisis Prioritas (Pengeluaran)</h3>
                <div class="relative h-64">
                    <canvas id="pieChart"></canvas>
                </div>
                <div class="grid grid-cols-3 gap-2 mt-6">
                    <div class="text-center p-2 rounded-xl bg-blue-50">
                        <p class="text-[8px] font-bold text-blue-400 uppercase">Primer</p>
                        <p id="stat-primer" class="text-[10px] font-extrabold text-blue-700">Rp 0</p>
                    </div>
                    <div class="text-center p-2 rounded-xl bg-emerald-50">
                        <p class="text-[8px] font-bold text-emerald-400 uppercase">Sekunder</p>
                        <p id="stat-sekunder" class="text-[10px] font-extrabold text-emerald-700">Rp 0</p>
                    </div>
                    <div class="text-center p-2 rounded-xl bg-orange-50">
                        <p class="text-[8px] font-bold text-orange-400 uppercase">Lainnya</p>
                        <p id="stat-lain" class="text-[10px] font-extrabold text-orange-700">Rp 0</p>
                    </div>
                </div>
            </div>

            <div class="bg-white p-6 rounded-[2rem] custom-shadow">
                <h3 class="text-xs font-extrabold text-gray-400 uppercase mb-4">Per Kategori</h3>
                <canvas id="barChart"></canvas>
            </div>
        </section>

        <!-- View: Riwayat -->
        <section id="view-list" class="hidden space-y-3 pb-10">
            <div class="flex justify-between items-center mb-2 px-1">
                <h3 class="text-xs font-extrabold text-gray-400 uppercase">Log Transaksi</h3>
                <button onclick="clearAll()" class="text-[10px] font-bold text-red-400">HAPUS SEMUA</button>
            </div>
            <div id="history-container" class="space-y-3"></div>
        </section>
    </main>

    <!-- Success Message -->
    <div id="toast" class="fixed bottom-24 left-1/2 -translate-x-1/2 bg-gray-900 text-white px-6 py-3 rounded-full text-xs font-bold opacity-0 transition-all pointer-events-none z-50">
        Data Berhasil Disimpan!
    </div>

    <script>
        // Mapping Kategori ke Prioritas
        const groups = {
            "Makan Sembako": "Primer", "Sewa Cicilan": "Primer", "Listrik Air": "Primer", "Kesehatan": "Primer",
            "Transportasi": "Sekunder", "Gizi Buah": "Sekunder", "Internet": "Sekunder",
            "Hiburan": "Lainnya", "Hobi": "Lainnya", "Sosial": "Lainnya", "Lain-lain": "Lainnya"
        };

        let data = JSON.parse(localStorage.getItem('keuangan_db')) || [];
        let activeType = 'pemasukan';
        let charts = {};

        // Inisialisasi
        window.onload = () => {
            document.getElementById('date').value = new Date().toISOString().split('T')[0];
            renderUI();
        };

        // Format Ribuan Input
        document.getElementById('disp-amount').addEventListener('input', (e) => {
            let val = e.target.value.replace(/[^0-9]/g, '');
            document.getElementById('raw-amount').value = val;
            e.target.value = val ? parseInt(val).toLocaleString('id-ID') : '';
        });

        function setType(type) {
            activeType = type;
            const tInc = document.getElementById('type-inc');
            const tExp = document.getElementById('type-exp');
            if(type === 'pemasukan') {
                tInc.className = "flex-1 py-3 rounded-xl bg-blue-600 text-white text-xs font-bold transition-all shadow-lg";
                tExp.className = "flex-1 py-3 rounded-xl text-gray-400 text-xs font-bold transition-all";
            } else {
                tExp.className = "flex-1 py-3 rounded-xl bg-red-500 text-white text-xs font-bold transition-all shadow-lg";
                tInc.className = "flex-1 py-3 rounded-xl text-gray-400 text-xs font-bold transition-all";
            }
        }

        function changeTab(tab) {
            ['input', 'stat', 'list'].forEach(id => {
                document.getElementById('view-' + id).classList.add('hidden');
                document.getElementById('nav-' + id).classList.remove('active-tab', 'text-blue-600');
                document.getElementById('nav-' + id).classList.add('text-gray-500');
            });
            document.getElementById('view-' + tab).classList.remove('hidden');
            document.getElementById('nav-' + tab).classList.add('active-tab');
            document.getElementById('nav-' + tab).classList.remove('text-gray-500');
            if(tab === 'stat') updateCharts();
            if(tab === 'list') renderHistory();
        }

        document.getElementById('finance-form').onsubmit = (e) => {
            e.preventDefault();
            const rawVal = document.getElementById('raw-amount').value;
            if(!rawVal) return;

            const entry = {
                id: Date.now(),
                type: activeType,
                amount: parseInt(rawVal),
                category: document.getElementById('category').value,
                date: document.getElementById('date').value,
                priority: groups[document.getElementById('category').value] || "Dana Masuk"
            };

            data.push(entry);
            localStorage.setItem('keuangan_db', JSON.stringify(data));
            
            // Reset Form
            document.getElementById('finance-form').reset();
            document.getElementById('raw-amount').value = '';
            document.getElementById('date').value = new Date().toISOString().split('T')[0];
            
            showToast();
            renderUI();
        };

        function renderUI() {
            let balance = 0;
            data.forEach(item => {
                balance += (item.type === 'pemasukan' ? item.amount : -item.amount);
            });
            document.getElementById('total-balance').innerText = balance.toLocaleString('id-ID');
        }

        function renderHistory() {
            const container = document.getElementById('history-container');
            const sorted = [...data].sort((a,b) => b.id - a.id);
            if(sorted.length === 0) {
                container.innerHTML = `<div class="text-center py-20 text-gray-300 text-[10px] font-bold uppercase tracking-widest">Belum ada data</div>`;
                return;
            }
            container.innerHTML = sorted.map(item => `
                <div class="bg-white p-4 rounded-2xl flex justify-between items-center border border-gray-50 custom-shadow">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-xl flex items-center justify-center font-bold ${item.type === 'pemasukan' ? 'bg-blue-50 text-blue-600' : 'bg-red-50 text-red-600'}">
                            ${item.type === 'pemasukan' ? '↙' : '↗'}
                        </div>
                        <div>
                            <p class="font-bold text-xs text-gray-800">${item.category}</p>
                            <p class="text-[9px] font-bold text-gray-400 uppercase">${item.priority} • ${item.date}</p>
                        </div>
                    </div>
                    <div class="text-right">
                        <p class="font-extrabold text-xs ${item.type === 'pemasukan' ? 'text-blue-600' : 'text-red-600'}">
                            ${item.type === 'pemasukan' ? '+' : '-'} ${item.amount.toLocaleString('id-ID')}
                        </p>
                        <button onclick="deleteItem(${item.id})" class="text-[8px] font-bold text-gray-300 uppercase hover:text-red-400">Hapus</button>
                    </div>
                </div>
            `).join('');
        }

        function updateCharts() {
            if(charts.pie) charts.pie.destroy();
            if(charts.bar) charts.bar.destroy();

            const expenses = data.filter(i => i.type === 'pengeluaran');
            
            // Pie Chart Data
            const prioTotals = { "Primer": 0, "Sekunder": 0, "Lainnya": 0 };
            expenses.forEach(i => { if(prioTotals[i.priority] !== undefined) prioTotals[i.priority] += i.amount; });
            
            document.getElementById('stat-primer').innerText = 'Rp ' + prioTotals.Primer.toLocaleString('id-ID');
            document.getElementById('stat-sekunder').innerText = 'Rp ' + prioTotals.Sekunder.toLocaleString('id-ID');
            document.getElementById('stat-lain').innerText = 'Rp ' + prioTotals.Lainnya.toLocaleString('id-ID');

            charts.pie = new Chart(document.getElementById('pieChart'), {
                type: 'doughnut',
                data: {
                    labels: ['Primer', 'Sekunder', 'Lainnya'],
                    datasets: [{
                        data: [prioTotals.Primer, prioTotals.Sekunder, prioTotals.Lainnya],
                        backgroundColor: ['#2563eb', '#10b981', '#f59e0b'],
                        borderWidth: 0,
                        cutout: '75%'
                    }]
                },
                options: { maintainAspectRatio: false, plugins: { legend: { display: false } } }
            });

            // Bar Chart Data
            const catMap = {};
            expenses.forEach(i => { catMap[i.category] = (catMap[i.category] || 0) + i.amount; });
            
            charts.bar = new Chart(document.getElementById('barChart'), {
                type: 'bar',
                data: {
                    labels: Object.keys(catMap),
                    datasets: [{
                        label: 'Pengeluaran',
                        data: Object.values(catMap),
                        backgroundColor: '#6366f1',
                        borderRadius: 8
                    }]
                },
                options: { indexAxis: 'y', plugins: { legend: { display: false } } }
            });
        }

        function deleteItem(id) {
            data = data.filter(i => i.id !== id);
            localStorage.setItem('keuangan_db', JSON.stringify(data));
            renderUI();
            renderHistory();
        }

        function clearAll() {
            if(confirm("Hapus semua data permanen?")) {
                data = [];
                localStorage.setItem('keuangan_db', JSON.stringify(data));
                renderUI();
                renderHistory();
            }
        }

        function showToast() {
            const t = document.getElementById('toast');
            t.style.opacity = '1';
            setTimeout(() => t.style.opacity = '0', 2000);
        }
    </script>
</body>
</html>

<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KeuanganKu Web - Prioritas & Grafik</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;800&display=swap');
        body { font-family: 'Plus Jakarta Sans', sans-serif; -webkit-tap-highlight-color: transparent; }
        .active-tab { background-color: white; color: #2563eb; box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1); }
        .custom-shadow { box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.05); }
    </style>
</head>
<body class="bg-[#F8FAFC] min-h-screen pb-24">

    <!-- Hero Section -->
    <header class="bg-blue-600 text-white pt-8 pb-12 px-6 rounded-b-[3rem] shadow-2xl relative overflow-hidden">
        <div class="absolute top-0 right-0 -mr-16 -mt-16 w-64 h-64 bg-white/10 rounded-full blur-3xl"></div>
        <div class="max-w-md mx-auto relative z-10">
            <h1 class="text-xl font-bold opacity-90">Dashboard Keuangan</h1>
            <p class="text-xs opacity-75 mb-6">Analisis Pengeluaran Pokok & Lainnya</p>
            
            <div class="bg-white/10 backdrop-blur-md p-6 rounded-3xl border border-white/20">
                <span class="text-[10px] uppercase tracking-widest font-bold opacity-70">Sisa Saldo</span>
                <div class="flex items-baseline gap-2">
                    <span class="text-sm font-semibold">Rp</span>
                    <h2 id="total-balance" class="text-3xl font-extrabold tracking-tight">0</h2>
                </div>
            </div>
        </div>
    </header>

    <main class="max-w-md mx-auto px-4 -mt-8 relative z-20">
        <!-- Navigation -->
        <nav class="bg-gray-100 p-1.5 rounded-2xl flex gap-1 mb-6 custom-shadow">
            <button onclick="changeTab('input')" id="nav-input" class="flex-1 py-3 text-xs font-bold rounded-xl transition-all active-tab">CATAT</button>
            <button onclick="changeTab('stat')" id="nav-stat" class="flex-1 py-3 text-xs font-bold rounded-xl transition-all text-gray-500">GRAFIK</button>
            <button onclick="changeTab('list')" id="nav-list" class="flex-1 py-3 text-xs font-bold rounded-xl transition-all text-gray-500">RIWAYAT</button>
        </nav>

        <!-- View: Input -->
        <section id="view-input" class="space-y-4">
            <div class="bg-white p-6 rounded-[2rem] custom-shadow border border-gray-100">
                <form id="finance-form" class="space-y-5">
                    <!-- Type Toggle -->
                    <div class="flex bg-gray-50 p-1 rounded-2xl border border-gray-100">
                        <button type="button" onclick="setType('pemasukan')" id="type-inc" class="flex-1 py-3 rounded-xl bg-blue-600 text-white text-xs font-bold transition-all shadow-lg">PEMASUKAN</button>
                        <button type="button" onclick="setType('pengeluaran')" id="type-exp" class="flex-1 py-3 rounded-xl text-gray-400 text-xs font-bold transition-all">PENGELUARAN</button>
                    </div>

                    <!-- Nominal -->
                    <div>
                        <label class="block text-[10px] font-extrabold text-gray-400 uppercase mb-2 ml-1">Nominal (Rp)</label>
                        <input type="text" id="disp-amount" required placeholder="0" class="w-full p-4 bg-gray-50 border-2 border-transparent focus:border-blue-500 rounded-2xl outline-none font-extrabold text-2xl text-gray-800 transition-all">
                        <input type="hidden" id="raw-amount">
                    </div>

                    <div class="grid grid-cols-2 gap-4">
                        <div>
                            <label class="block text-[10px] font-extrabold text-gray-400 uppercase mb-2 ml-1">Kategori</label>
                            <select id="category" class="w-full p-3 bg-gray-50 border border-gray-100 rounded-xl font-bold text-sm text-gray-700 outline-none">
                                <optgroup label="Primer (Kebutuhan Pokok)">
                                    <option value="Makan Sembako">Makan/Sembako</option>
                                    <option value="Sewa Cicilan">Sewa/Cicilan</option>
                                    <option value="Listrik Air">Listrik & Air</option>
                                    <option value="Kesehatan">Kesehatan</option>
                                </optgroup>
                                <optgroup label="Sekunder (Gizi & Rutin)">
                                    <option value="Transportasi">Transportasi</option>
                                    <option value="Gizi Buah">Gizi/Buah/Susu</option>
                                    <option value="Internet">Internet/Pulsa</option>
                                </optgroup>
                                <optgroup label="Lainnya (Hiburan/Keinginan)">
                                    <option value="Hiburan">Hiburan/Film</option>
                                    <option value="Hobi">Hobi/Belanja</option>
                                    <option value="Sosial">Sosial/Sedekah</option>
                                    <option value="Lain-lain">Lain-lain</option>
                                </optgroup>
                                <optgroup label="Pemasukan">
                                    <option value="Gaji Bulanan">Gaji Bulanan</option>
                                    <option value="Bonus Usaha">Bonus/Usaha</option>
                                </optgroup>
                            </select>
                        </div>
                        <div>
                            <label class="block text-[10px] font-extrabold text-gray-400 uppercase mb-2 ml-1">Tanggal</label>
                            <input type="date" id="date" required class="w-full p-3 bg-gray-50 border border-gray-100 rounded-xl font-bold text-sm text-gray-700 outline-none">
                        </div>
                    </div>

                    <button type="submit" class="w-full bg-blue-600 text-white py-5 rounded-2xl font-extrabold text-sm tracking-widest shadow-xl shadow-blue-200 active:scale-[0.98] transition-all">SIMPAN DATA</button>
                </form>
            </div>
        </section>

        <!-- View: Grafik -->
        <section id="view-stat" class="hidden space-y-6">
            <div class="bg-white p-6 rounded-[2rem] custom-shadow">
                <h3 class="text-xs font-extrabold text-gray-400 uppercase mb-4">Analisis Prioritas (Pengeluaran)</h3>
                <div class="relative h-64">
                    <canvas id="pieChart"></canvas>
                </div>
                <div class="grid grid-cols-3 gap-2 mt-6">
                    <div class="text-center p-2 rounded-xl bg-blue-50">
                        <p class="text-[8px] font-bold text-blue-400 uppercase">Primer</p>
                        <p id="stat-primer" class="text-[10px] font-extrabold text-blue-700">Rp 0</p>
                    </div>
                    <div class="text-center p-2 rounded-xl bg-emerald-50">
                        <p class="text-[8px] font-bold text-emerald-400 uppercase">Sekunder</p>
                        <p id="stat-sekunder" class="text-[10px] font-extrabold text-emerald-700">Rp 0</p>
                    </div>
                    <div class="text-center p-2 rounded-xl bg-orange-50">
                        <p class="text-[8px] font-bold text-orange-400 uppercase">Lainnya</p>
                        <p id="stat-lain" class="text-[10px] font-extrabold text-orange-700">Rp 0</p>
                    </div>
                </div>
            </div>

            <div class="bg-white p-6 rounded-[2rem] custom-shadow">
                <h3 class="text-xs font-extrabold text-gray-400 uppercase mb-4">Per Kategori</h3>
                <canvas id="barChart"></canvas>
            </div>
        </section>

        <!-- View: Riwayat -->
        <section id="view-list" class="hidden space-y-3 pb-10">
            <div class="flex justify-between items-center mb-2 px-1">
                <h3 class="text-xs font-extrabold text-gray-400 uppercase">Log Transaksi</h3>
                <button onclick="clearAll()" class="text-[10px] font-bold text-red-400">HAPUS SEMUA</button>
            </div>
            <div id="history-container" class="space-y-3"></div>
        </section>
    </main>

    <!-- Success Message -->
    <div id="toast" class="fixed bottom-24 left-1/2 -translate-x-1/2 bg-gray-900 text-white px-6 py-3 rounded-full text-xs font-bold opacity-0 transition-all pointer-events-none z-50">
        Data Berhasil Disimpan!
    </div>

    <script>
        // Mapping Kategori ke Prioritas
        const groups = {
            "Makan Sembako": "Primer", "Sewa Cicilan": "Primer", "Listrik Air": "Primer", "Kesehatan": "Primer",
            "Transportasi": "Sekunder", "Gizi Buah": "Sekunder", "Internet": "Sekunder",
            "Hiburan": "Lainnya", "Hobi": "Lainnya", "Sosial": "Lainnya", "Lain-lain": "Lainnya"
        };

        let data = JSON.parse(localStorage.getItem('keuangan_db')) || [];
        let activeType = 'pemasukan';
        let charts = {};

        // Inisialisasi
        window.onload = () => {
            document.getElementById('date').value = new Date().toISOString().split('T')[0];
            renderUI();
        };

        // Format Ribuan Input
        document.getElementById('disp-amount').addEventListener('input', (e) => {
            let val = e.target.value.replace(/[^0-9]/g, '');
            document.getElementById('raw-amount').value = val;
            e.target.value = val ? parseInt(val).toLocaleString('id-ID') : '';
        });

        function setType(type) {
            activeType = type;
            const tInc = document.getElementById('type-inc');
            const tExp = document.getElementById('type-exp');
            if(type === 'pemasukan') {
                tInc.className = "flex-1 py-3 rounded-xl bg-blue-600 text-white text-xs font-bold transition-all shadow-lg";
                tExp.className = "flex-1 py-3 rounded-xl text-gray-400 text-xs font-bold transition-all";
            } else {
                tExp.className = "flex-1 py-3 rounded-xl bg-red-500 text-white text-xs font-bold transition-all shadow-lg";
                tInc.className = "flex-1 py-3 rounded-xl text-gray-400 text-xs font-bold transition-all";
            }
        }

        function changeTab(tab) {
            ['input', 'stat', 'list'].forEach(id => {
                document.getElementById('view-' + id).classList.add('hidden');
                document.getElementById('nav-' + id).classList.remove('active-tab', 'text-blue-600');
                document.getElementById('nav-' + id).classList.add('text-gray-500');
            });
            document.getElementById('view-' + tab).classList.remove('hidden');
            document.getElementById('nav-' + tab).classList.add('active-tab');
            document.getElementById('nav-' + tab).classList.remove('text-gray-500');
            if(tab === 'stat') updateCharts();
            if(tab === 'list') renderHistory();
        }

        document.getElementById('finance-form').onsubmit = (e) => {
            e.preventDefault();
            const rawVal = document.getElementById('raw-amount').value;
            if(!rawVal) return;

            const entry = {
                id: Date.now(),
                type: activeType,
                amount: parseInt(rawVal),
                category: document.getElementById('category').value,
                date: document.getElementById('date').value,
                priority: groups[document.getElementById('category').value] || "Dana Masuk"
            };

            data.push(entry);
            localStorage.setItem('keuangan_db', JSON.stringify(data));
            
            // Reset Form
            document.getElementById('finance-form').reset();
            document.getElementById('raw-amount').value = '';
            document.getElementById('date').value = new Date().toISOString().split('T')[0];
            
            showToast();
            renderUI();
        };

        function renderUI() {
            let balance = 0;
            data.forEach(item => {
                balance += (item.type === 'pemasukan' ? item.amount : -item.amount);
            });
            document.getElementById('total-balance').innerText = balance.toLocaleString('id-ID');
        }

        function renderHistory() {
            const container = document.getElementById('history-container');
            const sorted = [...data].sort((a,b) => b.id - a.id);
            if(sorted.length === 0) {
                container.innerHTML = `<div class="text-center py-20 text-gray-300 text-[10px] font-bold uppercase tracking-widest">Belum ada data</div>`;
                return;
            }
            container.innerHTML = sorted.map(item => `
                <div class="bg-white p-4 rounded-2xl flex justify-between items-center border border-gray-50 custom-shadow">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-xl flex items-center justify-center font-bold ${item.type === 'pemasukan' ? 'bg-blue-50 text-blue-600' : 'bg-red-50 text-red-600'}">
                            ${item.type === 'pemasukan' ? '↙' : '↗'}
                        </div>
                        <div>
                            <p class="font-bold text-xs text-gray-800">${item.category}</p>
                            <p class="text-[9px] font-bold text-gray-400 uppercase">${item.priority} • ${item.date}</p>
                        </div>
                    </div>
                    <div class="text-right">
                        <p class="font-extrabold text-xs ${item.type === 'pemasukan' ? 'text-blue-600' : 'text-red-600'}">
                            ${item.type === 'pemasukan' ? '+' : '-'} ${item.amount.toLocaleString('id-ID')}
                        </p>
                        <button onclick="deleteItem(${item.id})" class="text-[8px] font-bold text-gray-300 uppercase hover:text-red-400">Hapus</button>
                    </div>
                </div>
            `).join('');
        }

        function updateCharts() {
            if(charts.pie) charts.pie.destroy();
            if(charts.bar) charts.bar.destroy();

            const expenses = data.filter(i => i.type === 'pengeluaran');
            
            // Pie Chart Data
            const prioTotals = { "Primer": 0, "Sekunder": 0, "Lainnya": 0 };
            expenses.forEach(i => { if(prioTotals[i.priority] !== undefined) prioTotals[i.priority] += i.amount; });
            
            document.getElementById('stat-primer').innerText = 'Rp ' + prioTotals.Primer.toLocaleString('id-ID');
            document.getElementById('stat-sekunder').innerText = 'Rp ' + prioTotals.Sekunder.toLocaleString('id-ID');
            document.getElementById('stat-lain').innerText = 'Rp ' + prioTotals.Lainnya.toLocaleString('id-ID');

            charts.pie = new Chart(document.getElementById('pieChart'), {
                type: 'doughnut',
                data: {
                    labels: ['Primer', 'Sekunder', 'Lainnya'],
                    datasets: [{
                        data: [prioTotals.Primer, prioTotals.Sekunder, prioTotals.Lainnya],
                        backgroundColor: ['#2563eb', '#10b981', '#f59e0b'],
                        borderWidth: 0,
                        cutout: '75%'
                    }]
                },
                options: { maintainAspectRatio: false, plugins: { legend: { display: false } } }
            });

            // Bar Chart Data
            const catMap = {};
            expenses.forEach(i => { catMap[i.category] = (catMap[i.category] || 0) + i.amount; });
            
            charts.bar = new Chart(document.getElementById('barChart'), {
                type: 'bar',
                data: {
                    labels: Object.keys(catMap),
                    datasets: [{
                        label: 'Pengeluaran',
                        data: Object.values(catMap),
                        backgroundColor: '#6366f1',
                        borderRadius: 8
                    }]
                },
                options: { indexAxis: 'y', plugins: { legend: { display: false } } }
            });
        }

        function deleteItem(id) {
            data = data.filter(i => i.id !== id);
            localStorage.setItem('keuangan_db', JSON.stringify(data));
            renderUI();
            renderHistory();
        }

        function clearAll() {
            if(confirm("Hapus semua data permanen?")) {
                data = [];
                localStorage.setItem('keuangan_db', JSON.stringify(data));
                renderUI();
                renderHistory();
            }
        }

        function showToast() {
            const t = document.getElementById('toast');
            t.style.opacity = '1';
            setTimeout(() => t.style.opacity = '0', 2000);
        }
    </script>
</body>
</html>

