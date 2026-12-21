# vag-ariza-sozluk

VAG (Volkswagen, Audi, Seat, Skoda) araçlar için OBD-II arıza kodu (DTC) sözlüğü: `dtc_sozluk.json`.

## Dosya yapısı

- `kodlar`: kod → başlık. 971 kodun başlığı Türkçe, diğerleri İngilizce.
- `kaynaklar`: varsayılan kaynaktan farklı olan kodların kaynağı ve doğrulama durumu.
- `varsayilan_kaynak`: `kaynaklar` içinde olmayan kodların kaynağı.
- `surum`: veri sürümü.

Hiçbir kayıt resmi bir üretici veya SAE belgesiyle karşılaştırılmadı (`dogrulandi: false`). Parça değiştirmeden önce kodu araca özel servis bilgisiyle doğrulayın.

## Kaynaklar

| Kodlar | Adet | Kaynak | Lisans |
|---|---|---|---|
| Genel SAE kodları (P0, P2, P3, B0, C0, U0, U3) | 9.533 | [OBDex](https://github.com/foerbsnavi/obdex) | CC0 |
| Volkswagen/VAG'a özel P1xxx | 528 | [Wal33D/dtc-database](https://github.com/Wal33D/dtc-database) | MIT |
| B3Axx klima kodları (SAE karşılığı teyit edilmedi) | 92 | [Wal33D/dtc-database](https://github.com/Wal33D/dtc-database) | MIT |

## Sürüm geçmişi

- **6**: Sürüm 5'te eklenen 620 kodun başlıkları Türkçeye çevrildi (Türkçe başlıklı kod sayısı 351'den 971'e çıktı).
- **5**: 528 VW P1xxx kodu ve 92 B3Axx kodu eklendi (toplam 10.153). OBDex'in güncel sürümünde yeni kod yoktu.

## Lisans notu

Wal33D/dtc-database verisi MIT lisanslıdır:

> MIT License — Copyright (c) 2024 Wal33D (Waleed Judah)
