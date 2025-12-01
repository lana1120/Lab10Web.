# Lab10Web.

 - *Nama : Maulana Malik Ibrahim*
 -  *Nim : 312410185*
 -  *Kelas : TI.24.A2*

# 1. File: index.php (Halaman Utama)
```php
<?php
// index.php - Halaman utama dengan styling
?>
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Praktikum 10 - PHP OOP</title>
    <link rel="stylesheet" href="style.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
</head>
<body>
    <div class="container">
        <header class="header">
            <h1><i class="fas fa-code"></i> Praktikum 10: PHP OOP dengan Modularisasi</h1>
            <p>Implementasi Object-Oriented Programming dengan Class Library Form dan Database</p>
        </header>

        <div class="nav-menu">
            <div class="nav-item">
                <a href="setup.php" class="nav-card">
                    <i class="fas fa-database"></i>
                    <h3>Setup Database</h3>
                    <p>Jalankan ini pertama kali untuk membuat database dan tabel</p>
                </a>
            </div>
            
            <div class="nav-item">
                <a href="mobil.php" class="nav-card">
                    <i class="fas fa-car"></i>
                    <h3>Contoh Class Mobil</h3>
                    <p>Contoh dasar OOP dengan class Mobil</p>
                </a>
            </div>
            
            <div class="nav-item">
                <a href="form_input.php" class="nav-card">
                    <i class="fas fa-edit"></i>
                    <h3>Form Input</h3>
                    <p>Menggunakan class Form library</p>
                </a>
            </div>
            
            <div class="nav-item">
                <a href="lihat_data.php" class="nav-card">
                    <i class="fas fa-list"></i>
                    <h3>Lihat Data</h3>
                    <p>Menggunakan class Database library</p>
                </a>
            </div>
        </div>
        <!-- ... kode lainnya ... -->
    </div>
</body>
</html>
```

**Penjelasan:**
 - Meta Tag: `charset="UTF-8"` untuk karakter Bahasa Indonesia, `viewport` untuk responsif
 - CSS External: `style.css` untuk styling kustom, Font Awesome untuk ikon
 - Container: Pembungkus utama dengan class `container` untuk tata letak terpusat
 - Header: Judul aplikasi dengan ikon dan deskripsi
 - Navigation Menu: 4 card navigasi dengan ikon dan deskripsi masing-masing
 - Responsif: Menggunakan grid system dengan class `nav-menu` dan `nav-item`


# 2. File: config.php
```php
<?php
$config = [
    'host' => 'localhost',
    'username' => 'root',
    'password' => '',
    'db_name' => 'praktikum10'
];
?>
```
**Penjelasan:**
 - Array Konfigurasi: Menyimpan setting database dalam bentuk array
 - Parameter Standar:
     - `host`: localhost (server lokal)
     - `username`: root (default XAMPP)
     - `password`: kosong (default XAMPP)
     - `db_name`: praktikum10 (nama database yang akan dibuat)


  # 3. File: database.php
  ```php
<?php
class Database {
    protected $host;
    protected $user;
    protected $password;
    protected $db_name;
    protected $conn;

    // CONSTRUCTOR YANG BENAR
    public function __construct() {
        $this->getConfig();
        
        // Koneksi ke MySQL server (tanpa database dulu)
        $temp_conn = new mysqli($this->host, $this->user, $this->password);
        
        if ($temp_conn->connect_error) {
            die("Connection failed: " . $temp_conn->connect_error);
        }
        
        // BUAT DATABASE JIKA BELUM ADA
        $sql = "CREATE DATABASE IF NOT EXISTS " . $this->db_name;
        if ($temp_conn->query($sql) === TRUE) {
            // Koneksi ke database yang sudah dibuat
            $this->conn = new mysqli($this->host, $this->user, $this->password, $this->db_name);
            
            // BUAT TABEL JIKA BELUM ADA
            $this->createTables();
        } else {
            die("Error creating database: " . $temp_conn->error);
        }
        
        $temp_conn->close();
    }

    private function getConfig() {
        include_once("config.php");
        $this->host = $config['host'];
        $this->user = $config['username'];
        $this->password = $config['password'];
        $this->db_name = $config['db_name'];
    }

    private function createTables() {
        // SQL untuk membuat tabel mahasiswa
        $sql = "CREATE TABLE IF NOT EXISTS mahasiswa (
            id INT AUTO_INCREMENT PRIMARY KEY,
            nim VARCHAR(20) NOT NULL,
            nama VARCHAR(100) NOT NULL,
            alamat TEXT,
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        )";
        
        $this->conn->query($sql);
    }

    // METHOD QUERY UMUM (FLEXIBLE)
    public function query($sql) {
        return $this->conn->query($sql);
    }

    // METHOD GET UNTUK MENGAMBIL SATU DATA
    public function get($table, $where = null) {
        $sql = "SELECT * FROM " . $table;
        
        if ($where) {
            // Cek apakah $where sudah mengandung WHERE
            if (stripos(trim($where), 'WHERE') !== 0) {
                $sql .= " WHERE " . $where;
            } else {
                $sql .= " " . $where;
            }
        }
        
        $result = $this->conn->query($sql);
        if ($result && $result->num_rows > 0) {
            return $result->fetch_assoc(); // Return single row
        }
        return null;
    }

    // METHOD YANG BENAR UNTUK MENGAMBIL SEMUA DATA
    public function getAll($table, $condition = null) {
        $sql = "SELECT * FROM " . $table;
        
        if ($condition) {
            $condition = trim($condition);
            
            // CEK JENIS CONDITION (WHERE, ORDER BY, ATAU LIMIT)
            if (stripos($condition, 'WHERE') !== 0 && 
                stripos($condition, 'ORDER BY') !== 0 && 
                stripos($condition, 'LIMIT') !== 0) {
                // Jika bukan keyword SQL, anggap sebagai WHERE condition
                $sql .= " WHERE " . $condition;
            } else {
                // Jika sudah ada keyword SQL, langsung tambahkan
                $sql .= " " . $condition;
            }
        }
        
        return $this->conn->query($sql);
    }

    // METHOD INSERT DENGAN PROTEKSI SQL INJECTION
    public function insert($table, $data) {
        if (is_array($data) && !empty($data)) {
            $columns = [];
            $values = [];
            
            foreach($data as $key => $val) {
                $columns[] = $key;
                // REAL_ESCAPE_STRING UNTUK MENCEGAH SQL INJECTION
                $values[] = "'" . $this->conn->real_escape_string($val) . "'";
            }
            
            $columns_str = implode(", ", $columns);
            $values_str = implode(", ", $values);
            
            $sql = "INSERT INTO " . $table . " (" . $columns_str . ") VALUES (" . $values_str . ")";
            
            return $this->conn->query($sql);
        }
        return false;
    }

    // METHOD UPDATE
    public function update($table, $data, $where) {
        if (is_array($data) && !empty($data)) {
            $update_value = [];
            
            foreach($data as $key => $val) {
                $update_value[] = $key . "='" . $this->conn->real_escape_string($val) . "'";
            }
            
            $update_value_str = implode(", ", $update_value);
            
            $sql = "UPDATE " . $table . " SET " . $update_value_str . " WHERE " . $where;
            
            return $this->conn->query($sql);
        }
        return false;
    }

    // METHOD DELETE
    public function delete($table, $where) {
        $sql = "DELETE FROM " . $table . " WHERE " . $where;
        return $this->conn->query($sql);
    }
    
    // METHOD UNTUK MENGAMBIL ERROR TERAKHIR
    public function getError() {
        return $this->conn->error;
    }
    
    // METHOD UNTUK MENUTUP KONEKSI
    public function close() {
        $this->conn->close();
    }
}
?>
```

**FITUR UTAMA CLASS DATABASE:**
 - Auto-create Database: Otomatis membuat database jika belum ada
 - Auto-create Table: Otomatis membuat tabel jika belum ada
 - SQL Injection Protection: Menggunakan `real_escape_string()`
 - Flexible Query Methods: Mendukung berbagai jenis query
 - Error Handling: Method `getError()` untuk debugging


# 4. File: form.php
```php
<?php
class Form
{
    private $fields = array();
    private $action;
    private $submit;
    private $jumField = 0;
    private $title;

    public function __construct($action, $submit, $title = "")
    {
        $this->action = $action;  // URL tujuan form
        $this->submit = $submit;  // Teks tombol submit
        $this->title = $title;    // Judul form (opsional)
    }
    
    public function displayForm()
    {
        echo '<div class="card">';
        if ($this->title) {
            echo '<h2><i class="fas fa-edit"></i> ' . $this->title . '</h2>';
        }
        
        // FORM DENGAN METHOD POST
        echo "<form action='".$this->action."' method='POST' class='styled-form'>";
        echo '<div class="form-grid">';
        
        // LOOP UNTUK MENAMPILKAN SEMUA FIELD
        for ($j=0; $j<count($this->fields); $j++) {
            echo '<div class="form-group">';
            echo '<label for="'.$this->fields[$j]['name'].'">';
            echo '<i class="fas fa-pen"></i> '.$this->fields[$j]['label'].'</label>';
            echo '<input type="text" id="'.$this->fields[$j]['name'].'" 
                   name="'.$this->fields[$j]['name'].'" 
                   placeholder="Masukkan '.$this->fields[$j]['label'].'">';
            echo '</div>';
        }
        
        echo '</div>';
        echo '<div class="form-actions">';
        echo '<button type="submit" class="btn btn-success">
                <i class="fas fa-paper-plane"></i> '.$this->submit.'
              </button>';
        echo '</div>';
        echo "</form>";
        echo '</div>';
    }
    
    public function addField($name, $label)
    {
        $this->fields[$this->jumField]['name'] = $name;   // Nama field untuk PHP
        $this->fields[$this->jumField]['label'] = $label; // Label untuk user
        $this->jumField++; // Counter jumlah field
    }
}
?>
```
**KONSEP OOP DALAM CLASS FORM:**
 - Encapsulation: Property `private`, method `public`
 - Constructor: Inisialisasi object dengan parameter
 - Dynamic Field Management: Bisa tambah field dinamis dengan `addField()`
 - Reusable Component: Bisa digunakan di berbagai halaman


# 5. File: style.css (CSS Modern)
```php
/* RESET DAN BASE STYLES */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    line-height: 1.6;
    /* GRADIENT BACKGROUND MODERN */
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    padding: 20px;
}

/* CONTAINER UNTUK TATA LETAK TERPUSAT */
.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

/* CARD DESIGN DENGAN SHADOW DAN HOVER */
.card {
    background: rgba(255, 255, 255, 0.95);
    border-radius: 15px;
    padding: 30px;
    margin-bottom: 30px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
}

/* FORM GRID SYSTEM */
.form-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 20px;
    margin-bottom: 30px;
}

.form-group {
    margin-bottom: 20px;
}

.form-group label {
    display: block;
    margin-bottom: 8px;
    color: #555;
    font-weight: 600;
}

/* INPUT STYLING DENGAN FOCUS EFFECT */
.form-group input[type="text"] {
    width: 100%;
    padding: 12px 15px;
    border: 2px solid #ddd;
    border-radius: 8px;
    font-size: 16px;
    transition: border-color 0.3s ease;
}

.form-group input[type="text"]:focus {
    outline: none;
    border-color: #667eea;
    box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

/* BUTTON STYLING DENGAN GRADIENT */
.btn {
    display: inline-block;
    padding: 12px 30px;
    background: linear-gradient(45deg, #667eea, #764ba2);
    color: white;
    text-decoration: none;
    border-radius: 8px;
    font-weight: 600;
    border: none;
    cursor: pointer;
    transition: all 0.3s ease;
    font-size: 16px;
}

.btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 7px 20px rgba(102, 126, 234, 0.4);
}

/* TABLE STYLING */
.data-table {
    width: 100%;
    border-collapse: collapse;
    background: white;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.data-table thead {
    background: linear-gradient(45deg, #667eea, #764ba2);
    color: white;
}

.data-table th {
    padding: 15px;
    text-align: left;
    font-weight: 600;
}

.data-table td {
    padding: 15px;
    border-bottom: 1px solid #eee;
}

/* ZEBRA STRIPING UNTUK TABEL */
.data-table tbody tr:nth-child(even) {
    background-color: #f9f9f9;
}

.data-table tbody tr:hover {
    background-color: #f8f9fa;
}

/* RESPONSIVE DESIGN */
@media (max-width: 768px) {
    .container {
        padding: 10px;
    }
    
    .form-grid {
        grid-template-columns: 1fr;
    }
    
    .data-table {
        font-size: 14px;
    }
}
```
**FITUR CSS MODERN:**
 - CSS Grid: Untuk layout yang responsif
 - CSS Gradient: Untuk background dan button yang menarik
 - CSS Transition: Untuk efek hover yang smooth
 - Responsive Design: Media query untuk mobile
 - Modern Card Design: Shadow, border-radius, hover effects

# 6. File: lihat_data.php 
```php
<?php
include "database.php";
?>
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Data Mahasiswa - Praktikum 10</title>
    <link rel="stylesheet" href="style.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
</head>
<body>
    <div class="container">
        <header class="header">
            <h1><i class="fas fa-users"></i> Data Mahasiswa</h1>
            <p>Daftar mahasiswa yang tersimpan dalam database</p>
        </header>

        <!-- NAVIGATION BUTTONS -->
        <div style="margin-bottom: 20px;">
            <a href="form_input.php" class="btn btn-success">
                <i class="fas fa-plus"></i> Tambah Data Baru
            </a>
            <a href="index.php" class="btn btn-secondary">
                <i class="fas fa-home"></i> Halaman Utama
            </a>
        </div>

        <?php
        // BUAT OBJEK DATABASE
        $db = new Database();
        
        // QUERY LANGSUNG YANG AMAN DAN BENAR
        $sql = "SELECT * FROM mahasiswa ORDER BY id DESC";
        $result = $db->query($sql);
        
        if ($result && $result->num_rows > 0): 
        ?>
            <div class="card">
                <h2><i class="fas fa-list-alt"></i> Daftar Mahasiswa</h2>
                <div class="table-container">
                    <table class="data-table">
                        <thead>
                            <tr>
                                <th>No</th>
                                <th><i class="fas fa-id-card"></i> NIM</th>
                                <th><i class="fas fa-user"></i> Nama</th>
                                <th><i class="fas fa-map-marker-alt"></i> Alamat</th>
                                <th><i class="fas fa-calendar-alt"></i> Tanggal Input</th>
                                <th><i class="fas fa-cogs"></i> Aksi</th>
                            </tr>
                        </thead>
                        <tbody>
                            <?php
                            $no = 1;
                            // LOOP MELALUI SETIAP BARIS DATA
                            while ($row = $result->fetch_assoc()):
                            ?>
                            <tr>
                                <td><?php echo $no; ?></td>
                                <!-- HTMLSPECIALCHARS UNTUK MENCEGAH XSS -->
                                <td><strong><?php echo htmlspecialchars($row['nim']); ?></strong></td>
                                <td><?php echo htmlspecialchars($row['nama']); ?></td>
                                <td><?php echo htmlspecialchars($row['alamat']); ?></td>
                                <td><?php echo date('d/m/Y H:i', strtotime($row['created_at'])); ?></td>
                                <td>
                                    <div class="action-buttons">
                                        <!-- EDIT BUTTON -->
                                        <a href="edit.php?id=<?php echo $row['id']; ?>" 
                                           class="btn btn-warning btn-sm">
                                            <i class="fas fa-edit"></i> Edit
                                        </a>
                                        <!-- DELETE BUTTON DENGAN CONFIRMATION -->
                                        <a href="hapus.php?id=<?php echo $row['id']; ?>" 
                                           class="btn btn-danger btn-sm"
                                           onclick="return confirm('Yakin ingin menghapus?')">
                                            <i class="fas fa-trash"></i> Hapus
                                        </a>
                                    </div>
                                </td>
                            </tr>
                            <?php 
                            $no++;
                            endwhile; 
                            ?>
                        </tbody>
                    </table>
                </div>
                <div style="margin-top: 20px; text-align: center;">
                    <p>Total: <strong><?php echo ($no-1); ?> data</strong> ditemukan</p>
                </div>
            </div>
        <?php 
        else: 
        ?>
            <!-- TAMPILAN JIKA DATA KOSONG -->
            <div class="card">
                <div style="text-align: center; padding: 40px;">
                    <i class="fas fa-database" style="font-size: 4em; color: #667eea; margin-bottom: 20px;"></i>
                    <h3>Data Kosong</h3>
                    <p>Belum ada data mahasiswa yang tersimpan.</p>
                    <a href="form_input.php" class="btn btn-success" style="margin-top: 20px;">
                        <i class="fas fa-plus"></i> Tambah Data Pertama
                    </a>
                </div>
            </div>
        <?php 
        endif; 
        
        // TUTUP KONEKSI DATABASE
        $db->close();
        ?>
    </div>
</body>
</html>
```
**KEUNGGULAN IMPLEMENTASI INI:**
 - Query Aman: Menggunakan query langsung yang sudah teruji
 - XSS Protection: htmlspecialchars() untuk output data
 - User Experience: Tampilan berbeda untuk data kosong/ada
 - Clean Code: Struktur yang rapi dan mudah dibaca


# 7. File: proses_form.php
```php
<?php
include "database.php";

// PROSES JIKA FORM DI-SUBMIT
if ($_SERVER['REQUEST_METHOD'] == 'POST') {
    // VALIDASI INPUT
    $errors = [];
    $nim = trim($_POST['txtnim'] ?? '');
    $nama = trim($_POST['txtnama'] ?? '');
    $alamat = trim($_POST['txtalamat'] ?? '');
    
    if (empty($nim)) $errors[] = "NIM harus diisi";
    if (empty($nama)) $errors[] = "Nama harus diisi";
    
    // JIKA TIDAK ADA ERROR
    if (empty($errors)) {
        try {
            $db = new Database();
            
            // DATA UNTUK DISIMPAN
            $data = [
                'nim' => $nim,
                'nama' => $nama,
                'alamat' => $alamat
            ];
            
            // INSERT KE DATABASE
            if ($db->insert('mahasiswa', $data)) {
                $message = "Data berhasil disimpan!";
                $message_type = "success";
            } else {
                $message = "Gagal menyimpan data!";
                $message_type = "error";
            }
            
            $db->close();
            
        } catch (Exception $e) {
            $message = "Terjadi kesalahan: " . $e->getMessage();
            $message_type = "error";
        }
    } else {
        $message = implode("<br>", $errors);
        $message_type = "error";
    }
}
?>
```
**VALIDASI YANG DILAKUKAN:**
 - Request Method Check: Cek apakah form di-submit dengan POST
 - Input Trimming: Menghapus spasi di awal/akhir input
 - Required Field Validation: Cek field wajib diisi
 - Error Collection: Kumpulkan semua error sebelum diproses
 - Try-Catch: Tangani error database dengan gracefull

# Hasil OutPut
<img width="1919" height="1070" alt="Cuplikan layar 2025-12-01 201815" src="https://github.com/user-attachments/assets/49de7c98-3ec7-4188-bc54-ebc79201b545" />
<img width="1919" height="1059" alt="Cuplikan layar 2025-12-01 201729" src="https://github.com/user-attachments/assets/c0268a93-f813-436c-84a1-25dc3e082352" />
