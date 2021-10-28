![Shape1](RackMultipart20211028-4-1l6dj41_html_8d47b9e4400b7763.gif)

# **Technical Design Document**

# **[Incremental Game]**

# Content Version History

| **Time** | **Ver** | **Author** | **Changes** |
| --- | --- | --- | --- |
| 10-04-2021 | 0.0 | Daniel | Initial Document |
|
 |
 |
 |
 |

# Table of Contents

[Content Version History 2](#_Toc84358201)

[1. Introduction 4](#_Toc84358202)

[1.1Purpose &amp; Objective 4](#_Toc84358203)

[1.2Project Scope 4](#_Toc84358204)

[2. Technical Overview 5](#_Toc84358205)

[2.1 Target System Requirements 5](#_Toc84358206)

[2.2 Tools Used 5](#_Toc84358207)

[2.3 Engine &amp; Middleware 5](#_Toc84358208)

[2.4 File Format 5](#_Toc84358209)

[2.5 Technical Code 5](#_Toc84358210)

[_2.5.1_ _Technical specification_ 5](#_Toc84358211)

[3. Technical Feature 6](#_Toc84358212)

[3.1 Save &amp; Load dari Cloud 6](#_Toc84358213)

[_3.1.1_ _Implementation 1 – Firebase_ 6](#_Toc84358214)

[_3.1.2_ _Selected Implementation_ 6](#_Toc84358215)

[4. Technical Design 6](#_Toc84358216)

[4.1 Class Diagram 6](#_Toc84358217)

[4.2 Activity Diagram 7](#_Toc84358218)

[5. Administrative Data 7](#_Toc84358219)

[4.1 Server 7](#_Toc84358220)

[4.2 Database 8](#_Toc84358221)

[4.3 Other 8](#_Toc84358222)

[6. Other Notes 8](#_Toc84358223)

1.
# Introduction

Incremental Game merupakan sebuah casual game di mana pemainhanya perlu melakukan klik pada layar dan mengumpulkan koin sebanyak-banyaknya dan meningkatkan _resources_ untuk menambah jumlah koin yang didapat pemain dalam satu kali klik.

      1.
## Purpose &amp; Objective


Incremental Game ditargetkan untuk pemain casual dan dapat dimainkan pada sela-sela waktu aktivitas pemain. Target utama dalam game ini adalah untuk mengumpulkan koin sebanyak-banyaknya.
 Pemain hanya perlu _idle_ atau melakukan tap pada layar dan membuka atau meningkatkan sumber daya dengan koin untuk mendapatkan koin yang lebih banyak saat melakukan tap.

      1.
## Project Scope

Pada Game ini akan diimplementasikan fitur-fitur berikut:

- Area untuk melakukan tap.
- _Unlock_ atau _Level Up_ sumber daya.
- Melakukan _save_ dan _load_ secara lokal dan _cloud_.
- Merekam _action_ yang dilakukan player.

1.
# Technical Overview

  1.
# Target System Requirements

**Platform/OS** :Android 4.1 API level 16
**RAM** :512MB

  1.
## Tools Used

| **Users** | **Tool** | **Use** |
| --- | --- | --- |
| **Prog** | Java SDK | **jdk\_v11.0.10 and jre v11.0.10** |
| **Prog** | Unity | **Ver 2018.3.3f1** |

  1.
## Engine &amp; Middleware

Game akan dibuat menggunakan Unity2D game engine.

  1.
## File Format

|
 |
 |
 |
| --- | --- | --- |
| **Assets** | .png | Gambar yang dipakai di game |
| **Code script** | .cs | Game Script |

  1.
## Technical Code

    1.
### _Technical specification_

|
 |
 |
| --- | --- |
| **Platform:** | Android Mobile |
| **Programming language:** | C# |

1.
# Technical Feature

  1.
## Save &amp; Load dari Cloud

Hal yang terdapat pada game seperti koin, level sumber daya dapat disimpan dan di_load_ sehingga permainan tidak diulang dari awal.

    1.
### _Implementation 1 – Firebase_

Mengintegrasikan game dengan _firebase_ yang dimana _firebase_ merupakan tempat penyimpanan _cloud_ yang biasa dipakai untuk aplikasi _android_.

    1.
### _Selected Implementation_

Mengintegrasikan game dengan _firebase_ serta menambahkan dan mengubah script agar dapat menyimpan informasi mengenai koin dan level sumber daya ke _firebase_. Dengan firebase, kita juga dapat melakukan implementasi untuk _track action_ yang dilakukan pemain dan dapat digunakan secara gratis.

1.
# Technical Design

  1.
## Class Diagram

_Diagram class yang digunakan dalam game adalah sebagai berikut._

![](RackMultipart20211028-4-1l6dj41_html_f73f1fca25b5d819.png)

  1.
## Activity Diagram

_Diagram aktivitas untuk menggambarkan alur permainan Incremental Game adalah sebagai berikut._

![](RackMultipart20211028-4-1l6dj41_html_1f3e72fa70aea294.png)

1.
# Administrative Data

  1.
## Server

| Item | Value | Note |
| --- | --- | --- |
| Host IP |
 |
 |
| Domain Name |
 |
 |
| Username |
 |
 |
| Password |
 |
 |

  1.
## Database

| Item | Value | Note |
| --- | --- | --- |
| Host IP |
 |
 |
| Server Username |
 |
 |
| Server Password |
 |
 |
| DB Username |
 |
 |
| DB Password |
 |
 |

  1.
## Other

| Item | Value | Note |
| --- | --- | --- |
| Cloud Save | Firebase |
 |
| Project Number | 661678092193 |
 |
| API Key | AIzaSyBsTuwEAEdaI\_zJt95b1xF8q-E\_rKQBMwQ |
 |
| Email | ppprocash@gmail.com |
 |

1.
# Other Notes

Hanya email-email orang yang berwenang yang akan diberikan akses untuk menjadi editor pada firebase project. Selain itu, pada firebase dapat dilihat mengenai _action-action_ yang dilakukan player serta berapa lama mereka bermain dan tempat mereka berasal.