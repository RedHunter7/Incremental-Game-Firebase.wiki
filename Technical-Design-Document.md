# Technical Design Document - Incremental Game
## Content Version History
| Time          | Ver           | Author   | Changes           |
| ------------- | ------------- | -------- | ----------------- |
| 5-10-2021     | 0.0           | Adli     | Initial Document  |

## Table of Content 
* Template Version history
* Content version history
* Table of Content
1. Introduction
2. Technical Overview<br>
2.1. Target System Requirements<br>
2.2. Tools Used<br>
2.3. Engines & Middleware<br>
2.4. File Format<br>
2.5. Technical Code<br>
3. Technical Feature<br>
3.1. Feature A<br>
3.2. Feature B<br>
4. Technical Design<br>
4.1. System Architecture<br>
4.2. Class Diagram<br>
4.3. Database Diagram<br>
5. Administrative Data<br>
5.1. Server<br>
5.2. Database<br>
5.3. Other<br>
6. Reusable Codes<br>
6.1. FB Module<br>
6.2. Blablabla Module<br>
7. Other Notes

## 1. Introduction
Incremental Game merupakan sebuah Game Casual dimana player diharuskan untuk meng-klik gambar koin secara terus-menerus untuk mendapatkan gold sebanyak-banyaknya. Game ini menggunakan gold untuk membeli beberapa item yang bisa digunakan untuk mempermudah pemain dalam mengumpulkan koin.

### 1.1 Purpose and Objective
Game ini ditargetkan untuk pemain Casual yang hanya punya waktu sedikit untuk bermain game dan dimainkan di sela-sela waktu aktifitas para pemain.<br>
Target utama dari game ini mengumpulkan koin sebanyak-banyaknya.
### 1.2 Project Scope
Game ini mengimplementasikan fitur-fitur berikut.
* Fitur klik koin untuk mendapatkan gold.
* Cloud Save dimana pencapaian pemain tidak akan hilang ketika berpindah device.
* in-game currency yang bisa digunakan untuk membeli item.
* in-game item untuk mempermudah pemain dalam mengumpulkan koin

## 2. Technical Overview

### 2.1 Target System Requirements
* Platform/OS: Android 4.4 API level 19 
* RAM: 512MB

### 2.2 Tools Used
| Users         | Tool          | Use           |
| ------------- | ------------- | ------------- |
| Prog          | Unity         | 2020.2.14f1   |
| Prog          | Firebase      | 8.3           |

### 2.3 Engines & Middleware
Game ini dibuat dengan Unity Engine 2D sebagai core game-nya dan Firebase sebagai cloud save dan analytic.

### 2.4 File Format
| x             | y             | z                        |
| ------------- | ------------- | ------------------------ |
| Assets        | .png          | Image Used in game       |
| Code Scripts  | .cs           | Game Script              |

### 2.5 Technical Code
* 2.5.1 Technical Specification <br>
 Platform             : Android Mobile
 Programming Language : C#

## 3. Technical Feature
### 3.1 Klik Gambar koin untuk mendapatkan Gold 
* 3.1.1 UI Tap Area Panel
Agar Gold bisa bertambah ketika Gmbar koin ditekan maka perlu membuat GameObject Tap Area yang berfungsi sebagai area user interface yang akan diklik oleh para pemain. Pada GameObject tap Area dimasukkan Script yang bernama TapArea.cs. Skrip TapArea berisi kode handler ketika suatu objek di klik oleh pemain. 
* 3.1.1 Selected Implementation
Dengan membuat GameObject TapArea sebagai area user interface, kita bisa mengubah lebar dan panjang area UI yang akan di klik oleh user nanti

### 3.2 Cloud Save
* 3.2.1 Firebase
Untuk menyimpan pencapaian pemain ketika bermain game, maka dibutuhkan layanan firebase yang bisa menyimpan data-data pencapaian user dan user tidak akan takut untuk kehilangan pencapaian game apabila berpindah device.
* 3.2.1 Selected Implementation
Layanan Firebase digunakan karena firebase telah di support oleh unity sebagai layanan untuk menyimpan data.
 
## 4. Technical Design
### 4.1 Class Diagram
![Class Diagram](https://raw.githubusercontent.com/RedHunter7/Incremental-Game-Firebase/main/Image/Class%20Diagram_Incremental%20Game.png)
### 4.2 Activity Diagram
![Activity Diagram](https://raw.githubusercontent.com/RedHunter7/Incremental-Game-Firebase/main/Image/Flow%20Chart_Incremental%20Game.png)

## 5. Administrative Data
### 5.1 Cloud Storage
| Item                 | Value                                        | Note          |
| -------------------- | -------------------------------------------- | ------------- |
| Host IP              |                                              |               |
| Domain Name          | gs://incremental-game-39743.appspot.com      |               |
| Google store account | adlirafif42121@gmail.com                     |               |

## 6. Reusable Codes
### 6.1 UserDataManager.Save(bool uploadToCloud = false)
* 6.1.1 Description<br>
Modul ini digunakan untuk menyimpan pencapaian pemain ke local & cloud storage. Di dalam modul ini dikasih pilihan apakah mau menyimpan pencapaian pemain di cloud atau tidak tergantung dari nilai parameter itu sendiri.

* 6.1.2 How to Use<br>
Bila ingin menyimpan suatu pencapaian pemain ke cloud atau local storage, maka kita tinggal memanggil modul tersebut. Apabila kita ingin menyimpannya ke cloud storage maka tinggal kasih nilai `true` pada parameter dalam modul. 

### 6.2 UserDataManager.Progress.Gold
* 6.2.1 Description<br>
Modul ini digunakan untuk menyimpan nilai gold pada game ini. Nilai dari modul ini bisa bertambah apabila pemain terus meng-klik koin atau berkurang apabila nilai dari modul ini digunakan untuk membeli/upgrade item.

* 6.2.2 How to Use<br>
Modul ini digunakan ketika kita ingin menambah atau mengurangi gold pada Game. Modul ini juga bisa digunakan sebagai perbandingan harga item. Sebagai contoh : apabila nilai dari modul ini kurang dari harga item, maka kita belum bisa membeli item tersebut.

### 6.3 GameManager.AddGold(double value)
* 6.3.1 Description<br>
Modul ini digunakan untuk menambah nilai Gold pada game. Apabila modul ini dipanggil maka otomatis nilai dari modul `UserDataManager.Progress.Gold` juga bertambah sesuai dengan nilai paramater `value` dan langsung menyimpan pencapaian pemain dengan memanggil modul `UserDataManager.Save(bool uploadToCloud = false)`.

* 6.3.2 How to Use<br>
Modul ini digunakan ketika kita ingin menambah/Mengurangi gold pada Game. Contoh penggunaannya pada skrip TapArea.CS ketika setelah meng-upgrade item, maka dipanggil modul `GameManager.Instance.AddGold (-upgradeCost)` yang mengurangi nilai Gold pada game.