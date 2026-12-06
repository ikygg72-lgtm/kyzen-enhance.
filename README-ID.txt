KYZEN ENHANCE — VERCEL BACKEND

ISI FOLDER
- index.html: frontend yang sudah dihubungkan ke backend HitPaw.
- api/enhance.js: upload foto + membuat task HitPaw.
- api/status.js: memeriksa progres task.
- api/result.js: mengambil hasil gambar dari server.
- api/_hitpaw.js: helper HitPaw.
- package.json: dependency Busboy.
- vercel.json: konfigurasi function.

CARA DEPLOY
1. Upload seluruh isi folder ini ke satu repository GitHub.
2. Import repository tersebut ke Vercel.
3. Buka Vercel Project → Settings → Environment Variables.
4. Tambahkan:
   Name: HITPAW_API_KEY
   Value: API key HitPaw BARU yang belum pernah dibagikan.
   Environment: Production, Preview, Development sesuai kebutuhan.
5. Save, lalu lakukan Redeploy.
6. Buka domain Vercel dan coba upload foto JPG/PNG/WEBP.

PENTING
- Jangan memasukkan API Key ke index.html, JavaScript browser, atau GitHub.
- API key yang pernah dikirim di chat sebaiknya di-rotate/revoke dan diganti key baru.
- Fungsi Vercel pada paket tertentu dapat memiliki batas durasi dan ukuran request. Upload besar bisa terkena limit platform.
- Integrasi memakai alur yang ditemukan pada plugin: presign-put → PUT file → photo-enhancer → task-status.
- Belum diuji dengan API key aktif/deploy Vercel, jadi keberhasilan proses akhir perlu dites setelah Environment Variable dipasang.
