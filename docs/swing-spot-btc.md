# Panduan & SOP Swing Trading Spot Bitcoin (BTC/IDR)

Dokumen ini merupakan kerangka kerja (*Standard Operating Procedure*) untuk mengeksekusi strategi *swing trading* pada pasar spot Bitcoin (pasangan BTC/IDR di bursa lokal seperti Indodax atau Triv) dengan horizon waktu **beberapa hari hingga beberapa minggu**.

---

## 1. Manajemen Modal & Biaya Transaksi
* **Pemisahan Dana:** Pisahkan modal *swing trading* dari dana investasi/akumulasi jangka panjang (*DCA*). Alokasikan maksimal **10%–20%** dari total portofolio kripto per posisi *swing*.
* **Jenis Order:** Selalu prioritaskan **Limit Order (Maker)** dibanding *Market Order (Taker)* untuk menekan biaya transaksi (*fee*) bursa.
* **Perhitungan Biaya Pulang-Pergi:** Perhitungkan total biaya beli + jual + pajak kripto lokal (sekitar **0,4% – 0,8%** total) ke dalam target keuntungan. Pastikan target *profit* minimal **+4% hingga +6%** agar margin bersih tetap optimal.
* **Rasio Risiko (*Risk/Reward Ratio*):** Minimal **1:2** (contoh: batas rugi maksimal -2,5%, target untung minimal +5%).

---

## 2. Empat Pilar Pantauan Utama

### Pilar 1: Peta Harga (*Support* & *Resistance* Kunci)
* **Zona *Support* (Area Beli):** Level lantai harga di mana penurunan tertahan dan pembeli mulai masuk. Hindari membeli di tengah rentang harga (*no man's land*).
* **Zona *Resistance* (Area Jual / *Take Profit*):** Level atap harga di mana kenaikan sering tertahan dan tekanan jual meningkat.

### Pilar 2: Indikator Teknikal (Timeframe 4H & 1D)
Gunakan grafik **Harian (1D)** untuk membaca arah tren besar, dan grafik **4 Jam (4H)** untuk mencari titik masuk (*entry*):
* **EMA 20 & EMA 50 (Arah Tren):** Tunggu harga memantul di atas garis EMA atau mulai memotong ke atas (*golden cross* pada timeframe 4H).
* **RSI Periode 14 (Momentum):**
  * **Sinyal Beli:** RSI 4H turun menyentuh area **< 35** (*oversold*) lalu berbalik arah memotong ke atas.
  * **Sinyal Jual:** RSI 4H atau 1D naik mendekati **> 68 – 70** (*overbought*) di dekat area *resistance*.
* **Volume Transaksi:** Pastikan pantulan harga di *support* atau penembusan *resistance* disertai batang **volume yang lebih tinggi dari rata-rata**. Hindari sinyal kenaikan dengan volume tipis (seperti pada akhir pekan).

### Pilar 3: Faktor Makro, Kurs Rupiah & Arus Dana Institusi
* **Kebijakan The Fed & Kalender Ekonomi AS:** Pantau jadwal rapat FOMC, rilis risalah The Fed (*FOMC Minutes*), inflasi (CPI), dan data tenaga kerja (NFP).
  * *Aturan:* Tahan *entry* baru beberapa jam sebelum pengumuman penting; masuk setelah 1–2 *candle* 4H pasca-rilis ketika volatilitas mereda dan arah pasar terkonfirmasi.
* **Arus Dana ETF Spot AS:** Cek *net inflow/outflow* harian ETF Bitcoin AS (misal melalui Farside Investors atau CoinGlass). *Inflow* positif beruntun mendukung kelanjutan reli *swing*.
* **Nilai Tukar USD/IDR:** Perhatikan fluktuasi kurs Dolar terhadap Rupiah karena memengaruhi harga konversi akhir pada pasangan BTC/IDR.

### Pilar 4: Checklist Sebelum Eksekusi Order
- [ ] Harga berada dekat area *support* kuat atau baru saja menembus *resistance* dengan volume tinggi.
- [ ] RSI 4H mendukung arah masuk (memantul dari area jenuh jual, bukan sudah jenuh beli).
- [ ] Tidak ada rilis data makro AS besar (FOMC/CPI/NFP) dalam 3–6 jam ke depan.
- [ ] Target **Take Profit (TP)** dan batas **Stop Loss (SL)** sudah ditentukan angkanya sebelum membeli.
- [ ] Menggunakan **Limit Order** untuk efisiensi *fee* bursa.

---

## 3. Skenario Eksekusi *Entry* & *Exit*

| Skenario | Kondisi Masuk (*Entry*) | Target Jual (*Take Profit*) | Batas Risiko (*Stop Loss*) |
| :--- | :--- | :--- | :--- |
| **1. Buy on Support** *(Utama)* | Harga menyentuh zona *support* + muncul *candle* pantulan hijau (4H) + RSI 4H memantul naik dari area < 35. | Dekat zona *resistance* terdekat (atau saat RSI 4H mendekati 70). | Penutupan *candle* 4H di bawah batas *support* (maksimal -3% hingga -5% dari harga beli). |
| **2. Breakout Entry** *(Konservatif)* | *Candle* 4H/1D ditutup kuat di atas *resistance* kunci disertai lonjakan volume. | Level *resistance* berikutnya di atasnya. | Harga kembali turun dan ditutup di bawah garis *resistance* yang baru ditembus. |

---

## 4. Rutinitas Pantauan Harian (15–20 Menit/Hari)
1. **Pagi Hari (07.00 – 08.00 WIB):** Evaluasi penutupan *candle* harian (*daily close*). Cek apakah struktur harga masih bertahan di atas *support* kunci dan sesuaikan *limit order* jika perlu.
2. **Malam Hari (20.30 – 21.30 WIB):** Pantau pembukaan pasar saham AS (Wall Street) untuk melihat masuknya likuiditas utama dan pergerakan arus dana ETF.

---

## 5. Template Jurnal Trading (Catat Setiap Transaksi)

| Tanggal Beli | Harga Beli (IDR) | Modal (IDR) | Alasan Entry (Sinyal) | Target TP (IDR) | Batas SL (IDR) | Tanggal Jual | Harga Jual (IDR) | Profit/Loss Bersih (Rp & %) | Evaluasi / Catatan |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| YYYY-MM-DD | Rp... | Rp... | Misal: Pantulan Support + RSI 4H 32 | Rp... | Rp... | YYYY-MM-DD | Rp... | +Rp... (+...%) | Disiplin sesuai rencana |
