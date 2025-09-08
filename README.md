# Rüzgar Ölçer Projesi / Wind Speed Sensor Project

## Proje Açıklaması / Project Description
Bu projede, rüzgar hızını ölçmek için Hall Effect sensörü (UGN3503), mıknatıs ve LM358 entegresi kullanılmıştır.  
Rüzgarın etkisiyle dönen sistem, çelik ana gövde üzerinde sabit bir mil ve bu mil üzerinde dönen çift rulmanlı kepçe kollarını taşıyan gövdeye sahiptir.  
Sistemin üzerinde ayrıca yağmur, kar gibi hava şartlarından korumak için bir şapka bulunmaktadır.

This project measures wind speed using a Hall Effect sensor (UGN3503), a magnet, and an LM358 IC.  
The rotating system is built on a fixed steel shaft with double-bearing paddle arms.  
A protective cap shields the mechanism from rain, snow, and other weather conditions.

## Teknik Özellikler / Technical Features
- Sistem 5V ile beslenmektedir. / Operates at 5V  
- Her bir turda 2 adet dijital çıkış palsi üretir. / Generates 2 digital pulses per rotation  
- 5V Arduino kartlarıyla uyumludur. / Compatible with 5V Arduino boards  
- 3.3V sistemlerde gerilim bölücü (2 direnç) kullanılarak çalıştırılabilir. / Can also work with 3.3V systems using a voltage divider (2 resistors)

## Kullanılan Bileşenler / Components
- Hall Effect Sensörü: UGN3503 / Hall Effect Sensor: UGN3503  
- LM358 Entegresi / LM358 IC  
- Mıknatıs / Magnet  
- Çelik ana gövde ve rulmanlı kepçe kolları / Steel body and double-bearing paddle arms  

## Sistem Tasarımı / System Design
- Sabit mil üzerine dönen kepçe kolları / Rotating paddle arms on a fixed shaft  
- Çelik ana gövde üzerinde tüm mekanizma / Entire mechanism mounted on a steel body  
- Hava şartlarından koruyucu şapka / Protective cap for weather conditions

## Besleme ve Bağlantı / Power and Connections
- Çalışma Voltajı: 5V / Operating Voltage: 5V  
- Dijital Çıkış: 2 pulse/tur / Digital Output: 2 pulses per rotation  
- 3.3V sistemlerde gerilim bölücü ile kullanım mümkün / Voltage divider allows use with 3.3V systems

## Bağlantı Şeması / Wiring Diagram
![Bağlantı Şeması / Wiring Diagram] https://github.com/hobici-ank/Ruzgar-Olcer-Wind-Speed-Sensor/raw/main/ruzgar_olcer_sensor_devresi.png

## Proje Videosu / Project Video
[YouTube'da İzle / Watch on YouTube] https://www.youtube.com/watch?v=5ES16VFfN74
