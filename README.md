# HTP Drawing Analyst (`htp-drawing-analyst`)

Skill AI untuk menganalisis gambar tes proyektif **HTP (*House-Tree-Person* / *Synthetic HTP*)**, **BAUM (Pohon)**, dan **DAP (Orang)** secara mendalam, terstruktur, empatik, dan etis berdasarkan teori John N. Buck, Emanuel Hammer, dan Karl Koch.

---

## Fitur Utama Analisis

Skill ini mengarahkan agen AI untuk menyusun analisis dalam **5 bagian terstruktur**:
1. **Aspek Formal & Struktural** — komposisi, penempatan di kertas, proporsi, serta kontras tekanan goresan untuk melihat pusat energi/ketegangan emosional.
2. **Analisis Mendalam per Elemen** — Rumah (*House*), Pohon (*Tree*), Orang (*Person*), serta elemen lingkungan (awan, matahari, burung, bunga, semak, garis cakrawala).
3. **Sintesis Psikologis** — rangkuman dinamika kepribadian, kontras antara tampak luar vs. beban batin, konteks tahap perkembangan usia, serta kekuatan psikologis (*strengths/resilience*).
4. **Pertanyaan Eksploratif (*Post-Drawing Interrogation* / PDI)** — 3–4 pertanyaan terbuka spesifik yang merujuk langsung ke detail gambar untuk validasi lanjutan.
5. **Catatan Etis & Konteks Non-Klinis** — mempertimbangkan alat tulis, spontanitas, konteks budaya (termasuk konteks Indonesia), serta penegasan batas interpretasi.

---

## Cara Clone / Pull & Menggunakan Skill Ini

Anda bisa memasang skill ini secara **Global** (aktif di semua proyek/percakapan) atau di level **Workspace** (khusus satu proyek).

### Opsi 1: Pasang Global di Antigravity (Direkomendasikan)

**Windows (PowerShell):**
```powershell
git clone https://github.com/mohamadrifky628/htp-drawing-analyst.git "$env:USERPROFILE\.gemini\config\skills\htp-drawing-analyst"
```

**macOS / Linux:**
```bash
git clone https://github.com/mohamadrifky628/htp-drawing-analyst.git ~/.gemini/config/skills/htp-drawing-analyst
```

### Opsi 2: Pasang di Workspace / Proyek Tertentu

Jalankan dari folder root proyek Anda:
```bash
git clone https://github.com/mohamadrifky628/htp-drawing-analyst.git .agents/skills/htp-drawing-analyst
```

### Opsi 3: Tanpa Git (Manual Download)

1. Klik file [`SKILL.md`](./SKILL.md) di repositori ini lalu klik **Download raw file**.
2. Simpan file tersebut di lokasi:
   - **Windows:** `C:\Users\<Username>\.gemini\config\skills\htp-drawing-analyst\SKILL.md`
   - **macOS / Linux:** `~/.gemini/config/skills/htp-drawing-analyst/SKILL.md`

### Cara Update (`git pull`)

Jika ada pembaruan di repositori ini, cukup jalankan `git pull` di dalam folder skill:

**Windows (PowerShell):**
```powershell
cd "$env:USERPROFILE\.gemini\config\skills\htp-drawing-analyst"
git pull
```

**macOS / Linux:**
```bash
cd ~/.gemini/config/skills/htp-drawing-analyst
git pull
```

---

## Cara Menggunakan di ChatGPT & Gemini (Web)

Jika Anda menggunakan ChatGPT atau Gemini di browser, Anda tetap bisa memakai skill ini dengan menyalin isi [`SKILL.md`](./SKILL.md) (mulai dari baris `# HTP Drawing Analyst...` ke bawah, tanpa blok `---` di bagian paling atas).

### Di ChatGPT
- **Custom GPT (ChatGPT Plus/Team):** Buka **Explore GPTs** → **+ Create** → tab **Configure** → beri nama `HTP Drawing Analyst` → tempel isi `SKILL.md` ke kolom **Instructions** → klik **Create / Save**.
- **Projects (ChatGPT Plus):** Buat Project baru → tempel isi `SKILL.md` di **Project Instructions** (atau unggah file `SKILL.md` di **Project Files**).
- **Akun Gratis:** Unggah file `SKILL.md` bersamaan dengan gambar HTP di awal chat, lalu tulis: *"Ikuti seluruh panduan di file SKILL.md ini untuk menganalisis gambar berikut."*

### Di Gemini ([gemini.google.com](https://gemini.google.com))
- **Gems (Direkomendasikan):** Buka **Gem manager** → **New Gem** → beri nama `HTP Drawing Analyst` → tempel isi `SKILL.md` ke kolom **Instructions** → klik **Save**.
- **Chat Biasa:** Unggah file `SKILL.md` bersamaan dengan gambar HTP di chat yang sama, lalu tulis: *"Gunakan instruksi pada file SKILL.md ini untuk menganalisis gambar berikut."*

---

## Cara Menggunakan Setelah Terpasang

Setelah file `SKILL.md` berada di folder skills, skill akan **terdeteksi otomatis** saat Anda mengunggah gambar HTP/BAUM/DAP atau meminta analisis gambar.

**Contoh prompt:**
> *"Tolong analisis gambar HTP ini. Nama: Rifky, usia 24 tahun."*
> *(lalu lampirkan gambarnya)*

Anda juga bisa menambahkan konteks tambahan (opsional) agar analisis lebih tajam:
- Usia dan jenis kelamin penggambar.
- Urutan menggambar (Rumah → Pohon → Orang atau urutan lain).
- Cerita singkat atau kesan penggambar terhadap gambarnya.

---

## Catatan Etis

Analisis yang dihasilkan oleh skill ini bersifat **interpretatif, edukatif, dan reflektif** berdasarkan literatur teori HTP. Hasilnya **bukan merupakan diagnosis klinis** dan tidak menggantikan asesmen langsung dari psikolog atau psikiater berlisensi.

---

## Lisensi

Repositori ini dirilis di bawah lisensi penuh *open source* **[MIT License](./LICENSE)** — bebas digunakan, dimodifikasi, dan dibagikan kembali.
