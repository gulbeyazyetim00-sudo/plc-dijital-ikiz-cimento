# PLC Tabanlı Dijital İkiz: Çimento Paketleme Hattı

Siemens S7-1200 G2 PLC'nin kontrol ettiği, Unreal Engine'de modellenmiş 3 konveyörlü bir çimento paketleme hattının dijital ikizi. PLC programı TIA Portal'da yazıldı ve PLCSIM Advanced ile simüle ediliyor. Bir Python köprü programı PLC ile Unreal Engine arasındaki veriyi gerçek zamanlı taşıyor.

> **EN:** A digital twin of a 3-conveyor cement packing line: a Siemens S7-1200 G2 PLC program (TIA Portal, simulated in PLCSIM Advanced) controls a 3D line modeled in Unreal Engine, connected in real time through a Python bridge.

![Önizleme](docs/onizleme.jpg)

**Demo videosu:** [docs/dijital-ikiz-demo.mp4](docs/dijital-ikiz-demo.mp4) (5 dk 20 sn)



https://github.com/user-attachments/assets/6995f1fa-6803-4af1-9eab-97caaea9da80



## Nasıl çalışıyor?

```
┌──────────────────────┐      ┌──────────────────┐      ┌──────────────────────────┐
│ TIA Portal           │      │ Python köprüsü   │      │ Unreal Engine            │
│ S7-1200 G2 programı  │ ───▶ │ (kopru.py)       │ ───▶ │ 3B hat + operatör paneli │
│ PLCSIM Advanced      │ ◀─── │ PLC ⇄ Unreal     │ ◀─── │ BAŞLAT / DURDUR / RESET  │
└──────────────────────┘      └──────────────────┘      └──────────────────────────┘
```

- **PLC → Unreal:** motor durumu, konveyörlerin (K1, K2, K3) çalışma durumu, torba sayacı, uyarı lambası.
- **Unreal → PLC:** operatör panelindeki BAŞLAT, DURDUR, RESET ve ACİL STOP komutları, simüle edilen sensör sinyalleri.

## Özellikler

- 3 konveyörlü hat. Her konveyörün durumu (çalışıyor / duruyor) sahnede gösteriliyor.
- Kamyon yükleme sayacı: 20 torba dolunca hat otomatik duruyor, RESET ile yeni kamyona geçiliyor.
- Operatör paneli: BAŞLAT, DURDUR, RESET ve ACİL STOP düğmeleri.
- Alarm geçmişi: "Hat çalışmaya başladı", "Kamyon doldu – hat durduruldu" gibi olaylar saat bilgisiyle listeleniyor.
- Bağlantı koptuğunda köprü programı otomatik olarak yeniden bağlanıyor.

## PLC değişkenleri

| Değişken | Adres | Tip | Görevi |
| --- | --- | --- | --- |
| HMI_Start | %M1.0 | Bool | Panelden başlat komutu |
| HMI_Stop | %M1.1 | Bool | Panelden durdur komutu |
| HMI_Reset | %M1.2 | Bool | Sayacı sıfırla / yeni kamyon |
| E_Stop | %I0.4 | Bool | Acil stop |
| Conveyor_Motor | %Q0.0 | Bool | Konveyör motoru |
| Warning_Lamp | %Q0.1 | Bool | Uyarı lambası |
| Conveyor_Run_Mem | %M0.0 | Bool | Hat çalışma hafızası |
| Box_Count | %MW10 | Int | Yüklenen torba sayısı |
| Sim_Box_Sensor | %M1.3 | Bool | Simüle edilen torba sensörü |
| K1/K2/K3_Calisiyor | %M2.6 / %M3.4 / %M4.4 | Bool | Konveyör durumları |

## Kullanılan teknolojiler

Siemens TIA Portal (STEP 7) · S7-1200 G2 · PLCSIM Advanced · Python · Unreal Engine

## Yol haritası

- [x] Tek hatlı paketleme bölümü (bu sürüm)
- [ ] Kırıcı, değirmen, döner fırın ve silo bölümleri
- [ ] Uçtan uca çimento üretim hattının dijital ikizi

## Geliştiren

**Gülbeyaz Yetim**, Başkent Üniversitesi Bilgisayar Mühendisliği · [GitHub](https://github.com/gulbeyazyetim00-sudo)
