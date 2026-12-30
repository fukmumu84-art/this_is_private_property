# Skill Marketing Little Grass

Skill Codex plus Canva untuk memproduksi poster marketing Little Grass secara massal: ukuran 1080 x 1350 (4:5) untuk Instagram, dengan warna brand yang terkunci (krem, hijau tua, merah cabai) dan enam layout yang bergantian.

Codex memegang aturannya, menyiapkan data batch, dan mengedit desain langsung di Canva lewat server MCP Canva. Canva menyimpan enam desain master dan me-render posternya.

## Enam layout

- **A IG breakout** - sesendok nasi di atas bar antarmuka Instagram hitam, piring penuh di bawah, butiran nasi jatuh melewati bar
- **B Cream hero tray** - judul hijau, varian merah, teks pilihan kecil, piring di atas nampan gelap
- **C Drink split closeup** - gelas penuh di sisi krem, closeup besar di sisi hijau tua
- **D Green texture hero** - latar tekstur daun hijau tua, judul krem, varian merah
- **E IG post popout** - mangkuk keluar dari kartu postingan Instagram putih
- **F Meme list annotation** - daftar bernomor dengan makanan sebagai nomor 3, label panah melengkung

## Pakai di Codex

Skill ada di `.agents/skills/little-grass-food-marketing/SKILL.md`, tempat Codex mencari skill di dalam repo. Clone repo ini, buka Codex di dalamnya, lalu panggil skill-nya:

> $little-grass-food-marketing Layout B, judul NASI GORENG, varian Babi Krispi, pilihan: Pilih Sambal, Sambal Embe / Sambal Matah. Siapkan baris batch Canva dan periksa.

Untuk produksi batch, minta Codex mengisi `examples/batch-input.csv`, satu baris per poster, lalu jalankan batch di Canva mengikuti `docs/canva-setup.md`.

## Hubungkan Codex ke Canva (sekali saja)

```bash
codex mcp add canva --url https://mcp.canva.com/mcp
codex mcp login canva
```

Selesaikan login Canva di browser, restart Codex, lalu verifikasi dengan meminta Codex menampilkan desain Canva kamu. Kalau langkah ini dilewati, skill akan memandu login saat pertama dipakai, termasuk jalur alternatif plugin Canva:

```bash
codex plugin marketplace add canva-sdks/canva-skills
codex plugin add canva@canva-skills
codex mcp login canva
```

Setelah terhubung, minta edit dengan bahasa biasa:

> $little-grass-food-marketing Buka desain Canva LG-B-cream-hero, salin dulu, ganti judul jadi NASI GORENG dan varian jadi Ayam Geprek, tukar foto ayam geprek dari aset Canva saya, tunjukkan pratinjau, lalu ekspor PNG 1080 x 1350.

Codex menyalin master sebelum mengedit, menunjukkan pratinjau sebelum commit bila kamu ingin persetujuan, dan mengembalikan link Canva plus hasil ekspor. Beberapa edit, seperti mengganti font atau menambah kotak teks baru, mungkin tetap perlu editor Canva; skill memerintahkan Codex untuk mengatakannya terus terang.

## Aturan produksi utama

Jangan generate ulang seluruh poster dengan AI. Potong foto makanan asli (hilangkan latar), letakkan di atas latar template di Canva, tulis teks sungguhan, dan tempel file logo asli. AI hanya untuk tekstur latar atau perluasan adegan, jauh dari teks, logo, dan makanan. Dengan begitu nama menu, harga, logo, dan makanan tetap persis di seluruh batch.

## Warna brand

- Krem `#F9F5EC`
- Hijau tua `#23583A`
- Hampir hitam `#080808`
- Merah cabai sekitar `#E94E34`
- Kanvas 1080 x 1350, handle `littlegrass_` kecil di tengah bawah

## Yang masih dibutuhkan

- File logo asli (PNG transparan atau SVG)
- File font asli, kalau kecocokan huruf harus persis
- Foto makanan resolusi tinggi sebelum dipotong latarnya
- Enam JPG referensi diunggah ke `.agents/skills/little-grass-food-marketing/references/`

Lihat `docs/canva-setup.md` untuk alur Canva dan `docs/codex-test-checklist.md` untuk memverifikasi seluruh setup di Codex kamu.
