## Upgrade GLPI v11.0.5 to v11.0.13

1. Cek versi eksisting
```
sudo -u nginx php /data/www/glpi/bin/console --version
```
2. Cek identitas plugin dan batas versi GLPI yang didukung oleh setiap plugin yang terpasang di folder /data/www/glpi/plugins/.
Tujuannya: Memastikan tidak ada plugin yang gagal dimuat atau otomatis dinonaktifkan oleh sistem setelah Anda selesai melakukan upgrade GLPI ke versi yang lebih tinggi.
Khususnya nilai 'min' (versi GLPI terendah yang didukung) dan 'max' (versi GLPI tertinggi yang diizinkan) pada ('requirements' -> 'glpi')
```
grep -rnA 15 "function plugin_version_" /data/www/glpi/plugins/*/setup.php
```
