# YKS Pusula — Tasarım Belgesi

Tarih: 2026-12-13 · Durum: taslak, onay bekliyor
Çalışma adı: "YKS Pusula" (isim değiştirilebilir)

## 0. Aşamalar (güncelleme)

- **Aşama 1 — Prompt (şimdi):** Proje sahibinin kararıyla ilk etapta uygulama yok. Genç,
  hazır bir promptu kendi Claude sohbetine yapıştırır; Claude onunla konuşarak profilini,
  akademik durumunu ve makas analizini çıkarır, sonunda PDF'e dönüştürülebilir bir özet
  hazırlar. Genç PDF'i isterse kendisi gönderir. Dosya: `prompts/yks-pusula-prompt.md`.
  Sınırları: deneme geçmişi tek sohbette ya da özetin sonundaki "devam bloğu" ile taşınır;
  resmî veri yüklü değil, Claude rakam uydurmaz (web araması varsa kaynakla, yoksa
  "YÖK Atlas'tan kontrol et" der).
- **Aşama 2 — Modüler uygulama (sonra):** bu belgenin geri kalanında anlatılan yapı.
  Aşama 1'den öğrenilenlerle güncellenecek; builder kontrolü o zaman yapılacak.

## 1. Amaç ve neden

YKS'ye hazırlanan 18 yaşındaki gençlerin (ilk kullanıcılar: proje sahibinin yeğenleri)
**eğitim tercihi kararını kolaylaştıran**, yapay zekâ destekli bir araç.

Temel fikir: **hayal ile gerçek arasındaki makası kapatmak.** Makas iki yönlü açılabilir:

- **Hayal kapasitenin önünde:** genç tıp istiyor, denemeleri yetmiyor. Araç hayalinden
  *vazgeçirmez*; hedefe giden planı ve yanında alternatif yolları gösterir.
- **Kapasite hayalin önünde:** genç sayısalda çok güçlü ama işletme istiyor. Araç açık olan
  diğer kapıları ve onların nasıl bir hayata çıktığını görünür kılar. Karar yine gencindir.

"Dünya gerçeği" yalnızca taban sıralaması değildir. Asıl eksik, gencin bir bölümün **ne
olduğuna dair bilgisinin kısıtlı olması**: dört yıl ne okunur, mezunlar ne iş yapar,
istihdam ve gelir nasıldır, yapay zekâ çağında meslek nereye gider.

**Asıl ürün, gencin kendini tanımasıdır.** Araç tamamen gencindir; veriler yalnızca gencin
tarafında durur.

Kullanım süresi: yaklaşık 6 aylık hazırlık dönemi (Aralık 2026 → Haziran 2027 YKS).

## 2. Hedefler

1. **Konuşarak profil:** Claude (Sonnet 5.5) gençle sohbet ederek dört boyutu ölçer:
   - *Yatkınlık:* merak alanları, insan/sayı/el/fikirle çalışma eğilimi, akış hissi.
   - *Arzu:* ne istediği ve **neden** istediği (ilgi, statü, aile beklentisi…).
   - *Hayal:* 10 yıl sonrası, nasıl bir hayat.
   - *Maddi gerçeklik:* şehir dışına gidebilme, vakıf ücreti, okurken çalışma gereği vb.
   Profil tek seferlik değildir; genç sonradan sohbete dönüp güncelleyebilir.
2. **Akademik kapasite:** genç çözdüğü TYT/AYT denemelerinin sonuçlarını girer
   (fotoğraftan otomatik okuma veya elle). Araç ders/konu bazında güçlü-zayıf yanları,
   zaman içindeki eğilimi ve kalan sürede gerçekçi varılabilecek aralığı gösterir.
3. **Bölüm bilgisi:** her bölüm için iki ayrı türde bilgi, ekranda ayrı gösterilir:
   - *Ölçülmüş veri:* taban sıralama/puan, kontenjan, mezun istihdam ve gelir rakamları —
     resmî kaynaklardan, yılı belirtilerek.
   - *Yorum:* "yapay zekâ sonrası bu meslek" gibi kimsenin kesin bilmediği konular —
     Claude'un düşünce ortaklığı, açıkça "öngörü" diye etiketlenir.
4. **Makas analizi ve kazanımlar:** profil + kapasite + bölüm bilgisi birleşir. Çıktılar:
   - hedef(ler) ile mevcut durum arasındaki fark, somut kazanımlara çevrilmiş
     (ör. "Hedefin için AYT Matematikte ~8 net daha; en çok türev ve olasılıkta
     kaybediyorsun");
   - alternatif yollar (yakın bölümler, farklı şehir/üniversite, gencin fark etmediği
     güçlü yanlarına uyan bölümler);
   - her yeni denemeyle güncellenen tablo.
5. **Tercih listesi taslağı:** sınav yaklaştıkça/sonrasında tahmini sıralamaya göre
   "güvenli / hedef / hayal" sınıflandırması.
6. **PDF özet:** genç tek tuşla kendi profil ve durum özetini PDF olarak indirir;
   isterse kendisi (WhatsApp, e-posta vb.) aileye/dayısına gönderir.

## 3. Hedef olmayanlar (bu aşamada)

- Proje sahibinin veya ailenin gençlerin verisini görmesi. **Hiçbir merkezi panel yok.**
- Soru bankası, konu anlatımı, deneme çözdürme. Araç denemeyi *çözdürmez*, sonucunu okur.
- Ücretli API, sunucu, kendi veritabanımız.
- Mobil uygulama mağazası dağıtımı.

## 4. Karşı hedefler (teknik olarak çalışsa bile başarısızlık sayılır)

- Genci hayalinden **caydıran** ya da tek bir "doğru bölüm" dayatan bir ton.
- Uydurma rakam: Claude'un hafızasından gelen taban sıralaması, maaş, istihdam oranı.
  Ölçülmüş veri yalnızca yüklenmiş resmî veriden gelir; yoksa "veri yok" denir.
- Öngörünün kesin bilgi gibi sunulması.
- Gencin özel itiraflarının (maddi durum, aile baskısı, "aslında istemiyorum") gencin
  isteği dışında başkasına ulaşması.
- Ücretsiz hesabın günlük limitini birkaç tıklamada bitiren, her ekranda Claude çağıran
  bir tasarım.

## 5. Kısıtlar

- **Platform:** Claude içinde çalışan yayınlanmış sayfa (claude.ai artifact). Ücretsiz
  claude.ai hesapları dışarıdaki bir uygulamaya bağlanamaz (API ayrı ve ücretli; oturum
  bilgisini başka uygulamada kullanmak koşullara aykırı). Bu yüzden uygulama Claude'un
  içinde çalışır, yapay zekâ çağrıları **açan gencin kendi hesabından ve limitinden** gider.
- **Model:** Sonnet 5.5 istenir (`claude-sonnet-5-5`). Ücretsiz hesapta kullanılamazsa
  platform başka modele düşer; araç hangi modelin kullanıldığını sessizce gösterir.
- **Kullanım limiti:** ücretsiz hesap limiti düşüktür. Claude yalnızca değerli anlarda
  çağrılır: profil sohbeti, deneme fotoğrafı okuma, haftalık/deneme sonrası değerlendirme,
  bölüm yorumu. Hesaplamalar (net, eğilim, sıralama karşılaştırma) sayfa içinde, Claude'suz
  yapılır. Limit dolunca araç açıkça söyler ve yeniden denemeyi zorlamaz.
- **Veri gizliliği:** her gencin verisi platformun kişiye özel alanında (`data/users/<id>/`)
  durur; bu alan sayfa sahibinden de gizlidir.
- **Kaynak kod:** GitHub reposunda tutulur; gençler uygulamaya Claude bağlantısıyla erişir.
- **Dil:** arayüz ve Claude'un konuşması Türkçe; 18 yaşına uygun, samimi ama
  ciddiye alan bir ton.

## 6. Yaklaşımlar

| | Yol | Artı | Eksi |
|---|---|---|---|
| A | Tek HTML dosyası | En hızlı | Birkaç bin satırlık tek dosya; 6 ay geliştirmede içinden çıkılmaz, veri güncellemek kodu açmayı gerektirir |
| **B** | **Modüler web projesi → derlenip Claude'da tek bağlantı olarak yayınlanır** | **Modüller ayrı, sınanabilir; bölüm verisi ayrı dosyalarda, yıllık güncellenir** | **Bir derleme adımı var** |
| C | Uygulama yok; Claude Projesi + talimat/bilgi dosyaları | Neredeyse sıfır kod | Deneme takibi, grafik, 6 aylık ilerleme kaydı yok; kapasite zamanla ölçülemez |

**Seçilen: B.** Proje sahibi kodu kendisi sahiplenip geliştireceği ve araç 6 ay boyunca
büyüyeceği için. (Proje sahibi yolu açıkça seçmedi, kararı bana bıraktı; bu benim önerim.)

## 7. Kararlaştırılanlar

- Claude içi uygulama; her genç kendi hesabı ve kendi limitiyle kullanır.
- Profil, konuşarak çıkarılır (yatkınlık, arzu, hayal, maddi gerçeklik).
- Hayalden vazgeçirmeme; iki yönlü makas; alternatif yolları gösterme.
- Ölçülmüş veri ile yorum ayrımı.
- Proje sahibi veri görmez; genç özeti PDF olarak kendisi gönderir.

## 8. Benim kararlarım (onayında düzeltilebilir)

- **Ekranlar (sekmeler):** Ben (profil sohbeti) · Denemeler · Bölümler · Makas (analiz ve
  kazanımlar) · Özet/PDF.
- **Deneme girişi:** önce fotoğraf (Claude görsel okuma) → genç okunan netleri onaylar /
  düzeltir → kaydedilir. Elle giriş her zaman mümkün. Yayınevi formatları farklı olduğu
  için fotoğraf okuma "öneri"dir, gencin onayı olmadan kaydedilmez.
- **Sesle konuşma:** profil sohbetinde dikte (konuşarak yazma) seçeneği.
- **Paylaşma:** PDF dışında hiçbir paylaşım yok. PDF, gencin cihazında üretilir.
- **Bölüm verisi kapsamı:** önce lisans programları (tüm üniversiteler) için son 3 yıl
  taban sıralama/puan ve kontenjan; istihdam/gelir verisi bölüm (meslek alanı) düzeyinde.
- **Teknoloji:** TypeScript + Vite; arayüz kütüphanesi yapıcıya bırakıldı (küçük ve sade
  tercih edilmeli). Derlenen dosyalar çok dosyalı artifact olarak yayınlanır.
- **Sınav tarihi:** ayarlanabilir; varsayılan ÖSYM'nin açıkladığı 2027 YKS tarihi.

## 9. Doğrulanması gereken risk (kod yazmadan önce)

Sayfanın sahibi proje sahibi olacak; gençler ayrı ücretsiz kişisel hesaplardan açacak.
**Bu gençlerin, sahibin paylaştığı sayfada kendi özel alanlarına veri yazabildiği ve
`sample` (Claude çağrısı) ile kendi limitlerini kullanabildiği doğrulanmalı.** İlk adım
küçük bir deneme sayfası: kaydet/oku + tek Claude çağrısı + fotoğraf okuma; bir yeğenin
hesabıyla denenir.

Olmazsa yedek plan: her genç sayfanın kendi kopyasını kendi hesabında yayınlar (sahibi
kendisi olur); repo bunu bir komutla/talimatla kolaylaştırır.

## 10. Yapıcıya bırakılanlar

- Veri modeli ve depolama şeması (platformun kişiye özel db alanı içinde).
- Claude'a giden talimatların (prompt) metni ve yapısı; profil sohbetinin akışı ve
  sorulacak soruların tasarımı (ilgi envanteri mantığından ilham alınabilir, ama test gibi
  değil sohbet gibi hissettirmeli).
- Resmî veri kaynaklarının tespiti, indirilmesi ve dönüştürülmesi (YÖK Atlas, ÖSYM,
  mezun istihdam istatistikleri). Her rakamın kaynağı ve yılı veride saklanmalı.
- Grafik ve PDF kütüphaneleri, görsel tasarım.
- Test stratejisi (hesaplama mantığı birim testleriyle sınanmalı: net hesabı, eğilim,
  sıralama karşılaştırma, güvenli/hedef/hayal sınıflandırma).
