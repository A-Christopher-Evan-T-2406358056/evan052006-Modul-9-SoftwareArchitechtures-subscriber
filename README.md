1. What is amqp?
AMQP (Advanced Message Queueing Protocol) adalah suatu Open Standard Protocol Application Layer untuk message broker / middleware. Pada intinya, kita bisa mudah mengirim dan menerima Messages dari suatu broker tersentralisir. Ini umum digunakan pada IOT dalam pengiriman dan manajemen data sensor karena standar AMQP memungkinkan fitur seperti routing, queueing, message delivery guarantees, dll. Komponen dari komunikasi tersebut mencakupi Publishers yang akan mengirim data pada suatu broker (Salah satu yang popular ialah RabbitMQ) sehingga diterima oleh Subcribers. AMQP sudah menyediakan implementasi teknikalnya sehingga memberikan Developer wewenang untuk fokus pada high level business logic dalam pengembangan sistem. 

[amqp official website](https://www.amqp.org/)

2. What does it mean? guest:guest@localhost:5672 , what is the first guest, and what
is the second guest, and what is localhost:5672 is for?

Bagian `guest:guest` merujuk pada bagian "amqp_authority" pada uri scheme, dimana "guest" pertama berarti username lalu "guest" kedua berarti password. Kredensial ini digunakan untuk mengautentikasi client pada broker nanti.

"localhost:5672" merujuk "localhost" pertama berarti address host untuk melakukan koneksi TCP amqp tersebut, sedangkan "5672" adalah port dari host tersebut.

[rabbitmq specifications on amqp uri schemes](https://www.amqp.org/)

Screenshot delay simulation
![ss-delay](delay.png)

Saya hitung berapa kali saya jalankan publishernya (yakni 11 kali), karena ada 5 x 11 messages,
masuk akal mengapa grafik puncak pada rabbitmq menunjukkan sekitar 55 message dalam queue.

Screenshot console saat simulasi 3 subscriber
![](ss-console-multiple.png)

Screenshot rabbitmq saat simulasi 3 subscriber
![](./ss-rabbitmq-multiple.png)

Analisis console saya dapatkan semua message yang telah
dikirim oleh publisher (yakni 25 total dari x5 run). Tersebar rata
pada semua subscriber dengan urutan yang sesuai pertama kali nyala.
(i.e. subs1 dapet A, subs2 dapet B, subs3 dapet C, lalu ulang lagi
subs 1 dapet D).

Dari GUI terlihat lebih intuitif dimana beban time.sleep mengurangi
waktu message menunggu pada queue (garis ungu yang lebih tidak landai). 
