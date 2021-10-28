
# **Technical Design Document**
Created by : Ahmad Reza M.Z

# **[Incremental Game]**

# Content Version History

| **Time** | **Ver** | **Author** | **Changes** |
| --- | --- | --- | --- |
|  **05 Oktober 2021** | V.0.01 | Reza M.Z | Buat Game |
| **06 Oktober 2021** | V.0.02 | Reza M.Z | Mengimplementasikan ke Dalam Firebase |


# Table of Contents

## [1. Introduction 4](#_Toc84358202)

### [1.1Purpose &amp; Objective 4](#_Toc84358203)

### [1.2Project Scope 4](#_Toc84358204)

## [2. Technical Overview 5](#_Toc84358205)

### [2.1 Target System Requirements 5](#_Toc84358206)

### [2.2 Tools Used 5](#_Toc84358207)

### [2.3 Engine &amp; Middleware 5](#_Toc84358208)

### [2.4 File Format 5](#_Toc84358209)

### [2.5 Technical Code 5](#_Toc84358210)

### [_2.5.1_ _Technical specification_ 5](#_Toc84358211)

## [3. Technical Feature 6](#_Toc84358212)

### [3.1 Save &amp; Load dari Cloud 6](#_Toc84358213)

### [_3.1.1_ _Implementation 1 – Firebase_ 6](#_Toc84358214)

### [_3.1.2_ _Selected Implementation_ 6](#_Toc84358215)

## [4. Technical Design 6](#_Toc84358216)

### [4.1 Class Diagram 6](#_Toc84358217)

### [4.2 Activity Diagram 7](#_Toc84358218)

## [5. Administrative Data 7](#_Toc84358219)

### [5.1 Other 8](#_Toc84358222)

## [6. Other Notes 8](#_Toc84358223)

# 1. Introduction

Incremental Game merupakan sebuah casual game di mana pemainhanya perlu melakukan klik pada layar dan mengumpulkan koin sebanyak-banyaknya dan meningkatkan _resources_ untuk menambah jumlah koin yang didapat pemain dalam satu kali klik.

      
## 1.1 Purpose &amp; Objective


Incremental Game ditargetkan untuk pemain casual dan dapat dimainkan pada sela-sela waktu aktivitas pemain. Target utama dalam game ini adalah untuk mengumpulkan koin sebanyak-banyaknya.
 Pemain hanya perlu _idle_ atau melakukan tap pada layar dan membuka atau meningkatkan sumber daya dengan koin untuk mendapatkan koin yang lebih banyak saat melakukan tap.

      
## 1.2 Project Scope

Pada Game ini akan diimplementasikan fitur-fitur berikut:

- Area untuk melakukan tap.
- _Unlock_ atau _Level Up_ sumber daya.
- Melakukan _save_ dan _load_ secara lokal dan _cloud_.
- Merekam _action_ yang dilakukan player.


# 2. Technical Overview

  
##  2.1 Target System Requirements

**Platform/OS** :Android 4.1 API level 16
**RAM** :512MB

  
## 2.2 Tools Used

| **Users** | **Tool** | **Use** |
| --- | --- | --- |
| **Ahmad Reza M.Z** | Unity | **Ver 2018.3.3f1** |
| **Ahmad Reza M.Z** | Android SDK + OpenJDK | **1.8.0_152** |
| **Ahmad Reza M.Z** | Android NDK | **Android NDK r16b** |
| **Service** | Firebase | **8.3.0** |
  
## 2.3 Engine &amp; Middleware

Game akan dibuat menggunakan Unity2D game engine.

  
## 2.4 File Format

|
 |
 |
 |
| --- | --- | --- |
| **Assets** | .png | Gambar yang di gunakan dalam game |
| **Code Script** | .cs | Script pada game |


## 2.5 Technical Code

    
### 2.5.1 _Technical specification_

|
 |
 |
| --- | --- |
| **Platform:** | Android Mobile |
| **Programming language:** | C# |


# 3.Technical Feature

  
## 3.1 Save &amp; Load dari Cloud

Hal yang terdapat pada game seperti koin, level sumber daya dapat disimpan dan di_load_ sehingga permainan tidak diulang dari awal.

   
###  3.1.1 _Implementation 1 – Firebase_

Mengintegrasikan game dengan _firebase_ yang dimana _firebase_ merupakan tempat penyimpanan _cloud_ yang biasa dipakai untuk aplikasi _android_.

    
### 3.1.2 _Selected Implementation_

Mengintegrasikan game dengan _firebase_ serta menambahkan dan mengubah script agar dapat menyimpan informasi mengenai koin dan level sumber daya ke _firebase_. Dengan firebase, kita juga dapat melakukan implementasi untuk _track action_ yang dilakukan pemain dan dapat digunakan secara gratis.


# 4.Technical Design

  
## 4.1 Class Diagram

_Diagram class yang digunakan dalam game adalah sebagai berikut._

![](https://firebasestorage.googleapis.com/v0/b/dilo---incremental-game-51bff.appspot.com/o/Gambar%20TDD%2FClass%20Diagram.jpg?alt=media&token=62bb87f0-c5f3-46d3-838d-bb44ee9193cc)

 
## 4.2 Activity Diagram

_Diagram aktivitas untuk menggambarkan alur permainan Incremental Game adalah sebagai berikut._

![](https://firebasestorage.googleapis.com/v0/b/dilo---incremental-game-51bff.appspot.com/o/Gambar%20TDD%2FActivity%20Diagram.jpg?alt=media&token=a61550b1-ffab-4414-b6b3-3ff296134806)


# 5.Administrative Data

  
## 5.1 Other

| Item | Value | Note |
| --- | --- | --- |
| Google FireBase Account | ahmad.reza4816@gmail.com | Akun Gmail |
| UserName | rentarou | UserName FireBase |
| Password | 481690 | Password FireBase |



# 6. Other Notes

Hanya email-email orang yang berwenang yang akan diberikan akses untuk menjadi editor pada firebase project. Selain itu, pada firebase dapat dilihat mengenai action-action yang dilakukan player serta berapa lama mereka bermain dan tempat mereka berasal.