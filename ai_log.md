**Bu dosya, web-projesi (Ortak Gider Takipçisi) projesinde yapay zekanın nerede, nasıl ve ne kadar kullanıldığını kayıt altına alır.**
	
*Kullanılan araç:	claude.ai 
*Kullanım tarihi:	15.10.2026
*Proje	web: ortak harcamaları takip eden web uygulaması
*Kullanım amacı:	prototip kodu


** Soru - Cevap Kayıtları

#** 1. Proje problemi
**Sorduğum soru:**
> bana günlük hayattan bir problemden bahset

**Verilen cevap:**
Yapay zeka web ile çözülebilecek 5 problem önerdi: ortak giderleri takip edememek, ders ve ödev tarihlerini kaçırmak, yemek israfı, çalışma zamanını verimsiz kullanmak ve yemekhane menüsüne ulaşamamak. Kendi yaşadığım bir sıkıntıyı seçmemi önerdi.

**Nasıl kullandım:** Listeden ortak gider takibini seçtim.

### 3. Prototip
**Sorduğum soru:**
> bahsettiğin bu özellikleri yapabilecek misin

**Verilen cevap (özet):**
Evet, tek dosyalık `index.html` ile yapılabileceğini söyledi. Kişi ekleme, harcama ekleme, kişi başı pay hesabı, borç durumu ve silme/düzenleme özelliklerini sayıp, bunun giriş sistemi ve veritabanı olmayan bir prototip olacağını belirtti.

**Nasıl kullandım:** Verilen `index.html` dosyasını repoya yükledim ve GitHub Pages ile yayınladım.

### 4. GitHub Pages
**Sorduğum soru:**
> save atmama izin vermiyor

**Verilen cevap (özet):**
Save butonunun gri olmasının Pages'in zaten açık ve kayıtlı olduğunu gösterdiğini, sitenin `2kalayci.github.io/web-projesi/` adresinde açılacağını söyledi.

**Nasıl kullandım:** Adresi açıp sayfanın çalıştığını kontrol ettim.

!!Yapmamda yardım ettiği kodları gözden geçirdim hangisinin ne işe yaradığını öğrendim ve bildiklerimle değiştirebileceğim şeyleri değiştirdim.
Ayrıca her satıra öğrenmek amaçlı "/**/" ile küçük notlar hangisinin ne işe yaradığını belirttim. !!

**Test ettiklerim:**
* 2-3 kişi ekleyip birkaç harcama girdim, sonuçlar doğru çıktı.
* Elle hesapladığım sonuçla karşılaştırdım.
* Düzenleme ve silme çalışıyor.
* Sayfayı yenileyince veriler duruyor.
* Telefonda / dar ekranda açıp baktım.
* Kodu olduğu gibi kullandım.

**Kodun mantığı**
Her kişinin bakiyesi = ödediği toplam tutar − kişi başı pay. Pozitifse alacaklı, negatifse borçludur.
Kişi başı pay = toplam harcama ÷ kişi sayısı.
Kim kime ödeyecek: En çok borçlu kişi, en çok alacaklı kişiye ödeme yapar. Biri sıfırlanınca sıradakine geçilir. Böylece hesap en az ödemeyle kapanır.

**Önem verdiğim şeyler**
Uygulama harcamaları herkes arasında eşit böler. Farklı pay oranları desteklenmiyor.
Veriler sadece kullanıcının tarayıcısında tutulur, sunucu veya giriş sistemi yoktur.
Yapay zekanın yazdığı kodu körü körüne kullanmadım, çalıştırıp sonuçları kontrol ettim.
Yapay zeka hata yapabilir. Bu yüzden hesaplama sonuçlarını elle de doğruladım.

**Yapay zekayı yardımcı araç olarak kullandım. Çıktıları okudum, test ettim ve projeye kendi kararlarımla uyarladım.**



# AI Kullanım Kaydı (ai_log.md)

## Genel Bilgi
- **Kullanılan yapay zekâ aracı:** Claude (Anthropic)
- **Proje:** web-projesi (harcama takip sitesi)
- **Repo:** https://github.com/2kalayci/web-projesi
- **Canlı site:** https://2kalayci.github.io/web-projesi/
- **Tarih:** 11.12.2026
- **Bu haftanın görevi:** Siteye arama, sıralama ve filtreleme özellikleri eklemek; bunu GitHub'da issue, branch, commit ve Pull Request ile yönetmek.

---

## Kayıt 1: Hocanın ders anlatımını anlama

**AI'dan ne istedim:**
Hocanın ders kaydının yazıya dökülmüş metnini Claude'a verdim. Hocanın benden tam olarak ne istediğini anlamadığım için şu an hangi aşamada olduğumu ve ne yapmam gerektiğini sordum.

**AI ne cevap verdi:**
Claude metindeki istekleri bir kontrol listesine çevirdi:
- GitHub hesabını VS Code'a bağlamak
- Siteye arama, sıralama ve filtre eklemek
- GitHub'da issue'lar açmak ve bunları branch'e bağlamak
- Değişiklikleri commit edip push etmek
- ai_log.md dosyasını güncellemek
- Gelecek hafta hocaya göstermek

Benim yaptıklarımı bu listeyle karşılaştırdı. Issue, branch, commit ve push kısımlarının tamam olduğunu, ai_log ile README güncellemesi ve merge işleminin kaldığını söyledi.

**Ben ne kadarını kullandım:**
Listeyi kendi kontrol listem olarak kullandım. Hocanın metnini kendim de okudum. Claude'un söylediklerini hocanın anlattıklarıyla karşılaştırdım.

---

## Kayıt 2: Pull Request #13 ve issue numaraları

**AI'dan ne istedim:**
GitHub'da açtığım Pull Request #13'ün ekran görüntüsünü Claude'a gösterdim. Daha önce başka bir sohbette aldığım cevabı da yapıştırıp bu cevapta benden ne istendiğini sordum.

**AI ne cevap verdi:**
Claude cevabı adım adım açıkladı. Asıl istenen şey, merge etmeden önce commit mesajındaki "Closes #4, #5, #6" numaralarının doğru issue'lara denk gelip gelmediğini kontrol etmemdi. Sonra Issues sayfasının ekran görüntüsünü gösterdim. Claude şunu fark etti: açık issue'larım aslında #9 (arama kutusu), #10 (tutara göre sıralama), #11 (ödeyene göre filtreleme) ve #12 (README ve ai_log) idi. Yani commit mesajındaki numaralar yanlıştı. Merge edersem benim issue'larım kapanmayacak, eski issue'larla karışıklık olacaktı.

Claude iki çözüm önerdi:
1. PR açıklamasına `Closes #9, closes #10, closes #11` yazmak
2. Merge sonrası issue'ları elle kapatmak

**Ben ne kadarını kullandım:**
Numaraların yanlış olduğunu Claude'un uyarısıyla fark ettim. Önerilen iki çözümden birini kendim seçmedim. Issue'ları PR'ın sağ tarafındaki **Development** bölümünden #9, #10, #11 olacak şekilde elle bağladım.

---

## Kayıt 3: Issue'ları branch / PR ile ilişkilendirme

**AI'dan ne istedim:**
Hoca issue'ların branch ile ilişkilendirilmesini istemişti. Issue'larımı bağlamak için ne yapmam gerektiğini sordum.

**AI ne cevap verdi:**
Claude, bağlantının iki yoldan kurulabileceğini anlattı. Birincisi commit mesajı veya PR açıklamasına `Closes #numara` yazmak. İkincisi PR sayfasında sağdaki Development bölümünden issue seçmek. Bağlantı doğru kurulduysa merge edince issue'ların otomatik "Closed" olacağını söyledi. Merge sonrası Issues sekmesinden bunu kontrol etmemi önerdi.

**Ben ne kadarını kullandım:**
Development bölümünü kullandım, issue'lar PR'a bağlandı. Issues listesinde #9, #10, #11 ve #12'nin yanında PR bağlantısı simgesi (1) görünüyor.

---

## Kayıt 4: Branch kontrolü

**AI'dan ne istedim:**
VS Code'da hangi branch'te çalıştığıma nasıl bakacağımı sordum.

**AI ne cevap verdi:**
VS Code penceresinin sol alt köşesinde dal simgesiyle branch adının yazdığını söyledi. Oradaki ada tıklayınca branch listesinin açıldığını ve buradan branch değiştirebileceğimi anlattı. Source Control sekmesinde de branch adının görülebileceğini ekledi. Merge sonrasında `main` branch'ine geçip Pull yapmam gerektiğini de söyledi.

**Ben ne kadarını kullandım:**
- Sol alttan branch adını kontrol ettim (`arama-filtre-siralama`).
- Merge sonrası `main`'e geçip Pull yaptım.

---

## Kayıt 5: ai_log.md dosyasını hazırlama

**AI'dan ne istedim:**
ai_log.md dosyasını nasıl dolduracağımı sordum, yardım istedim.

**AI ne cevap verdi:**
Claude bir taslak hazırladı. Test sonuçlarını ve benim yaptıklarımı uydurmak yerine bunları kendim doldurmamı söyledi. Hocanın istediği üç şeyin net olması gerektiğini vurguladı: AI'dan ne istedim, AI ne cevap verdi, ben ne kadarını kullandım.

**Ben ne kadarını kullandım:**
Taslağı temel aldım, kendi yaptıklarımı ve test sonuçlarımı kendim ekledim.

---

## Siteyi test etme

Canlı sitede (https://2kalayci.github.io/web-projesi/) Ctrl+F5 ile yenileyip denediklerim:

| Özellik | Ne denedim | Sonuç |
|---|---|---|
| Arama kutusu | [Ne yazdın? Örn: "market"] | [Ne oldu?] |
| Tutara göre sıralama | [Artan/azalan denedin mi?] | [Ne oldu?] |
| Ödeyene göre filtre | [Hangi kişiyi seçtin?] | [Ne oldu?] |
| Üçünü birlikte | [Arama + filtre aynı anda?] | [Ne oldu?] |

---

## Genel Değerlendirme

Yapay zekâ bu hafta özellikle Git ve GitHub sürecinde işimi kolaylaştırdı. En faydalı olduğu an, commit mesajındaki yanlış issue numaralarını fark etmemi sağlamasıydı. Bunu kendim kontrol etmeseydim yanlış issue'lar kapanmaya çalışacaktı. Cevapları olduğu gibi kabul etmedim; numaraları kendim Issues sekmesinden kontrol ettim, bağlantıyı kendim kurdum, siteyi kendim test ettim.

**Yapay zekâ ne yaptı:** Hocanın isteklerini listeledi, hatayı fark etti, adımları açıkladı, log taslağı hazırladı.
**Ben ne yaptım:** Kodu yazdırıp projeye ekledim, issue'ları açtım ve bağladım, commit ve push attım, test ettim.

---

# Yönetim Paneli (24.12.2026)

- **Araç:** Claude (claude.ai)
- **AI'dan ne istedim:** Mevcut projeme CRUD işlemleri yapılabilen, localStorage kullanan bir yönetim paneli eklemesini istedim.
- **AI ne cevap verdi:** `admin.html` dosyasını yazdı. `index.html` içine panel bağlantısı, kategori/tarih/not gösterimi ve verileri yenileme kodu ekledi. README'deki özellik listesini güncelledi.
- **Ben ne kadarını kullandım:** [kendin doldur]
- **Test sonuçlarım:** [kendin doldur]
