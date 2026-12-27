# Rangkuman Strategi Swing Trading & Long Hold Spot BTC (Indodax Pro)

Dokumen ini merangkum panduan lengkap strategi kombinasi **Long Hold (70%)** dan **Swing Trading Mingguan (30%)** menggunakan **Spot BTC** di bursa lokal berizin OJK (**Indodax Pro**).

---

## 1. Pemilihan Platform: Spot CEX vs. Derivatif (XTB)
* **Hindari Derivatif/CFD (seperti XTB) untuk Strategi Ini:** Instrumen CFD mengenakan biaya *swap* harian setiap tengah malam saat posisi ditahan dari akhir pekan ke awal pekan, tidak memberikan kepemilikan koin fisik, serta memiliki risiko likuidasi (*margin call*) jika harga koreksi tajam.
* **Gunakan Bursa Spot Resmi OJK (Indodax Mode Pro / Tokocrypto):**
  * **Bebas Biaya Simpan:** Koin BTC murni dapat ditahan tanpa potongan harian meskipun harga sedang turun.
  * **Struktur Pajak & Fee Transparan:** Sesuai ketentuan pajak kripto (PMK 50/2025), transaksi kripto bebas PPN dan dikenakan PPh Pasal 22 Final sebesar **0,21%** saat penjualan.
  * **Estimasi Total Biaya Indodax Pro (Pair IDR):**
    * **Limit Order (*Maker*):** Beli **~0,11%** | Jual **~0,32%** (Total bolak-balik **~0,43%**).
    * **Market/Instant Order (*Taker*):** Beli **~0,21%** | Jual **~0,42%** (Lebih mahal dan berisiko *slippage*).

---

## 2. Manajemen Deposit, Withdraw & Jenis Order
* **Metode Deposit:**
  * **Modal Kecil (<= Rp100.000):** Gunakan **QRIS** karena gratis biaya admin (0%) untuk nominal hingga Rp100.000.
  * **Modal Besar (> Rp100.000):** Gunakan **Virtual Account (VA) Rekening Bank** karena biayanya *flat* (Rp0 – Rp3.330), jauh lebih hemat dibanding potongan persentase *e-wallet*/QRIS (0,7% – 2%).
* **Metode Withdraw:**
  * Penarikan ke rekening bank memiliki batas minimal **Rp100.000** dengan biaya admin *flat* **Rp10.000**.
  * **Aturan Penting:** Jangan tarik dana ke bank setiap minggu. Biarkan modal dan hasil penjualan mengendap di saldo **IDR/USDT** aplikasi agar tidak terpotong Rp10.000 berulang kali.
* **Jenis Order Wajib:** Selalu gunakan **Limit Order (*Maker*)** pada tab **Indodax Pro** (hindari mode *Lite* atau *Instant Order*) untuk menekan biaya transaksi ke level terendah.

---

## 3. Alokasi Modal & Strategi Keluar Market
* **Pemisahan Kantong Modal (Core-Satellite):**
  * **70% Long Hold (Core):** Beli BTC saat koreksi dalam dan simpan jangka panjang. Jangan ikut dijual saat kenaikan mingguan tipis.
  * **30% Swing Mingguan (Satellite):** Khusus untuk ritme beli di akhir pekan dan pasang target jual (*Limit Sell*) di awal pekan (target kenaikan **3% – 5%**).
  * **Compounding Profit:** Keuntungan bersih dari setiap siklus *swing* langsung dibelikan BTC dan digabungkan ke kantong *Long Hold*.
* **Tempat Parkir Dana Saat Narasi Negatif (Misal: Koreksi Sektor Tech/AI):**
  * Gunakan **USDT** (atau **IDR**) sebagai tempat parkir sementara dana *swing* (30%), bukan token emas (PAXG/XAUT).
  * USDT menjaga nilai tetap stabil tanpa fluktuasi harga komoditas dan menghindari biaya transaksi ganda (*double fee*) saat ingin membeli BTC kembali di akhir pekan.

---

## 4. Indikator Teknikal untuk Eksekusi Mingguan
Gunakan grafik **Indodax Pro** dengan kombinasi 3 indikator utama pada *timeframe* **4 Jam (4H)** dan **1 Hari (1D)**:

| Indikator | Pengaturan | Sinyal Beli (Akhir Pekan) | Sinyal Jual (Awal Pekan) |
| :--- | :--- | :--- | :--- |
| **RSI** | Periode 14 (4H) | Turun ke area **30 – 35** (*oversold*), lalu mulai berbelok naik. | Naik mendekati **65 – 70** (*overbought*). |
| **EMA** | EMA 20 & EMA 50 (4H)<br>EMA 200 (1D) | Harga memantul dari **EMA 50 (4H)** dan tren besar masih di atas **EMA 200 (1D)**. | Harga menjauh di atas **EMA 20 (4H)** dan tertahan di area puncak. |
| **Support & Resistance** | Garis Horizontal (4H & 1D) | Pasang *Limit Buy* di lantai harga (*support*) sepekan terakhir. | Pasang *Limit Sell* tepat **di bawah garis *resistance*** terdekat. |

* **Skenario Jika Awal Pekan Turun:** Jangan panik *cut loss*. Batalkan order jual, tahan (*hold*) koin BTC tersebut, dan tunggu pemulihan harga pada pekan berikutnya.

---

## 5. Panduan Fase Belajar dengan Modal Rp100.000
* **Sangat Layak (*Worth It*):** Modal Rp100.000 sudah melewati minimal order Indodax (Rp10.000) dan bebas biaya deposit via QRIS.
* **Simulasi Hasil Bersih (Limit Order):**
  * **Naik +2%:** Profit bersih **~Rp1.564** (sudah melewati titik impas *fee* ~0,43%).
  * **Naik +4%:** Profit bersih **~Rp3.553**.
* **Target Evaluasi:** Lakukan pencatatan jurnal secara disiplin selama **4 hingga 8 siklus mingguan (1–2 bulan)** untuk mengukur *win rate* sebelum menambah porsi modal yang lebih besar.
