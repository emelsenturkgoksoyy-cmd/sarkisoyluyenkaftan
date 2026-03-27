🥁 Mehter Marşı – Arduino Projesi

Bu proje, Arduino ile iki buzzer kullanarak Mehter Marşı çalmanıza olanak sağlar.

Buzzer1: Sağ el melodisi
Buzzer2: Sol el (bas) melodisi
pitches.h dosyası gerektirmez, tüm notalar tek dosya içinde tanımlıdır.
📌 Özellikler
Tek dosya (.cpp) ile çalışır
İki buzzer senkron çalar
Cızırtı azaltılmış (kısa boşluklar ile)
Tinkercad ve gerçek Arduino uyumlu
⚙️ Donanım Gereksinimleri
Arduino Uno veya benzeri
2 adet buzzer (passive buzzer önerilir)
2 adet direnç (220Ω veya 330Ω önerilir)
Breadboard ve jumper kablolar

Bağlantılar:

Buzzer	Arduino Pin
Sağ el (melodi)	8
Sol el (bas)	9
💻 Yazılım
Arduino IDE veya Tinkercad kullanabilirsiniz
Kod dosyasını açın ve yükleyin
Buzzer’lar aynı anda melodiyi çalmaya başlayacak
📝 Kod Özet
melody[] → Sağ el melodisi
bassMelody[] → Sol el bas notaları
tone(pin, freq) → Notayı çalar
noTone(pin) → Buzzer’ı durdurur
🔧 Notlar
Bass ve melodiyi aynı anda çalmak için tone() fonksiyonları aynı anda çağrılır
Her notadan sonra kısa bir boşluk (delay(30)) cızırtıyı azaltır
Melodi ve bas notaları kolayca değiştirilebilir
