# Dokumentasi Website PPDB Online SMK Nusantara

Pada dokumentasi ini, terdapat fitur membuat laporan PDF yang dibuat pada **Website PPDB Online SMK Nusantara**, yang dapat diakses langsung melalui dashboard staf.

* **Link Website:** Berjalan di `localhost`

---

### Identitas Pembuat
* **Nama:** Benedictus Imanuel Wicaksono
* **NRP:** 5025251039

---

## 1. Fitur Laporan PDF (FPDF)

Fitur ini memungkinkan staf (**Admin**, **Pengurus**, dan **Pegawai**) untuk mengunduh atau mencetak rekapitulasi data pendaftaran siswa baru ke dalam format PDF yang rapi. Laporan ini dibuat menggunakan library **FPDF** dan di-*generate* langsung dari data database MySQL.

![Tampilan Cetak Laporan PDF](image.png)<br>
![Tampilan Cetak PDF](image-1.png)<br>

---

## 2. Langkah-Langkah Implementasi

### Langkah 1: Menyiapkan Library FPDF
Library FPDF diunduh dari situs resmi ([fpdf.org](http://www.fpdf.org/)). Karena proyek ini menggunakan PHP modern, file library diletakkan di dalam folder khusus agar struktur proyek tetap rapi.

![Letak fpdf folder](image-2.png)<br>

File `fpdf.php` dan folder `font/` dipindahkan ke dalam direktori:
```text
ppdb-online-smk/fpdf/
```

---

### Langkah 2: Membuat Script Generator PDF (`cetak-laporan.php`)
File `cetak-laporan.php` dibuat di direktori utama. File ini bertugas mengambil data dari database, menyusunnya ke dalam *layout* tabel FPDF, lalu menampilkannya ke browser.

**Source Code `cetak-laporan.php`:**

```php
<?php
declare(strict_types=1);
require_once __DIR__ . '/koneksi.php';
require_once __DIR__ . '/fpdf/fpdf.php';

$actor = require_roles(['admin', 'pengurus', 'pegawai']); 
$pdo = db();

$pdf = new FPDF('L', 'mm', 'A4');
$pdf->AddPage();

// --- HEADER LAPORAN ---
$pdf->SetFont('Arial', 'B', 16);
$pdf->Cell(270, 8, 'LAPORAN REKAPITULASI PENDAFTARAN SISWA', 0, 1, 'C');
$pdf->SetFont('Arial', 'B', 12);
$pdf->Cell(270, 8, 'SMK NUSANTARA - TAHUN AJARAN 2026/2027', 0, 1, 'C');
$pdf->Cell(10, 7, '', 0, 1);

// --- HEADER TABEL ---
$pdf->SetFont('Arial', 'B', 10);
$pdf->Cell(10, 8, 'No', 1, 0, 'C');
$pdf->Cell(40, 8, 'No. Pendaftaran', 1, 0, 'C');
$pdf->Cell(60, 8, 'Nama Lengkap', 1, 0, 'C');
$pdf->Cell(35, 8, 'NISN', 1, 0, 'C');
$pdf->Cell(40, 8, 'Jurusan', 1, 0, 'C');
$pdf->Cell(35, 8, 'No. HP', 1, 0, 'C');
$pdf->Cell(50, 8, 'Status', 1, 1, 'C');

// --- ISI TABEL DARI DATABASE ---
$pdf->SetFont('Arial', '', 10);
$query = "
    SELECT p.nomor_pendaftaran, s.nama_lengkap, s.nisn, s.no_hp, j.kode_jurusan, p.status 
    FROM pendaftaran p
    INNER JOIN siswa s ON p.user_id = s.user_id
    INNER JOIN jurusan j ON p.jurusan_id = j.id
    ORDER BY p.created_at DESC
";
$stmt = $pdo->query($query);
$no = 1;

while ($row = $stmt->fetch()) {
    $pdf->Cell(10, 7, (string)$no, 1, 0, 'C');
    $pdf->Cell(40, 7, $row['nomor_pendaftaran'] ?? '-', 1, 0, 'C');
    $pdf->Cell(60, 7, $row['nama_lengkap'], 1, 0, 'L'); 
    $pdf->Cell(35, 7, $row['nisn'], 1, 0, 'C');
    $pdf->Cell(40, 7, $row['kode_jurusan'], 1, 0, 'C');
    $pdf->Cell(35, 7, $row['no_hp'], 1, 0, 'C');
    $pdf->Cell(50, 7, ucfirst($row['status']), 1, 1, 'C');
    $no++;
}

// Menambahkan keterangan siapa yang mencetak
$pdf->SetY(-15);
$pdf->SetFont('Arial', 'I', 8);
$pdf->Cell(0, 10, 'Dicetak oleh: ' . $actor['nama_lengkap'] . ' (' . role_label((string)$actor['role']) . ')', 0, 0, 'L');

$pdf->Output('I', 'Laporan_PPDB_SMKNusantara.pdf');
?>
```

---

### Langkah 3: Menambahkan Akses di Dashboard Staf
Agar laporan bisa diakses dari Dashboard, tombol navigasi ditambahkan pada file `dashboard.php`. Tombol ini menggunakan atribut `target="_blank"` agar PDF terbuka di tab baru.

![Tampilan Tombol Cetak PDF](image.png)<br>

**Source Code (Potongan `dashboard.php`):**

```html
<?php if (in_array($role, ['admin', 'pengurus', 'pegawai'], true)): ?>
<section class="panel">
  <div class="panel-head"><h2>Laporan Rekapitulasi PPDB</h2></div>
  <p style="font-size:13px;color:var(--muted);margin:0 0 14px">Pantau persentase okupansi daya tampung tiap program keahlian dan unduh laporan rekapitulasi.</p>
  <div style="display:flex; gap:10px; flex-wrap:wrap;">
    <a class="btn btn-sm" href="halaman_pengurus.php">Buka Laporan PPDB</a>
    <a class="btn btn-sm" href="cetak-laporan.php" target="_blank" style="background-color:#e11d48; color:white;">Cetak PDF</a>
  </div>
</section>
<?php endif; ?>
```

---

### Langkah 4: Penerapan Hak Akses (*Role-Based Access Control*)
Keamanan data dijaga dengan memastikan hanya staf dengan *role* tertentu yang bisa mengakses file PDF. Hal ini diterapkan langsung di baris paling atas `cetak-laporan.php`:

```php
$actor = require_roles(['admin', 'pengurus', 'pegawai']); 
```

Fungsi `require_roles` akan otomatis menghentikan eksekusi dan mengalihkan pengguna ke halaman login jika mereka belum masuk (atau memiliki *role* siswa). Nama staf yang mencetak laporan juga otomatis tercetak di bagian *footer* PDF.

