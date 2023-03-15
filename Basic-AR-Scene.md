Membuat scene Augmented Reality (AR) dengan Unity AR Foundation. 

Objective: <br>
• Membuat Project AR dengan Unity ARFoundation <br>
• Export dan import assets yang digunakan <br>
• Introduction  C# programming dan MonoBehaviour class <br>
• Menggunakan AR raycast untuk menempatkan obyek pada plane <br>
• Instansiasi GameObject <br>
• Membuat dan Mengedit Prefabs <br>

### Basic AR Scene
bagian ini berisi basic AR Scene yang akan digunakan dalam pengembangan. Perlu diketahui, Unity sudah menerapkan URP (Universal Render Pipleine) sehingga dapat dengan mudah digunakan ketika kita ingin mengembangkan aplikasi berbasis AR.<br>
Kita akan membuat SimpleAR yang akan menampilkan obyek sederhana pada scene. AR Session dan AR Session Origin dari ARFoundation akan digunakan untuk mentracking obyej dan plane. Kemudian dengan menggunakan kita akan meletaan obyek 3D dengan bantuan script input system action controller.  

1. Buka Unity Hub, Pilih versi Unity yang diakan digunakan (prefer untuk memilih versi LTS). <br>
2. Buat Project baru dan kemudian pilih ARCore dari template. Lakukan kustomisasi nama project dan lokasi penyimpanan project. Pilih create dan tunggu hingga Window Unity terbuka. <br>
![AR Core New Project](https://live.staticflickr.com/65535/52748931909_97e9a63bc0.jpg)
3. Pada bagian Hierarchy, pastikan terdapat komponen AR berupa AR Session dan AR Session Origin serta AR Camera. <br>
![Scene Heirarchy](https://live.staticflickr.com/65535/52748924894_288132277c_m.jpg)<br>

### AR Session
AR Session bertanggung jawab untuk mengaktifkan dan menonaktifkan fitur augmented reality pada platform target. Ketika memilih objek AR Session pada scene Hierarchy, pada Inspector Windows akan mucul tampilan sebagai berikut. <br>
![](https://live.staticflickr.com/65535/52748172177_4b71d3b6a7_o.jpg)
<br>
* **Attemp Update** = akan menginstall software yang AR pada device target, jika menggunakan android akan menginstall  Google Play Services for AR (https://play.google.com/store/apps/details?id=com.google.ar.core) jika belum. <br>
* **Tracking Mode** = secara default akan diset **Position and Rotation**. Tracking physical world 3D space menggunakan semua posisi dan rotasi sumbu XYZ. Mengacu pada **6DOF** - [six degree of freedom tracking](https://en.wikipedia.org/wiki/Six_degrees_of_freedom). <br>
* **AR Input Manager** = komponen yang mengatur **XR Input Subsystem** untuk tracking pose device pada ruang fisik 3D. 

