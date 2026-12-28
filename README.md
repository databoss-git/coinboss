# CoinBoss: Quantitative Analysis & Backtesting for Spot BTC Swing Trading

## 📌 Project Overview
**CoinBoss** adalah proyek *data science* yang menguji hipotesis anomali musiman mingguan (*weekend-to-early-week seasonality*) pada pasar Spot Bitcoin (BTC/IDR). Proyek ini menggabungkan analisis data historis OHLCV, rekayasa fitur indikator teknikal, simulasi biaya transaksi riil di bursa lokal (Indodax Pro), serta evaluasi performa jurnal *trading* aktual.

## 🎯 Key Objectives
1. **Seasonality & Hypothesis Testing:** Menguji secara statistik apakah pembelian BTC di akhir pekan (Sabtu/Minggu) dan penjualan di awal pekan (Senin/Selasa) menghasilkan *return* positif yang signifikan secara historis.
2. **Real-World Cost & Tax Modeling:** Menghitung titik impas (*break-even point*) dan *net ROI* setelah dikurangi *maker/taker fee* (~0,11% - 0,32%) serta PPh Pasal 22 Final (0,21%).
3. **Signal Filtering (Feature Engineering):** Mengukur peningkatan *win rate* saat entri difilter menggunakan indikator **RSI (14)**, **EMA (20/50/200)**, dan level *Support/Resistance* pada *timeframe* 4H & 1D.
4. **Core-Satellite Simulation:** Memodelkan pertumbuhan aset jangka panjang dengan skema alokasi **70% Long Hold** dan **30% Swing Trading** (*compounding* profit *swing* ke aset inti).

## 📂 Repository Structure
* `data/` — Dataset historis harga BTC (OHLCV) & log jurnal *trading* aktual (`.xlsx`/`.csv`).
* `notebooks/` — Eksplorasi data (EDA), uji statistik *return* harian, dan visualisasi *drawdown*.
* `src/` — Skrip Python untuk kalkulasi indikator teknikal, simulasi *fee/tax*, dan *backtesting*.
* `docs/` — Dokumentasi aturan strategi (*trading plan*) dan catatan evaluasi.


https://share.google/aimode/YcYaSHW5C8qGNDrZQ
