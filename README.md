Berlian Kusumayuda
A11.2023.15247
A11.4602

# WordPress Docker Stack

## Cara Menjalankan
```bash
git clone [https://github.com/berlliankusumayuda/Dockerize-WordPress-dengan-MySQL-dan-Redis.git]
cd wordpress-docker
docker compose up -d
```
Buka browser: http://localhost:8000

## Screenshots
![WordPress Install](screenshots/wp-install.png)
![WordPress Dashboard](screenshots/wp-dashboard.png)
![Docker PS](screenshots/docker-ps.png)
![Redis CLI](screenshots/redis-cli.png)

## Jawaban Pertanyaan

### Kenapa perlu volume untuk MySQL?
Volume memastikan data database tersimpan di host machine,
bukan di dalam container. Jika container dihapus atau
di-restart, data tidak hilang karena disimpan di volume
yang persisten.

### Apa fungsi depends_on?
depends_on mengatur urutan start container. WordPress
harus menunggu MySQL siap terlebih dahulu sebelum
mencoba koneksi ke database, menghindari error koneksi
saat startup.

### Bagaimana WordPress container connect ke MySQL?
WordPress menggunakan environment variable
WORDPRESS_DB_HOST: mysql:3306. "mysql" adalah nama
service di docker-compose.yml yang otomatis menjadi
hostname dalam custom network wp_network.

### Apa keuntungan Redis untuk WordPress?
Redis menyimpan hasil query database dan objek PHP
di memori (RAM), sehingga request berikutnya tidak
perlu query ke database lagi. Ini mempercepat
loading halaman WordPress secara signifikan.
