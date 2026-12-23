<div align="center">

<a href="https://plancheck.com.tr"><img src="docs/readme/kapak.jpg" alt="PlanCheck: arsadan teslim paftasına, tek projede" width="100%"></a>

<br>

**Mimari projeyi tarayıcıda kuran, çizen, sunan ve yönetmeliğe göre kontrol eden web ve masaüstü uygulaması.**

[![Canlı](https://img.shields.io/badge/canlı-plancheck.com.tr-E27A45?style=for-the-badge)](https://plancheck.com.tr)
[![Yardım](https://img.shields.io/badge/yardım-merkezi-6F7F96?style=for-the-badge)](https://plancheck.com.tr/help)

![Durum](https://img.shields.io/badge/durum-demo-E8A87C) ![.NET](https://img.shields.io/badge/.NET-9-7C6FA8) ![React](https://img.shields.io/badge/React-18-6FA8B8) ![TypeScript](https://img.shields.io/badge/TypeScript-5-6F8FB8) ![Electron](https://img.shields.io/badge/Electron-33-7F9AA8) ![Backend](https://img.shields.io/badge/backend-GridBase-D98A5F)

[Neler yapar](#neler-yapar) · [Ekranlar](#ekranlar) · [Mimari](#mimari) · [Yol haritası](#yol-haritası)

</div>

---

## Neler yapar

Bir proje, yedi sekme: **Çizim · Cephe · 3D · Sunum · Kontrol et · Kurallar · Proje**. Mimari modelli projede hepsi aynı modelden beslenir; planda taşınan duvar kesitte, görünüşte ve metrajda da taşınır.

<table>
<tr>
<td width="50%" valign="top">
<img src="docs/readme/sihirbaz.jpg" alt="Proje sihirbazı ve 3D maket">
<h3>Sihirbazla kur</h3>
Altı adım: Başla, Arsa, Bina, Planlar, Yerleşim, Kontrol ve üret. İmar bilgisi ve kat taslağından plan, kesit, görünüş, vaziyet, detay ve antet çıkar. Sağdaki maket cevaplarla birlikte değişir.
</td>
<td width="50%" valign="top">
<img src="docs/readme/cephe.jpg" alt="Cephe tasarımı sekmesi">
<h3>Cepheyi tasarla</h3>
Yüzeye tıkla; taş, ahşap, tuğla, panel ya da cam ver. Kaplama görünüş paftasına, kesitteki katman adına, 3D'ye ve m² metrajına geçer.
</td>
</tr>
<tr>
<td valign="top">
<img src="docs/readme/sunum.jpg" alt="Sunum paftası">
<h3>Müşteriye sun</h3>
Kaplanmış plan, 3D kesit, dış görünüş, oda içi, film ve internetsiz açılan gezinti. Görüntü kullanıcının bilgisayarında hesaplanır; istenirse müşteriye süreli canlı bağlantı verilir.
</td>
<td valign="top">
<img src="docs/readme/kurallar.jpg" alt="Projenin kuralları">
<h3>Yönetmeliğe göre kontrol et</h3>
DWG / DXF'ten mahal listesi, alanlar, TAKS, KAKS ve öteki ön kontroller; Excel ve PDF rapor. Belediyeye ya da projeye özel değer, dayanağıyla yazılır.
</td>
</tr>
</table>

### Çıkanlardan örnekler

| Renkli kesit | Renkli görünüş | Emsal hesabı |
|:---:|:---:|:---:|
| <img src="docs/readme/kesit.jpg" alt="Renkli A-A kesiti"> | <img src="docs/readme/gorunus.jpg" alt="Renkli ön görünüş"> | <img src="docs/readme/emsal.jpg" alt="Emsal hesabı paftası"> |

| 3D kat planı | Oda içi |
|:---:|:---:|
| <img src="docs/readme/kat-3d.jpg" alt="3D kat planı"> | <img src="docs/readme/salon.jpg" alt="Salon görüntüsü"> |

### Ayrıca

- **Çizim düzenleyici:** AutoCAD'e benzer komut satırı ve kısaltmalar, layer'lar, ölçü stilleri, referans, ölçekli vektör PDF çıktısı (`PLOT`).
- **Mimari mod:** duvar, kapı, pencere, merdiven, asansör, rampa, çatı, temel, arazi, istinat; çok bloklu projeler.
- **İç mekân:** tavan, aydınlatma, perde, kapı ve mobilya renkleri; mahal listesi paftası.
- **İncelemeler:** çizimin üstüne not, davet bağlantısı, rapor.
- **Çevrimdışı:** web uygulaması ve masaüstü internetsiz de açılır; kayıtlar bağlantı gelince yüklenir.

### Ne ücretsiz

Çizmek ve kaydetmek ücretsizdir. Hak üç işte düşer; her hafta bedava hak verilir. Sayılar Yönetim › Haklar'dan değişir.

| İş | Hak |
|---|:---:|
| Elle çizmek, kaydetmek, PDF / DWG indirmek | Ücretsiz |
| Sihirbaz çizimini ilk kez indirmek (Sunum dahil) | 5 |
| Elle çizilen projede Sunum dosyalarını ilk kez almak | 3 |
| Kontrol et › Hesapla (başarıyla bitince) | 1 |

> [!IMPORTANT]
> PlanCheck demo sürümündedir ve bir **ön hesap aracıdır**. Sonuçlar resmî onay süreçlerinin yerine geçmez; projenin kontrolü ve sorumluluğu müelliftedir.

## Ekranlar

| Ekran | Adres |
|---|---|
| Tanıtım | [`/landing`](https://plancheck.com.tr/landing) |
| Projeler | `/draw` |
| Proje sihirbazı | `/draw/wizard` |
| Proje (yedi sekme) | `/draw/:id` · `?tab=facade`, `3d`, `present`, `check`, `rules`, `project` |
| Projeye eklemeden çizim aç | `/cad` |
| İnceleme | `/reviews/:id` |
| Görselleştir (istek hazırlar; görsel servisi bağlı değil) | `/visualize` |
| Ayarlar: Kurallar, İncelemeler, Layer şablonları, Çevrimdışı | `/settings?tab=…` |
| Müşterinin açtığı gezinti (girişsiz) | `/view/:token` |
| Satın alımlar · Profil · Destek | `/purchase` · `/profile` · `/support` |
| Yardım merkezi (girişsiz de açılır) | [`/help`](https://plancheck.com.tr/help) |
| Yönetim (yalnız Admin) | `/admin` |

`/check`, `/projects`, `/start` ve `/documents` eski adreslerdir; yenilerine yönlenir.

## Mimari

```mermaid
flowchart LR
  W["web · React + Vite<br/>düzenleyici, sihirbaz, 3D, Sunum"]
  D["desktop · Electron"]
  A["PlanCheck.Api<br/>ASP.NET Core 9"]
  E["PlanCheck.Engine<br/>DWG okuma, kontroller, rapor"]
  M["PlanCheck.Wasm<br/>motorun tarayıcı hâli"]
  G[("GridBase<br/>kimlik, tablolar, dosyalar")]
  D --> W
  W -->|çizim, hesap, rapor| A
  W -->|giriş, proje, dosya| G
  W -.->|sıra uzunsa| M
  A --> E
  M --> E
  A -->|token, hak, kayıt| G
```

- **GridBase:** kullanıcılar, projeler, çizim dosyaları ve hak hareketleri burada; PlanCheck'in ayrı veritabanı yok.
- **PlanCheck.Api:** GridBase token'ını doğrular, çizimi imzalı linkten indirir, motoru çalıştırır, hakkı düşer. Bakiye kilidi ve hesap kuyruğu bellekte olduğu için **tek kopya** çalışır.
- **PlanCheck.Engine:** arayüzden bağımsız. Sıra uzadığında aynı motor WebAssembly olarak tarayıcıda çalışır; hak ve kayıt yine sunucudadır.
- **Çizim üretimi:** planlar, kesitler, görünüşler ve paftalar tarayıcıda, TypeScript ile modelden üretilir (`web/src/pages/Cad/bim`).
- **Kurallar veridir:** ölçü ve sınırlar `web/src/common/kurallar/liste.json` içindedir, koda yazılmaz.

| Parça | Teknoloji |
|---|---|
| Motor | C# / .NET 9, ACadSharp, NetTopologySuite, ClosedXML, QuestPDF, PdfPig |
| API | ASP.NET Core 9 |
| Arayüz | React 18, TypeScript, Vite, TanStack Query, reactstrap, Velzon |
| Çizim ve 3D | Kütüphanesiz canvas düzenleyici, three.js, three-gpu-pathtracer |
| Masaüstü | Electron (Mac, Windows, Linux) |

> [!NOTE]
> Kaynak kod kapalıdır; bu repo yalnız tanıtım içindir. Uygulamayı [plancheck.com.tr](https://plancheck.com.tr) adresinde deneyebilirsin.

## Yol haritası

- [x] Çizim düzenleyici, mimari mod, pafta kitabı, PLOT
- [x] Proje sihirbazı ve canlı 3D maket
- [x] Hak sistemi, çevrimdışı çalışma, masaüstü paketleri
- [x] Cephe tasarımı, iç mekân, mahal listesi paftası
- [x] Sunum, film, gezinti ve müşteri bağlantısı
- [ ] Kart ödemesi (iyzico) ve e-Arşiv fatura
- [ ] Doğrulanmamış yönetmelik değerlerinin resmî metinle karşılaştırılması
- [ ] Görselleştir için görsel servisi

---

<div align="center">

**[plancheck.com.tr](https://plancheck.com.tr)** · [Yardım merkezi](https://plancheck.com.tr/help) · [İletişim](https://plancheck.com.tr/contact)

</div>
