# TUGAS 1 MINPRO PBW ZIDAN DAFFA RAMADHAN


## Deskripsi Projek

Projek ini itu website portofolio pribadi yang dibuat dengan menggunakan HTML, CSS, Bootstrap 5, dan Vue JS. Website ini menampilkan informasi profil, pengalaman, skill, serta sertifikat yang saya miliki.

Website dirancang responsif sehingga dapat diakses dengan baik melalui desktop maupun mobile.

## Tampilan Setiap Section/Fitur

### Section Home

<img width="1919" height="1035" alt="image" src="https://github.com/user-attachments/assets/19821d5d-12c4-4e7d-8882-9c3a97f42afa" />


Di section home ini merupakan halaman pembuka yang akan menampilkan foto profil, nama lengkap, tagline, dan tombol navighasi lihat selengkapnya ke bagian about

di section ini menggunakan hero layout dengan tampilan terpusat agar fokus pengguna langsung ke identitas yang ada di portofolio

### Section About Me

<img width="1919" height="958" alt="image" src="https://github.com/user-attachments/assets/f3025320-06e0-458f-80ec-8fb78ec657ee" />


#### Deskripsi

menampilkan ringkasan profil saya

#### Pengalaman

menampilkan daftar pengalaman-pengalaman saya dengan menggunakan vue (v-for)

<img width="563" height="327" alt="image" src="https://github.com/user-attachments/assets/ce521862-2b3e-4341-8a02-d60a191c1808" />


#### Skills

Menampilan kemampuan dalam bentuk progress bar bootstrap dengan data dinamis dari vue

tujuannya agar memberikan gambaran kompetensi secara cepat dan visual

<img width="589" height="317" alt="image" src="https://github.com/user-attachments/assets/d65a2190-949d-4161-aa9d-9987f809d156" />


<img width="460" height="139" alt="image" src="https://github.com/user-attachments/assets/0843b012-7788-4ca9-966a-d4a479bcd571" />


<img width="693" height="305" alt="image" src="https://github.com/user-attachments/assets/0ae17727-1e93-432b-a619-28ff63b45b65" />


### Section Certificates

di section ini menampilkan sertifikat yang saya miliki dalam bentuk card grid.

fitur di section ini ada gambar sertifikat, judul sertifikat, instansi penerbit, dan layout responsive grid. Data ini ditampilkan dengan menggunakan v-for Vue

<img width="572" height="377" alt="image" src="https://github.com/user-attachments/assets/7fe73147-f2dc-4a2f-92c8-3e32e5205345" />

di section ini berfungsi sebagai bukti pencapaian dan kredibilitas.


### Navbar

di navbar ini punya beberapa fitur seperti;

- Fixed top navigation
- responsive hamburger menu
- smooth navigation ke setiap section
- styling menggunakan bootstrap

Navbar membantu pengguna berpindah antar section dengan mudah.

### Footer

di footer ini berisi copyright sederhana di bawah tampilan supaya hak milik cipta saya.


## Penjelasan Code Setiap Section/Fitur

### Struktur HTML


<img width="1057" height="842" alt="image" src="https://github.com/user-attachments/assets/05a4979c-206f-41aa-a06a-95fefb676060" />


HTML digunakan untuk sebagai kerangka utama pada website yang terdiri dari Navbar, Section Home, Section About, Section Certificate, dan Footer.

Setiap section memliki id agar bisa diakses melalui navigasi.

### Pengunaan Vue JS

vue digunakan untuk membuat konten menjadi dinamis dan reusable

fitur vue:

- data yang digunakan untuk menyimpan seluruh data portofolio

<img width="711" height="314" alt="image" src="https://github.com/user-attachments/assets/1f61eaf8-1135-4dde-94ff-fa7f2f2c8bf6" />


- {{ }} digunakan untuk interpolasi data

<img width="362" height="91" alt="image" src="https://github.com/user-attachments/assets/a6829009-dd60-4e90-964a-dd17f5fe431d" />


<img width="757" height="56" alt="image" src="https://github.com/user-attachments/assets/a21c5eea-e8d3-4f4c-8b02-37a36ca1f213" />


- v-for digunakan untuk looping pengalaman, skills, dan sertifikat

<img width="348" height="26" alt="image" src="https://github.com/user-attachments/assets/fb76e0eb-7a4f-4e46-8d3f-911098d0e584" />



- :src untuk binding gambar

<img width="413" height="24" alt="image" src="https://github.com/user-attachments/assets/91535924-e107-480e-a5fb-ce15d17610e8" />



- :style digunakan untuk binding progress bar

<img width="316" height="21" alt="image" src="https://github.com/user-attachments/assets/1dff4092-7b16-4659-8e8e-866c4c41e514" />



### Styling dengan css

File CSS digunakan untuk Styling hero section, Mengatur ukuran foto profil, Spacing tambahan, dan Custom tampilan agar lebih personal

CSS bekerja berdampingan dengan Bootstrap.

<img width="601" height="748" alt="image" src="https://github.com/user-attachments/assets/b0476e16-7b2f-4608-a3a9-0ef825750ffb" />



### Bootstrap 5

bootstrap digunakan untuk mempercepat pembuatan UI, meliputi:

- Grid system (container, row, dan col-md-*

<img width="189" height="25" alt="image" src="https://github.com/user-attachments/assets/2a258faa-6366-46be-8047-953dc33da219" />


<img width="224" height="22" alt="image" src="https://github.com/user-attachments/assets/c2fbd163-9855-40c2-b201-ec434b50dfd4" />


<img width="295" height="43" alt="image" src="https://github.com/user-attachments/assets/0c1be2c7-ab5b-405e-a416-ade4880b1b53" />


- navbar responsive

<img width="581" height="293" alt="image" src="https://github.com/user-attachments/assets/bf66c6d8-808c-41ad-b6ab-bbe18ac6e3f2" />



- card component

<img width="640" height="332" alt="image" src="https://github.com/user-attachments/assets/d87888c4-1c53-4680-91a1-ec0f7abf4ca9" />



- progress bar

<img width="317" height="131" alt="image" src="https://github.com/user-attachments/assets/f98f4d51-e07c-4502-8a56-d53c8c807a2a" />


### Teknologi yang digunakan

- HTML
- CSS
- Bootstrap
- Vue JS

### Struktur Folder

Portofolio/
-index.html
-css-portofolio.css
-gueganteng.jpeg
-uiux.png
-skd.jpg
-bskt.jpg


# Sekian dan Terima Kasih, Semoga Puasanya Lancar Bang.
