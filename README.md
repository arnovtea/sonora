
MANUAL BOOK
SANORA MARINE (ESP32)


BADAN RISET DAN INOVASI NASIONAL
2026




A.	INFORMASI APLIKASI
Hak cipta yang diusulkan berupa program komputer (firmware/source code) yang berjudul “SANORA MARINE (ESP32)”. Aplikasi/firmware ini digunakan untuk melakukan pemantauan kualitas perairan secara real-time pada sistem budidaya dan habitat laut berbasis mikrokontroler ESP32. Sistem mampu mengukur dan menampilkan berbagai parameter lingkungan perairan seperti suhu air, pH, dan salinitas air yang ditampilkan melalui layar OLED serta antarmuka Web Dashboard yang dapat diakses melalui WiFi Access Point mandiri menggunakan telepon pintar sehingga bisa diakses lewat ponsel pintar (Gambar 1). Firmware juga menyertakan mekanisme pembacaan sensor secara real-time, penyimpanan status sistem, serta visualisasi data dalam bentuk dashboard interaktif berbasis web dengan tampilan modern. Selain itu, sistem dilengkapi fitur kalibrasi sensor pH dan salinitas untuk meningkatkan akurasi hasil pengukuran sesuai kondisi lapangan. Aplikasi ini merupakan pengembangan team oleh  Effi Mujahidah Saniyyah, Novi Arisman dan Regina Purnama Sari (BRIN – Pusat Riset Budidaya Laut) untuk mendukung riset dan budidaya kelautan (mis. seaweed/anggur laut, tambak, dan lingkungan perairan). Target penggunaan adalah lingkungan lapangan dengan konektivitas terbatas karena perangkat dapat berfungsi tanpa internet (WiFi AP lokal).



	










Gambar 1 & 2. Tangkapan layar halaman web utama yang menampilkan suhu air, pH, dan salinitas air
B.	Keunggulan Aplikasi
Keunggulan SANORA MARINE terletak pada kemampuannya mengintegrasikan berbagai parameter kualitas perairan dalam satu sistem monitoring berbasis ESP32 yang murah, portabel, dan dapat beroperasi secara mandiri tanpa koneksi internet. perangkat membentuk Wi-Fi Access Point sendiri sehingga ponsel bisa langsung terhubung tanpa internet, dengan antarmuka web ringan yang menampilkan responsif dengan visualisasi data real-time berupa suhu air, pH, salinitas, serta informasi waktu pengukuran. Sistem menggunakan pembacaan sensor secara real-time yang ditampilkan baik pada layar OLED maupun dashboard web berbasis glassmorphism sehingga memudahkan interpretasi kondisi lingkungan perairan. Selain itu, sistem dirancang modular sehingga mudah dikembangkan dengan penambahan sensor maupun fitur baru sesuai kebutuhan penelitian dan budidaya.
C.	Kebaruan Aplikasi
Berbeda dari banyak sistem monitoring kualitas air berbasis ESP32 yang telah beredar yang umumnya hanya menampilkan data sensor secara terpisah atau memerlukan koneksi internet untuk mengakses data, SANORA MARINE mengintegrasikan pemantauan parameter utama kualitas perairan, yaitu suhu air, pH, dan salinitas ke dalam satu dashboard web interaktif yang dapat diakses secara langsung melalui Wi-Fi Access Point mandiri tanpa memerlukan server maupun koneksi internet eksternal.
Sistem ini tidak hanya menyajikan hasil pengukuran secara real-time pada layar OLED, tetapi juga menampilkan data yang sama melalui antarmuka web responsif yang dapat diakses menggunakan telepon pintar, tablet, maupun komputer. Integrasi tampilan lokal dan dashboard web dalam satu perangkat memberikan kemudahan bagi pengguna untuk melakukan pemantauan kondisi perairan secara langsung di lapangan. dalam satu perangkat memberikan kemudahan bagi pengguna untuk melakukan pemantauan kondisi perairan secara langsung di lapangan.
Kebaruan lainnya terletak pada penerapan prosedur kalibrasi sensor yang mendukung peningkatan akurasi pengukuran. Sensor pH dikalibrasi menggunakan larutan buffer standar pH 6,86 dan pH 4,01 untuk memperoleh parameter kalibrasi yang sesuai dengan karakteristik sensor yang digunakan. Sementara itu, sensor salinitas/TDS dikalibrasi menggunakan larutan standar 9,18 ppm sehingga hasil pengukuran yang ditampilkan lebih representatif terhadap kondisi perairan sebenarnya. Penerapan kalibrasi pada kedua sensor tersebut menjadi nilai tambah dibandingkan sistem monitoring sederhana yang umumnya hanya mengandalkan parameter bawaan sensor tanpa proses penyesuaian terhadap larutan standar. Penerapan konsep monitoring mandiri (stand-alone monitoring system) berbasis ESP32 yang dilengkapi dengan Pendekatan ini sangat sesuai untuk kegiatan riset dan budidaya kelautan di wilayah pesisir, tambak, dan lokasi lapangan yang memiliki keterbatasan infrastruktur jaringan.
Dibandingkan sistem monitoring komersial yang umumnya memerlukan biaya lebih tinggi dan infrastruktur tambahan, SANORA MARINE dapat diwujudkan menggunakan komponen yang lebih ekonomis dengan tetap menyediakan fungsi monitoring kualitas perairan secara real-time, portabel, dan mudah digunakan. Kombinasi antara biaya yang relatif rendah, operasi mandiri, serta kemudahan akses melalui perangkat bergerak menjadikan SANORA MARINE sebagai solusi yang relevan untuk mendukung riset dan budidaya kelautan.
D.  Spesifikasi Kebutuhan Aplikasi
Bahasa pemrograman 
	-	C/C++ (Arduino core untuk ESP32)
-	HTML5, CSS, dan JavaScript (embedded dalam firmware untuk Web Dashboard)
Syarat minimum perangkat keras	-	 Board mikrokontroler: ESP32 DevKit V1 atau setara
-	 Layar: OLED SSD1306 128×64 I2C (SDA = GPIO21, SCL = GPIO22)
-	Sensor suhu air (DS18B20 waterproof)
-	 Sensor pH analog beserta modul antarmuka Ph
-	 Sensor salinitas/TDS analog beserta modul antarmuka sensor
-	Modul WiFi terintegrasi pada ESP32
-	 Breadboard atau PCB perakitan
-	 Kabel jumper male-to-male dan male-to-female
-	Catu daya 5V DC yang stabil
-	Koneksi ground (GND) bersama untuk seluruh modul
Jenis Server	-	 Embedded Web Server (HTTP) pada ESP32
-	 Berjalan pada jaringan WiFi Access Point (AP Mode)
-	Port HTTP: 80

E.	Algoritma Aplikasi

Aplikasi SANORA MARINE memiliki alur kerja yang dimulai ketika perangkat berbasis ESP32 dinyalakan atau di-reset (Gambar 3). Pada tahap awal, sistem melakukan inisialisasi seluruh komponen yang digunakan, meliputi konfigurasi WiFi sebagai Access Point mandiri, aktivasi layar OLED, inisialisasi sensor suhu air, sensor pH, sensor salinitas, Setelah seluruh proses inisialisasi selesai dilakukan, sistem akan masuk ke mode monitoring (LIVE).. Pada mode LIVE, ESP32 secara berkala membaca data dari sensor suhu air, pH, dan salinitas. Data hasil pembacaan kemudian diproses dan ditampilkan secara real-time pada layar OLED serta dashboard web yang dapat diakses melalui telepon pintar yang terhubung ke jaringan WiFi perangkat. 
Selanjutnya, sistem terus memantau akses pengguna melalui antarmuka web. Pengguna dapat melihat kondisi perairan secara langsung melalui dashboard yang diperbarui secara otomatis secara berkala. Seluruh data hasil pengukuran ditampilkan dalam bentuk nilai numerik dan indikator status sehingga memudahkan interpretasi kondisi perairan.Setelah proses pembacaan dan penampilan data selesai dilakukan, sistem akan kembali mengulangi siklus monitoring secara terus-menerus selama perangkat beroperasi. Algoritma ini memungkinkan pemantauan suhu air, pH, dan salinitas berlangsung secara real-time, sederhana, dan mandiri tanpa memerlukan koneksi internet maupun server eksternal, sehingga sesuai digunakan untuk kegiatan riset dan budidaya kelautan di lapangan.





























Gambar 2. Algoritma dari SANORA

F. Cara Penggunaan Aplikasi
1)	Nyalakan perangkat SANORA MARINE dengan menghubungkannya ke sumber daya melalui konektor USB Type-C atau catu daya yang sesuai. Setelah perangkat aktif, layar OLED akan menampilkan informasi suhu air, pH, dan salinitas.
2)	Hubungkan telepon pintar atau komputer ke jaringan WiFi Access Point SANORA menggunakan kata sandi (password) 12345678.
3)	Buka peramban (browser) dan akses alamat http://192.168.4.1/.
4)	Setelah dashboard web terbuka, sistem akan secara otomatis menampilkan data suhu air, pH, dan salinitas yang diperoleh dari sensor secara real-time.
5)	Pastikan seluruh sensor terhubung dengan baik dan berada pada media pengukuran agar data yang ditampilkan sesuai dengan kondisi perairan yang diamati.
6)	Lakukan pemantauan kondisi perairan melalui layar OLED atau dashboard web. Nilai pengukuran akan diperbarui secara berkala selama perangkat tetap menyala.
7)	Untuk mengakhiri penggunaan, putuskan sumber daya listrik dari perangkat. Saat perangkat dinyalakan kembali, sistem akan melakukan proses inisialisasi dan monitoring secara otomatis.
G.	Diagram Relasi Database (jika menggunakan database)
Tidak menggunakan database (embedded web server saja).
H.	Panduan Instalasi Aplikasi
 Pola pengkabelan untuk SANORA MARINE  ini Adalah sebagai berikut:
Modul	Pin pada Module	Pin ESP32
OLED	SDA	21
OLED	SCL	22
Sensor Suhu DS18B20	DATA	4
Sensor Suhu DS18B20	VCC	3.3V
Sensor Suhu DS18B20	GND	GND
Sensor pH	AO (Analog Output)	34
Sensor pH	VCC	5V
Sensor Salinitas/TDS	AO (Analog Output)	GPIO 35
Sensor Salinitas/TDS	VCC	5V
Sensor Salinitas/TDS	GND	GND
Adapun panduan instalasinya Adalah sebagai berikut:
1.	Instal Arduino IDE versi 2.x dan ESP32 Core melalui Board Manager (esp32 by Espressif Systems).
2.	Pastikan pustaka (library) berikut telah terinstal:
• WiFi.h
• WebServer.h
• Wire.h
• Adafruit GFX Library
• Adafruit SSD1306
• OneWire
• DallasTemperature
3.	Hubungkan seluruh modul sesuai dengan tabel pengkabelan yang telah ditentukan.
4.	Pilih board ESP32 Dev Module pada Arduino IDE.
5.	Hubungkan ESP32 ke komputer menggunakan kabel USB.
6.	Kompilasi dan unggah (upload) firmware SANORA MARINE ke ESP32.
7.	Setelah proses upload berhasil, perangkat akan secara otomatis membuat jaringan WiFi Access Point.
8.	Hubungkan telepon pintar atau komputer ke jaringan WiFi SANORA Marine dengan kata sandi (password) 12345678.
9.	Buka peramban (browser), kemudian akses alamat http://192.168.4.1.
10.	Dashboard web akan menampilkan informasi suhu air, pH, dan salinitas.
I.	Source code
Salinan source code aplikasi ini bisa didownload melaui tautan berikut:
https://github.com/arnovtea/turbidiy
Source Code Lengkap:
/*
  SANORA Monitor - ESP32

  Buka WiFi "SANORA", lalu akses http://192.168.4.1

  Library yang diperlukan:
  - Adafruit GFX Library
  - Adafruit SSD1306
  - OneWire
  - DallasTemperature
*/

#include <WiFi.h>
#include <WebServer.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <OneWire.h>
#include <DallasTemperature.h>

const char* ap_ssid = "SANORA";
const char* ap_password = "12345678";

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_ADDR 0x3C
#define OLED_RESET -1
#define SDA_PIN 21
#define SCL_PIN 22

#define ONE_WIRE_BUS 4
#define TdsSensorPin 34
#define PhSensorPin 35

#define VREF 3.3
#define ADC_RES 4095.0

const int TDS_SAMPLES = 30;
const int PH_SAMPLES = 10;
const int TDS_ADC_MIN_VALID = 1;
const int TDS_ADC_MAX_VALID = 4090;

const float FAKTOR_KALIBRASI = 1.2;
const float KONVERSI_SALINITAS = 3.88;

float PH_SLOPE = -5.70;
float PH_OFFSET = 21.34;

int tdsBuffer[TDS_SAMPLES];
int phBuffer[PH_SAMPLES];
int tdsBufferIndex = 0;
int phBufferIndex = 0;

float suhuC = 25.0;
float phVoltage = 0.0;
float phValue = 7.0;
float averageTdsVoltage = 0.0;
float tdsValue = 0.0;
float salinityPPT = 0.0;

bool tempOK = false;
bool tdsOK = false;
bool phOK = false;

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);
OneWire oneWire(ONE_WIRE_BUS);
DallasTemperature sensors(&oneWire);
WebServer server(80);

int getMedianNum(const int sourceArray[], int filterLen) {
  int sortedArray[30];

  if (filterLen > 30) {
    filterLen = 30;
  }

  for (int i = 0; i < filterLen; i++) {
    sortedArray[i] = sourceArray[i];
  }

  for (int j = 0; j < filterLen - 1; j++) {
    for (int i = 0; i < filterLen - j - 1; i++) {
      if (sortedArray[i] > sortedArray[i + 1]) {
        int temp = sortedArray[i];
        sortedArray[i] = sortedArray[i + 1];
        sortedArray[i + 1] = temp;
      }
    }
  }

  if ((filterLen & 1) > 0) {
    return sortedArray[(filterLen - 1) / 2];
  }

  return (sortedArray[filterLen / 2] + sortedArray[filterLen / 2 - 1]) / 2;
}

void fillInitialBuffers() {
  for (int i = 0; i < TDS_SAMPLES; i++) {
    tdsBuffer[i] = analogRead(TdsSensorPin);
    delay(10);
  }

  for (int i = 0; i < PH_SAMPLES; i++) {
    phBuffer[i] = analogRead(PhSensorPin);
    delay(10);
  }
}

String getHTMLPage() {
  String tempText = tempOK ? String(suhuC, 1) : "--.-";
  String phText = phOK ? String(phValue, 2) : "--";
  String salText = tdsOK ? String(salinityPPT, 1) : "--.-";

  int tempProgress = constrain((int)((suhuC / 40.0) * 100.0), 0, 100);
  String tempState = "normal";
  String tempLabel = "Normal";
  if (!tempOK) {
    tempState = "critical";
    tempLabel = "Sensor Error";
    tempProgress = 0;
  } else if (suhuC < 20.0 || suhuC > 35.0) {
    tempState = "critical";
    tempLabel = "Critical";
  } else if (suhuC < 24.0 || suhuC > 32.0) {
    tempState = "warning";
    tempLabel = "Warning";
  }

  int phProgress = constrain((int)((phValue / 14.0) * 100.0), 0, 100);
  if (!phOK) phProgress = 0;

  String html = R"rawliteral(
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="refresh" content="3">
  <title>SANORA MARINE</title>
  <style>
    :root{
      --green:#8FD694;
      --pink:#F8BBD9;
      --mint:#DFF8E7;
      --rose:#FFF0F7;
      --ink:#25362f;
      --muted:#74877d;
      --glass:rgba(255,255,255,.46);
      --line:rgba(255,255,255,.62);
      --shadow:0 18px 42px rgba(83,126,96,.22);
      --danger:#ef6f86;
      --warn:#f2c86b;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      min-height:100vh;
      font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Arial,sans-serif;
      color:var(--ink);
      background:
        radial-gradient(circle at 12% 14%, rgba(248,187,217,.78), transparent 28%),
        radial-gradient(circle at 85% 10%, rgba(143,214,148,.72), transparent 27%),
        linear-gradient(140deg,#fff7fb 0%,#f8bbd9 44%,#8fd694 100%);
      padding:18px;
      overflow-x:hidden;
    }
    body.dark{
      --ink:#f6fff8;
      --muted:#cfe2d6;
      --glass:rgba(22,38,31,.46);
      --line:rgba(255,255,255,.16);
      --shadow:0 18px 42px rgba(0,0,0,.32);
      background:
        radial-gradient(circle at 12% 14%, rgba(248,187,217,.26), transparent 28%),
        radial-gradient(circle at 85% 10%, rgba(143,214,148,.28), transparent 27%),
        linear-gradient(140deg,#14241d 0%,#422a39 48%,#183726 100%);
    }
    .particles,.particles:before,.particles:after{
      position:fixed;
      inset:0;
      content:"";
      pointer-events:none;
      background-image:
        radial-gradient(circle,rgba(255,255,255,.72) 1px,transparent 2px),
        radial-gradient(circle,rgba(143,214,148,.56) 1px,transparent 2px);
      background-size:88px 88px,132px 132px;
      animation:float 18s linear infinite;
      opacity:.58;
    }
    .particles:before{animation-duration:25s;transform:scale(1.3)}
    .particles:after{animation-duration:32s;transform:scale(.82)}
    @keyframes float{from{background-position:0 0,0 0}to{background-position:0 -420px,220px -520px}}
    .wrap{position:relative;max-width:1120px;margin:0 auto;z-index:1}
    .hero{
      display:grid;
      grid-template-columns:auto 1fr auto;
      gap:16px;
      align-items:center;
      background:var(--glass);
      border:1px solid var(--line);
      box-shadow:var(--shadow);
      border-radius:30px;
      padding:20px;
      backdrop-filter:blur(18px);
      animation:fadeUp .65s ease both;
    }
    .logo{
      width:66px;height:66px;border-radius:24px;
      background:linear-gradient(135deg,var(--pink),var(--green));
      display:grid;place-items:center;
      box-shadow:0 14px 30px rgba(248,187,217,.38);
      animation:logoFloat 3.6s ease-in-out infinite;
    }
    .logo svg{width:42px;height:42px;filter:drop-shadow(0 6px 8px rgba(50,90,65,.22))}
    @keyframes logoFloat{0%,100%{transform:translateY(0)}50%{transform:translateY(-7px)}}
    h1{font-size:clamp(25px,5vw,44px);margin:0;letter-spacing:.5px}
    .subtitle{margin:6px 0 0;color:var(--muted);font-weight:600}
    .top-status{display:flex;gap:8px;flex-wrap:wrap;justify-content:flex-end}
    .pill{
      border:1px solid var(--line);
      background:rgba(255,255,255,.42);
      border-radius:999px;
      padding:8px 11px;
      font-size:13px;
      font-weight:700;
      color:var(--ink);
      backdrop-filter:blur(12px);
    }
    body.dark .pill{background:rgba(255,255,255,.09)}
    .online{box-shadow:inset 0 0 0 1px rgba(143,214,148,.55)}
    .switch{position:relative;width:54px;height:30px;border:0;border-radius:999px;background:#fff;box-shadow:inset 0 0 0 1px var(--line);cursor:pointer}
    .switch span{position:absolute;width:24px;height:24px;left:3px;top:3px;border-radius:50%;background:linear-gradient(135deg,var(--pink),var(--green));transition:.25s}
    body.dark .switch span{transform:translateX(24px)}
    .grid{display:grid;grid-template-columns:repeat(12,1fr);gap:16px;margin-top:16px}
    .card{
      grid-column:span 4;
      min-height:190px;
      position:relative;
      overflow:hidden;
      background:var(--glass);
      border:1px solid var(--line);
      border-radius:28px;
      padding:18px;
      box-shadow:var(--shadow);
      backdrop-filter:blur(18px);
      animation:fadeUp .75s ease both;
    }
    .card.wide{grid-column:span 6}
    .card:before{
      content:"";
      position:absolute;
      inset:-40% -30% auto auto;
      width:150px;height:150px;border-radius:50%;
      background:rgba(248,187,217,.32);
      filter:blur(6px);
    }
    .label{position:relative;display:flex;align-items:center;gap:10px;color:var(--muted);font-size:13px;font-weight:800;text-transform:uppercase;letter-spacing:.8px}
    .icon{font-size:30px}
    .value{position:relative;font-size:clamp(34px,7vw,54px);font-weight:800;margin:16px 0 8px}
    .unit{font-size:18px;color:var(--muted);margin-left:4px}
    .state{position:relative;display:inline-flex;padding:8px 11px;border-radius:999px;background:#e3f9e9;color:#247a4c;font-weight:800;font-size:13px}
    .state.warning{background:#fff1c9;color:#9a6a16}
    .state.critical{background:#ffe0e8;color:#ad3650}
    .ring{
      --p:50;
      position:absolute;right:18px;bottom:18px;width:82px;height:82px;border-radius:50%;
      background:conic-gradient(var(--green) calc(var(--p)*1%),rgba(255,255,255,.42) 0);
      display:grid;place-items:center;
    }
    .ring:after{content:"";width:58px;height:58px;border-radius:50%;background:rgba(255,255,255,.7);box-shadow:inset 0 0 0 1px var(--line)}
    body.dark .ring:after{background:rgba(20,36,29,.72)}
    .gauge{height:12px;border-radius:999px;background:linear-gradient(90deg,#ef6f86,#f2c86b,#8fd694,#f2c86b,#ef6f86);overflow:hidden;margin-top:18px}
    .needle{width:4px;height:22px;background:var(--ink);border-radius:99px;transform:translateX(calc(var(--p)*1%));animation:pulse 1.4s ease infinite}
    .wave{
      position:absolute;left:0;right:0;bottom:0;height:72px;opacity:.58;
      background:linear-gradient(180deg,rgba(143,214,148,.12),rgba(143,214,148,.55));
    }
    .wave:before,.wave:after{
      content:"";position:absolute;left:-20%;top:-22px;width:140%;height:48px;
      background:rgba(255,255,255,.44);border-radius:48%;animation:wave 4.4s linear infinite;
    }
    .wave:after{top:-12px;opacity:.5;animation-duration:6.5s;animation-direction:reverse}
    @keyframes wave{from{transform:translateX(0)}to{transform:translateX(-120px)}}
    .tank{position:absolute;right:22px;bottom:20px;width:58px;height:128px;border:3px solid rgba(255,255,255,.68);border-radius:18px;overflow:hidden;background:rgba(255,255,255,.2)}
    .fill{position:absolute;left:0;right:0;bottom:0;height:78%;background:linear-gradient(180deg,var(--pink),var(--green));animation:fill 2.2s ease both}
    .fill:before{content:"";position:absolute;left:-30%;right:-30%;top:-14px;height:28px;background:rgba(255,255,255,.52);border-radius:45%;animation:wave 3.8s linear infinite}
    @keyframes fill{from{height:0}to{height:78%}}
    .action{position:relative;border:0;border-radius:18px;padding:13px 16px;background:linear-gradient(135deg,var(--pink),var(--green));color:#284135;font-weight:900;box-shadow:0 12px 22px rgba(143,214,148,.28);cursor:pointer}
    .toggle{position:relative;width:64px;height:36px;border-radius:999px;background:linear-gradient(135deg,var(--green),#b8f2c3);box-shadow:inset 0 0 0 1px var(--line)}
    .toggle:after{content:"";position:absolute;right:4px;top:4px;width:28px;height:28px;border-radius:50%;background:white;box-shadow:0 4px 12px rgba(0,0,0,.18)}
    .bubbles{position:absolute;right:20px;bottom:14px;width:80px;height:110px}
    .bubbles span{position:absolute;bottom:0;width:12px;height:12px;border-radius:50%;background:rgba(255,255,255,.65);animation:bubble 2.8s infinite ease-in}
    .bubbles span:nth-child(2){left:28px;animation-delay:.55s}.bubbles span:nth-child(3){left:52px;animation-delay:1.05s}
    @keyframes bubble{from{transform:translateY(0) scale(.8);opacity:.2}to{transform:translateY(-96px) scale(1.25);opacity:.9}}
    .flow{font-size:48px;display:inline-block;animation:flow 1.2s ease-in-out infinite}
    @keyframes flow{0%,100%{transform:translateX(0)}50%{transform:translateX(10px)}}
    .alerts{grid-column:span 12;min-height:auto}
    .alert-row{display:flex;gap:10px;align-items:center;flex-wrap:wrap;color:var(--muted);font-weight:700}
    footer{text-align:center;margin:18px 0 4px;color:var(--muted);font-weight:800}
    @keyframes fadeUp{from{opacity:0;transform:translateY(18px)}to{opacity:1;transform:translateY(0)}}
    @keyframes pulse{50%{opacity:.55}}
    @media(max-width:860px){.card,.card.wide{grid-column:span 6}.hero{grid-template-columns:1fr}.top-status{justify-content:flex-start}}
    @media(max-width:560px){body{padding:12px}.card,.card.wide,.alerts{grid-column:span 12}.hero{border-radius:24px}.tank{position:relative;right:auto;bottom:auto;margin-top:10px}.ring{position:relative;right:auto;bottom:auto;margin-top:12px}}
  </style>
</head>
<body>
  <div class="particles"></div>
  <main class="wrap">
    <section class="hero">
      <div class="logo" aria-label="leaf water logo">
        <svg viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path d="M35 7C24 9 15 18 13 30c13 1 25-6 30-18 2 11-1 23-9 31" stroke="white" stroke-width="5" stroke-linecap="round"/>
          <path d="M42 26c6 7 10 13 10 19 0 8-6 13-13 13s-13-5-13-13c0-6 6-13 16-19z" fill="rgba(255,255,255,.84)"/>
        </svg>
      </div>
      <div>
        <h1>🌸 SANORA MARINE 🌿</h1>
        <p class="subtitle">Smart Aquaculture Monitoring System</p>
      </div>
      <div class="top-status">
        <span class="pill" id="clock">--:--:--</span>
        <span class="pill">WiFi: )rawliteral";
  html += String(ap_ssid);
  html += R"rawliteral(</span>
        <span class="pill online">ESP32 Online</span>
        <button class="switch" onclick="document.body.classList.toggle('dark')" aria-label="Dark mode"><span></span></button>
      </div>
    </section>

    <section class="grid">
      <article class="card">
        <div class="label"><span class="icon">🌡️</span>Water Temperature</div>
        <div class="value">)rawliteral";
  html += tempText;
  html += R"rawliteral(<span class="unit">°C</span></div>
        <span class="state )rawliteral";
  html += tempState;
  html += R"rawliteral(">)rawliteral";
  html += tempLabel;
  html += R"rawliteral(</span>
        <div class="ring" style="--p:)rawliteral";
  html += String(tempProgress);
  html += R"rawliteral("></div>
      </article>

      <article class="card">
        <div class="label"><span class="icon">⚗️</span>Water pH</div>
        <div class="value">)rawliteral";
  html += phText;
  html += R"rawliteral(</div>
        <span class="state">Live Gauge</span>
        <div class="gauge"><div class="needle" style="--p:)rawliteral";
  html += String(phProgress);
  html += R"rawliteral("></div></div>
      </article>

      <article class="card wide">
        <div class="label"><span class="icon">🌿</span>Salinity</div>
        <div class="value">)rawliteral";
  html += salText;
  html += R"rawliteral(<span class="unit">ppt</span></div>
        <span class="state">Aquaculture Range</span>
      </article>

      <article class="card alerts">
        <div class="label"><span class="icon">🔔</span>Notification Panel</div>
        <div class="alert-row">
          <span class="state">System Online</span>
          <span>)rawliteral";
  html += (tempOK && phOK && tdsOK) ? "All active sensors are reporting normally." : "Please check one or more active sensors.";
  html += R"rawliteral(</span>
        </div>
      </article>
    </section>
    <footer>Powered by ESP32</footer>
  </main>
  <script>
    function tick(){
      var d=new Date();
      document.getElementById('clock').textContent=d.toLocaleTimeString('id-ID');
    }
    tick();
    setInterval(tick,1000);
  </script>
</body>
</html>
)rawliteral";
  return html;
}

String getJSONData() {
  String json = "{";
  json += "\"ph_ok\":" + String(phOK ? "true" : "false") + ",";
  json += "\"ph\":" + String(phValue, 2) + ",";
  json += "\"temp_ok\":" + String(tempOK ? "true" : "false") + ",";
  json += "\"temperature_c\":" + String(suhuC, 2) + ",";
  json += "\"tds_ok\":" + String(tdsOK ? "true" : "false") + ",";
  json += "\"tds_ppm\":" + String(tdsValue, 0) + ",";
  json += "\"salinity_ppt\":" + String(salinityPPT, 2);
  json += "}";
  return json;
}

void handleRoot() {
  server.send(200, "text/html", getHTMLPage());
}

void handleData() {
  server.send(200, "application/json", getJSONData());
}

void handlePH() {
  if (!phOK) server.send(200, "text/plain", "Sensor Error");
  else server.send(200, "text/plain", String(phValue, 2));
}

void handleTemperature() {
  if (!tempOK) server.send(200, "text/plain", "Sensor Error");
  else server.send(200, "text/plain", String(suhuC, 2));
}

void handleSalinity() {
  if (!tdsOK) server.send(200, "text/plain", "Sensor Error");
  else server.send(200, "text/plain", String(salinityPPT, 2));
}

void handleTDS() {
  if (!tdsOK) server.send(200, "text/plain", "Sensor Error");
  else server.send(200, "text/plain", String(tdsValue, 0));
}

void updateSensorData() {
  sensors.requestTemperatures();
  float tempReading = sensors.getTempCByIndex(0);

  if (tempReading == DEVICE_DISCONNECTED_C) {
    tempOK = false;
    suhuC = 25.0;
    Serial.println("Sensor DS18B20 tidak terbaca");
  } else {
    tempOK = true;
    suhuC = tempReading;
  }

  int medianTDS = getMedianNum(tdsBuffer, TDS_SAMPLES);
  averageTdsVoltage = medianTDS * (VREF / ADC_RES);

  float compensationCoefficient = 1.0 + 0.02 * (suhuC - 25.0);
  float compensationVoltage = averageTdsVoltage / compensationCoefficient;

  tdsValue = (133.42 * compensationVoltage * compensationVoltage * compensationVoltage
              - 255.86 * compensationVoltage * compensationVoltage
              + 857.39 * compensationVoltage) * FAKTOR_KALIBRASI;

  if (tdsValue < 0.0) {
    tdsValue = 0.0;
  }

  salinityPPT = (tdsValue / 1000.0) * KONVERSI_SALINITAS;
  tdsOK = (medianTDS >= TDS_ADC_MIN_VALID && medianTDS <= TDS_ADC_MAX_VALID);

  int medianPH = getMedianNum(phBuffer, PH_SAMPLES);
  phVoltage = medianPH * (VREF / ADC_RES);
  phValue = (PH_SLOPE * phVoltage) + PH_OFFSET;

  if (phValue < 0.0) phValue = 0.0;
  if (phValue > 14.0) phValue = 14.0;

  phOK = !(medianPH <= 0 || phVoltage < 0.01);

  Serial.println("===== DATA SENSOR =====");

  Serial.print("pH ADC   : ");
  Serial.print(medianPH);
  Serial.print(" | Volt  : ");
  Serial.print(phVoltage, 3);
  Serial.print(" V | pH  : ");
  if (phOK) Serial.println(phValue, 2);
  else Serial.println("ERROR");

  Serial.print("Temp     : ");
  if (tempOK) {
    Serial.print(suhuC, 1);
    Serial.println(" C");
  } else {
    Serial.println("ERROR");
  }

  Serial.print("Sal ADC  : ");
  Serial.print(medianTDS);
  Serial.print(" | Volt  : ");
  Serial.print(averageTdsVoltage, 3);
  Serial.print(" V | Sal : ");
  if (tdsOK) {
    Serial.print(tdsValue, 0);
    Serial.print(" ppm | Sal: ");
    Serial.print(salinityPPT, 1);
    Serial.println(" ppt");
  } else {
    Serial.println("ERROR");
  }
}

void updateOLED() {
  display.clearDisplay();
  display.setTextColor(SSD1306_WHITE);
  display.setTextSize(1);

  display.setCursor(0, 0);
  display.println("SANORA Monitor");
  display.drawLine(0, 10, 127, 10, SSD1306_WHITE);

  display.setCursor(0, 14);
  if (phOK) {
    display.print("pH   : ");
    display.println(phValue, 2);
  } else {
    display.println("pH   : Error");
  }

  display.setCursor(0, 28);
  if (tempOK) {
    display.print("Temp : ");
    display.print(suhuC, 1);
    display.println(" C");
  } else {
    display.println("Temp : Error");
  }

  display.setCursor(0, 42);
  if (tdsOK) {
    display.print("Sal  : ");
    display.print(salinityPPT, 1);
    display.println(" ppt");
  } else {
    display.println("Sal  : Error");
  }

  display.setCursor(0, 56);
  if (tdsOK) {
    if (salinityPPT < 0.5) display.print("Air Tawar");
    else if (salinityPPT <= 30.0) display.print("Air Payau");
    else display.print("Air Laut");
  } else {
    display.print("Cek sensor");
  }

  display.display();
}

void setup() {
  Serial.begin(115200);
  delay(1000);

  pinMode(ONE_WIRE_BUS, INPUT_PULLUP);
  pinMode(TdsSensorPin, INPUT);
  pinMode(PhSensorPin, INPUT);

  Wire.begin(SDA_PIN, SCL_PIN);

  if (!display.begin(SSD1306_SWITCHCAPVCC, OLED_ADDR)) {
    Serial.println("OLED tidak terdeteksi");
    while (true) {
      delay(1000);
    }
  }

  sensors.begin();

  analogReadResolution(12);
  analogSetPinAttenuation(TdsSensorPin, ADC_11db);
  analogSetPinAttenuation(PhSensorPin, ADC_11db);
  fillInitialBuffers();

  display.clearDisplay();
  display.setTextColor(SSD1306_WHITE);
  display.setTextSize(1);
  display.setCursor(0, 10);
  display.println("Membuat WiFi AP...");
  display.display();

  WiFi.mode(WIFI_AP);
  WiFi.softAP(ap_ssid, ap_password);
  IPAddress IP = WiFi.softAPIP();

  Serial.println();
  Serial.print("Access Point aktif. IP: ");
  Serial.println(IP);

  display.clearDisplay();
  display.setTextSize(1);
  display.setCursor(0, 0);
  display.println("AP Aktif");
  display.setCursor(0, 12);
  display.println(ap_ssid);
  display.setCursor(0, 28);
  display.println("IP:");
  display.setCursor(0, 40);
  display.println(IP);
  display.display();
  delay(3000);

  server.on("/", handleRoot);
  server.on("/data", handleData);
  server.on("/ph", handlePH);
  server.on("/temperature", handleTemperature);
  server.on("/salinity", handleSalinity);
  server.on("/tds", handleTDS);
  server.begin();

  Serial.println("Web server aktif");

  updateSensorData();
  updateOLED();
}

void loop() {
  server.handleClient();

  static unsigned long tdsSampleTimepoint = millis();
  if (millis() - tdsSampleTimepoint > 40U) {
    tdsSampleTimepoint = millis();
    tdsBuffer[tdsBufferIndex] = analogRead(TdsSensorPin);
    tdsBufferIndex++;
    if (tdsBufferIndex >= TDS_SAMPLES) tdsBufferIndex = 0;
  }

  static unsigned long phSampleTimepoint = millis();
  if (millis() - phSampleTimepoint > 30U) {
    phSampleTimepoint = millis();
    phBuffer[phBufferIndex] = analogRead(PhSensorPin);
    phBufferIndex++;
    if (phBufferIndex >= PH_SAMPLES) phBufferIndex = 0;
  }

  static unsigned long sensorTimepoint = millis();
  if (millis() - sensorTimepoint > 1000U) {
    sensorTimepoint = millis();
    updateSensorData();
    updateOLED();
  }
}



/*
 

![Uploading image.png…]()
