# YKS Pusula 🧭

Hayalin ile gerçekler arasındaki makası kapatmana yardım eden bir yapay zekâ rehberi.
Kendi ücretsiz Claude hesabınla kullanırsın. Konuştukların yalnızca senin hesabında
kalır, kimse görmez.

## Ne işe yarar?

- Konuşarak **neye yatkın olduğunu, ne istediğini ve neden istediğini** çıkarır.
- Deneme sonuçlarını **somut kazanımlara** çevirir: "Hedefin için şu konuda şu kadar net."
- Aklındaki bölümlerin **gerçekte ne olduğunu** gösterir: ne okunur, mezunlar ne iş yapar,
  istihdam nasıl, yapay zekâ çağında nereye gidiyor.
- Hayalinden vazgeçirmez. Hedefine giden yolu ve alternatif yolları gösterir.
- Sonunda sana bir **özet PDF** verir. İstersen kendin paylaşırsın.

## Nasıl kullanılır?

### İlk sohbet (20-30 dakika)
1. [claude.ai](https://claude.ai) adresinde kendi hesabınla oturum aç ve **yeni sohbet** başlat.
2. [`prompts/tek-parca-prompt.md`](prompts/tek-parca-prompt.md) dosyasını aç. İki çizgi
   (`---`) arasındaki metnin tamamını kopyala, sohbete yapıştır ve gönder.
3. Soruları cevapla. İstemediğin soruyu "geç" diyerek atlayabilirsin.
4. Son 2-3 denemenin sonuç kâğıdını hazır tut. Fotoğrafını da gönderebilirsin.
5. Sonunda özetini PDF olarak kaydet.

### Sonraki sohbetler (her yeni denemeden sonra)
1. Yeni sohbet aç ve promptu yine yapıştır.
2. Hemen ardından son özetindeki **`=== YKS PUSULA DEVAM ===`** bloğunu yapıştır.
3. Yeni deneme sonucunu ver. Kazanımların güncellenir ve yeni özetini alırsın.

> **Daha ayrıntılı sürüm:** [`yks-pusula-prompt.md`](prompts/yks-pusula-prompt.md) ve
> konu listelerini içeren [`kazanim-haritasi.md`](prompts/kazanim-haritasi.md) birlikte
> kullanılır (dosyayı sohbete ekleyip promptu yapıştırırsın).

## İpuçları

- Ücretsiz hesabın **mesaj limiti** var. Limit dolarsa birkaç saat sonra aynı sohbete
  dönüp devam et.
- Claude rakam verirken `[VERİ: kaynak, yıl]` ya da `[YORUM]` yazar. **[YORUM] bir
  tahmindir.** Taban sıralamalarını her zaman [YÖK Atlas](https://yokatlas.yok.gov.tr)
  üzerinden kendin de kontrol et.
- Dürüst ol. Bu sohbetin amacı seni sınamak değil, **kendini tanımana** yardım etmek.

---

*Proje yapısı:* `prompts/` gençlerin kullandığı dosyalar · `docs/` tasarım notları
(2. aşama: Claude içinde çalışan uygulama).
