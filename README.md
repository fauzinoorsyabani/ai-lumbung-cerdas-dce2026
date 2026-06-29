<div align="center">

# 🌾 Lumbung Cerdas

### AI Agent Penggabung Volume Komoditas Desa via WhatsApp

**Hackathon Digital Cooperatives Expo 2026**
*Kementerian Koperasi Republik Indonesia × PEBS FEB Universitas Indonesia*

[![Pilar](https://img.shields.io/badge/Pilar-3%20Ekonomi%20Desa-2E7D32?style=flat-square)]()
[![Status](https://img.shields.io/badge/Status-MVP%20In%20Progress-FFA000?style=flat-square)]()
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)]()

</div>

---

## 🎯 TL;DR

> **Koperasi desa tidak kalah karena tidak punya aplikasi. Mereka kalah karena volumenya terlalu kecil untuk dilirik pembeli besar.**

Lumbung Cerdas adalah AI agent berbasis WhatsApp yang **menggabungkan volume komoditas dari beberapa koperasi desa secara otomatis**, sehingga gabungan tersebut memenuhi minimum pembelian (MOQ) pembeli skala nasional — tanpa pengurus koperasi perlu belajar aplikasi baru.

---

## 🧩 Problem Statement

Koperasi desa di Indonesia umumnya memiliki volume komoditas yang terlalu kecil untuk menarik pembeli besar, sehingga sering terjebak menjual ke tengkulak dengan harga tidak adil.

Akar masalahnya **bukan ketiadaan aplikasi digital**, melainkan **fragmentasi**:

- Informasi harga & permintaan tersebar di banyak pembeli
- Volume tiap koperasi desa secara individu jarang memenuhi MOQ pembeli besar
- Solusi marketplace yang ada saat ini mengasumsikan pengurus koperasi mampu menjelajahi platform yang kompleks
- Realitanya, literasi digital pengurus koperasi desa masih terbatas

**Akibatnya:** koperasi tetap bergantung pada tengkulak meski produknya bagus dan permintaan pasar ada.

```
Koperasi A (200kg kopi)  ──┐
Koperasi B (150kg kopi)  ──┼──▶  sendiri-sendiri = DITOLAK pembeli besar (MOQ 500kg)
Koperasi C (300kg kopi)  ──┘

Koperasi A + B + C = 650kg ──▶  DIGABUNGKAN otomatis = MEMENUHI MOQ ✅
```

---

## ⚙️ Bagaimana Cara Kerjanya

```mermaid
flowchart LR
    A["📱 Pengurus koperasi<br/>kirim foto / voice note<br/>ke WhatsApp"] --> B["🤖 AI Agent<br/>parsing jadi data terstruktur<br/>(komoditas, qty, lokasi, waktu)"]
    B --> C["🔍 Engine pencocokan<br/>cari koperasi lain dgn<br/>komoditas sejenis & lokasi dekat"]
    C --> D{"Volume gabungan<br/>≥ MOQ pembeli?"}
    D -- Belum --> E["📊 Tampilkan status:<br/>'butuh 2 koperasi lagi'"]
    D -- Sudah --> F["✅ Rekomendasi:<br/>pembeli + harga wajar<br/>+ daftar koperasi pool"]
```

1. **Input natural** — pengurus koperasi kirim foto/voice note: *"kopi 200kg siap panen minggu depan"*
2. **Parsing AI** — LLM mengekstrak data terstruktur dari input tidak terstruktur tersebut
3. **Matching engine** — mencocokkan dengan koperasi lain (komoditas sejenis + lokasi berdekatan + jadwal kompatibel)
4. **Threshold check** — begitu volume gabungan menyentuh MOQ pembeli, sistem memicu rekomendasi
5. **Output actionable** — bahasa natural via WhatsApp, bukan dashboard rumit

---

## 💡 Kebaruan & Diferensiasi

| Pendekatan Umum (Marketplace UMKM) | Lumbung Cerdas |
|---|---|
| Listing harga statis, pasif | Agregator volume aktif, proaktif mencari peluang pool |
| Asumsi pengguna eksplorasi platform | WhatsApp-first, nol kurva belajar |
| Unit analisis = 1 koperasi | Unit analisis = **klaster koperasi** |
| Sukses = transaksi terjadi | Sukses = **MOQ tercapai → akses pembeli baru** |

Pergeseran paradigma dari *"marketplace individual"* menjadi **agregator volume lintas-koperasi** — pendekatan yang belum banyak diterapkan di ekosistem digital koperasi Indonesia, dan selaras dengan agenda penguatan **Koperasi Desa Merah Putih**.

---

## 🏗️ Arsitektur & Tech Stack

```
┌─────────────────┐     ┌──────────────────┐     ┌───────────────────┐
│  WhatsApp Cloud  │────▶│   Backend API     │────▶│   LLM API          │
│  API (input)     │     │  (Node.js/Python) │     │  (parsing + reason)│
└─────────────────┘     └──────────────────┘     └───────────────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │  Database          │
                         │  (Supabase/Postgres)│
                         └──────────────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │  Dashboard Web     │
                         │  (Next.js)          │
                         │  untuk Dinas Koperasi│
                         └──────────────────┘
```

**Stack:**
- **Frontend/Dashboard:** Next.js + Tailwind
- **Backend:** Node.js / Python (FastAPI)
- **AI Layer:** LLM API untuk parsing input natural language → structured data
- **Database:** Supabase / PostgreSQL
- **Channel:** WhatsApp Cloud API (simulasi chat untuk demo MVP)
- **Deploy:** Vercel / Railway

---

## 📦 MVP Scope (Hackathon Build)

- [x] Problem research & validasi konsep
- [ ] Parsing input teks/voice → data terstruktur (komoditas, qty, lokasi, waktu)
- [ ] Logika matching & agregasi volume antar-koperasi (data simulasi)
- [ ] Kartu rekomendasi: pembeli, harga acuan, status pool
- [ ] Dashboard ringkas untuk monitoring agregasi ekonomi desa
- [ ] Demo flow end-to-end (3 koperasi simulasi → 1 pool berhasil)

---

## 🎬 Demo Scenario

> 3 koperasi desa kopi — **200kg**, **150kg**, **300kg** — masing-masing di bawah ambang batas pembeli besar (MOQ 500kg). Begitu Lumbung Cerdas mendeteksi kesamaan komoditas, wilayah, dan jadwal panen, gabungan **650kg** langsung memenuhi syarat, dan sistem merekomendasikan pembeli serta harga wajar ke ketiga koperasi sekaligus.

---

## 🌱 Roadmap Pasca-MVP

| Fase | Fokus |
|---|---|
| **Fase 1** (MVP) | Parsing + matching dasar, demo WhatsApp simulasi |
| **Fase 2** | Integrasi data harga acuan resmi (BPS/Kemendag), WA Cloud API produksi |
| **Fase 3** | Perjanjian digital pooling antar-koperasi, integrasi pembayaran |
| **Fase 4** | Dashboard nasional untuk Kemenkop — pemantauan agregasi ekonomi desa real-time |

---

## ⚠️ Risiko & Mitigasi

| Risiko | Mitigasi |
|---|---|
| Akurasi data harga | Kerja sama data dengan BUMN pangan / pasar lelang komoditas |
| Kepercayaan antar-koperasi dalam pooling | Perjanjian digital sederhana + verifikasi melalui pendamping koperasi |
| Adopsi oleh pengurus dengan literasi digital rendah | Desain WhatsApp-first, human-in-the-loop pendamping koperasi |

---

## 👥 Tim

| Nama | Peran |
|---|---|
| Fauzi Noorsyabani | *(isi peran)* |
| *(Anggota 2)* | *(isi peran)* |
| *(Anggota 3 — opsional)* | *(isi peran)* |

**Asal:** Tasikmalaya, Jawa Barat

---

## 📄 Lisensi

Project ini dibuat untuk keperluan **Hackathon Digital Cooperatives Expo 2026**. Hak kekayaan intelektual mengikuti ketentuan resmi kompetisi (IP Waiver bagi 10 Besar / 3 Pemenang Utama kepada Kementerian Koperasi RI).

<div align="center">

*Dibangun dengan niat menghubungkan desa ke pasar yang lebih luas — satu kilogram pada satu waktu.* 🌾

</div>
