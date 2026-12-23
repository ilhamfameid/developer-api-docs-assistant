# Panduan Developer: Gemini API (REST) untuk Pemula

Dokumen ini adalah ringkasan penggunaan Gemini API lewat REST untuk developer yang baru mulai. Nama model, batas penggunaan (rate limit), dan fitur bisa berubah, jadi selalu cek dokumentasi resmi di ai.google.dev untuk informasi terbaru.

## 1. Gambaran Umum

Gemini API memungkinkan aplikasi mengirim prompt (teks, gambar, atau campuran) ke model Gemini dan menerima jawaban. Akses dilakukan lewat HTTP request ke endpoint REST, atau lewat SDK resmi (Python, JavaScript, Go, Java, dll).

Base URL:

```
https://generativelanguage.googleapis.com/v1beta
```

## 2. Autentikasi

Setiap request wajib menyertakan API key. Cara mendapatkan API key:

1. Buka Google AI Studio.
2. Masuk ke menu API Keys.
3. Klik Create API key, lalu salin key tersebut.

Cara mengirim API key lewat REST adalah dengan header `x-goog-api-key`:

```
x-goog-api-key: YOUR_API_KEY
```

Aturan keamanan API key:

- Jangan menaruh API key di kode yang di-commit ke GitHub.
- Simpan key di environment variable, misalnya `GEMINI_API_KEY`.
- Jangan menaruh key di kode front-end (browser atau aplikasi mobile) karena bisa diambil orang lain.
- Jika key bocor, hapus key tersebut di AI Studio lalu buat key baru.

## 3. Endpoint generateContent

Endpoint ini dipakai untuk meminta model menghasilkan teks.

- Method: `POST`
- URL: `/v1beta/models/{model}:generateContent`
- Contoh model: `gemini-2.5-flash`

Header yang dibutuhkan:

- `Content-Type: application/json`
- `x-goog-api-key: YOUR_API_KEY`

### Contoh request dengan curl

```bash
curl "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -H "Content-Type: application/json" \
  -X POST \
  -d '{
    "contents": [
      {
        "parts": [
          { "text": "Jelaskan apa itu REST API dalam 3 kalimat." }
        ]
      }
    ]
  }'
```

### Struktur request body

- `contents`: daftar pesan. Setiap item punya `parts` yang berisi `text`.
- `systemInstruction`: instruksi tetap yang mengatur perilaku model (persona, aturan, format jawaban).
- `generationConfig`: pengaturan cara model menghasilkan jawaban.

### Contoh dengan system instruction dan generationConfig

```json
{
  "systemInstruction": {
    "parts": [
      { "text": "Kamu adalah asisten dokumentasi developer. Jawab singkat dan jelas." }
    ]
  },
  "contents": [
    { "parts": [{ "text": "Bagaimana cara autentikasi ke API ini?" }] }
  ],
  "generationConfig": {
    "temperature": 0.2,
    "maxOutputTokens": 512
  }
}
```

## 4. Parameter generationConfig

- `temperature`: mengatur tingkat keacakan jawaban. Nilai rendah (misalnya 0.1 sampai 0.3) membuat jawaban lebih konsisten dan faktual. Nilai tinggi membuat jawaban lebih kreatif.
- `maxOutputTokens`: batas maksimum jumlah token pada jawaban.
- `topP` dan `topK`: mengatur seberapa luas pilihan token yang dipertimbangkan model.
- `stopSequences`: daftar teks yang membuat model berhenti menghasilkan jawaban.

Untuk chatbot dokumentasi yang harus akurat, gunakan `temperature` rendah.

## 5. Struktur Response

Response sukses berstatus `200 OK` dengan body JSON. Teks jawaban ada di:

```
candidates[0].content.parts[0].text
```

Contoh struktur response:

```json
{
  "candidates": [
    {
      "content": {
        "parts": [{ "text": "REST API adalah ..." }],
        "role": "model"
      },
      "finishReason": "STOP"
    }
  ],
  "usageMetadata": {
    "promptTokenCount": 12,
    "candidatesTokenCount": 85,
    "totalTokenCount": 97
  }
}
```

Field penting:

- `finishReason`: alasan model berhenti. `STOP` berarti selesai normal, `MAX_TOKENS` berarti terpotong karena batas token, `SAFETY` berarti diblokir oleh filter keamanan.
- `usageMetadata`: jumlah token yang dipakai, berguna untuk memantau kuota dan biaya.

## 6. Streaming Response

Untuk menampilkan jawaban sedikit demi sedikit, gunakan endpoint streaming:

```
POST /v1beta/models/{model}:streamGenerateContent?alt=sse
```

Jawaban dikirim bertahap sebagai Server-Sent Events, sehingga pengguna tidak perlu menunggu seluruh jawaban selesai.

## 7. Embeddings

Embedding mengubah teks menjadi deretan angka (vektor) sehingga kemiripan makna antar teks bisa dihitung. Ini dipakai untuk semantic search dan RAG (Retrieval-Augmented Generation).

- Model embedding yang umum dipakai: `gemini-embedding-001`
- Endpoint: `POST /v1beta/models/gemini-embedding-001:embedContent`
- Ukuran dimensi vektor default model ini adalah 3072. Dimensi collection di vector database harus sama dengan dimensi embedding, kalau tidak penyimpanan akan gagal.

Contoh request:

```json
{
  "model": "models/gemini-embedding-001",
  "content": { "parts": [{ "text": "Cara membuat API key" }] }
}
```

## 8. Kode Error Umum dan Solusinya

| HTTP Status | Status Gemini | Penyebab | Solusi |
|---|---|---|---|
| 400 | INVALID_ARGUMENT | Format request salah atau parameter tidak valid | Periksa struktur JSON dan nama field |
| 403 | PERMISSION_DENIED | API key salah atau tidak punya izin | Periksa API key dan pastikan proyeknya aktif |
| 404 | NOT_FOUND | Model atau resource tidak ditemukan | Periksa nama model dan versi API pada URL |
| 429 | RESOURCE_EXHAUSTED | Melebihi rate limit atau kuota | Kurangi frekuensi request, tunggu, lalu coba lagi |
| 500 | INTERNAL | Error di sisi server | Coba lagi nanti, perkecil input jika perlu |
| 503 | UNAVAILABLE | Layanan sedang overload | Coba lagi dengan jeda yang makin lama (exponential backoff) |
| 504 | DEADLINE_EXCEEDED | Request terlalu lama diproses | Perkecil prompt atau perpanjang timeout |

## 9. Rate Limit dan Kuota

Free tier memiliki batas jumlah request per menit, token per menit, dan request per hari. Angka pastinya berbeda untuk tiap model dan bisa berubah, jadi cek halaman rate limits di dokumentasi resmi.

Tips menghindari error 429:

- Tambahkan jeda antar request.
- Gunakan retry dengan exponential backoff.
- Cache jawaban untuk pertanyaan yang sama.
- Kirim prompt seringkas mungkin.

## 10. Best Practice

1. Simpan API key di environment variable, bukan di kode.
2. Gunakan `systemInstruction` untuk mengatur persona dan aturan, supaya prompt pengguna tetap singkat.
3. Pakai `temperature` rendah untuk jawaban faktual.
4. Selalu tangani error dan lakukan retry untuk status 429, 500, dan 503.
5. Periksa `finishReason` sebelum menampilkan jawaban ke pengguna.
6. Pantau `usageMetadata` untuk mengontrol penggunaan token.
7. Untuk jawaban berbasis dokumen, gunakan RAG dan beri instruksi agar model hanya menjawab dari konteks yang diberikan, serta mengatakan "tidak ditemukan" jika jawabannya tidak ada.

## 11. Konsep Dasar REST API

Bagian ini berlaku untuk hampir semua API web.

### HTTP Method

- `GET`: mengambil data.
- `POST`: membuat data baru atau mengirim data untuk diproses.
- `PUT`: mengganti data secara penuh.
- `PATCH`: mengubah sebagian data.
- `DELETE`: menghapus data.

### Kelompok HTTP Status Code

- `2xx`: berhasil (200 OK, 201 Created, 204 No Content).
- `4xx`: kesalahan dari sisi client (400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 429 Too Many Requests).
- `5xx`: kesalahan dari sisi server (500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable).

### Perbedaan 401 dan 403

- `401 Unauthorized`: kredensial tidak ada atau tidak valid (belum terautentikasi).
- `403 Forbidden`: kredensial valid, tetapi tidak punya izin untuk resource tersebut.

### Header Umum

- `Content-Type`: format body yang dikirim, misalnya `application/json`.
- `Accept`: format response yang diinginkan.
- `Authorization` atau header API key: untuk autentikasi.
