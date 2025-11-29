VLAN YAPILANDIRMASI 

1. 🎯 Proje Amacı
Bu projenin temel amacı, Cisco Packet Tracer ortamında sanal yerel alan ağı (VLAN) kavramını uygulamalı olarak öğrenmek, farklı VLAN'lar arası iletişimi kısıtlamak ve iki ayrı bina (Switch) arasında Trunk bağlantısı kurarak VLAN trafiğini etkin bir şekilde yönetme becerisini geliştirmektir.

2. 🗺️ Ağ Senaryosu ve Topoloji
OSTİM Teknik Üniversitesi'ne ait iki farklı bina (Meslek Yüksekokulu ve Mühendislik Fakültesi) baz alınarak kurulan bu senaryoda, her iki binada da aynı birimlere ait PC'ler bulunmaktadır.

Switch0 Meslek Yüksekokulu'nu temsil etmektedir.
Switch1 Mühendislik Fakültesini temsil etmektedir.

3. 🌐 Adresleme ve VLAN Tanımlamaları

A. IP Adresleme
Tüm ağ, yönergeye uygun olarak tek bir büyük ağ kimliğine 150.10.0.0 sahiptir, ancak VLAN'lar ile mantıksal olarak ayrılmıştır.

Net ID (Ağ Kimliği): 150.10.0.0
Alt Ağ Maskesi: 255.255.0.0

B. Tanımlanan VLAN'lar
Her iki Switch üzerinde de aynı VLAN'lar tanımlanmıştır:

VLAN 5 --> Akademik
VLAN 10 --> İdari
VLAN 15 --> Öğrenci

4. ⚙️ Uygulanan Konfigürasyon Adımları
Proje, iki temel bileşen üzerine kuruludur: Erişim Portu Ataması ve Switch'ler Arası Trunk Bağlantısı.

A. Port VLAN Atamaları (Access Ports)
Her PC, ait olduğu birimin VLAN'ına atanmıştır. Örneğin, PC0 ve PC1 (Akademik), Switch0 üzerinde VLAN 5'e atanmıştır.

PC0, PC1	 VLAN 5 (Akademik)	     Switch0
PC2, PC3	 VLAN 10 (İdari)	     Switch0
PC4, PC5	 VLAN 15 (Öğrenci)	     Switch0
PC6, PC7	 VLAN 5 (Akademik)	     Switch1
PC8, PC9	 VLAN 10 (İdari)	     Switch1
PC10, PC11	 VLAN 15 (Öğrenci)	     Switch1


B. Switch'ler Arası Trunk Yapılandırması
Switch0 ve Switch1'i birbirine bağlayan portlar, farklı VLAN trafiğini taşıyabilmek için Trunk portu olarak yapılandırılmıştır.

Örnek: Switch0'da Trunk Port Yapılandırması

Switch> enable
Switch# configure terminal
Switch(config)# interface Fa0/24
Switch(config-if)# switchport mode trunk
Switch(config-if)# end
Switch# write memory

(Bu yapılandırma, Switch1'in Trunk portunda da tekrarlanmıştır.)