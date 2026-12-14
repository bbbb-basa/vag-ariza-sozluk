# -*- coding: utf-8 -*-
"""
sozluk.py - Sözlük, kaynak/doğrulama takibi ve güncelleme.
ariza_teshis_v5.py ile AYNI klasörde durmalıdır.
"""
import json
import os
import re
import urllib.error
import urllib.request

from dtc_veri import DTC_VARSAYILAN, VARSAYILAN_KAYNAK

try:
    KLASOR = os.path.dirname(os.path.abspath(__file__))
except NameError:
    KLASOR = os.getcwd()

SOZLUK_DOSYASI = os.path.join(KLASOR, "dtc_sozluk.json")
KULLANICI_DOSYASI = os.path.join(KLASOR, "kullanici_sozluk.json")
AYAR_DOSYASI = os.path.join(KLASOR, "ayarlar.json")
KAYNAK_DOSYASI = os.path.join(KLASOR, "kaynak_notlari.json")

KOD_DESENI = re.compile(r"^[PCBU][0-9A-F]{4}$")


SOZLUK = {"surum": 1, "kodlar": {}, "kullanici": {}, "notlar": {},
          "kaynaklar": {}, "varsayilan": VARSAYILAN_KAYNAK}


# ------------------------------------------------------- JSON YARDIMCILARI
def json_oku(yol, varsayilan):
    try:
        with open(yol, encoding="utf-8") as f:
            return json.load(f)
    except (OSError, ValueError):
        return varsayilan


def json_yaz(yol, veri):
    gecici = yol + ".tmp"
    with open(gecici, "w", encoding="utf-8") as f:
        json.dump(veri, f, ensure_ascii=False, indent=1, sort_keys=True)
    os.replace(gecici, yol)


# ---------------------------------------------------------------- SÖZLÜK
def sozluk_gecerli(veri):
    """İndirilen/okunan sözlüğün biçimini doğrular (kod çalıştırılmaz, sadece veri)."""
    if not isinstance(veri, dict):
        return False
    surum, kodlar = veri.get("surum"), veri.get("kodlar")
    if not isinstance(surum, int) or isinstance(surum, bool) or surum < 1:
        return False
    if not isinstance(kodlar, dict) or not 0 < len(kodlar) <= 50000:
        return False
    for kod, metin in kodlar.items():
        if not (isinstance(kod, str) and KOD_DESENI.match(kod)):
            return False
        if not (isinstance(metin, str) and 0 < len(metin) <= 200):
            return False
    return True


def sozluk_yukle():
    veri = json_oku(SOZLUK_DOSYASI, None)
    if not sozluk_gecerli(veri):
        veri = {"surum": 1, "kodlar": DTC_VARSAYILAN,
                "varsayilan_kaynak": VARSAYILAN_KAYNAK}
        json_yaz(SOZLUK_DOSYASI, veri)
    SOZLUK["surum"] = veri["surum"]
    SOZLUK["kodlar"] = veri["kodlar"]
    SOZLUK["varsayilan"], SOZLUK["kaynaklar"] = meta_ayikla(veri)
    kullanici = json_oku(KULLANICI_DOSYASI, {})
    SOZLUK["kullanici"] = kullanici if isinstance(kullanici, dict) else {}
    SOZLUK["notlar"] = {}
    notlar = json_oku(KAYNAK_DOSYASI, {})
    if isinstance(notlar, dict):
        for kod, bilgi in notlar.items():
            if KOD_DESENI.match(str(kod)) and kaynak_gecerli(bilgi):
                SOZLUK["notlar"][kod] = bilgi


def aciklama(kod):
    if kod in SOZLUK["kullanici"]:
        return SOZLUK["kullanici"][kod]
    return SOZLUK["kodlar"].get(kod, "Açıklama sözlükte yok (kodu araştırın)")


def kaynak_gecerli(o):
    return (isinstance(o, dict) and isinstance(o.get("kaynak"), str)
            and 0 < len(o["kaynak"]) <= 200
            and isinstance(o.get("dogrulandi"), bool))


def meta_ayikla(veri):
    """Sözlükteki kaynak bilgilerinden yalnızca biçimi doğru olanları alır."""
    varsayilan = veri.get("varsayilan_kaynak")
    if not kaynak_gecerli(varsayilan):
        varsayilan = VARSAYILAN_KAYNAK
    kaynaklar = {}
    ham = veri.get("kaynaklar")
    if isinstance(ham, dict):
        for kod, bilgi in ham.items():
            if KOD_DESENI.match(str(kod)) and kaynak_gecerli(bilgi):
                kaynaklar[kod] = bilgi
    return varsayilan, kaynaklar


def kaynak_bilgi(kod):
    """Kodun kaynağı ve doğrulama durumu. Sözlükte yoksa None."""
    if kod in SOZLUK["notlar"]:
        return SOZLUK["notlar"][kod]
    if kod in SOZLUK["kullanici"]:
        return {"kaynak": "Kullanıcı tarafından eklendi", "dogrulandi": False}
    if kod in SOZLUK["kaynaklar"]:
        return SOZLUK["kaynaklar"][kod]
    if kod in SOZLUK["kodlar"]:
        return SOZLUK["varsayilan"]
    return None


def sozluk_icerigi():
    return {"surum": SOZLUK["surum"], "kodlar": SOZLUK["kodlar"],
            "varsayilan_kaynak": SOZLUK["varsayilan"],
            "kaynaklar": SOZLUK["kaynaklar"]}


def dogrulama_notu(kodlar):
    if any(not (kaynak_bilgi(k) or {}).get("dogrulandi") for k in kodlar):
        print("\nNot: Bazı açıklamalar henüz doğrulanmadı "
              "(kaynak için Kod sorgula, 5).")


def sozluk_guncelle(sessiz=False):
    ayar = json_oku(AYAR_DOSYASI, {})
    adres = str(ayar.get("guncelleme_adresi", "")).strip()
    if not adres:
        if sessiz:
            return
        adres = input("Sözlük adresi (https://....json): ").strip()
        if not adres:
            print("İptal edildi.")
            return
    if not adres.lower().startswith(("http://", "https://")):
        if not sessiz:
            print("Adres http:// veya https:// ile başlamalı.")
        return
    try:
        with urllib.request.urlopen(adres, timeout=3 if sessiz else 10) as yanit:
            ham = yanit.read(2000000)
        yeni = json.loads(ham.decode("utf-8"))
    except (OSError, ValueError) as hata:
        if not sessiz:
            print("Güncelleme alınamadı (internet yok olabilir):", hata)
        return
    if not sozluk_gecerli(yeni):
        if not sessiz:
            print("İndirilen dosya geçerli bir sözlük değil, güncelleme yapılmadı.")
        return
    ayar["guncelleme_adresi"] = adres
    json_yaz(AYAR_DOSYASI, ayar)
    if yeni["surum"] <= SOZLUK["surum"]:
        if not sessiz:
            print("Sözlük zaten güncel (sürüm %d)." % SOZLUK["surum"])
        return
    eski = SOZLUK["surum"]
    json_yaz(SOZLUK_DOSYASI + ".yedek", sozluk_icerigi())
    SOZLUK["surum"], SOZLUK["kodlar"] = yeni["surum"], yeni["kodlar"]
    SOZLUK["varsayilan"], SOZLUK["kaynaklar"] = meta_ayikla(yeni)
    json_yaz(SOZLUK_DOSYASI, sozluk_icerigi())
    print("Sözlük güncellendi: sürüm %d -> %d (%d kod)."
          % (eski, yeni["surum"], len(yeni["kodlar"])))


def kod_ekle():
    kod = input("Kod (ör. P1234): ").strip().upper()
    if not KOD_DESENI.match(kod):
        print("Geçersiz kod biçimi (örnek: P0300).")
        return
    metin = input("Açıklama: ").strip()
    if not metin or len(metin) > 200:
        print("Açıklama boş olamaz ve 200 karakteri geçemez.")
        return
    kaynak = input("Kaynak (boş bırakabilirsiniz): ").strip()[:200]
    dogru = False
    if kaynak:
        dogru = input("Açıklamayı bu kaynaktan doğruladınız mı? (e/h): "
                      ).strip().lower() == "e"
    SOZLUK["kullanici"][kod] = metin
    SOZLUK["notlar"][kod] = {"kaynak": kaynak or "Kullanıcı tarafından eklendi",
                             "dogrulandi": dogru}
    json_yaz(KULLANICI_DOSYASI, SOZLUK["kullanici"])
    json_yaz(KAYNAK_DOSYASI, SOZLUK["notlar"])
    print("%s kaydedildi (güncellemelerde silinmez)." % kod)


def kaynak_dogrula():
    kod = input("Kod (ör. P0300): ").strip().upper()
    if kod not in SOZLUK["kodlar"] and kod not in SOZLUK["kullanici"]:
        print("Bu kod sözlükte yok. Önce 2 ile ekleyin.")
        return
    print("Şu anki açıklama:", aciklama(kod))
    kaynak = input("Kaynak (ör. SAE J2012, servis kitabı): ").strip()[:200]
    if not kaynak:
        print("Kaynak yazılmadan doğrulama kaydedilmez.")
        return
    dogru = input("Açıklamayı bu kaynakla karşılaştırıp doğruladınız mı? (e/h): "
                  ).strip().lower() == "e"
    SOZLUK["notlar"][kod] = {"kaynak": kaynak, "dogrulandi": dogru}
    json_yaz(KAYNAK_DOSYASI, SOZLUK["notlar"])
    print("%s kaydedildi: %s." % (kod, "doğrulandı" if dogru else "doğrulanmadı"))
    if not dogru:
        print("Açıklama yanlışsa 2 ile düzeltebilirsiniz.")


def dogrulanmamislari_listele():
    tum = sorted(set(SOZLUK["kodlar"]) | set(SOZLUK["kullanici"]))
    liste = [k for k in tum if not kaynak_bilgi(k)["dogrulandi"]]
    print("Doğrulanmamış kod sayısı: %d" % len(liste))
    gosterilen = liste[:160]
    for i in range(0, len(gosterilen), 8):
        print("  " + " ".join(gosterilen[i:i + 8]))
    if len(liste) > len(gosterilen):
        print("  ... (ilk %d kod gösterildi)" % len(gosterilen))


def adres_degistir():
    ayar = json_oku(AYAR_DOSYASI, {})
    print("Şu anki adres:", ayar.get("guncelleme_adresi") or "ayarlı değil")
    adres = input("Yeni adres (boş bırakırsanız değişmez): ").strip()
    if not adres:
        print("Değiştirilmedi.")
        return
    if not adres.lower().startswith(("http://", "https://")):
        print("Adres http:// veya https:// ile başlamalı.")
        return
    ayar["guncelleme_adresi"] = adres
    json_yaz(AYAR_DOSYASI, ayar)
    print("Adres kaydedildi. Şimdi 1 ile güncellemeyi deneyin.")


def sozluk_bilgi():
    ayar = json_oku(AYAR_DOSYASI, {})
    tum = set(SOZLUK["kodlar"]) | set(SOZLUK["kullanici"])
    dogru = sum(1 for k in tum if kaynak_bilgi(k)["dogrulandi"])
    print("Sözlük sürümü : %d" % SOZLUK["surum"])
    print("Kod sayısı    : %d (+ %d kendi kodunuz)"
          % (len(SOZLUK["kodlar"]), len(SOZLUK["kullanici"])))
    print("Doğrulanan    : %d / %d" % (dogru, len(tum)))
    print("Güncelleme adresi:", ayar.get("guncelleme_adresi") or "ayarlı değil")


def sozluk_menusu():
    print("\nSözlük: 1) Güncelle  2) Kod ekle/düzelt  3) Bilgi"
          "  4) Kaynak doğrula  5) Doğrulanmamışlar  6) Adresi değiştir  0) Geri")
    s = input("Seçim: ").strip()
    if s == "1":
        sozluk_guncelle()
    elif s == "2":
        kod_ekle()
    elif s == "3":
        sozluk_bilgi()
    elif s == "4":
        kaynak_dogrula()
    elif s == "5":
        dogrulanmamislari_listele()
    elif s == "6":
        adres_degistir()
