### PDF Version
<a href='https://firebasestorage.googleapis.com/v0/b/dilo---incremental-game-51bff.appspot.com/o/Gambar%20TDD%2FFile%20PDF%2FTechnical%20Design%20Document.pdf?alt=media&token=6d045c0f-8bc7-4b09-8294-3f195c71ce07'> Link Untuk mengakses PDF </a>





# **Technical Design Document**

![](RackMultipart20211006-4-1ammyj8_html_16f89748a8082b37.png)

# **[INCREMENTAL FIREBASE]**

Created by : Ahmad Reza M.Z

**Content version history**

| **Time** | **Ver** | **Author** | **Changes/improvement** |
| --- | --- | --- | --- |
| **05 Oktober 2021** | V.0.01 | Reza M.Z | Buat Game |
| **06 Oktober 2021** | V.0.02 | Reza M.Z | Mengimplementasikan ke Dalam Firebase |
|
 |
 |
 |
 |

**Table of Content**

[Template Version history](about:blank)[1](about:blank)

[Content version history](about:blank)[2](about:blank)

[Table of Content](about:blank)[3](about:blank)

[1Introduction](about:blank)[4](about:blank)

[2Technical Overview](about:blank)[4](about:blank)

[2.1Target System Requirements](about:blank)[4](about:blank)

[2.2Tools Used](about:blank)[4](about:blank)

[2.3Engines &amp; Middleware](about:blank)[5](about:blank)

[2.4File Format](about:blank)[5](about:blank)

[2.5Technical Code](about:blank)[5](about:blank)

[3Technical Feature](about:blank)[5](about:blank)

[3.1Feature A](about:blank)[5](about:blank)

[3.2Feature B](about:blank)[6](about:blank)

[4Technical Design](about:blank)[6](about:blank)

[4.1System Architecture](about:blank)[6](about:blank)

[4.2Class Diagram](about:blank)[7](about:blank)

[4.3Database Diagram](about:blank)[8](about:blank)

[5Administrative Data](about:blank)[8](about:blank)

[5.1Server](about:blank)[8](about:blank)

[5.2Database](about:blank)[8](about:blank)

[5.3Other](about:blank)[8](about:blank)

[6Reusable Codes](about:blank)[8](about:blank)

[6.1FB Module](about:blank)[8](about:blank)

[6.2Blablabla Module](about:blank)[9](about:blank)

[7Other Notes](about:blank)[9](about:blank)

￼

1. **Introduction**

Implementasi firebase merupakan game dimana player mendapatkan coin ketika mengklik objek coin tersebut. Game ini membutuhkan penyimpanan firebase di cloud sehingga dapat menyimpan coin player tersebut secara real time.

  1. _ **Purpose &amp; Objective** _

Incremental game ditargetkan untuk pemain casual dan juga ramah terhadap anak-anak sehingga dapat digunakan dalam semua umur. Target utama dalam game ini adalah untuk mendapatkan coin sebanyak mungkin.

  1. _ **Project Scope** _

Pada game ini akan diimplementasikan fitur-fitur berikut:

- Membuat auto collect system
- Menampilkan info coin/gold
- Upgrade level
- Unlock resources
- Achievement

1. **Technical Overview**
  1. _ **Target System Requirements** _

**Platform/OS** : Android 4.1 API level 16

**RAM** :100MB

  1. _ **Tools Used** _

| **Users** | **Tool** | **Use** |
| --- | --- | --- |
| **Ahmad Reza M.Z** | Unity | **Ver 2018.3.3f1** |
|
 |
 |
 |

  2. _ **Engines &amp; Middleware** _

Game ini dibuat menggunakan Unity2D game engine. Fitur-fitur seperti unlock resources, upgrade level, achievement menggunakan fitur game generator yang berisi script C# dengan pengaturan modifikasi UI

  1. _ **File Format** _

| **File** | **Extenssion** | **Descriptisdon** |
| --- | --- | --- |
| **Assets** | .png | Gambar yang di gunakan dalam game |
| **Code Script** | .cs | Script pada game |

  1. _ **Technical Code** _
    1. **Technical specification**

| **Type** | **Description** |
| --- | --- |
| **PLATFORM :** | Android Mobile |
| **Programming Language :** | C# |

1. **Technical Feature**

_ **3.1 Membuat Auto Collect System** _

_Pada sesi ini membuat auto collect sytem dimana ketika player meng-klik coin maka coin akan otomatis_

_tercollect dan tersimpan kemudian ditampilkan ke interface._

_ **3.1.1 Persiapan** _

_Pertama menyiapkan toggle mode lain pada resource UI, kemudian menambahkan script untuk mengubah_

_tampilan resource UI._

_ **3.1.2 Menampilkan Info Gold** _

_Membuat game object baru yang nantinya akan menampilkan gold info kemudian memodifikasi_

_script pada game manager_

_ **3.1.3 Selected Implementation** _

_Implementasi yang digunakan adalah membuat UI terlebih dahulu dan membuat script_

_gamemanager.cs yang berisi tentang modifikasi script untuk menyimpan dan menampilkan fitur_

_auto collect system._

_Solusi yang dipilih dan alasannya_

_ **3.2 Incremental Tap** _

_Penjelasan fitur dan problem yang dihadapi, dan solusinya_

_Pada fitur ini memuat tentang cara agar object coin dapat di tap dan coin akan bertambah._

_ **3.2.1 Menambahkan fungsi tap collect** _

_Membuat game object baru yang menampilkan tap text ketika di klik, kemudian menambahkan_

_script bernama TapText.cs lalu dimasukkan ke dalam game object Tap Text._

_ **3.2.2 Selected Implementation** _

_Memasukkan script TapText.cs dalam game object Tap Text dan memodifikasi script_

_GameManager agar dapat meng-generate coin ketika di tap oleh player._

_ **3.3 Upgrade Level** _

_Fitur ketika player dapat upgrade level ketika memperoleh coin yang sudah ditentukan._

_ **3.3.1 Button Resource UI** _

_Memodifikasi kode pada ResourceController untuk menambahkan button dan listener pada UI_

_sehingga dapat di klik._

_ **3.3.2 Menambahkan perbedaan warna upgrade** _

_Menambahkan kode pada script GameManager untuk menambahkan perubahan sprite pada_

_resource. Kemudian memasukkan seluruh script pada array ResourcesSprites._

_ **3.3.3 Selected Implementation** _

_Pada modifikasi script ResourceController dan GameManager kali ini akan mebambahkan button_

_dan listener pada UI sehingga dapat di klik dan juga menambahkan perubahan sprite pada_

_resource._

_ **3.4 Unlock Resources** _

_Fitur ketika player dapat meng-unlock resources yang tersedia menggunakan coin yang_

_diperoleh._

_ **3.4.1 Menambahkan Resource baru** _

_Memodifikasi kode pada ResourceController untuk menambahkan system unlock ketika resource_

_UI di klik pada waktu resource belum di unlock._

_ **3.4.2 Memodifikasi Script GameManager.cs** _

_Menambahkan kode pada script GameManager untuk memunculkan hanya satu buah resource_

_yang dapat di unlock selanjutnya saja, bukan menampilkan semuanya._

_ **3.4.3 Selected Implementation** _

_Pada modifikasi script ResourceController dan GameManager kali ini akan mebambahkan_

_system unlock ketika resource UI di klik pada waktu resource belum di unlock dan meunculkan_

_haya satu buah resource yang dapat di unlock._

_ **3.5 Achievement** _

_Fitur ketika player dapat melihat pop up achievement ketika meng-unlock achievement_

_ **3.5.1 Mempersiapkan UI Achievement** _

_Membuat game object baru dengan mengatur Rect-Transform agar peletakan pop up sesuai_

_dengan yang diinginkan._

_ **3.5.2 Membuat Script AchievementController.cs** _

_Membuat script ini dibuat sebagai singleton, agar memudahkan pemanggilan event achievement yang_

_terlalu beragam. Script ini juga sekaligus memunculkan pop up achievement ketika achievement berhasil_

_dicapai. Kemudian memasukkan script ini pada game object Achievement Controller._

_ **3.5.3 Selected Implementation** _

_Solusi yang digunakan adalah membuat UI Achievement dengan menggunakan Rect-Transform_

_bottom-center dengan POS Y = 25 dan paragraph middle. Kemudian memasukkan script_

_AchievementController.cs ke game object Achievement Controller._

1. **Technical Design**
  1. _ **Class Diagram** _

![](https://firebasestorage.googleapis.com/v0/b/dilo---incremental-game-51bff.appspot.com/o/Gambar%20TDD%2FClass%20Diagram.jpg?alt=media&token=62bb87f0-c5f3-46d3-838d-bb44ee9193cc)

  1. _ **Activity Diagram** _

![](https://firebasestorage.googleapis.com/v0/b/dilo---incremental-game-51bff.appspot.com/o/Gambar%20TDD%2FActivity%20Diagram.jpg?alt=media&token=a61550b1-ffab-4414-b6b3-3ff296134806)

1. **Administrative Data**
  1. _ **Server** _

| Item | Value | Note |
| --- | --- | --- |
| Host IP |
 |
 |
| Domain name |
 |
 |
| Username |
 |
 |
| Password |
 |
 |

  2. _ **Database** _

| Item | Value | Note |
| --- | --- | --- |
| Host IP |
 |
 |
| Domain name |
 |
 |
| Server username |
 |
 |
| Sserver password |
 |
 |
| DB username |
 |
 |
| DB password |
 |
 |

  3. _ **Other** _

| Item | Value | Note |
| --- | --- | --- |
| Google store account |
 |
 |
| Apple developer id |
 |
 |
| Username |
 |
 |
| Password |
 |
 |

1. **Reusable Codes**

**GameManager.cs:** digunakan untuk mengatur UI, generate auto collect system, generate incremental tap, generate upgrade level, unlock resources

**ResourceController.cs:** digunakan untuk generate resource button, incremental tap, upgrade level, unlock resources dan menampilkan achievement pop up.

**TapText.cs:** digunakan untuk menampilkan text ketika sprite coin diklik

**AchievementController.cs:** digunakan untuk mengontrol achievement dan menampilkan pop up achievement

  1. _ **Modul Incremental Game** _
    1. **Description**

Modul ini berisi tentang tutorial bagaimana cara membuat incremental game. Berisi tentang step by step pembuatan incremental game.

Modul ini terdapat script GameManager.cs, ResourceController.cs, TapText.cs, dan AchievementController.cs

    1. **How to Use**

Cara menggunakan modul ini yaitu mengikuti tutorial step-step yang tedapat di dalam modul.

1. **Other Notes**

Untuk Incremental Game versi 0.02 sudah dimasukkan ke dalam firebase sehingga data player dapat disimpan secara real time.
