<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nusantara Digest - Portal Berita Interaktif</title>
    <style>
        :root {
            --bg-color: #f3f4f6;
            --card-bg: #ffffff;
            --text-color: #1f2937;
            --text-muted: #6b7280;
            --primary: #2563eb;
            --border: #e5e7eb;
        }

        body.dark-mode {
            --bg-color: #0f172a;
            --card-bg: #1e293b;
            --text-color: #f8fafc;
            --text-muted: #94a3b8;
            --border: #334155;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', system-ui, sans-serif; transition: background 0.3s, color 0.3s; }
        body { background-color: var(--bg-color); color: var(--text-color); line-height: 1.6; }
        .container { max-width: 1100px; margin: 0 auto; padding: 0 20px; }

        /* Header Interaktif */
        header { background: var(--card-bg); border-bottom: 1px solid var(--border); sticky; top: 0; z-index: 100; box-shadow: 0 2px 10px rgba(0,0,0,0.05); }
        .header-content { display: flex; justify-content: space-between; align-items: center; padding: 16px 0; }
        .brand-logo { font-size: 24px; font-weight: 800; color: var(--text-color); text-decoration: none; }
        .brand-logo span { color: var(--primary); }

        .controls-group { display: flex; gap: 12px; align-items: center; }
        .search-box { padding: 8px 14px; border-radius: 20px; border: 1px solid var(--border); background: var(--bg-color); color: var(--text-color); outline: none; font-size: 14px; }
        .btn-toggle { background: var(--primary); color: white; border: none; padding: 8px 14px; border-radius: 20px; cursor: pointer; font-weight: 600; font-size: 13px; }

        /* Filter Kategori JS */
        .category-bar { display: flex; gap: 10px; margin: 24px 0 10px; overflow-x: auto; padding-bottom: 5px; }
        .cat-btn { padding: 6px 16px; border-radius: 20px; border: 1px solid var(--border); background: var(--card-bg); color: var(--text-color); cursor: pointer; font-size: 14px; font-weight: 600; }
        .cat-btn.active { background: var(--primary); color: white; border-color: var(--primary); }

        /* Grid Artikel */
        .articles-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 24px; margin-bottom: 40px; }
        .article-card { background: var(--card-bg); border-radius: 12px; overflow: hidden; border: 1px solid var(--border); display: flex; flex-direction: column; }
        .card-banner { height: 160px; background: linear-gradient(135deg, #1e3a8a, #3b82f6); color: white; display: flex; align-items: center; justify-content: center; font-weight: 700; font-size: 16px; }
        .card-body { padding: 20px; flex-grow: 1; display: flex; flex-direction: column; }
        .badge { font-size: 11px; font-weight: 700; color: var(--primary); text-transform: uppercase; margin-bottom: 8px; }
        .card-title { font-size: 17px; font-weight: 700; margin-bottom: 10px; }
        .card-text { font-size: 14px; color: var(--text-muted); margin-bottom: 16px; flex-grow: 1; }
        
        .card-footer { display: flex; justify-content: space-between; align-items: center; border-top: 1px solid var(--border); padding-top: 12px; }
        .btn-read { background: transparent; color: var(--primary); border: none; font-weight: 700; cursor: pointer; font-size: 13px; }
        .like-btn { background: var(--bg-color); border: 1px solid var(--border); padding: 4px 10px; border-radius: 12px; color: var(--text-color); cursor: pointer; font-size: 12px; }

        /* Widget Interaktif (Poll/Jajak Pendapat) */
        .poll-widget { background: var(--card-bg); border-radius: 12px; padding: 24px; border: 1px solid var(--border); margin-bottom: 40px; }
        .poll-option { margin-top: 12px; background: var(--bg-color); padding: 10px 14px; border-radius: 8px; cursor: pointer; border: 1px solid var(--border); position: relative; overflow: hidden; }
        .poll-progress { position: absolute; left: 0; top: 0; bottom: 0; background: rgba(37, 99, 235, 0.2); width: 0%; transition: width 0.5s ease; }
        .poll-text { position: relative; z-index: 1; display: flex; justify-content: space-between; font-weight: 600; font-size: 14px; }

        /* Modal Popup Interaktif */
        .modal-overlay { position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: rgba(0,0,0,0.6); display: none; align-items: center; justify-content: center; z-index: 1000; padding: 20px; }
        .modal-card { background: var(--card-bg); max-width: 600px; width: 100%; border-radius: 12px; padding: 30px; position: relative; max-height: 85vh; overflow-y: auto; }
        .close-modal { position: absolute; top: 15px; right: 20px; font-size: 24px; cursor: pointer; color: var(--text-muted); }

        footer { background: var(--card-bg); border-top: 1px solid var(--border); text-align: center; padding: 20px; color: var(--text-muted); font-size: 13px; }
    </style>
</head>
<body>

    <!-- Header + Live Search & Dark Mode -->
    <header>
        <div class="container header-content">
            <a href="#" class="brand-logo">NUSA<span>DIGEST</span></a>
            <div class="controls-group">
                <input type="text" id="searchInput" class="search-box" placeholder="Cari artikel..." onkeyup="filterArticles()">
                <button class="btn-toggle" onclick="toggleDarkMode()" id="themeBtn">🌙 Dark</button>
            </div>
        </div>
    </header>

    <div class="container">

        <!-- Category Filters (JS) -->
        <div class="category-bar">
            <button class="cat-btn active" onclick="filterCategory('all', this)">Semua</button>
            <button class="cat-btn" onclick="filterCategory('Teknologi', this)">Teknologi</button>
            <button class="cat-btn" onclick="filterCategory('Finansial', this)">Finansial</button>
            <button class="cat-btn" onclick="filterCategory('Sains', this)">Sains</button>
        </div>

        <!-- Dynamic Articles Grid -->
        <div class="articles-grid" id="articlesGrid">
            
            <div class="article-card" data-category="Teknologi">
                <div class="card-banner" style="background: linear-gradient(135deg, #059669, #10b981);">📱 TEKNOLOGI</div>
                <div class="card-body">
                    <span class="badge">Teknologi</span>
                    <h3 class="card-title">Pengembangan Komputasi Awan Masa Depan</h3>
                    <p class="card-text">Inovasi arsitektur cloud server kini memungkinkan pemrosesan data kilat dengan tingkat keamanan tinggi...</p>
                    <div class="card-footer">
                        <button class="btn-read" onclick="openModal('Pengembangan Komputasi Awan Masa Depan', 'Teknologi sistem komputasi terdistribusi kini menjadi tulang punggung utama efisiensi industri digital global.')">Baca Selengkapnya</button>
                        <button class="like-btn" onclick="addLike(this)">❤️ <span>12</span></button>
                    </div>
                </div>
            </div>

            <div class="article-card" data-category="Finansial">
                <div class="card-banner" style="background: linear-gradient(135deg, #d97706, #f59e0b);">📈 FINANSIAL</div>
                <div class="card-body">
                    <span class="badge">Finansial</span>
                    <h3 class="card-title">Strategi Pengelolaan Keuangan Digital</h3>
                    <p class="card-text">Tips efisien dalam mengatur portofolio dan manajemen risiko di era ekonomi serba otomatis...</p>
                    <div class="card-footer">
                        <button class="btn-read" onclick="openModal('Strategi Pengelolaan Keuangan Digital', 'Pentingnya diversifikasi aset dan pemanfaatan sistem pembayaran terintegrasi untuk stabilitas finansial.')">Baca Selengkapnya</button>
                        <button class="like-btn" onclick="addLike(this)">❤️ <span>28</span></button>
                    </div>
                </div>
            </div>

            <div class="article-card" data-category="Sains">
                <div class="card-banner" style="background: linear-gradient(135deg, #7c3aed, #8b5cf6);">🧬 SAINS</div>
                <div class="card-body">
                    <span class="badge">Sains</span>
                    <h3 class="card-title">Riset Energi Terbarukan Musim Ini</h3>
                    <p class="card-text">Para peneliti berhasil menemukan material baru yang dapat meningkatkan efisiensi panel surya hingga 40%...</p>
                    <div class="card-footer">
                        <button class="btn-read" onclick="openModal('Riset Energi Terbarukan Musim Ini', 'Penemuan sel surya berbasis perovskite memberikan harapan baru bagi penyediaan energi ramah lingkungan.')">Baca Selengkapnya</button>
                        <button class="like-btn" onclick="addLike(this)">❤️ <span>45</span></button>
                    </div>
                </div>
            </div>

        </div>

        <!-- Interactive Poll Widget -->
        <div class="poll-widget">
            <h3 style="margin-bottom: 6px;">📊 Jajak Pendapat Pembaca</h3>
            <p style="font-size: 14px; color: var(--text-muted); margin-bottom: 16px;">Menurut Anda, seberapa penting efisiensi sistem otomatisasi digital saat ini?</p>
            
            <div class="poll-option" onclick="votePoll(this, 68)">
                <div class="poll-progress"></div>
                <div class="poll-text"><span>Sangat Penting</span><span class="percent-text">68%</span></div>
            </div>
            <div class="poll-option" onclick="votePoll(this, 24)">
                <div class="poll-progress"></div>
                <div class="poll-text"><span>Cukup Penting</span><span class="percent-text">24%</span></div>
            </div>
            <div class="poll-option" onclick="votePoll(this, 8)">
                <div class="poll-progress"></div>
                <div class="poll-text"><span>Biasa Saja</span><span class="percent-text">8%</span></div>
            </div>
        </div>

    </div>

    <!-- Article Modal Popup -->
    <div class="modal-overlay" id="articleModal">
        <div class="modal-card">
            <span class="close-modal" onclick="closeModal()">&times;</span>
            <h2 id="modalTitle" style="margin-bottom: 12px; color: var(--primary);">Judul Artikel</h2>
            <p id="modalBody" style="color: var(--text-color); font-size: 15px; line-height: 1.7;">Isi artikel lengkap...</p>
        </div>
    </div>

    <footer>
        &copy; 2026 NusaDigest Media Network. Hak Cipta Dilindungi Undang-Undang.
    </footer>

    <!-- JavaScript Interaktif -->
    <script>
        // 1. Dark Mode Toggle
        function toggleDarkMode() {
            document.body.classList.toggle('dark-mode');
            const btn = document.getElementById('themeBtn');
            if (document.body.classList.contains('dark-mode')) {
                btn.innerHTML = '☀️ Light';
            } else {
                btn.innerHTML = '🌙 Dark';
            }
        }

        // 2. Filter Kategori
        function filterCategory(category, element) {
            document.querySelectorAll('.cat-btn').forEach(btn => btn.classList.remove('active'));
            element.classList.add('active');

            const cards = document.querySelectorAll('.article-card');
            cards.forEach(card => {
                if (category === 'all' || card.getAttribute('data-category') === category) {
                    card.style.display = 'flex';
                } else {
                    card.style.display = 'none';
                }
            });
        }

        // 3. Live Search Bar Filter
        function filterArticles() {
            const query = document.getElementById('searchInput').value.toLowerCase();
            const cards = document.querySelectorAll('.article-card');
            cards.forEach(card => {
                const title = card.querySelector('.card-title').innerText.toLowerCase();
                const text = card.querySelector('.card-text').innerText.toLowerCase();
                if (title.includes(query) || text.includes(query)) {
                    card.style.display = 'flex';
                } else {
                    card.style.display = 'none';
                }
            });
        }

        // 4. Like Counter Generator
        function addLike(btn) {
            const span = btn.querySelector('span');
            let count = parseInt(span.innerText);
            span.innerText = count + 1;
            btn.style.borderColor = '#2563eb';
            btn.style.color = '#2563eb';
        }

        // 5. Interactive Poll Voting
        function votePoll(element, percentage) {
            const parent = element.parentElement;
            parent.querySelectorAll('.poll-progress').forEach(p => p.style.width = '0%');
            const progress = element.querySelector('.poll-progress');
            progress.style.width = percentage + '%';
        }

        // 6. Modal Popup Handler
        function openModal(title, bodyText) {
            document.getElementById('modalTitle').innerText = title;
            document.getElementById('modalBody').innerText = bodyText;
            document.getElementById('articleModal').style.display = 'flex';
        }

        function closeModal() {
            document.getElementById('articleModal').style.display = 'none';
        }
    </script>
</body>
</html>
