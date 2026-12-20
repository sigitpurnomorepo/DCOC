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
