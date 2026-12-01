# TryMail — Disposable Temporary Email Web Client

> **Projek Besar Mata Kuliah Pola Desain Perangkat Lunak**
>
> Program Studi D4 Teknik Informatika, Politeknik Elektronika Negeri Surabaya (PENS)
>
> Semester 7 / Gasal 2026

TryMail adalah aplikasi web email sementara berbasis React dan TypeScript. Pengguna dapat membuat alamat sementara, membaca pesan masuk, dan menerima notifikasi email baru. Aplikasi ini menerapkan tiga pola desain Gang of Four (GoF), yaitu **Adapter**, **Facade**, dan **Observer**.

## Arsitektur

```mermaid
flowchart TD
    subgraph UI["Antarmuka React"]
        App["App.tsx dan komponen UI"]
        Query["TanStack Query"]
        MailHook["useTempMail"]
        ObserverHook["useMailObserver"]
        App --> Query
        App --> MailHook
        App --> ObserverHook
    end

    F["Facade · TempMailFacade"]
    Store[("sessionStorage")]
    Sanitizer["Sanitasi HTML · DOMPurify"]

    subgraph Adapters["Adapter · akses provider"]
        Contract["ITempMailProvider"]
        Guerrilla["GuerrillaMailAdapter"]
        Mock["MockMailAdapter"]
        Api["API Guerrilla Mail"]
        Memory[("Mailbox simulasi dalam memori")]
        Contract --> Guerrilla
        Contract --> Mock
        Guerrilla --> Api
        Mock --> Memory
    end

    subgraph Events["Observer · notifikasi"]
        Publisher["MailEventManager"]
        Audio["AudioAlertListener"]
        Badge["TabTitleBadgeListener"]
        Toast["ToastNotificationListener"]
        Publisher --> Audio
        Publisher --> Badge
        Publisher --> Toast
    end

    Query -->|Sinkronisasi inbox| F
    MailHook -->|Kelola mailbox| F
    App -->|Buka detail email| F
    F -->|Delegasikan operasi provider| Contract
    F -->|Simpan sesi dan inbox| Store
    F -->|Bersihkan isi email| Sanitizer
    F -->|Terbitkan event| Publisher
    ObserverHook -->|Daftarkan listener melalui Facade| Publisher
```

React menampilkan mailbox dan inbox. TanStack Query mengelola status pengambilan data, cache, dan polling. `TempMailFacade` menjadi titik masuk operasi email dan meneruskan panggilan ke provider melalui `ITempMailProvider`. Ketika ada pesan baru, `MailEventManager` memberi tahu listener audio, judul tab, dan toast secara terpisah.

### Peran setiap pola

| Pola | Implementasi | Peran |
| --- | --- | --- |
| **Adapter** (struktural) | [`ITempMailProvider`](src/services/adapter/ITempMailProvider.ts), [`GuerrillaMailAdapter`](src/services/adapter/GuerrillaMailAdapter.ts), dan [`MockMailAdapter`](src/services/adapter/MockMailAdapter.ts) | Facade menggunakan kontrak yang sama untuk membuat mailbox, mengambil inbox, membuka pesan, dan menghapus mailbox. Sebagai contoh, adapter Guerrilla Mail mengubah `mail_id` dari API menjadi `id` pada model `IncomingEmail`. |
| **Facade** (struktural) | [`TempMailFacade`](src/services/facade/TempMailFacade.ts) | Menyediakan operasi tingkat tinggi seperti `createNewMailbox()`, `switchProvider()`, `syncInbox()`, `openEmail()`, dan `disposeCurrentMailbox()`. Facade mengurus pemilihan adapter, penyimpanan sesi, sanitasi HTML, dan penerbitan event. |
| **Observer** (perilaku) | [`MailEventManager`](src/services/observer/MailEventManager.ts), [`IMailEventListener`](src/types/observer.types.ts), dan [`useMailObserver`](src/hooks/useMailObserver.ts) | Publisher memanggil `update()` pada listener yang berlangganan event. Hook React memasang listener saat komponen aktif dan melepasnya saat komponen dibongkar. |

### Provider yang tersedia

| Provider | Status | Cara kerja |
| --- | --- | --- |
| **Guerrilla Mail** | Aktif dan dipilih secara bawaan | Menggunakan API eksternal untuk membuat sesi mailbox dan mengambil pesan. |
| **Mock Mail** | Aktif dan tersedia di pemilih provider | Menyimpan mailbox dan pesan di memori. Tombol **Simulate Incoming Email** menambahkan pesan melalui alur sinkronisasi yang sama. |
| **Mail.tm** dan **1secmail** | Adapter tersedia di kode dan belum terdaftar | [`MailTmAdapter`](src/services/adapter/MailTmAdapter.ts) dan [`OneSecMailAdapter`](src/services/adapter/OneSecMailAdapter.ts) mengimplementasikan kontrak yang sama. |

### Alur email masuk

```mermaid
sequenceDiagram
    participant Q as TanStack Query
    participant F as TempMailFacade
    participant A as Adapter aktif
    participant E as MailEventManager
    participant L as Listener audio, judul tab, dan toast

    Q->>F: syncInbox()
    F->>A: getInbox(mailboxId, token)
    A-->>F: Daftar IncomingEmail
    F->>F: Bandingkan ID pesan dengan knownMessageIds
    opt Ada pesan baru
        F->>E: notify EMAIL_RECEIVED
        E->>L: update(event, payload)
    end
    F->>F: Simpan sesi dan inbox ke sessionStorage
    F-->>Q: Daftar pesan untuk ditampilkan
```

1. Saat mailbox aktif dan halaman berada di latar depan, TanStack Query memanggil `syncInbox()` setiap lima detik. Tombol **Refresh** juga dapat memicu sinkronisasi.
2. Adapter mengambil dan menyeragamkan data inbox. Facade membandingkan ID pesan dengan ID yang sudah dikenal.
3. Jika ada pesan baru, publisher memberi tahu listener. Listener audio membunyikan notifikasi jika aktif, listener judul tab memperbarui indikator, dan listener toast meneruskan pengirim serta subjek ke UI.
4. Facade menyimpan sesi dan daftar pesan ke `sessionStorage`, lalu mengembalikan inbox ke TanStack Query untuk ditampilkan.

Saat pengguna membuka pesan, `openEmail()` mengambil detail lewat adapter, menyaring HTML dengan [DOMPurify](src/utils/sanitizer.ts), dan menandai pesan terbaca di aplikasi. Detail pesan dapat ditautkan melalui parameter URL `?mailId=...`.

## Struktur direktori

```text
trymail/
├── specs/                   # Spesifikasi dan rencana pengembangan
├── src/
│   ├── App.tsx              # Antarmuka utama dan query inbox
│   ├── main.tsx             # Entrypoint React dan QueryClientProvider
│   ├── components/          # Tampilan mailbox, inbox, dan notifikasi
│   ├── hooks/               # Integrasi layanan dan langganan event ke React
│   ├── library/constants.ts # Endpoint, interval polling, dan konfigurasi
│   ├── services/
│   │   ├── adapter/         # Kontrak dan implementasi provider
│   │   ├── facade/          # Operasi tingkat tinggi mailbox dan inbox
│   │   └── observer/        # Publisher dan listener
│   ├── types/               # Model mailbox, email, dan kontrak event
│   └── utils/               # Sanitasi HTML dan pemformatan data
└── tests/unit/              # Unit test layanan dan sanitasi HTML
```

## Menjalankan proyek

Gunakan Node.js 18 atau lebih baru dan npm 9 atau lebih baru. Dari direktori `trymail`, jalankan perintah berikut.

```bash
npm install
npm run dev
```

Buka [http://localhost:5173](http://localhost:5173). Untuk melihat alur notifikasi tanpa memanggil API eksternal, pilih **Mock Mail (Offline Simulation)** lalu klik **Simulate Incoming Email**.

### Pengujian dan build

```bash
npm test
npm run typecheck
npm run build
```

Suite Vitest berisi 20 unit test untuk adapter, Facade, Observer, dan sanitasi HTML. Build produksi menghasilkan aset di direktori `dist/`.

## Desain antarmuka

Antarmuka memakai gaya neubrutalisme dengan garis tepi hitam, bayangan tegas, dan palet pastel. Komponen menerima data dan callback dari `App.tsx` serta menggunakan ikon Lucide React untuk aksi seperti menyalin alamat dan menyegarkan inbox.
