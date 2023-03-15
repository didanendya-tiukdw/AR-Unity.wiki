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

1. Buka Unity Hub, Pilih versi Unity yang diakan digunakan (prefer untuk memilih versi LTS)
2. Buat Project baru dan kemudian pilih ARCore dari template. Lakukan kustomisasi nama project dan lokasi penyimpanan project. Pilih create dan tunggu hingga Window Unity terbuka. 
3. Pada bagian Hierarchy, pastikan terdapat komponen AR berupa AR Session dan AR Session Origin serta AR Camera.
![Scene Heirarchy](https://drive.google.com/file/d/150UpSB93gEsFcVGFZXzSNBVD13_cCgZG/view?usp=share_link)
4.