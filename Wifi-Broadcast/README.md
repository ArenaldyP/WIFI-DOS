# Wi-Fi Broadcast Deauth Tool — Kali Linux

Tool CLI Python 3 untuk **auditing keamanan Wi-Fi** dengan mengirim
*deauthentication frame* secara **broadcast** ke seluruh klien pada satu
Access Point target. Dibangun di atas suite `aircrack-ng`.

Versi ini adalah varian **broadcast-only**: satu perintah `aireplay-ng`
mengusir semua station pada AP target sekaligus — tanpa whitelist MAC dan
tanpa tahap scan klien.

> ⚠️ **DISCLAIMER**
> Tool ini hanya untuk **edukasi** dan **pengujian pada jaringan milik sendiri**
> atau jaringan yang kamu punya **izin tertulis** untuk diuji.
> Deauthentication attack terhadap jaringan orang lain **melanggar hukum**
> (mis. UU ITE Pasal 30/46 di Indonesia, CFAA di AS). Penulis tidak bertanggung
> jawab atas penyalahgunaan.

---

## Daftar Isi

1. [Fitur](#fitur)
2. [Perbedaan dengan Versi Per-Klien](#perbedaan-dengan-versi-per-klien)
3. [Kebutuhan Sistem](#kebutuhan-sistem)
4. [Instalasi](#instalasi)
5. [Cara Menjalankan](#cara-menjalankan)
6. [Flowchart](#flowchart)
7. [System Design](#system-design)
8. [Struktur Direktori](#struktur-direktori)
9. [Referensi Tabel Alignment](#referensi-tabel-alignment)
10. [Troubleshooting](#troubleshooting)
11. [Mengembalikan Adapter ke Managed Mode](#mengembalikan-adapter-ke-managed-mode)
12. [Lisensi & Kredit](#lisensi--kredit)

---

## Fitur

| Fitur | Deskripsi |
|---|---|
| Deteksi interface | `iwconfig`, fallback `iw dev` |
| Monitor mode | `airmon-ng check kill` + `airmon-ng start`, nama interface monitor dideteksi dari output |
| Pilihan band | `bg` (2.4 GHz), `a` (5 GHz), `abg` (keduanya, lebih lambat) |
| Scan AP | `airodump-ng --band <BAND>` ke CSV, dibaca tiap 1 detik |
| Pilih target | Tabel AP bernomor, `Ctrl+C` untuk masuk ke tahap pemilihan |
| Deauth broadcast | `aireplay-ng --deauth 0 -a <BSSID>` tanpa `-c` → semua klien terputus |
| Live status | Tabel menampilkan BSSID, channel, band, mode, dan durasi serangan |
| Auto-backup | Semua `*.csv` dipindah ke `backup/<timestamp>-*.csv` sebelum run |
| Diagnostik | Bila `aireplay-ng` exit, exit code ditampilkan + dugaan penyebab |
| Cleanup | `pkill airodump-ng` / `pkill aireplay-ng` saat keluar |
| Tabel rapi | Renderer ASCII lebar-otomatis, aman untuk ESSID CJK/emoji |
| Single process | Hanya 1 proses `aireplay-ng` (hemat resource, cocok adapter kelas bawah) |

---

## Perbedaan dengan Versi Per-Klien

| Aspek | Per-Klien (`-c`) | **Broadcast (versi ini)** |
|---|---|---|
| Perintah | `aireplay-ng --deauth 0 -a BSSID -c MAC` | `aireplay-ng --deauth 0 -a BSSID` |
| Jumlah proses | 1 proses per klien (thread daemon) | **1 proses total** |
| Whitelist MAC | ✅ didukung | ❌ tidak ada |
| Scan klien (`clients*.csv`) | ✅ ada | ❌ tidak diperlukan |
| Informasi klien di layar | ✅ tabel status per MAC | ❌ hanya durasi |
| Proteksi device sendiri | ✅ bisa | ❌ tidak bisa, ikut terputus |
| Beban CPU/RAM | sedang (N subprocess) | **rendah** |
| Efektivitas | sama | sama |

> Broadcast = frame deauth dikirim ke alamat `FF:FF:FF:FF:FF:FF`, sehingga
> semua station yang mendengar dan sedang berasosiasi dengan BSSID tersebut
> akan memutus koneksi.

---

## Kebutuhan Sistem

- **OS**: Kali Linux / Debian-based dengan `aircrack-ng`
- **Python**: 3.8+ (hanya stdlib, tanpa `pip install`)
- **Hardware**: Wi-Fi adapter dengan **monitor mode** + **packet injection**
  - 2.4 GHz: hampir semua adapter
  - 5 GHz: butuh adapter dual-band
- **Privilege**: wajib `sudo`

### Paket

```bash
sudo apt update
sudo apt install -y aircrack-ng iw wireless-tools python3
```

| Binary | Kegunaan |
|---|---|
| `airmon-ng` | Kill proses bentrok, aktifkan monitor mode, set channel |
| `airodump-ng` | Scan AP → CSV |
| `aireplay-ng` | Kirim deauth broadcast |
| `iw` / `iwconfig` | Listing interface |
| `pkill` | Cleanup proses |

---

## Instalasi

```bash
git clone https://github.com/<username>/Wifi-Dos-Script.git
cd Wifi-Dos-Script
chmod +x wifi_dos_broadcast.py
```

> Sesuaikan nama file dengan script kamu (mis. `wifi_dos_own2.py`).

---

## Cara Menjalankan

### 1. Cek adapter

```bash
sudo iw dev
sudo airmon-ng
```

### 2. Jalankan

```bash
sudo python3 wifi_dos_broadcast.py
```

### 3. Ikuti prompt

#### a. Backup CSV otomatis

```text
[backup] file-01.csv -> backup/20261230-134012-file-01.csv
```

#### b. Pilih interface

```text
=== WIFI INTERFACE ===
+---+-----------+
| # | Interface |
+---+-----------+
| 0 | wlan0     |
| 1 | wlan1     |
+---+-----------+
Pilih interface untuk attack: 0
```

#### c. Pilih band

```text
=== PILIH BAND ===
+---+-----------------------------------------+------+
| # | Band                                    | Kode |
+---+-----------------------------------------+------+
| 0 | 2.4 GHz (band b/g)                      | bg   |
| 1 | 5 GHz (band a)                          | a    |
| 2 | 2.4 GHz + 5 GHz (band a/b/g) - lambat   | abg  |
+---+-----------------------------------------+------+
Pilih band: 0
```

#### d. Scan AP → `Ctrl+C` → pilih target

```text
Scanning band 'bg' - tekan Ctrl+C untuk memilih target.
Access point terdeteksi: 3

+----+-------------------+----+-----+-------+------------------+
| No | BSSID             | Ch | PWR | ENC   | ESSID            |
+----+-------------------+----+-----+-------+------------------+
|  0 | AA:BB:CC:DD:EE:01 |  6 | -43 | WPA2  | MyHomeWiFi       |
|  1 | AA:BB:CC:DD:EE:02 | 11 | -71 | WPA2  | Kost_Melati      |
|  2 | AA:BB:CC:DD:EE:03 | 36 | -88 | OPEN  | <hidden>         |
+----+-------------------+----+-----+-------+------------------+

Pilih nomor AP target: 0
```

#### e. Deauth broadcast berjalan

```text
=== TARGET TERPILIH ===
+-------------------+----+-------+-----+------------+
| BSSID             | Ch | ENC   | PWR | ESSID      |
+-------------------+----+-------+-----+------------+
| AA:BB:CC:DD:EE:01 |  6 | WPA2  | -43 | MyHomeWiFi |
+-------------------+----+-------+-----+------------+

=== BROADCAST DEAUTH ===
+-------------------+----+------+-----------+--------------------------------------+
| BSSID             | Ch | Band | Mode      | Perintah                             |
+-------------------+----+------+-----------+--------------------------------------+
| AA:BB:CC:DD:EE:01 |  6 | bg   | BROADCAST | aireplay-ng --deauth 0 -a AA:BB:...  |
+-------------------+----+------+-----------+--------------------------------------+

=== BROADCAST DEAUTH AKTIF ===
+-------------------+----+------+-----------+--------+
| BSSID             | Ch | Band | Mode      | Durasi |
+-------------------+----+------+-----------+--------+
| AA:BB:CC:DD:EE:01 |  6 | bg   | BROADCAST | 12s    |
+-------------------+----+------+-----------+--------+

Semua klien pada AP ini akan terputus (broadcast).
Tekan Ctrl+C untuk berhenti.
```

#### f. Stop

`Ctrl+C` → `aireplay-ng` diterminasi, `cleanup()` menjalankan
`pkill -f aireplay-ng` dan `pkill -f airodump-ng`.
**Adapter tetap dalam monitor mode.**

### 4. Flag ringkas

| Aksi | Perintah |
|---|---|
| Jalankan | `sudo python3 wifi_dos_broadcast.py` |
| Stop deauth | `Ctrl+C` |
| Kill manual | `sudo pkill -f aireplay-ng` |
| Cek proses | `ps aux \| grep -E "airodump\|aireplay"` |

---

## Flowchart

### Alur utama

```mermaid
flowchart TD
    A([START]) --> B{"SUDO_UID ada?"}
    B -- tidak --> B1[/"print: jalankan dengan sudo<br/>exit(1)"/]
    B -- ya --> C["backup_csv()<br/>*.csv → backup/TIMESTAMP-*.csv"]
    C --> D["find_interfaces()<br/>iwconfig (fallback: iw dev)"]
    D --> E{"interface wlan* ada?"}
    E -- tidak --> E1[/exit/]
    E -- ya --> F["Tabel INTERFACE<br/>pilih index"]
    F --> G["Tabel BAND<br/>pilih bg / a / abg"]
    G --> H["airmon-ng check kill"]
    H --> I["airmon-ng start iface<br/>parse → ifacemon"]
    I --> J["airodump-ng --band BAND<br/>-w file ..."]
    J --> K["Loop tabel AP<br/>baca CSV tiap 1s"]
    K -- "Ctrl+C" --> L["Pilih index AP"]
    L --> M["print TARGET TERPILIH"]
    M --> N["airmon-ng start mon ch<br/>(set channel)"]
    N --> O["aireplay-ng --deauth 0<br/>-a BSSID mon_iface"]
    O --> P["Loop live status<br/>tiap 1s: tampilkan durasi"]
    P --> Q{"aireplay exit?"}
    Q -- ya --> Q1["tampilkan exit code<br/>+ dugaan penyebab"]
    Q -- tidak --> P
    P -- "Ctrl+C" --> R["terminate aireplay-ng"]
    Q1 --> S["cleanup(): pkill"]
    R --> S
    S --> T([END<br/>adapter tetap monitor mode])
```

### Interaksi proses

```mermaid
sequenceDiagram
    participant U as User (sudo)
    participant S as wifi_dos_broadcast.py
    participant AM as airmon-ng
    participant AD as airodump-ng
    participant AR as aireplay-ng
    participant FS as File CSV

    U->>S: sudo python3 wifi_dos_broadcast.py
    S->>S: require_sudo() + backup_csv()
    S->>U: menu interface & band
    U-->>S: index 0, band bg
    S->>AM: check kill
    S->>AM: start wlan0
    AM-->>S: wlan0mon
    S->>AD: --band bg -w file (Popen)
    AD->>FS: file-01.csv (write-interval 1s)
    loop tiap 1 detik
        S->>FS: read_networks_from_csv()
    end
    U-->>S: Ctrl+C lalu pilih nomor AP
    S->>AD: terminate + pkill airodump-ng
    S->>AM: start wlan0mon 6
    S->>AR: --deauth 0 -a AA:BB:CC:DD:EE:01 wlan0mon (Popen)
    AR-->>FS: (broadcast, tanpa -c)
    loop tiap 1 detik
        S->>AR: poll() cek exit code
        S->>U: tabel live status + durasi
    end
    U-->>S: Ctrl+C
    S->>AR: terminate
    S->>AR: pkill -f aireplay-ng
    S->>AD: pkill -f airodump-ng
    Note over S: adapter TETAP monitor mode
```

### State machine script

| State | Trigger masuk | Aksi | Trigger keluar |
|---|---|---|---|
| `INIT` | start | banner, `require_sudo`, `backup_csv` | sukses |
| `SELECT_IFACE` | INIT | tabel interface, input index | input valid |
| `SELECT_BAND` | SELECT_IFACE | tabel band, input index | input valid |
| `MONITOR_MODE` | SELECT_BAND | `check kill`, `start`, parse `wlanXmon` | iface monitor didapat |
| `SCAN_AP` | MONITOR_MODE | `Popen airodump`, loop baca CSV | `Ctrl+C` |
| `PICK_AP` | SCAN_AP | tabel AP, input index | input valid |
| `DEAUTH_RUNNING` | PICK_AP | `Popen aireplay` broadcast, loop status | `Ctrl+C` / proses exit |
| `CLEANUP` | semua exit path | `pkill` + info restore manual | — |
| `END` | CLEANUP | — | — |

---

## System Design

### Arsitektur lapisan

```mermaid
flowchart LR
    subgraph L1["1. Presentation Layer"]
        P1["Banner ASCII"]
        P2["print_table / pad / truncate<br/>(disp_width CJK-aware)"]
        P3["choose() menu generator"]
        P4["print_section()"]
    end

    subgraph L2["2. Control Layer"]
        C1["main()<br/>orchestrator (linear, no threads)"]
        C2["require_sudo()"]
        C3["broadcast_deauth()<br/>Popen + poll loop"]
    end

    subgraph L3["3. Domain Layer"]
        D1["find_interfaces()"]
        D2["put_in_monitor_mode()"]
        D3["scan_access_points()"]
        D4["backup_csv()"]
        D5["cleanup()"]
    end

    subgraph L4["4. Data Layer"]
        R1["read_networks_from_csv()"]
        F1[("file-01.csv")]
        F3[("backup/*.csv")]
    end

    subgraph L5["5. OS / External"]
        O1["iwconfig / iw"]
        O2["airmon-ng"]
        O3["airodump-ng"]
        O4["aireplay-ng"]
        O5["pkill"]
    end

    L1 --> L2 --> L3 --> L4
    L3 --> L5
    L4 -.-> F1 & F3
    L5 -.-> O1 & O2 & O3 & O4 & O5
```

### Komponen & tanggung jawab

| Komponen | Fungsi | Input | Output |
|---|---|---|---|
| `main()` | Orkestrasi linear seluruh alur | CLI | side effect + exit code |
| `require_sudo()` | Guard privilege | env `SUDO_UID` | `SystemExit(1)` |
| `backup_csv()` | Arsip CSV lama | `*.csv` cwd | `backup/<ts>-*.csv` |
| `find_interfaces()` | Deteksi NIC | — | `list[str]` |
| `put_in_monitor_mode()` | Aktifkan monitor | `iface` | `ifacemon` |
| `scan_access_points()` | Scan AP + pilih | `mon_iface`, `band` | `dict` AP |
| `read_networks_from_csv()` | Parser AP | path `.csv` | `list[dict]` |
| `print_network_table()` | Render tabel AP | `list[dict]` | stdout |
| `broadcast_deauth()` | Jalankan & pantau deauth | `mon_iface`, BSSID, ch, band | `Popen` lifecycle |
| `print_table()` | Render tabel generik | headers, rows | stdout |
| `cleanup()` | Kill proses | — | — |

### Model proses (perbedaan utama)

```text
Per-Klien:   main ──┬── Thread 1 ── aireplay-ng -c MAC1
                    ├── Thread 2 ── aireplay-ng -c MAC2
                    └── Thread N ── aireplay-ng -c MACN

Broadcast:   main ──── aireplay-ng --deauth 0 -a BSSID   (1 proses)
```

| Aspek | Detail |
|---|---|
| Subprocess | `airodump-ng` (scan), `aireplay-ng` (deauth) → `Popen`, output → `DEVNULL` |
| Threading | **tidak dipakai** |
| Blocking | `broadcast_deauth()` loop 1 detik dengan `poll()` agar `Ctrl+C` tetap responsif |
| Cleanup | `terminate()` → `wait(3)` → `kill()`, lalu `pkill -f` untuk sisa proses `sudo` |
| Sinyal | `Ctrl+C` (SIGINT) diterima parent; child diterminasi eksplisit di `finally` |

### Skema CSV airodump-ng (AP)

File: `file-01.csv`

| Index | Field | Dipakai |
|---|---|---|
| 0 | `BSSID` | ✅ validasi baris + target |
| 3 | `channel` | ✅ |
| 5 | `Privacy` | ✅ (ENC) |
| 8 | `Power` | ✅ (PWR) |
| 13 | `ESSID` | ✅ (`<hidden>` jika kosong) |
| 1,2,4,6,7,9–12,14 | — | diabaikan |

Parser berhenti saat baris diawali `Station MAC` → station MAC tidak terbaca sebagai BSSID.
Karena broadcast tidak butuh daftar klien, **tidak ada** `clients-*.csv` yang dibaca.

### Konfigurasi konstanta

| Konstanta | Nilai | Ubah untuk |
|---|---|---|
| `BAND_OPTIONS` | `bg / a / abg` | Menambah `n` / `ac` |
| `MAC_PATTERN` | `(?:[0-9a-fA-F]{2}[:-]){5}[0-9a-fA-F]{2}` | Validasi BSSID |
| `--write-interval` | `1` | Frekuensi update CSV |
| `--deauth 0` | infinite | `-n <count>` untuk burst terbatas |
| `time.sleep(1)` | `1s` | Responsivitas live status |
| `max_widths` ESSID | `34` | Lebar tabel |

### Keamanan & batasan desain

| Batasan | Penjelasan |
|---|---|
| **PMF / 802.11w** | Klien WPA3 dengan PMF aktif **mengabaikan** deauth tidak terlindungi (unprotected). Broadcast tidak menembus ini. |
| **Channel lock** | Adapter harus di channel AP target, jika tidak frame tidak sampai. Script menjalankan `airmon-ng start <mon> <ch>`. |
| **Injection support** | Adapter tanpa packet injection → `aireplay-ng` langsung exit non-zero, script menampilkan exit code. |
| **No selective protection** | Device sendiri ikut terputus karena tidak ada `-c`/whitelist. |
| **Reconnect otomatis** | Station umumnya reconnect dalam beberapa detik; deauth infinite membuatnya terus diputus (efek DoS). |
| **Legal** | Hanya untuk jaringan sendiri / izin tertulis. |

---

## Struktur Direktori

```text
Wifi-Dos-Script/
├── wifi_dos_broadcast.py     # script utama (versi broadcast)
├── README.md
├── backup/                   # arsip CSV lama (auto-dibuat)
│   └── 20261230-134012-file-01.csv
├── file-01.csv               # output scan AP (runtime)
└── file-01.cap
```

Tidak ada `clients-*.csv` karena tahap scan klien sudah dihapus.

---

## Referensi Tabel Alignment

Renderer menghitung lebar tampilan dengan `unicodedata.east_asian_width()`,
sehingga karakter **CJK / emoji** dihitung 2 kolom dan tabel tidak bergeser.

| Fungsi | Peran |
|---|---|
| `disp_width(str)` | Lebar tampilan (bukan `len()`) |
| `truncate(str, n)` | Potong + elipsis `…` sesuai lebar tampilan |
| `pad(str, n, align)` | Padding kiri/kanan |
| `print_table(headers, rows, aligns, max_widths)` | Render border `+---+` |

Contoh pemakaian di script:

```python
print_table(
    ["BSSID", "Ch", "Band", "Mode", "Durasi"],
    [(bssid, channel, band, "BROADCAST", f"{elapsed}s")],
    aligns=["left", "right", "left", "left", "right"],
    max_widths=[17, 4, 4, 10, 8],
)
```

---

## Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `Jalankan program ini dengan sudo.` | Tanpa privilege | `sudo python3 ...` |
| `Tidak ada WiFi adapter` | NIC tidak terdeteksi | `sudo iw dev`, cek driver adapter eksternal |
| Monitor mode gagal | `NetworkManager`/`wpa_supplicant` bentrok | `sudo airmon-ng check kill` manual lalu ulangi |
| Nama interface berubah | Monitor mode menghasilkan `wlan0mon` | Normal, dideteksi via `MON_PATTERN` |
| 5 GHz tidak ada AP | Adapter single-band | Pakai `bg` atau adapter dual-band |
| `aireplay-ng berhenti (exit code ...)` | Injection tidak didukung / channel salah / iface bukan monitor | Cek dukungan adapter, pastikan `wlan0mon`, ulangi |
| Deauth tidak berefek | PMF/802.11w aktif atau channel mismatch | Pastikan channel AP benar; target PMF tidak bisa |
| Tabel bergeser | Font non-monospace | Gunakan font monospace |
| Adapter hilang dari NM | Monitor mode aktif | Lihat bagian restore |
| Proses numpang | Sisa `sudo` child | `sudo pkill -9 -f aireplay-ng` |

---

## Mengembalikan Adapter ke Managed Mode

Script **tidak** mengembalikan adapter secara otomatis. Jalankan manual:

```bash
sudo airmon-ng stop wlan0mon
sudo systemctl restart NetworkManager
nmcli device status
```

Jika masih bermasalah:

```bash
sudo ip link set wlan0 down
sudo iwconfig wlan0 mode managed
sudo ip link set wlan0 up
sudo systemctl restart NetworkManager
```

---

## Lisensi & Kredit

- **Copyright © 2026 ArenaldyP**
- Portfolio: https://arenaldyp.github.io/Portofolio/
- LinkedIn: https://www.linkedin.com/in/ahmadrenaldypriono/
- Dibangun di atas [aircrack-ng suite](https://www.aircrack-ng.org/)

Gunakan hanya untuk pengujian keamanan yang sah. Lihat [DISCLAIMER](#wifi-broadcast-deauth-tool--kali-linux).
