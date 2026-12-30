# Wi-Fi Deauth Tool — Kali Linux

Tool CLI berbasis Python 3 untuk **auditing keamanan Wi-Fi** (uji deauthentication)
menggunakan suite `aircrack-ng`. Mendukung pemilihan **band (2.4 / 5 GHz)**,
**whitelist MAC**, serta **deauth per-klien** sehingga perangkat yang dilindungi
tidak ikut terputus.

> ⚠️ **DISCLAIMER**
> Tool ini hanya untuk **edukasi** dan **pengujian pada jaringan milik sendiri**
> atau jaringan yang kamu punya **izin tertulis** untuk diuji.
> Deauthentication attack terhadap jaringan orang lain **melanggar hukum**
> (mis. UU ITE Pasal 30/46 di Indonesia, CFAA di AS). Penulis tidak bertanggung
> jawab atas penyalahgunaan.

---

## Daftar Isi

1. [Fitur](#fitur)
2. [Kebutuhan Sistem](#kebutuhan-sistem)
3. [Instalasi](#instalasi)
4. [Cara Menjalankan](#cara-menjalankan)
5. [Flowchart](#flowchart)
6. [System Design](#system-design)
7. [Struktur Direktori](#struktur-direktori)
8. [Referensi Tabel Alignment](#referensi-tabel-alignment)
9. [Troubleshooting](#troubleshooting)
10. [Mengembalikan Adapter ke Managed Mode](#mengembalikan-adapter-ke-managed-mode)
11. [Lisensi & Kredit](#lisensi--kredit)

---

## Fitur

| Fitur | Deskripsi |
|---|---|
| Pemilihan interface | Deteksi otomatis `wlan*` via `iwconfig`, fallback ke `iw dev` |
| Monitor mode | `airmon-ng check kill` + `airmon-ng start`, nama interface monitor dideteksi dari output |
| Pilihan band | `bg` (2.4 GHz), `a` (5 GHz), `abg` (keduanya, lebih lambat) |
| Whitelist MAC | MAC yang tidak boleh di-deauth, input comma-separated + validasi regex |
| Deauth per-klien | `aireplay-ng --deauth 0 -a <BSSID> -c <MAC>` di thread terpisah (non-blocking) |
| Tabel rapi | Renderer tabel ASCII dengan lebar kolom otomatis, aman untuk ESSID CJK/emoji |
| Auto-backup | Semua `*.csv` dipindahkan ke `backup/` dengan timestamp sebelum run |
| Cleanup | `pkill airodump-ng` / `pkill aireplay-ng` saat keluar (tanpa mengubah mode adapter) |

---

## Kebutuhan Sistem

- **OS**: Kali Linux (atau Debian-based dengan `aircrack-ng`)
- **Python**: 3.8+ (modul standar saja, tanpa `pip install`)
- **Hardware**: Wi-Fi adapter yang mendukung **monitor mode** dan **packet injection**
  - 2.4 GHz: hampir semua adapter
  - 5 GHz: butuh adapter dual-band (internal laptop sering hanya 2.4 GHz)
- **Privilege**: harus dijalankan dengan `sudo`

### Paket yang dibutuhkan

```bash
sudo apt update
sudo apt install -y aircrack-ng iw wireless-tools python3
```

| Binary | Kegunaan |
|---|---|
| `airmon-ng` | Kill proses bentrok, aktifkan monitor mode |
| `airodump-ng` | Scan AP & klien, tulis hasil ke CSV |
| `aireplay-ng` | Kirim paket deauth |
| `iw` / `iwconfig` | List interface & cek wireless extension |
| `systemctl` | (Opsional) restart NetworkManager manual |

---

## Instalasi

```bash
git clone https://github.com/<username>/Wifi-Dos-Script.git
cd Wifi-Dos-Script

# opsional: virtualenv tidak diperlukan, semua modul stdlib
chmod +x wifi_dos.py
```

---

## Cara Menjalankan

### 1. Cek adapter terdeteksi

```bash
sudo iw dev
```

Pastikan ada interface seperti `wlan0`. Jika adapter eksternal dipakai, cek dengan:

```bash
sudo airmon-ng
```

### 2. Jalankan script dengan sudo

```bash
sudo python3 wifi_dos.py
```

> Tanpa `sudo`, script akan menolak jalan (`SUDO_UID` tidak ditemukan).

### 3. Ikuti prompt

#### a. Backup CSV otomatis

```text
[backup] file-01.csv -> backup/20261230-132145-file-01.csv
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

#### d. Whitelist MAC

```text
=== WHITELIST MAC ===
Masukkan MAC yang tidak ingin di-kick (mis. HP/AP sendiri).
Dipisah koma, contoh: 00:11:22:33:44:55,AA:BB:CC:DD:EE:FF
Whitelist (Enter untuk kosong): 00:11:22:33:44:55

Whitelist tersimpan (1 MAC):
+---+-------------------+
| # | MAC Address       |
+---+-------------------+
| 0 | 00:11:22:33:44:55 |
+---+-------------------+
```

Tekan **Enter** saja untuk melewati (semua klien menjadi target).

#### e. Scan AP → tekan `Ctrl+C` lalu pilih target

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

#### f. Monitoring & deauth

```text
=== TARGET TERPILIH ===
+-------------------+----+-------+-----+------------+
| BSSID             | Ch | ENC   | PWR | ESSID      |
+-------------------+----+-------+-----+------------+
| AA:BB:CC:DD:EE:01 |  6 | WPA2  | -43 | MyHomeWiFi |
+-------------------+----+-------+-----+------------+

=== DEAUTH MONITOR ===
+-------------------+----+------+-----------+
| BSSID             | Ch | Band | Whitelist |
+-------------------+----+------+-----------+
| AA:BB:CC:DD:EE:01 |  6 | bg   | 1 MAC     |
+-------------------+----+------+-----------+

Klien terdeteksi: 3
+----+-------------------+------------------------+
| No | Station MAC       | Status                 |
+----+-------------------+------------------------+
|  1 | 11:22:33:44:55:66 | WHITELIST - dilewati   |
|  2 | 66:55:44:33:22:11 | deauth berjalan        |
|  3 | AB:CD:EF:01:23:45 | deauth dikirim         |
+----+-------------------+------------------------+
```

#### g. Stop

`Ctrl+C` → script mematikan `airodump-ng` & `aireplay-ng`.
**Adapter tetap dalam monitor mode** (by design, fitur restore dihapus).

### 4. Flag ringkas

| Aksi | Perintah |
|---|---|
| Jalankan | `sudo python3 wifi_dos.py` |
| Stop deauth | `Ctrl+C` |
| Kill proses manual | `sudo pkill -f aireplay-ng` |
| Lihat proses aktif | `ps aux \| grep -E "airodump\|aireplay"` |

---

## Flowchart

### Alur utama

```mermaid
flowchart TD
    A([START]) --> B{"SUDO_UID ada?"}
    B -- tidak --> B1[/"print: jalankan dengan sudo<br/>exit(1)"/]
    B -- ya --> C["backup_csv()<br/>pindahkan *.csv → backup/TIMESTAMP-*.csv"]
    C --> D["find_interfaces()<br/>iwconfig (fallback: iw dev)"]
    D --> E{"interface wlan* ada?"}
    E -- tidak --> E1[/exit/]
    E -- ya --> F["Tabel INTERFACE<br/>pilih index"]
    F --> G["Tabel BAND<br/>pilih bg / a / abg"]
    G --> H["airmon-ng check kill"]
    H --> I["airmon-ng start iface<br/>parse → ifacemon"]
    I --> J["ask_whitelist()<br/>regex MAC → set()"]
    J --> K["airodump-ng --band BAND -w file"]
    K --> L["Loop tabel AP<br/>baca CSV tiap 1s"]
    L -- "Ctrl+C" --> M["Pilih index AP dari tabel"]
    M --> N["airmon-ng start mon ch"]
    N --> O["airodump-ng --bssid BSSID -c CH -w clients"]
    O --> P["Loop: read_clients_from_csv()"]
    P --> Q{"MAC ∈ whitelist?"}
    Q -- ya --> R["Status: WHITELIST - dilewati"]
    Q -- tidak --> S{"MAC ∈ already?"}
    S -- sudah --> R2["Status: deauth berjalan"]
    S -- belum --> T["Thread(daemon)<br/>aireplay-ng --deauth 0<br/>-a BSSID -c MAC"]
    T --> U["Status: deauth dikirim"]
    R --> V["sleep(2)"]
    R2 --> V
    U --> V
    V --> P
    P -- "Ctrl+C" --> W["terminate airodump-ng<br/>pkill airodump-ng"]
    W --> X["cleanup(): pkill aireplay-ng"]
    X --> Y([END<br/>adapter tetap monitor mode])
```

### Interaksi proses (sequence)

```mermaid
sequenceDiagram
    participant U as User (sudo)
    participant S as wifi_dos.py
    participant AM as airmon-ng
    participant AD as airodump-ng
    participant AR as aireplay-ng
    participant FS as File CSV

    U->>S: sudo python3 wifi_dos.py
    S->>S: require_sudo() + backup_csv()
    S->>U: menu interface & band
    U-->>S: index 0, band bg
    S->>AM: check kill
    S->>AM: start wlan0
    AM-->>S: wlan0mon
    S->>U: prompt whitelist MAC
    U-->>S: 00:11:22:33:44:55
    S->>AD: --band bg -w file (Popen)
    AD->>FS: file-01.csv (write-interval 1s)
    S->>FS: baca AP tiap 1 detik
    S->>U: tabel AP
    U-->>S: Ctrl+C lalu pilih nomor
    S->>AD: terminate (scan AP)
    S->>AM: start wlan0mon 6
    S->>AD: --bssid .. --channel 6 -w clients (Popen)
    AD->>FS: clients-01.csv
    loop setiap 2 detik
        S->>FS: read_clients_from_csv()
        alt MAC di whitelist
            S->>S: skip (status WHITELIST)
        else MAC baru
            S->>AR: deauth 0 -a BSSID -c MAC (thread)
        end
    end
    U-->>S: Ctrl+C
    S->>AD: terminate
    S->>AR: pkill -f aireplay-ng
    S->>AD: pkill -f airodump-ng
```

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
        C1["main()<br/>orchestrator"]
        C2["require_sudo()"]
        C3["ask_whitelist()"]
        C4["Thread manager<br/>(daemon per klien)"]
    end

    subgraph L3["3. Domain Layer"]
        D1["find_interfaces()"]
        D2["put_in_monitor_mode()"]
        D3["scan_access_points()"]
        D4["start_client_capture()"]
        D5["send_deauth()"]
        D6["backup_csv()"]
        D7["cleanup()"]
    end

    subgraph L4["4. Data Layer"]
        R1["read_networks_from_csv()"]
        R2["read_clients_from_csv()"]
        F1[("file-01.csv")]
        F2[("clients-01.csv")]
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
    L4 -.-> F1 & F2 & F3
    L5 -.-> O1 & O2 & O3 & O4 & O5
```

### Komponen & tanggung jawab

| Komponen | Fungsi | Input | Output |
|---|---|---|---|
| `main()` | Orkestrasi seluruh alur | CLI | Side effect + exit code |
| `require_sudo()` | Guard privilege | env `SUDO_UID` | `SystemExit(1)` |
| `backup_csv()` | Arsip CSV lama | `*.csv` cwd | `backup/<ts>-*.csv` |
| `find_interfaces()` | Deteksi NIC | — | `list[str]` |
| `put_in_monitor_mode()` | Aktifkan monitor | `iface` | `ifacemon` |
| `ask_whitelist()` | Parse whitelist | stdin | `set[mac]` |
| `scan_access_points()` | Scan AP + pilih | `mon_iface`, `band` | `dict` AP |
| `read_networks_from_csv()` | Parser AP | `.csv` path | `list[dict]` |
| `read_clients_from_csv()` | Parser klien | `clients*.csv` | `set[mac]` |
| `start_client_capture()` | Sniff klien | BSSID, ch | `Popen` |
| `send_deauth()` | Kirim deauth | BSSID, MAC | subprocess |
| `print_table()` | Render tabel | headers, rows | stdout |
| `cleanup()` | Kill proses | — | — |

### State machine tiap klien

| State | Kondisi | Transisi |
|---|---|---|
| `detected` | MAC muncul di CSV | → `whitelisted` / `targeted` |
| `whitelisted` | MAC ∈ `whitelist` | terminal (tidak pernah di-deauth) |
| `targeted` | MAC ∈ `already` | tetap berjalan sampai proses stop |
| `gone` | Tidak muncul lagi | tetap di `already` (tidak retarget) |

### Skema CSV airodump-ng

**Access point** (`file-01.csv`)

| Index | Field | Dipakai |
|---|---|---|
| 0 | `BSSID` | ✅ deteksi baris valid |
| 3 | `channel` | ✅ |
| 5 | `Privacy` | ✅ (ENC) |
| 8 | `Power` | ✅ (PWR) |
| 13 | `ESSID` | ✅ (`<hidden>` jika kosong) |
| 1,2,4,6,7,9–12,14 | — | diabaikan |

**Client** (`clients-01.csv`)

| Index | Field | Dipakai |
|---|---|---|
| 0 | `Station MAC` | ✅ (marker section + target) |
| 1–6 | — | diabaikan |

Parser berhenti di baris `Station MAC` → mencegah station MAC terbaca sebagai BSSID.

### Threading & resource model

- Setiap klien baru → **1 daemon thread** → **1 proses `aireplay-ng`** (`--deauth 0` = infinite).
- Thread ditandai `daemon=True` → otomatis mati saat main thread exit.
- Proses anak `aireplay-ng` **tidak otomatis mati** → ditangani `cleanup()` via `pkill`.
- `already: set` mencegah duplikasi thread untuk MAC yang sama.
- `airodump-ng` dijalankan sebagai `Popen` non-blocking, output dibuang ke `DEVNULL`, data dibaca dari CSV.

### Konfigurasi konstanta

| Konstanta | Nilai | Ubah untuk |
|---|---|---|
| `BAND_OPTIONS` | `bg / a / abg` | Menambah band `n` / `ac` |
| `MAC_PATTERN` | `(?:[0-9a-fA-F]{2}[:-]){5}[0-9a-fA-F]{2}` | Validasi MAC |
| `--write-interval` | `1` | Frekuensi update CSV |
| `sleep(2)` loop klien | `2s` | Responsivitas vs CPU |
| `max_widths` ESSID | `34` | Lebar tabel |

---

## Struktur Direktori

```text
Wifi-Dos-Script/
├── wifi_dos.py               # script utama
├── README.md
├── backup/                   # arsip CSV lama (auto-dibuat)
│   └── 20261230-132145-file-01.csv
├── file-01.csv               # output scan AP (runtime)
├── file-01.cap
└── clients-01.csv            # output scan klien (runtime)
```

Runtime artifact (`file-*`, `clients-*`) aman dihapus; CSV akan dipindah ke
`backup/` pada run berikutnya.

---

## Referensi Tabel Alignment

Renderer memakai `unicodedata.east_asian_width()` agar karakter **CJK / emoji**
dihitung 2 kolom — tabel tidak bergeser saat ESSID berisi karakter lebar.

| Fungsi | Peran |
|---|---|
| `disp_width(str)` | Lebar tampilan (bukan `len()`) |
| `truncate(str, n)` | Potong + elipsis `…` sesuai lebar tampilan |
| `pad(str, n, align)` | Padding kiri/kanan |
| `print_table(headers, rows, aligns, max_widths)` | Render border `+---+` |

Contoh pemakaian:

```python
print_table(
    ["No", "BSSID", "Ch", "PWR", "ENC", "ESSID"],
    rows,
    aligns=["right", "left", "right", "right", "left", "left"],
    max_widths=[2, 17, 4, 4, 12, 34],
)
```

---

## Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `Try running this program with sudo.` | Tanpa privilege | `sudo python3 wifi_dos.py` |
| `Tidak ada WiFi adapter` | NIC tidak terdeteksi / jika `iwconfig` kosong | `sudo iw dev`, cek `dmesg \| tail`, adapter eksternal perlu driver |
| Monitor mode gagal | Proses `NetworkManager`/`wpa_supplicant` bentrok | `sudo airmon-ng check kill` manual, lalu ulangi |
| Interface tidak muncul setelah monitor | Nama jadi `wlan0mon` | Normal; script mendeteksi via regex `MON_PATTERN` |
| 5 GHz tidak menemukan AP | Adapter single-band | Pakai `bg`, atau adapter dual-band |
| Tabel bergeser | Terminal font non-monospace | Set font monospace (JetBrains Mono, Fira Code) |
| Klien tidak pernah muncul | Klien idle / power-save | Tunggu trafik, atau picu dengan ping dari klien |
| Deauth tidak efektif | PMF/802.11w aktif, channel mismatch | Target yang mendukung PMF tidak bisa di-deauth; pastikan `--channel` benar (script sudah handle) |
| Adapter hilang dari NetworkManager | Monitor mode aktif | Lihat bagian berikut |
| `pkill` tidak membunuh proses | Proses spawn via `sudo` | `sudo pkill -9 -f aireplay-ng` |

---

## Mengembalikan Adapter ke Managed Mode

Script **tidak** melakukan restore otomatis. Jalankan manual:

```bash
sudo airmon-ng stop wlan0mon
sudo systemctl restart NetworkManager
nmcli device status
```

Jika interface masih aneh:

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

Gunakan hanya untuk pengujian keamanan yang sah. Lihat [DISCLAIMER](#wifi-deauth-tool--kali-linux).

