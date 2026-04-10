 <!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>KOMA.com</title>

<style>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    background: #f5f5f5;
}

/* Navbar */
.navbar {
    background: #005bac;
    color: white;
    padding: 15px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.menu {
    cursor: pointer;
    font-size: 20px;
}

/* Dropdown */
.dropdown {
    display: none;
    position: absolute;
    right: 20px;
    top: 60px;
    background: white;
    border: 1px solid #ccc;
    border-radius: 5px;
}

.dropdown div {
    padding: 10px;
    cursor: pointer;
}

.dropdown div:hover {
    background: #eee;
}

/* Search */
.search-box {
    margin: 15px;
    text-align: center;
}

.search-box input {
    width: 80%;
    padding: 8px;
}

/* Container */
.container {
    max-width: 900px;
    margin: auto;
    padding: 20px;
}

/* Grid */
.news-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
}

/* Card */
.card {
    background: white;
    border-radius: 8px;
    overflow: hidden;
    cursor: pointer;
}

.card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
}

.card-title {
    padding: 10px;
    font-weight: bold;
}

/* Detail */
.detail {
    display: none;
    background: white;
    padding: 20px;
    border-radius: 8px;
}

.detail img {
    width: 100%;
}

.back-btn {
    background: #005bac;
    color: white;
    padding: 8px;
    border: none;
    cursor: pointer;
    margin-bottom: 10px;
}
</style>
</head>

<body>

<div class="navbar">
    <div>KOMA.com</div>

    <div style="display:flex; align-items:center; gap:10px;">
        <input 
            type="text" 
            placeholder="Cari berita..." 
            onkeyup="searchNews(this.value)"
            style="padding:5px; border:none; border-radius:3px;"
        >
        <span class="menu" onclick="toggleMenu()">⋮</span>
    </div>
</div>

<div id="dropdown" class="dropdown">
    <div>Profil</div>
    <div>Pengaturan</div>
    <div>Keluar</div>
</div>

<div class="container">

    <!-- LIST -->
    <div id="list" class="news-grid">

        <div class="card" data-title="literasi" onclick="openNews('literasi')">
            <img src="https://images.unsplash.com/photo-1524995997946-a1c2e315a42f">
            <div class="card-title">Pentingnya Literasi</div>
        </div>

        <div class="card" data-title="mbg" onclick="openNews('mbg')">
            <img src="https://blue.kumparan.com/image/upload/fl_progressive,fl_lossy,c_fill,f_auto,q_auto:best,w_640/v1634025439/01k6a6dakb0ng7b49yfssmw9nr.jpg">
            <div class="card-title">Program MBG</div>
        </div>

        <!-- BERITA BARU -->
        <div class="card" data-title="pendidikan" onclick="openNews('pendidikan')">
            <img src="https://images.unsplash.com/photo-1503676260728-1c00da094a0b">
            <div class="card-title">Perkembangan Pendidikan di Indonesia</div>
        </div>

    </div>

    <!-- DETAIL -->
    <div id="detail" class="detail">
        <button class="back-btn" onclick="goBack()">← Kembali</button>
        <div id="content"></div>
    </div>

</div>

<script>
function openNews(type) {
    document.getElementById("list").style.display = "none";
    document.getElementById("detail").style.display = "block";

    let content = "";

    if (type === "literasi") {
        content = `
            <h2>Pentingnya Literasi di Dunia Pendidikan untuk Masa Depan Generasi</h2>
            <img src="https://images.unsplash.com/photo-1524995997946-a1c2e315a42f">

            <p>Literasi merupakan salah satu kemampuan dasar yang sangat penting dalam dunia pendidikan. Tidak hanya mencakup kemampuan membaca dan menulis, literasi juga melibatkan kemampuan memahami, menganalisis, dan menggunakan informasi secara efektif.</p>

            <p>Di era digital saat ini, literasi menjadi semakin kompleks. Seseorang tidak hanya dituntut mampu membaca buku, tetapi juga harus mampu memahami informasi dari internet, media sosial, dan berbagai platform digital lainnya.</p>

            <p>Menurut para ahli pendidikan, rendahnya tingkat literasi dapat berdampak pada kualitas sumber daya manusia. Individu dengan literasi rendah cenderung kesulitan dalam berpikir kritis dan mengambil keputusan.</p>

            <p><i>"Literasi adalah fondasi utama dalam membangun generasi yang cerdas, kritis, dan adaptif terhadap perubahan zaman."</i></p>

            <p>Oleh karena itu, sekolah memiliki peran penting dalam menumbuhkan budaya literasi. Program seperti membaca 15 menit sebelum pelajaran dimulai, pojok baca di kelas, dan perpustakaan digital menjadi langkah nyata dalam meningkatkan minat baca siswa.</p>

            <p>Tidak hanya sekolah, keluarga juga memiliki peran penting. Orang tua diharapkan dapat membiasakan anak membaca sejak dini agar literasi menjadi bagian dari kehidupan sehari-hari.</p>

            <p>Selain itu, pemerintah juga terus mendorong berbagai program literasi nasional. Kampanye gemar membaca dan penyediaan buku gratis menjadi salah satu upaya dalam meningkatkan literasi masyarakat.</p>

            <p>Dengan meningkatnya literasi, generasi muda diharapkan mampu menghadapi tantangan global, seperti perkembangan teknologi, arus informasi yang cepat, serta persaingan di dunia kerja.</p>

            <p>Pada akhirnya, literasi bukan hanya sekadar kemampuan membaca, tetapi juga kemampuan untuk memahami dunia secara lebih luas dan mendalam.</p>
        `;
    }

    if (type === "mbg") {
        content = `
            <h2>Program MBG: Makanan Bergizi Gratis untuk Meningkatkan Kesehatan Siswa</h2>
            <img src="https://asset.kompas.com/crops/ztBeB2Tov4RbtLvU9AIJF9r_DcM=/0x0:0x0/1200x800/data/photo/2025/05/28/683682b4a9481.jpg">

            <p>Program MBG (Makanan Bergizi Gratis) merupakan salah satu kebijakan pemerintah dalam meningkatkan kualitas kesehatan siswa di Indonesia.</p>

            <p>Program ini bertujuan untuk memberikan asupan makanan sehat dan bergizi kepada siswa secara gratis, terutama di tingkat sekolah dasar dan menengah.</p>

            <p>Gizi yang cukup sangat penting bagi perkembangan anak. Nutrisi yang seimbang dapat meningkatkan konsentrasi belajar, daya ingat, serta kesehatan secara keseluruhan.</p>

            <p><i>"Anak yang sehat akan memiliki kemampuan belajar yang lebih optimal dan prestasi yang lebih baik."</i></p>

            <p>Makanan yang disediakan dalam program MBG biasanya terdiri dari karbohidrat, protein, sayuran, dan buah-buahan yang disesuaikan dengan kebutuhan gizi anak.</p>

            <p>Program ini juga menjadi solusi dalam mengatasi masalah kekurangan gizi yang masih terjadi di beberapa daerah di Indonesia.</p>

            <p>Selain manfaat kesehatan, program MBG juga memberikan dampak sosial, seperti meningkatkan kehadiran siswa di sekolah dan mengurangi kesenjangan sosial.</p>

            <p>Pelaksanaan program ini melibatkan berbagai pihak, termasuk pemerintah daerah, sekolah, dan penyedia makanan.</p>

            <p>Ke depan, program MBG diharapkan dapat menjangkau lebih banyak siswa dan menjadi bagian dari sistem pendidikan nasional yang berkelanjutan.</p>

            <p>Dengan adanya program ini, diharapkan generasi muda Indonesia dapat tumbuh menjadi individu yang sehat, cerdas, dan siap menghadapi masa depan.</p>
        `;
    }

    if (type === "pendidikan") {
        content = `
            <h2>Perkembangan Pendidikan di Indonesia Menuju Era Digital</h2>
            <img src="https://images.unsplash.com/photo-1503676260728-1c00da094a0b">

            <p>Pendidikan di Indonesia terus mengalami perkembangan yang signifikan dari waktu ke waktu. Berbagai inovasi dilakukan untuk meningkatkan kualitas pembelajaran.</p>

            <p>Salah satu perubahan besar adalah pemanfaatan teknologi dalam dunia pendidikan. Pembelajaran kini tidak hanya dilakukan di dalam kelas, tetapi juga secara daring melalui berbagai platform digital.</p>

            <p>Transformasi digital ini memberikan banyak manfaat, seperti akses informasi yang lebih luas dan metode pembelajaran yang lebih interaktif.</p>

            <p><i>"Teknologi menjadi jembatan untuk menciptakan pendidikan yang lebih inklusif dan merata."</i></p>

            <p>Namun, tantangan juga masih ada, seperti kesenjangan akses internet di beberapa daerah serta keterbatasan fasilitas pendukung.</p>

            <p>Untuk mengatasi hal tersebut, pemerintah terus berupaya meningkatkan infrastruktur pendidikan, termasuk penyediaan jaringan internet dan perangkat teknologi di sekolah.</p>

            <p>Selain itu, peningkatan kualitas guru juga menjadi fokus utama. Pelatihan dan pengembangan kompetensi guru terus dilakukan agar mereka mampu beradaptasi dengan perubahan zaman.</p>

            <p>Pendidikan karakter juga tetap menjadi perhatian penting dalam sistem pendidikan nasional, agar siswa tidak hanya cerdas secara akademik tetapi juga memiliki moral yang baik.</p>

            <p>Dengan berbagai upaya tersebut, diharapkan pendidikan di Indonesia mampu mencetak generasi yang unggul, kreatif, dan siap bersaing di tingkat global.</p>

            <p>Ke depan, pendidikan di Indonesia akan terus berkembang seiring dengan kemajuan teknologi dan kebutuhan zaman yang semakin kompleks.</p>
        `;
    }

    document.getElementById("content").innerHTML = content;
}

function goBack() {
    document.getElementById("list").style.display = "grid";
    document.getElementById("detail").style.display = "none";
}


// kembali
function goBack() {
    document.getElementById("list").style.display = "grid";
    document.getElementById("detail").style.display = "none";
}

// search
function searchNews(keyword) {
    let cards = document.querySelectorAll(".card");
    cards.forEach(card => {
        let title = card.getAttribute("data-title");
        card.style.display = title.includes(keyword.toLowerCase()) ? "block" : "none";
    });
}

// menu titik tiga
function toggleMenu() {
    let menu = document.getElementById("dropdown");
    menu.style.display = menu.style.display === "block" ? "none" : "block";
}
</script>

</body>
</html>
