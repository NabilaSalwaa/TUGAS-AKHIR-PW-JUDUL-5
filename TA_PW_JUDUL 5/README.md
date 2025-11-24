# 🧮 Kalkulator Interaktif

Aplikasi kalkulator interaktif yang modern dan responsif dengan fitur lengkap untuk perhitungan matematika sehari-hari.

## ✨ Fitur Utama

### 🎯 Basic Functionality
- **Operasi Aritmatika Dasar**: Penjumlahan, pengurangan, perkalian, dan pembagian
- **Perhitungan Berantai**: Mendukung operasi beruntun seperti `5 + 3 × 2`
- **Penanganan Error**: Deteksi pembagian dengan nol dan overflow
- **Support Keyboard**: Input menggunakan keyboard (angka, operator, Enter, Escape, dll)

### 📊 Advanced Features
- **History Perhitungan**: Menyimpan 5 perhitungan terakhir
- **Memory Functions**: M+, M-, MR, MC untuk penyimpanan sementara
- **Responsive Design**: Tampilan optimal untuk desktop dan mobile
- **Animasi Modern**: Transisi dan efek visual yang smooth

### 🎨 Interface Elements
- **Display**: Menampilkan angka dan hasil dengan animasi neon glow
- **Button Controls**: 
  - Angka 0-9
  - Operator (+, -, ×, ÷)
  - Clear (C) dan Clear Entry (CE)
  - Equals (=)
  - Decimal point (.)
  - Memory functions (MC, MR, M+, M-)
  - Toggle sign (±)
  - Backspace (⌫)
- **History Panel**: Panel interaktif yang dapat dibuka/tutup untuk melihat riwayat

## 🚀 Cara Menggunakan

### Input Manual
- Klik tombol pada kalkulator untuk memasukkan angka dan operator
- Gunakan tombol `=` untuk menghitung hasil
- `C` untuk menghapus semua, `CE` untuk menghapus entry saat ini
- `⌫` untuk menghapus digit terakhir

### Keyboard Shortcuts
- **Angka 0-9**: Input angka
- **Operator**: `+`, `-`, `*` (untuk ×), `/` (untuk ÷)
- **Enter** atau `=`: Menghitung hasil
- **Escape**: Clear all (C)
- **Delete**: Clear entry (CE)
- **Backspace**: Hapus digit terakhir
- **.**: Titik desimal

### Memory Functions
- **M+**: Menambah nilai display ke memory
- **M-**: Mengurangi nilai display dari memory
- **MR**: Memanggil nilai dari memory
- **MC**: Menghapus memory

### History Features
- 📜 Panel riwayat terbuka otomatis saat halaman dimuat
- 👆 Klik pada item riwayat untuk menggunakan hasilnya kembali
- 🗑️ Klik tombol "Hapus" untuk menghapus semua riwayat
- 🔽 Klik toggle untuk membuka/menutup panel riwayat

## 🛠️ Teknologi yang Digunakan

- **HTML5**: Struktur aplikasi
- **CSS3**: Styling dengan gradient, animasi, dan responsive design
- **JavaScript (Vanilla)**: Logika kalkulator dan interaktivitas
- **Modern CSS Features**: 
  - CSS Grid untuk layout tombol
  - Flexbox untuk alignment
  - Custom animations dan transitions
  - Backdrop filters untuk efek glassmorphism
  - Keyframe animations untuk efek dinamis

### ✅ Core Requirements (100%)
- [x] Display untuk menampilkan angka dan hasil
- [x] Button untuk angka 0-9
- [x] Button untuk operasi (+, -, ×, ÷)
- [x] Button Clear (C) dan Clear Entry (CE)
- [x] Button equals (=)
- [x] Button decimal point (.)

### ✅ Functionality (100%)
- [x] Operasi aritmatika dasar (tambah, kurang, kali, bagi)
- [x] Perhitungan berantai (misal: 5 + 3 × 2)
- [x] Penanganan error (pembagian dengan nol)
- [x] Keyboard support (angka dan operator)

### ✅ Advanced Features (100%)
- [x] History perhitungan (5 perhitungan terakhir)
- [x] Memory functions (M+, M-, MR, MC)
- [x] Responsive design untuk mobile dan desktop

## 🔧 Fitur Tambahan (Bonus)

- ✨ **Animasi Modern**: Efek hover, ripple, dan transisi yang smooth
- 🎨 **Glass Morphism Design**: Tampilan modern dengan backdrop blur
- 🌈 **Gradient Colors**: Warna gradient yang vibrant dan eye-catching
- 💫 **Neon Glow Effects**: Efek cahaya pada display dan tombol
- 🔔 **Error Messages**: Pesan error yang informatif dengan animasi
- 📊 **Visual Feedback**: Indikator memory dan notifikasi interaktif
- 🎯 **Color-coded Buttons**: 
  - 🔵 Cyan untuk Memory functions
  - 🟣 Purple untuk Operator
  - 🔴 Pink untuk Equals
  - ⚫ Gray untuk Special functions
- 👆 **Interactive History**: Klik untuk reuse hasil dari riwayat
- 🏷️ **Badge Counter**: Menampilkan jumlah riwayat tersimpan
- 🎭 **Hover Effects**: Transform dan shadow effects pada buttons
- ⌨️ **Extended Keyboard Support**: Termasuk Backspace, Delete, Escape

## 📁 Struktur File

```
TA_PW_JUDUL_5/
├── index.html          # File utama aplikasi (single file)
└── README.md          # Dokumentasi proyek
```

## 🎨 Skema Warna

- **Primary Gradient**: #667eea → #764ba2 → #f093fb (Purple to Pink)
- **Operator Buttons**: #667eea → #764ba2 → #8b5cf6 (Blue Purple)
- **Equals Button**: #f093fb → #f5576c → #ff6b9d (Pink to Red)
- **Memory Buttons**: #4facfe → #00f2fe → #43e97b (Cyan to Green)
- **Background Dark**: #1e1e2e → #2d2d44 (Dark Blue)
- **Text**: White dengan text-shadow untuk efek glow

## 🔄 Logika Kalkulator

Aplikasi menggunakan pendekatan state-based calculation dengan:
- **State Management**: Tracking displayValue, firstOperand, operator, waitingForSecondOperand
- **Memory System**: Variabel memoryValue untuk fungsi memory
- **History Array**: Menyimpan max 5 perhitungan terakhir
- **Error Handling**: 
  - Pembagian dengan nol
  - Overflow detection
  - Input validation (max 12 digit)
- **Chain Calculation**: Otomatis menghitung hasil sebelum operasi berikutnya
- **Number Formatting**: Format angka besar dengan exponential notation

## 💡 Cara Kerja

### Perhitungan Berantai
```javascript
5 + 3 × 2
// Step 1: 5 + 3 = 8
// Step 2: 8 × 2 = 16
```

### Memory Functions
```javascript
// Contoh penggunaan:
10 [M+]     // Memory: 10
5 [M+]      // Memory: 15
[MR]        // Display: 15
[MC]        // Memory: 0
```

### History
- Otomatis menyimpan setiap perhitungan
- Maksimal 5 item (FIFO - First In First Out)
- Klik item untuk load hasil ke display

## 🌟 Highlights

- 🎯 **Single File Application**: Semua kode dalam satu file HTML
- 🚀 **No Dependencies**: Pure HTML, CSS, JavaScript (Vanilla)
- ⚡ **Fast & Lightweight**: Load cepat tanpa library external
- 🎨 **Modern UI/UX**: Design yang menarik dan user-friendly
- 📱 **Mobile First**: Optimized untuk semua device
- ♿ **Accessible**: Tooltip dan keyboard support untuk accessibility

## 📞 Informasi

Dibuat sebagai bagian dari **Tugas Akhir Praktikum Judul 5 Pemrograman Web 2025** dengan spesifikasi lengkap sesuai requirement. Aplikasi ini mendemonstrasikan:
- HTML5 semantic elements
- CSS3 advanced features (Grid, Flexbox, Animations)
- JavaScript ES6+ features
- Responsive Web Design principles
- User Experience (UX) best practices

---

**✨ Nikmati pengalaman berhitung yang menyenangkan dengan Kalkulator Interaktif!**

*© 2025 - Tugas Akhir Pemrograman Web*
