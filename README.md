# 🧩 Blockchain & Fintech Project

Repository ini merupakan tugas mata kuliah **Blockchain and Fintech Technology** yang berfokus pada pengembangan dan pengujian smart contract di jaringan Ethereum lokal menggunakan **Hardhat**, **Ganache**, dan **MetaMask**.

Teknologi yang Digunakan
- Solidity
- Hardhat
- Ganache (Local Ethereum Blockchain)
- MetaMask

Fitur
- Smart contract dasar untuk percobaan transaksi
- Deployment ke jaringan lokal menggunakan Hardhat
- Interaksi dengan wallet melalui MetaMask



```
jalankan ganache lalu buka metamask
METAMASK, add account, klik privatekey
copy adrress dari ganache, masukkan di metamask tadi
sesuaikan privatekey dan provider url yang berada di .env
jalankan bash 
npm install
npx hardhat run ./scripts/deploy.js --network localganache

Sebagian kode dalam proyek ini diadaptasi untuk kepentingan pembelajaran dari karya asli milik:

Abdul Hakim Altunkaya
Repository: SOLIDITY-web3-youtube
(Folder: 12_hardhat_ganache)

Segala hak cipta pada bagian kode yang diadaptasi tetap menjadi milik pemilik aslinya Semua hak cipta bagian kode yang diadaptasi tetap milik pemilik aslinya.
Proyek ini tidak untuk tujuan komersial.