# **Technical Design Document**

***
# Incremental Game

### Content Version History

----

| Time  | Ver | Author | Changes |
| ------------- | ------------- | ------------- | ------------- |
| 14-10-2021 | 0.0 | Ficky | Initial Document |
| 15-10-2021 | 0.1 | Ficky | Push |

## **1. Introduction**
_Incremental Game_ merupakan sebuah game yang bertujuan untuk menghasilkan poin/uang yang banyak dengan cara mengklik objek pada game tersebut untuk membuka _resource_. _Incremental Gam_e disebut juga game _clicker_, dan juga menggunakan fitur _auto collect system_ yang mana ketika _player_ merasa lelah atau jenuh maka fitur ini akan bekerja secara otomatis untuk mengumpulkan poin/uang dalam game tersebut. 

### **1.1. Purpose & Objective**
Incremental Game ditujukan untuk player yang menginginkan sebuah game yang tidak ribet dimainkan saat jenuh ataupun disaat mengisi waktu senggang.

### **1.2. Project Scope**
Pada game ini saya mengimplementasikan fitur-fitur sebagai berikut: 
* Tap to collect resource 
* Auto Collect Gold 
* Unlock Resource 
* Membuat penyimpanan cloud dan local

## **2. Technical Overview**

### **2.1. Target System Requirements**
* Platform/OS: Android 4.1 API level 16
* RAM : 512

### **2.2. Tools Used**

----

| User  | Tools | Use |
| ------------- | ------------- | ------------- |
| Program | Unity | Unity 2018.3.3f |
| Service | Firebase | 8.3.0 |

### **2.3. Engines & Middleware**
_Incremental Game_ ini dibuat menggunakan Unity Engine 2D dan menggunakan firebase sebagai basis datanya.

### **2.4. File Format**

----

| File type  | Extension | Description |
| ------------- | ------------- | ------------- |
| Assets | .png | Gambar yang digunakan dalam pembuatan game |
| Scripts | .cs | Skrip koding yang digunakan dalam pembuatan game |

### **2.5. Technical Code**

----

| Type | Description |
| ------------- | ------------- |
| Platform | Android Mobile |
| Programming language | C# |

#### 2.5.1. Technical specification

## **3. Technical Feature**

### **3.1. Unlock Resource**
_Unlock Resource_ dapat dilakukan ketika koin sudah mencukupi untuk membuka resource berikutnya.

### **3.2. Tap to Collect Gold**
_Player_ melakukan _tap_ pada ikon koin pada layar untuk mendapatkan _gold_.  Banyaknya _gold_ yang didapat setiap tap adalah total _output gold_ setiap _resource_ yang sudah terbuka.

### **3.3. Auto Collect Gold**
_Player_ akan mendapatkan _gold_ secara otomatis tanpa perlu tap koin setiap detik. Jumlah _gold_ yang didapatkan per detik adalah 10% dari _output gold_ normal (dengan tap koin).

### **3.4. Save Data Local**
Load data dari storage local.

### 3.5. **Save Data Cloud**
Load data dari storage cloud.

## **4. Technical Design**

### **4.1. Class Diagram**
Diagram _class_ untuk menggambarkan fitur yang ada dalam game.

### **4.2. Activity Diagram**
Diagram aktivitas untuk menggambarkan alur permainan dalam _Incremental Game_.

![Activity DIagram](https://github.com/fickygapratama14/tgsCh8_Firebase/blob/main/2.png)

## **5. Administrative Data**

### **5.1. Firebase**

## **6. Other Notes**
Modul ini digunakan untuk mengimplementasikan Incremental Game Tugas Chapter 9 Studi independent - Agate.




