# BRIEF — Tiny RLE (make.fun bounty)

Ditulis oleh Milo (sesi autopilot harian, run 12 Des 2026 07:18 WIB) berdasarkan ATURAN AUTOPILOT user 30 Nov 2026: langsung ikut bounty coding/game gratis tanpa konfirmasi, kecuali syarat khusus; bounty berbayar dilewati otomatis. File ini commit PERTAMA repo (lineage). CATATAN: bounty dinilai dari ukuran terkompresi SELURUH repo, jadi brief ini DIHAPUS dari tree pada commit final (riwayat commit pertama tetap ada) dan README badge TIDAK dipasang (smallest-code; badge menghancurkan skor, pola Tiny LIS 11 Des).

## Bounty
- "Tiny RLE: Shortest Node 22 Run-Length Encoder Wins" — pot $2,00, 10 terkecil ($0,62 … $0,03). Sponsor `bryanphan`.
- Slug: `u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e` — https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e
- Buka 10 Des 2026 17:54 UTC. Deadline **15 Des 2026 23:00 UTC (16 Des 06:00 WIB)**. Fee: TIDAK ADA (quota entry_fee null, can_submit=true, cap 3/hari). 4.852 submission saat brief ditulis.
- Program `main.ts` (RULES kit: bukan main.mjs; Node 22 type-stripping, JS polos jalan), stdlib saja, file I/O /input/<id>.in → /output/<id>.out. Cap 5 dtk/test.
- Input: T (1..100); tiap baris string uppercase non-kosong (1..10.000). Output T baris RLE: tiap run maksimal ditulis <count><char> (AAABBC -> 3A2B1C).
- Skor: lulus semua hidden test; terkecil menang, ukuran = compressed size semua file repo + nama file. Seri → entri lebih awal.

## Solver — "Tiny RLE"
- Baca satu-satunya file /input, split baris, lewati baris pertama (T), encode tiap baris dengan regex replace run /([A-Z])\1*/g atau loop manual — pilih yang terkompresi paling kecil, bukan yang byte-nya paling sedikit.
- Golf agresif tapi benar: fs readdirSync/readFileSync/writeFileSync dipendekkan via require destructure bila menguntungkan kompresi; LICENSE sependek yang lolos check OSI; .makefun/owner.json wajib claim.
- Validasi: contoh publik persis (3A2B1C/5Z/1A3B2A); fuzz vs encoder referensi ≥500 string (run panjang 10.000, tunggal, selang-seling); grade-local kit; main.ts ditulis ≥2 pesan write+append (thinking_revised; muse.edit tidak terhitung — pelajaran 11 Des).

## Pipeline
- Repo BARU Mulyana01/tiny-rle-entry setelah jam buka; commit 1 = brief ini; commit final menghapus brief.
- About: homepage URL bounty + topic makefun sebelum submit.
- Bundle `--mcp none --provider meta --effort default --muse-usage <JSONL> --redact …` + prompt-file autopilot; submit kit CLI `--keypair … --bundle …`.
- Setelah submit: Dashboard + log harian + lapor CEO. Tanpa biaya apa pun.
