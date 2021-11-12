### Technical Design Document
***
## Incremental Game

### Content version history

06-11-2021 ver0.1 [Initial Document]

06-11-2021 ver0.2 [Added local save data]

07-11-2021 ver0.3 [Firebase integrate]

08-11-2021 ver0.4 [Added save/load cloud data]

09-11-2021 ver0.5 [Bug fixes]

### 1 Introduction

Incremental Game adalah game yang bersifat tap to earn yaitu semakin banyak melakukan tap semakin baik pencapaian dalam game ini. Beberapa incremental game mulai mengembangkan fitur yang unik seperti menambahkan gacha, quest, events, dsb. Yang pada dasarnya game incremental memiliki tujuan agar player meraih currency dalam game sebanyak banyak dan menggunakan currency itu untuk meningkatkan pendapatan lebih lanjut.

## 1.1 Purpose & Objective

Incremental game di tujukan kepada pemain idle yang memiliki waktu sedikit sehingga game dibiarkan berjalan dengan sendirinya dengan fitur yang disediakan pada incremental game yaitu fitur automation yang artinya game dapat menghasilkan tanpa ada usaha dari pemain. Agar game tidak membosankan, dibuatlah fitur quest, gacha, upgrade, dan event.

## 1.2 Project Scope

- save/load local data

- save/load cloud data

- collect gold

- unlock resource (membuka resource untuk memperoleh gold lebih banyak)

- upgrade resource (menaikan income gold baik tap/auto)

- achievement (player mendapat achievement saat meng-unlock resource baru)

### 2 Technical Overview

## 2.1 Target System Requirements

**Platform/OS**: Android 4.1 API level 16

**RAM**: 100MB

## 2.2 Tools Used

Android Studio | Ver 3.5

Unity | Ver 2018.3.3f1

## 2.3 Engines & Middleware

Game ini akan dibuat menggunakan Unity Engine 2D, dan menggunakan plugin seperti SDK, JDK, dan NDK untuk build menjadi apk/aab nantinya menggunakan tools Android Studio untuk menginstal plugin.

## 2.4 File Format

.png : Image used in game

.cs : Game Script

.unitypackage : To integrate firebase in unity

.json : for serialize/deserialize object into playerprefs

## 2.5 Technical Code

# 2.5.1 Technical Specification

**Platform**: Android Mobile

**Programming Language** : C#

### 3 Technical Feature

## 3.1 Collect Gold

Melakukan tap untuk memperoleh gold dengan disediakan tap area, jika player mengklik di area collect maka player akan memperoleh gold sesuai dengan level resource

# 3.1.1 Solution 1 Canvas, Image dan Button

Untuk tap area membutuhkan image untuk panel area tap dan button agar image bisa berinteraksi saat di tekan pada area tersebut, sementara canvas merupakan syarat agar image dan button dapat dijalankan

# 3.1.2 Selected Implementation Canvas, Image dan Button

Menggunakan canvas, image, dan button. Karena lebih mudah untuk implementasi dan tidak mempengaruhi performa game.

## 3.2 Resources

Terdapat banyak resource dan tiap resource meningkatkan pendapatan gold baik secara manual atau auto click, resource dapat di unlock dan diupgrade sesuai dengan gold yang dimiliki player. Resource memiliki scroll bar secara vertical untuk mempermudah pemain melihat kumpulan resource nantinya.

# 3.2.1 Solution 1 Scroll View

Menggunakan Scroll View agar player dapat melihat resource dengan melakukan slide pada layar smartphone secara vertical.

# 3.2.2 Solution 2 Button

Menggunakan button untuk resource seperti menyediakan button previous untuk melihat resource sebelumnya atau button next untuk melihat resource selanjutnya

# 3.2.3 Selected Implementation Scroll View

Scroll View lebih mudah dan lebih modern karena dapat mengubah view sesuai dengan kecepatan slide player tanpa perlu mengeluarkan usaha banyak dibandingan menekan button secara cepat

## 3.3 Cloud Save/Load

Cloud Saving sangat mempermudah player untuk menyimpan data kedalam cloud, player  tidak perlu khawatir apabila telah menguninstall game karena progress sudah disimpan kedalam cloud dan dapat di muat ulang saat player menginstal game kembali nantinya dengan melakukan load from cloud.

# 3.3.1 Solution 1 Firebase

Menggunakan firebase dapat mempermudah developer dalam mengamati apa saja yang terjadi saat player memainkan game ini, fitur lainnya adalah dapat mengupload atau mendownload file dari server seperti image dan sebagainya untuk optimisasi. Diperlukan plugin untuk firebase storage dan analytics serta implementasi beberapa kode untuk firebase.

# 3.3.2 Solution 2 Google Play Service

Google player service menyediakan fitur save to cloud yang dapat mempermudah developer untuk memproses load/save dengan melakukan instalasi plugin dan implementasi kode untuk mengatur jadwal save/load to cloud di game.

# 3.3.3 Selected Implementation Firebase

Firebase memiliki kapasitas storage yang lebih besar dan dapat menganalisa data dari player sementara google play service hanya me-limit save data string sebesar 200 character dan kecepatan save load yang cukup lamban(dikarenakan seharusnya digunakan untuk menyimpan id player saja).

### 4 Technical Design

## 4.1 Class Diagram

![Class Diagram](https://cdn.discordapp.com/attachments/904877054502244385/908600394282860564/IncrementalGameClassDiagram.jpg)

## 4.2 Activity Diagram

![Activity Diagram](https://cdn.discordapp.com/attachments/904877054502244385/908600385541918720/IncrementalGameActivityDiagram.png)

### 5 Administrative Data

## 5.1 Server

Host IP : 

Domain Name :

Username : 

Password : 

## 5.2 Database

Host IP : 

Domain Name : 

Server Username : 

Server Password : 

DB username : 

DB password : 

## 5.3 Other

Google store account : 

Apple Developer id : 

Username : 

Password : 

### 6 Reusable Codes

## 6.1 Modul Achievement

# 6.1.1 Description

Modul ini digunakan untuk mengatur achievement mulai dari nama, tipe, value, dan juga dapat mengatur kapan achievement A dimunculkan dan achievement B dimunculkan diwaktu bersamaan maupun tidak bersamaan
 
Modul ini terdiri dari class bernama  AchievementController dan AchievementData

# 6.1.2 How to use

Cara menggunakan modul ini ialah dengan class AchievementController yaitu mengatur data data yang ada pada class AchievementData dan AchievementController dapat dipanggil pada class lain untuk penjadwalan munculnya achievement. Developer sewaktu waktu dapat mengubah data achievement pada inspector dalam Unity dengan mengklik objek yang memiliki script AchievementController dan mengubah isi data achievement sesuai dengan game yang ingin di garap. 

## 6.2 Module analytics

# 6.2.1 Description

Modul ini digunakan untuk menyediakan function analytics dimana developer nantinya dapat mengamati user behavior saat game sudah rilis dan mengetahui apa saja yang player lebih sering lakukan saat bermain game.

# 6.2.2 How to use

Cara menggunakan modul ini cukup mudah, karena semua method dan function untuk menjalankan analytics sudah ada dan hanya perlu memanggil method public tersebut dalam class lain dengan mengisi parameter yang ada pada method tersebut. Hal lain yang diperlu diperhatikan cukup menginstal plugin firebase analytics sebagai syarat untuk menggunakan modul ini.

### 7 Other Notes

