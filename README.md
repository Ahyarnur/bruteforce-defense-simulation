# 🔐 Fail2Ban untuk Proteksi SSH (Brute Force Protection)

Proyek ini mendemonstrasikan implementasi sistem keamanan server menggunakan **Fail2Ban** untuk mendeteksi dan secara otomatis memblokir serangan *brute force* pada layanan SSH. Repository ini sangat cocok untuk pembelajaran dasar *Cybersecurity* (Blue Teaming) dan administrasi server Linux.

---

## 🚀 Fitur Utama

- **Deteksi Otomatis:** Memantau log otentikasi server untuk menemukan anomali percobaan login gagal.
- **Auto-Block IP Attacker:** Memblokir IP penyerang secara otomatis melalui *firewall* setelah beberapa kali percobaan gagal.
- **Real-time Monitoring:** Memantau status keamanan dan log serangan secara langsung.
- **Simulasi Red Team:** Menyertakan skenario pengujian serangan menggunakan tools *brute-force* (Hydra).

---

## 📋 Persyaratan (Prerequisites)

Untuk mencoba simulasi ini, Anda membutuhkan setidaknya 2 mesin (bisa menggunakan *Virtual Machine* seperti VirtualBox / VMware):
1. **Server Target:** Linux (Ubuntu / Debian) dengan layanan SSH (Port 22) yang sudah berjalan.
2. **Mesin Penyerang (Attacker):** Kali Linux atau distribusi Linux lainnya yang terinstal aplikasi `hydra`.

---

## 🧱 Arsitektur Simulasi

```text
[ Attacker (Kali Linux) ] ---> [ SSH Server (Target) ] 
         |                                |
   (Brute Force)                     (Fail2Ban memantau auth.log)
         |                                |
         +----< IP DIBLOKIR! <----+ (nftables/iptables memutus koneksi)
```

---

## ⚙️ Langkah-Langkah Implementasi

### Fase 1: Konfigurasi Server (Target)

**1. Update & Install Fail2Ban**
Pastikan repositori server dalam keadaan *up-to-date*, kemudian install paket Fail2Ban.
```bash
sudo apt update
sudo apt install fail2ban -y
```

**2. Aktifkan Service Fail2Ban**
Jalankan fail2ban agar aktif secara otomatis bersamaan dengan saat sistem *booting*.
```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
sudo systemctl status fail2ban
```
*(Pastikan statusnya tertulis: `active (running)`)*

**3. Buat File Konfigurasi Lokal (`jail.local`)**
Sangat tidak disarankan untuk mengubah file `jail.conf` secara langsung. Kita akan membuat konfigurasi khusus untuk layanan `sshd` ke dalam file `.local`.
```bash
sudo nano /etc/fail2ban/jail.local
```
Tambahkan script konfigurasi berikut:
```ini
[sshd]
enabled = true
port = ssh
filter = sshd
logpath = /var/log/auth.log
maxretry = 5
findtime = 60
bantime = 600
```
> **Penjelasan Konfigurasi:**
> - `maxretry = 5`: Jumlah maksimal percobaan login gagal yang diizinkan (5 kali).
> - `findtime = 60`: Jeda waktu (dalam detik) di mana `maxretry` dihitung. (Artinya, 5 kali gagal dalam 60 detik).
> - `bantime = 600`: Durasi hukuman IP diblokir (600 detik / 10 menit).

**4. Terapkan Konfigurasi**
Restart service untuk memuat ulang aturan yang baru kita buat.
```bash
sudo systemctl restart fail2ban
```

---

### Fase 2: Simulasi Serangan (Attacker/Penyerang)

**1. Install Aplikasi Hydra**
Gunakan terminal pada mesin penyerang (Kali Linux/Ubuntu):
```bash
sudo apt install hydra -y
```

**2. Siapkan Wordlist (Daftar Password)**
Buat sebuah file teks berisi daftar tebakan *password*.
```bash
nano wordlist.txt
```
Isi dengan beberapa variasi kombinasi (pastikan salah satunya dikosongi atau diisi salah semua untuk memicu blokir):
```text
123456
admin123
password
root123
qwerty
```

**3. Mulai Serangan Brute Force SSH**
Jalankan `hydra` untuk mencoba login terus-menerus ke target. Ganti `<IP_TARGET>` dengan IP server Anda dan `nama_user` dengan user target di server.
```bash
hydra -l nama_user -P wordlist.txt ssh://<IP_TARGET> -t 4
```

---

### Fase 3: Monitoring & Verifikasi (Server Target)

**1. Cek Status Fail2Ban**
Setelah beberapa saat penyerang mengeksekusi hydra, cek status jail dari `sshd` pada Server:
```bash
sudo fail2ban-client status sshd
```
Anda akan melihat statistik jumlah teguran dan **IP yang masuk dalam daftar "Banned IP list"**.

**2. Pantau Log (Real-time)**
Pantau proses Fail2Ban mendeteksi serangan dari log *authentication* dan log operasional Fail2Ban.
```bash
# Memantau percobaan login gagal
sudo tail -f /var/log/auth.log

# Memantau aksi Ban/Unban Fail2Ban
sudo tail -f /var/log/fail2ban.log
```

**3. Validasi Firewall (nftables/iptables)**
Untuk melihat *rules* network secara langsung pada OS Modern (menggunakan nftables):
```bash
sudo nft list ruleset
```
*(Pada sistem lama yang masih menggunakan iptables, gunakan perintah: `sudo iptables -nL`)*

---

## ♻️ Manajemen IP (Unban & Whitelist)

**Cara Membuka Blokir (Unban IP):**
Jika IP Anda atau IP mesin penyerang ingin dibuka kembali agar bisa login, gunakan command ini:
```bash
sudo fail2ban-client set sshd unbanip <IP_PENYERANG>
```

**Tips Optimasi Tambahan (Whitelist):**
Agar IP Administrator (Anda sendiri) tidak tidak sengaja terblokir (meski salah ketik *password* berkali-kali), Anda dapat menambahkan `ignoreip` pada file `/etc/fail2ban/jail.local`:
```ini
[DEFAULT]
ignoreip = 127.0.0.1/8 ::1 192.168.1.100
```
*(Ganti `192.168.1.100` dengan IP Statik Anda)*

---

## 🔗 Pengembangan Selanjutnya (Future Work)
Untuk proyek tingkat lanjut, Anda bisa mengimplementasikan:
- [ ] Integrasi dengan **IDS/IPS (Snort atau Suricata)**.
- [ ] Pengiriman notifikasi log otomatis ke **Telegram Bot** atau **Email** ketika ada IP yang diblokir.
- [ ] Menerapkan Fail2Ban untuk memproteksi layanan lain seperti *(Web/Nginx, FTP/vsftpd, MySQL)*.

---
*Dibuat untuk keperluan simulasi arsitektur keamanan server dan pembelajaran manajemen Linux.*
