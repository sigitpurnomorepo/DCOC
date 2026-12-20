- Jika Anda belum yakin DC mana yang memegang peran PDC Emulator, jalankan perintah ini dulu di server/PC mana saja yang tergabung dalam domain:
```
netdom query fsmo
```

- cek Event ID 4740 di Domain Controller (PDC Emulator) menggunakan PowerShell:
  (Verifikasi: Output akan menampilkan tabel berisi waktu kejadian (TimeCreated), nama akun (User), dan hostname perangkat sumber yang memicu lockout (CallerComputer).)
```
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4740} -MaxEvents 20 |
  Select-Object TimeCreated, @{N='User';E={$_.Properties[0].Value}}, @{N='CallerComputer';E={$_.Properties[1].Value}} |
  Format-Table -AutoSize
```
<br><br>
<img width="344" height="317" alt="image" src="https://github.com/user-attachments/assets/760d5cbe-fa23-4d14-84d7-67db2eb3b9e2" />

Dari hasil tersebut, sumber lockout sudah ditemukan dengan sangat jelas. Ada 2 akun service yang sedang memicu lockout berulang kali secara otomatis setiap beberapa menit:
- Akun GMS → dipicu dari server HQ-GMSAM (terjadi di detik :37 secara berkala).
- Akun spadmsvc → dipicu dari server HQ-ESMS-FRONT (terjadi tepat setiap 15 menit: 04:51, 05:21, 05:36, 05:51, 06:06, 06:21, 06:36).
Pola waktu yang sangat teratur (khususnya spadmsvc yang persis setiap 15 menit) memastikan ini bukan ulah manusia atau brute-force, melainkan Scheduled Task, Windows Service, IIS Application Pool, atau sesi RDP/kredensial tersimpan yang masih menggunakan password lama.

Langkah Perbaikan di Masing-Masing Server
Lakukan pemeriksaan berikut di HQ-GMSAM (untuk akun GMS) dan HQ-ESMS-FRONT (untuk akun spadmsvc):
1. Cek Sesi RDP yang Nyangkut (Disconnected)
  Buka Task Manager → tab Users di kedua server. Jika ada sesi milik akun GMS atau spadmsvc yang berstatus Disconnected, klik kanan → Sign off.
Verification: Akun tersebut tidak lagi muncul di tab Users Task Manager.
2. Cek Scheduled Task, Services & IIS App Pool
   Periksa 3 tempat ini di HQ-GMSAM (cari GMS) dan HQ-ESMS-FRONT (cari spadmsvc):
    - Task Scheduler (taskschd.msc): Sangat cocok dengan pola tepat setiap 15 menit pada spadmsvc. Cek task yang diset       Run whether user is logged on or not, lalu perbarui passwordnya.
    - Services (services.msc): Urutkan berdasarkan kolom Log On As, cari akun terkait, lalu perbarui password di tab         Log On.
    - IIS Manager (inetmgr) → Application Pools: Cek kolom Identity (terutama di HQ-ESMS-FRONT yang terlihat seperti         server frontend), lalu perbarui passwordnya di Advanced Settings → Identity.
      Verification: Semua service, task, atau app pool yang memakai akun tersebut sudah diisi ulang dengan password          yang benar.

3. Cek Credential Manager (Jika Masih Kosong)
  Jika di langkah 2 tidak ditemukan, buka Control Panel → Credential Manager → Windows Credentials (saat login sebagai akun tersebut atau lewat profilnya) dan hapus kredensial domain lama yang tersimpan.
Verification: Tidak ada entri kredensial lama untuk domain/server lokal yang tersisa.

4. Unlock Akun di AD & Pantau Ulang Event ID 4740
  Setelah semua kredensial lama diperbaiki, lakukan Unlock akun GMS dan spadmsvc di Active Directory. Tunggu 15–30 menit, lalu jalankan kembali perintah Get-WinEvent tadi di PDC Emulator.
Verification: Tidak ada lagi baris timestamp baru untuk GMS dari HQ-GMSAM maupun spadmsvc dari HQ-ESMS-FRONT.
<br>

Selain menggunakan ui task scheduler, bisa juga melihat menggunakan powershell, langsung dari server gms:
```
Get-ScheduledTask | Where-Object { $_.Principal.UserId -match "gms" } | Select-Object TaskPath, TaskName, State, @{N='RunAs';E={$_.Principal.UserId}} | Format-Table -AutoSize
```
<img width="421" height="119" alt="image" src="https://github.com/user-attachments/assets/39f98216-0cf6-4411-8aab-20ce715204ce" />

Jika ingin memantau langsung di HQ-GMSAM apakah masih ada percobaan login gagal dari akun GMS (setelah password task Git Pull diperbarui), ganti filter Event ID-nya dari 4740 menjadi 4625 (Failed Logon):
```
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 20 |
  Where-Object { $_.Properties[5].Value -match "GMS" } |
  Select-Object TimeCreated, @{N='User';E={$_.Properties[5].Value}}, @{N='SourceIP';E={$_.Properties[19].Value}}, @{N='Process';E={$_.Properties[18].Value}} |
  Format-Table -AutoSize
```
<img width="420" height="181" alt="image" src="https://github.com/user-attachments/assets/768dc511-347a-45dc-a9a2-feb5a39df743" />

Dari hasil gambar di atas, time frame nya cocok dengan yang ada di history task git pull di Task Scheduler, COCOk!

