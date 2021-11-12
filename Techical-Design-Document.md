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