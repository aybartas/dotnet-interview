[← AZ-900 İçindekiler](README.md) · [📝 Deneme sınavı](5-practice-exam/quiz.md) · [Sınav stratejisi](5-practice-exam/README.md)

## ⚡ AZ-900 Cheat Sheet: Tüm Sınav Tek Sayfada

> 14 konunun özü tek sayfada. Her konu aynı sırayla ilerler: **kavram → kural → karşılaştırma → sınav tetikleyicisi**. Sınavdan önceki gün baştan sona oku; emin olmadığın satırda başlığın altındaki **📖 Konu** linkine dön.
>
> **Okuma anahtarı:** ⭐ en sık sorulan · 🔥🔥🔥 / 🔥🔥 / 🔥 konunun çalışma önceliği ([nasıl hesaplandı?](#hangi-konudan-kaç-soru-çıkar)) · 🎯 o konunun en sık soru kalıpları · → C1.x ilgili konu · ✅ doğru / ❌ yanlış · ⚠️ tuzak · 🔑 tablolarında sol sütun senaryoda göreceğin **ifade**, sağ sütun **cevap**.
>
> **Sınav:** 40-60 soru, **İngilizce** · 45-60 dk · geçme puanı **700 / 1000** · multiple choice, multiple answer, Yes/No, hot area (cümle tamamlama), drag and drop (eşleştirme), senaryo serisi ("Does this meet the goal?") · yanlış cevaba ceza yok · müfredat: *skills measured as of July 20, 2026*.

**Hızlı geçiş:** [🗺️ Harita](#sınav-haritası) · [🎯 Öncelik](#hangi-konudan-kaç-soru-çıkar) · **Alan 1:** [C1.1](#c11-bulut-modelleri-ve-fiyatlandırma) · [C1.2](#c12-bulutun-faydaları) · [C1.3](#c13-iaas-paas-saas-serverless) · **Alan 2:** [C1.4](#c14-temel-mimari) · [C1.5](#c15-compute-ve-vm) · [C1.6](#c16-uygulama-barındırma) · [C1.7](#c17-ağ) · [C1.8](#c18-storage) · [C1.9](#c19-kimlik-ve-erişim) · [C1.10](#c110-güvenlik) · **Alan 3:** [C1.11](#c111-maliyet-yönetimi) · [C1.12](#c112-yönetişim-ve-uyumluluk) · [C1.13](#c113-yönetim-ve-dağıtım-araçları) · [C1.14](#c114-monitoring-araçları) · **Son tekrar:** [Sayılar](#ezberlenecek-sayılar) · [Karışan çiftler](#karıştırılan-çiftler) · [Doğru/yanlış](#doğru-mu-yanlış-mı) · [🇬🇧 İngilizce ifadeler](#sınavın-diliyle-tetikleyiciler) · [Taktik](#sınav-taktiği)

---

### Sınav haritası

```text
AZ-900  (geçme 700/1000)                        tahmini soru (45 soruluk sınavda)
│
├─ ALAN 1  BULUT KAVRAMLARI .................... %25-30 · ~12
│   ├─ C1.1  shared responsibility · public/private/hybrid       ~6  🔥🔥🔥
│   │        CapEx → OpEx · pay-as-you-go / reservation / spot
│   ├─ C1.2  HA · scalability/elasticity · reliability            ~3  🔥🔥
│   │        predictability · security/governance · manageability
│   └─ C1.3  IaaS → PaaS → SaaS · serverless                      ~3  🔥🔥🔥
│
├─ ALAN 2  MİMARİ VE SERVİSLER ................. %35-40 · ~17  ← en ağır alan
│   ├─ C1.4  region · zone · pair · sovereign · MG → sub → RG     ~4-5 🔥🔥🔥
│   ├─ C1.5  VM + gerekli kaynaklar · deallocate · avset · VMSS   ~1-2 🔥
│   ├─ C1.6  App Service · ACI / Container Apps / AKS · Functions ~1-2 🔥
│   │        · AVD
│   ├─ C1.7  VNet · peering · DNS · VPN / ExpressRoute · endpoint ~2  🔥🔥
│   ├─ C1.8  Blob/Files/Queue/Table/Disk · LRS…RA-GZRS · tier     ~4  🔥🔥🔥
│   ├─ C1.9  Entra ID/DS · SSO/MFA/passwordless · B2B · CA · RBAC ~3  🔥🔥
│   └─ C1.10 Zero Trust · defense in depth · Defender for Cloud   ~2  🔥🔥
│
└─ ALAN 3  YÖNETİM VE YÖNETİŞİM ................ %30-35 · ~15  ← hedef başına en yoğun
    ├─ C1.11 maliyet faktörleri · Calculator ↔ Cost Mgmt · tag    ~4  🔥🔥🔥
    ├─ C1.12 Policy · lock · Purview                              ~3  🔥🔥🔥
    ├─ C1.13 portal · Cloud Shell · CLI/PowerShell · Arc · ARM    ~5  🔥🔥🔥
    └─ C1.14 Advisor · Service Health · Monitor                   ~3  🔥🔥
```

---

### Hangi konudan kaç soru çıkar?

Microsoft yalnızca **alan** ağırlıklarını yayımlıyor; konu bazında oran vermiyor. Haritadaki soru sayıları bir **tahmindir**: her alanın ağırlık ortası, o alandaki resmî hedef (bullet) sayısına bölündü ve ~45 soruluk bir sınava uygulandı. Gerçek sınavda her konudan ±1-2 sapma normaldir. 🔥 sayısı bu tahmine ek olarak konunun **başka konuların sorularına ne sıklıkla karıştığını** da hesaba katar. C1.3 ve C1.12 bu yüzden ~3 soruya rağmen 🔥🔥🔥 aldı. Deneme sınavı kaynakları da aynı konuları öne çıkarıyor.

**Tahminden çıkan 4 ders**

1. **Alan 3 en yoğun alan.** Alan 3'te resmî hedef başına **~1 soru** düşüyor, Alan 1'de ~0,8, Alan 2'de yalnızca **~0,6**. Yönetim araçlarının her maddesi (Policy, lock, Arc, ARM, Advisor, Service Health…) neredeyse kesin bir soru demek.
2. **Alan 2 geniş ama sığ.** Compute, uygulama barındırma ve ağ konularının her birinden 1-2 soru çıkar. Bu konularda derin yapılandırma değil, **"bu senaryoya hangi servis?"** eşleştirmesi yeter.
3. **Tek başına en çok soru getiren kavram: shared responsibility.** Deneme sınavı kaynakları 3-5 soru bekliyor; üstelik IaaS/PaaS/SaaS ve güvenlik sorularının içine de gömülür.
4. **Soruların çoğu "hangi servis/araç?" ayrımıdır.** Aşağıdaki yedi "süper konu" birden çok konuda tekrar tekrar sorulur. Sınavdan önceki son saatini bunlara ayır.

**Süper konular** (birden çok konuda soru getirenler)

1. **Shared responsibility** → C1.1, C1.3, C1.10
   - Veri, cihaz, hesap/kimlik **her zaman sende**; fiziksel katman **her zaman Microsoft'ta**; OS IaaS'ta sende.
2. **"Hangi araç?" üçlüleri** → C1.9, C1.11, C1.12, C1.14
   - **RBAC ↔ Policy ↔ Lock**: kim ↔ nasıl ↔ silinsin mi
   - **Pricing Calculator ↔ Cost Management**: tahmin ↔ gerçekleşen
   - **Advisor ↔ Service Health ↔ Monitor**: öneri ↔ Azure'un sağlığı ↔ kendi telemetrin
3. **Dayanıklılık merdiveni** → C1.4, C1.5, C1.8
   - Raf → availability set · datacenter → zone / ZRS · bütün region → region pair / GRS · felakette okuma → RA-
4. **Kapsam ve miras** → C1.4, C1.9, C1.12
   - MG → subscription → RG → resource; RBAC, Policy ve lock miras kalır, **tag kalmaz**; "birçok subscription" → management group.
5. **"En az yönetim yükü"** → C1.3, C1.6
   - Hazır uygulama → SaaS · kendi kodun → PaaS/serverless · OS kontrolü → IaaS.
6. **Kimlik üçlüsü** → C1.9, C1.10
   - SSO (giriş sayısı) ↔ MFA (kimliğin gücü) ↔ Conditional Access (koşula göre karar).
7. **Faydayı senaryodan bulma** → C1.2
   - "Otomatik" → elasticity · "kesintisiz" → HA · "toparlandı" → reliability · "uyum" → governance.

**Çalışma önceliği** (zamanın kısıtlıysa bu sırayla)

- **🔥🔥🔥 Mutlaka:** C1.1 · C1.3 · C1.4 · C1.8 · C1.11 · C1.12 · C1.13. Bunlar sınavın kabaca **üçte ikisi**.
- **🔥🔥 Önemli:** C1.2 · C1.7 · C1.9 · C1.10 · C1.14.
- **🔥 Senaryo eşleştirmesi yeter:** C1.5 · C1.6. Her servisin "ne zaman?" cümlesini bil, ayrıntıya girme.

---

### Alan 1: Bulut kavramları (%25-30)

#### C1.1 Bulut modelleri ve fiyatlandırma

📖 [Konu](1.1-cloud-computing-models-pricing/README.md) · 📝 [Quiz](1.1-cloud-computing-models-pricing/quiz.md)

> **🔥🔥🔥 · ~6 soru · Alan 1'in en ağır konusu.** 🎯 Sık çıkan kalıplar:
> - **Shared responsibility Yes/No tablosu** ("In SaaS, the customer is responsible for…"). Sınavın tek başına en çok soru getiren kavramı.
> - **"Which cloud model should you use?"**: veri yerinde + bulut ölçeği → hybrid · birden çok sağlayıcı → multicloud · tek kuruma ayrılmış tam kontrol → private.
> - **CapEx ↔ OpEx sınıflandırması** (cümle tamamlama): "Buying servers is an example of [answer choice]" → CapEx.
> - **Consumption-based modelin faydaları** (çoklu seçim): no upfront cost · pay only for what you use · stop paying when you delete. Tuzak şık: "fixed monthly cost".
> - **Fiyat modeli ↔ iş yükü:** değişken → pay-as-you-go · sabit 7/24 → reservation · kesilebilir toplu iş → spot.
> - **Serverless tanımı** resmî müfredatta bu başlığın altındadır; ayrıntısı C1.3'te.

**Cloud computing** = sunucu, depolama, ağ, veritabanı ve yazılım hizmetlerinin **internet üzerinden, ihtiyaç anında, kullandığın kadar ödeyerek** alınması. Donanımı sen almaz, kurmaz, bakımını yapmazsın.
**NIST'in 5 niteliği:** on-demand self-service · broad network access · resource pooling (multi-tenant) · rapid elasticity · measured service.

**Shared responsibility model** ⭐ (`Sen` = müşteri · `P` = paylaşımlı · `MS` = Microsoft)

| Katman | On-prem | IaaS | PaaS | SaaS |
|---|---|---|---|---|
| Bilgi ve veri | Sen | **Sen** | **Sen** | **Sen** |
| Cihazlar (mobil, PC) | Sen | **Sen** | **Sen** | **Sen** |
| Hesaplar ve kimlikler | Sen | **Sen** | **Sen** | **Sen** |
| Kimlik/directory altyapısı | Sen | Sen | P | P |
| Uygulamalar | Sen | Sen | P | MS |
| Ağ kontrolleri | Sen | Sen | P | MS |
| İşletim sistemi | Sen | Sen | MS | MS |
| Hypervisor, fiziksel host/ağ/datacenter | Sen | **MS** | **MS** | **MS** |

Tabloyu ezberlemek yerine üç kural yeter:

1. **Veri, cihazlar, hesaplar ve kimlikler her modelde müşteride**, SaaS'ta bile. MFA'yı açmak, şifre politikası ve kimin neye erişeceği senin işin.
2. **Fiziksel altyapı ve hypervisor bulutta her zaman Microsoft'ta.**
3. **Aradakiler modele göre kayar:** IaaS → PaaS → SaaS yönünde sorumluluk Microsoft'a geçer. Örneğin OS IaaS'ta sende, PaaS'ta Microsoft'ta. **Paylaşımlı** = platformu Microsoft işletir, doğru yapılandırmak senin işin.

**Bulut modelleri**

- **Public:** sağlayıcının çok kiracılı altyapısı · CapEx yok, dakikalar içinde başlarsın, ölçek sınırsıza yakın · fiziksel katmanda kontrolün yok.
- **Private:** tek kuruluşa ait altyapı (kendi datacenter'ı veya ayrılmış barındırma) · tam kontrol ve sıkı uyumluluk · donanım maliyeti ve ölçek sınırı kurumda. ⚠️ Azure'daki ayrı bir subscription private cloud **değildir**.
- **Hybrid:** public ve private birlikte, aralarında bağlantıyla · hassas veri yerinde kalır, esnek yük bulutta çalışır · tipik biçimleri: **cloud bursting** (taşan yük buluta), kademeli taşıma, bulutta DR kopyası.
- **Multicloud:** birden çok public cloud (Azure + AWS). Hybrid ile aynı şey değildir. Hepsini tek yerden yönetmek → **Azure Arc** (→ C1.13).
- **Veri egemenliği:** veri belirli bir coğrafyada kalmalı → o coğrafyadaki region · kurumun fiziksel kontrolünde kalmalı → hybrid · ABD kamu kurumu → sovereign region (Azure Government).

**CapEx ↔ OpEx** ⭐

| | CapEx | OpEx |
|---|---|---|
| Ne? | **Baştan** yapılan, fiziksel altyapıya büyük sabit yatırım | **Dönem dönem** yapılan, kullanıma göre değişen harcama |
| Örnek | Sunucu, bina, jeneratör almak | Bulut aboneliği, aylık hizmet bedeli |
| Muhasebe | Varlık; amortisman yıllara yayılır | O dönemin gideri |
| Risk | Fazla alırsan para boşta kalır, az alırsan kapasite yetmez | Kontrolsüz kullanımda fatura sürprizi |

Bulut harcamayı **CapEx'ten OpEx'e** kaydırır. **Consumption-based model:** ön yatırım yok, kullanılmayan kapasiteye ödeme yok, kaynağı silince ödeme durur. ⚠️ OpEx maliyetin **türüdür**, maliyetin düşük olduğu anlamına gelmez.

**Fiyatlandırma modelleri**

- **Pay-as-you-go:** taahhüt yok; saniye, saat, işlem veya GB başına ödersin. Ne zaman: değişken yük, deneme.
- **Reservation / savings plan:** 1 veya 3 yıllık **taahhüt** karşılığı büyük indirim; kullanmasan da ödersin. Ne zaman: 7/24 çalışan **sabit** yük.
- **Spot:** Azure'un boştaki kapasitesi, en büyük indirimle. Azure kapasiteye ihtiyaç duyunca VM **kesilir** (eviction). Ne zaman: kesintiye dayanıklı toplu iş, render, CI.
- **Free tier / ücretsiz hesap** öğrenme içindir. **Dev/test fiyatı** (Visual Studio aboneleri) yalnızca üretim dışı ortamlar içindir.
- İndirim oranları (reservation'da "en fazla %72", spot'ta "en fazla %90") pazarlama rakamıdır. Sınav oranı değil, **hangi modelin hangi iş yüküne uyduğunu** sorar.

**🔑 Senaryo → cevap**

| İfade | Cevap |
|---|---|
| "MFA / şifre politikası / kullanıcı erişimi kimin sorumluluğu?" | Her modelde **müşteri** (tuzak: SaaS'ta "Microsoft") |
| "OS yamaları kimin?" | IaaS → **müşteri** · PaaS/SaaS → **Microsoft** |
| "Fiziksel güvenlik / donanım kimin?" | Bulutta **her zaman Microsoft** |
| "Bulut modelleri içinde en çok sorumluluk müşteride" | **IaaS** |
| "Veri kurumda kalmalı ama ölçek gerekiyor" | **Hybrid** (tuzak: private) |
| "Birden çok bulut sağlayıcısı" | **Multicloud** (tuzak: hybrid) |
| "Donanım almadan, ön yatırımsız" | **OpEx / consumption-based** |
| "Yıllarca 7/24 çalışacak sabit yük için en ucuz" | **Reservation / savings plan** (tuzak: spot) |
| "Kesintiye dayanıklı toplu iş için en ucuz" | **Spot** |

#### C1.2 Bulutun faydaları

📖 [Konu](1.2-cloud-benefits/README.md) · 📝 [Quiz](1.2-cloud-benefits/quiz.md)

> **🔥🔥 · ~3 soru.** 🎯 Sık çıkan kalıplar:
> - **Senaryodan fayda bulma** (cümle tamamlama veya eşleştirme): "The ability to automatically add resources when demand increases is [answer choice]" → elasticity.
> - **HA ↔ scalability ↔ elasticity ↔ reliability** ayrımı. Anahtar kelimeler: "kesintisiz", "otomatik", "toparlandı".
> - **Predictability'nin iki yüzü:** maliyet (bütçe, tahmin) ve performans (autoscale).
> - **Security ↔ governance:** "uyum / standart / denetim" geçiyorsa cevap governance.

Resmî hedef faydaları dört çift halinde sayar: HA & scalability · reliability & predictability · security & governance · manageability. Sınav tanım sormaz, **senaryodan faydayı** buldurur.

**🔑 Senaryo → fayda**

| İfade | Fayda |
|---|---|
| "Bir datacenter düştü, hizmet **kesintisiz devam etti**" · "uptime / çalışma süresi hedefi" · "tek arıza noktası yok" | **High availability** |
| "Kapasite **eklenebilir/azaltılabilir**" · "daha büyük VM'e geçti" | **Scalability** (vertical) |
| "VM **sayısı** artırıldı" | **Scalability** (horizontal) |
| "Yük artınca **otomatik** büyüdü, azalınca küçüldü" | **Elasticity** |
| "Bölgesel felaketten sonra **toparlandı**" · "başka bölgeden devam etti" | **Reliability** (DR) |
| "Gelecek ayın faturası **tahmin edilebildi**" | **Predictability** (maliyet) |
| "Kullanıcı arttı ama yanıt süresi **değişmedi**" | **Predictability** (performans) |
| "Yamalar sağlayıcıda" · "DDoS koruması" · "tehditlere karşı" | **Security** |
| "Regülasyona/standarda **uyum**" · "uyumsuz kaynak tespiti" · "denetim" | **Governance** |
| "Portal, CLI, API ile yönetim" | **Manageability** (*in* the cloud) |
| "Şablonla dağıtım, izleme, uyarı, otomatik ölçek" | **Manageability** (*of* the cloud) |

```text
Scale UP / down    (vertical)    [VM] → [VM+++]         daha GÜÇLÜ · üst sınır, restart
Scale OUT / in     (horizontal)  [VM] → [VM][VM][VM]    daha ÇOK   · stateless uygulama
Elasticity = bunların yüke göre OTOMATİK yapılması (autoscale)
```

- **HA** bir çalışma süresi **hedefidir** (%99,9, %99,99). Ona ulaşmanın yolu **yedekliliktir**: birden çok instance ve zone. Tek büyük VM HA sağlamaz.
- **Reliability** arızadan toparlanmaktır. **Disaster recovery** bunun büyük felaket halidir: ikinci bir region'dan devam etmek.
- **Predictability** iki yüzlüdür: **performans** (autoscale, HA) ve **maliyet** (Pricing Calculator, Cost Management).
- **Security** = kontrol düzeyini seçebilmek (IaaS'ta tam kontrol, PaaS/SaaS'ta yamalar sağlayıcıda) + altyapı koruması · **Governance** = kurallara ve regülasyona uyum.
- **Araçlar:** HA → zone, availability set, VMSS · elasticity → autoscale · reliability → region pair, GRS · governance → Policy, management group, Purview · manageability → Monitor, ARM template, portal.
- ⚠️ Senaryoda "otomatik" kelimesi yoksa cevap **scalability**, varsa **elasticity**.

#### C1.3 IaaS, PaaS, SaaS, serverless

📖 [Konu](1.3-service-types-iaas-paas-saas/README.md) · 📝 [Quiz](1.3-service-types-iaas-paas-saas/quiz.md)

> **🔥🔥🔥 · ~3 soru + shared responsibility sorularının içinde.** 🎯 Sık çıkan kalıplar:
> - **"Which cloud service type…?"**: "minimize administrative effort" (en az yönetim) ↔ "full control over the OS" (tam kontrol).
> - **Servis → tür eşleştirmesi** (sürükle-bırak): VM → IaaS · App Service, Azure SQL Database → PaaS · Microsoft 365 → SaaS.
> - **Sorumluluk sorusu:** "In PaaS, who is responsible for patching the OS?" → Microsoft.
> - **Serverless:** "pay only when the code runs" · "event-driven" → Azure Functions.

| | IaaS | PaaS | SaaS |
|---|---|---|---|
| Ne kiralarsın? | Altyapı | Platform | Hazır uygulama |
| Sen ne yönetirsin? | OS ve üstü | Kod + veri | Kullanıcı + ayar |
| Kontrol | ★★★ en çok | ★★ | ★ en az |
| Yönetim yükü | ★★★ en çok | ★★ | ★ en az |
| Pizza 🍕 | Hamur al, evde pişir | Eve sipariş | Restorana git |

- **IaaS:** Virtual Machines, VM Scale Sets, VNet, Managed Disks, **VM'de SQL Server** · kullanım: lift-and-shift, hızlı açılıp silinen test/dev, legacy veya özel yazılım, HPC.
- **PaaS:** App Service, **Azure SQL Database**, Container Instances, Functions · kullanım: web/API geliştirme, analitik.
- **SaaS:** Microsoft 365, Dynamics 365, Outlook.com · kullanım: e-posta, ofis, CRM/ERP. ⚠️ Bunlar Azure servisi değildir, ama sınavda SaaS örneği olarak geçer.
- **Serverless** (PaaS'ın alt türü): sunucu **vardır**, ama sağlanması, ölçeklenmesi ve yönetimi sağlayıcıdadır. Olay tetiklemeli çalışır, **sıfıra** kadar ölçeklenir, çağrı + çalışma süresi kadar ödersin (boşta ücret yok). Bedeli cold start ve süre sınırı. Örnekler: **Azure Functions**, Azure Container Apps.

```text
Karar sırası (ilk "evet"te dur):
1) Hazır uygulama var mı?                       → SaaS
2) Kendi kodun olayla/aralıklı mı çalışıyor?    → Serverless (Functions)
3) Kendi kodun var, OS'a ihtiyaç yok mu?        → PaaS (App Service, SQL Database)
4) OS/ağ üzerinde tam kontrol, aynen taşıma?    → IaaS (VM)
```

**🔑 Senaryo → cevap**

| İfade | Cevap |
|---|---|
| "OS'a **tam erişim**" · "özel sürücü/yazılım kurulacak" · "**değiştirmeden** taşı" | **IaaS** |
| "Geliştiriciler yalnızca **koda** odaklansın" · "OS yaması yok" | **PaaS** |
| "**En az** yönetim yükü" + hazır uygulama | **SaaS** |
| "**En az** yönetim yükü" + kendi kodunu çalıştırma | **PaaS / serverless** |
| "Yalnızca kod **çalışırken** öde" · "olaya tepki olarak çalış" | **Serverless** |
| "SQL" kelimesi | Tek başına türü belirlemez: **VM'de SQL Server = IaaS** · **Azure SQL Database = PaaS** |

---

### Alan 2: Azure mimarisi ve servisleri (%35-40)

#### C1.4 Temel mimari

📖 [Konu](2.1-core-architecture/README.md) · 📝 [Quiz](2.1-core-architecture/quiz.md)

> **🔥🔥🔥 · ~4-5 soru · Alan 2'nin en ağır konusu.** 🎯 Sık çıkan kalıplar:
> - **"Hangi arızaya karşı?"**: datacenter → availability zone · bütün region → region pair · raf/bakım → availability set.
> - **Hiyerarşi ve kapsam:** "assign a policy to multiple subscriptions" → management group.
> - **Resource group Yes/No tablosu:** RG'ler iç içe olamaz · bir kaynak tek RG'dedir · RG'deki kaynaklar farklı region'larda olabilir · RG silinince içindekiler de silinir.
> - **Subscription = faturalama + erişim sınırı.** "Why create multiple subscriptions?" → ortam, faturalama, kota.
> - **Region pair ve sovereign region gerçekleri:** aynı coğrafya, sıralı güncelleme, öncelikli kurtarma · Azure Government, Azure China (21Vianet).

```text
FİZİKSEL                               MANTIKSAL (yönetim hiyerarşisi)
Geography (ör. Europe)                 Microsoft Entra tenant
└─ Region pair: North ↔ West Europe    └─ Root management group (tenant başına 1)
   └─ Region: West Europe                 └─ Management group (≤ 6 seviye)
      └─ Availability zone 1 · 2 · 3         └─ Subscription
         └─ Datacenter(lar)                     └─ Resource group
                                                   └─ Resource (VM, VNet, storage…)
```

```text
Hangi arızaya karşı?  ⭐
Raf / donanım / planlı bakım   → Availability SET     (aynı datacenter içinde)   → C1.5
Datacenter (zone) çöktü        → Availability ZONE    (aynı region içinde)
Bütün region felakete uğradı   → REGION PAIR / ikinci region
```

**Fiziksel yapı**

- **Datacenter** müşteri tarafından **seçilemez**. **Region** = düşük gecikmeli ağla bağlı bir veya daha çok datacenter; Azure'da 60'tan fazla region var. Servis uygunluğu ve fiyat region'a göre değişir. **Global** servisler region seçmez (Entra ID, Azure DNS).
- **Region seçim kriterleri:** kullanıcıya yakınlık (gecikme) · veri ikametgâhı/regülasyon · servis/VM boyutu uygunluğu · fiyat · dayanıklılık (zone desteği, eşleşik bölge).
- **Availability zone** ⭐ = region içinde fiziksel olarak ayrı, **bağımsız güç, soğutma ve ağa** sahip datacenter grubu. Zone destekleyen region'da **en az 3** zone var; ama her region zone desteklemez. Kullanım biçimleri: **zonal** (kaynağı sen bir zone'a sabitlersin: VM, disk, public IP) veya **zone-redundant** (platform zone'lar arasında çoğaltır: ZRS, zone-redundant SQL DB). Zone yedekliliği ek maliyet getirir.
- **Region pair** ⭐ = aynı coğrafyada, birbirinden en az ~300 mil (~480 km) uzak iki region. Bölgesel felakette biri **öncelikli kurtarılır** · planlı güncellemeler **sırayla** uygulanır · GRS ikincil kopyası buradadır · veri coğrafya içinde kalır. Bazı eşleşmeler **tek yönlüdür** (West India → South India); bazı yeni region'ların **eşi yoktur**.
- **Sovereign region:** **Azure Government** (ABD kamu kurumları; yalnızca taranmış ABD personeli işletir) · **Azure China** (Microsoft değil **21Vianet** işletir).

**Mantıksal yapı**

- **Resource group** ⭐ = kaynakların mantıksal kabı. Kural: **"birlikte silinecek olanlar birlikte durur"** (aynı yaşam döngüsü).
  - Her kaynak **tam olarak bir** RG'dedir. RG'ler **iç içe olmaz**.
  - Kaynak başka bir RG'ye, hatta başka bir subscription'a **taşınabilir**.
  - RG'nin konumu yalnızca meta verisinin tutulduğu yerdir; içindeki kaynaklar **farklı region'larda** olabilir.
  - **RG silinirse içindeki her şey silinir** (önlem → C1.12 lock).
- **Subscription** = faturalama ve erişim sınırı (**billing boundary + access control boundary**). Birden çok subscription açma nedenleri: ortam (dev/test/prod), organizasyon, faturalama, **kota/limit**. Türleri: free, pay-as-you-go, Visual Studio, EA, MCA, CSP. Bir hesabın birden çok subscription'ı olabilir; her subscription **tek bir** Entra tenant'a güvenir.
- **Management group** = subscription'ları gruplar, kaynak içermez. Ona atanan Policy ve RBAC **tüm alt subscription'lara miras kalır**. Tenant başına **1 root**; root ve subscription hariç **≤ 6 seviye**; dizin başına **≤ 10.000** MG; her MG ve subscription'ın **tek** ebeveyni olur.
- **Kapsam ve miras** (geniş → dar): management group → subscription → resource group → resource. Bir kuralı mümkün olan **en geniş uygun kapsama bir kez** ata.
  - Miras **alınır:** RBAC ✅ · Policy ✅ · Lock ✅
  - Miras **alınmaz:** **Tag ❌**
- **Azure Resource Manager (ARM):** portal, CLI, PowerShell ve SDK'dan gelen **her** istek ARM'dan geçer (→ C1.13).

**🔑 Senaryo → cevap**

| İfade | Cevap |
|---|---|
| "Bir **datacenter** arızasına karşı koru, aynı region'da kal" | **Availability zone** (tuzak: region pair) |
| "Bütün bir **region**'ın felaketine karşı koru" | **Region pair** / ikinci region |
| "Planlı güncellemeler iki bölgeye aynı anda uygulanmasın" | **Region pair** |
| "ABD kamu kurumu, ayrı ve uyumlu bulut" | **Azure Government** (sovereign) |
| "Politikayı/rolü **birden çok subscription**'a tek seferde uygula" | **Management group** (tuzak: RG) |
| "Kaynakları yaşam döngüsüne göre grupla, birlikte sil" | **Resource group** |
| "Departman başına **ayrı fatura**" | **Subscription** (maliyet tag'le de ayrılır) |
| "Hiyerarşiyi sırala" | MG → subscription → RG → resource |
| "Region seçmeden kullanılan servis" | Global servisler: **Entra ID, Azure DNS** |

#### C1.5 Compute ve VM

📖 [Konu](2.2-compute-virtual-machines/README.md) · 📝 [Quiz](2.2-compute-virtual-machines/quiz.md)

> **🔥 · ~1-2 soru.** 🎯 Sık çıkan kalıplar:
> - **Availability set ↔ zone ↔ VMSS:** "planned maintenance" → update domain · "automatically scale" → VMSS.
> - **VM için gerekli olan / olmayan kaynak** ("Which resource is NOT required…?").
> - **Deallocate ve ücret:** "stop paying for compute" → stopped (deallocated).

**Azure VM** (IaaS): donanım almadan kiralanan sanal sunucu. OS'tan yukarısı (yama, yazılım, yedek) senin sorumluluğunda. Ne zaman: OS'a tam kontrol gerektiğinde, lift-and-shift'te, test/dev ortamında, datacenter'ı buluta genişletirken.

**Bir VM için gereken kaynaklar** ⭐

- **Zorunlu çekirdek:**
  - **Boyut (SKU):** aileler B/D genel amaçlı · F compute · E/M bellek · L storage · N GPU · H HPC. Sonradan değiştirilebilir (genellikle yeniden başlatma gerekir).
  - **Image:** Windows Server, Ubuntu… Marketplace'ten veya kendi özel imajın.
  - **OS diski:** managed disk (Standard HDD, Standard SSD, Premium SSD, Ultra).
  - **VNet + subnet**.
  - **NIC:** VM'i subnet'e bağlar, private IP taşır.
- **İsteğe bağlı:**
  - **Public IP:** prod'da genellikle verilmez.
  - **Veri diskleri**.
  - **NSG:** SSH 22 / RDP 3389'u internete açık bırakma.
- ⚠️ "VM için **gerekli olmayan** hangisi?" sorusunda cevap: public IP, App Service plan, Function App gibi şıklar.

**VM durumu ve ücret** ⭐

| Durum | Compute ücreti | Disk ücreti |
|---|---|---|
| Running | 💰 var | 💰 var |
| Stopped (OS içinden kapatıldı / `az vm stop`) | 💰 **var**, donanım hâlâ ayrılmış | 💰 var |
| **Stopped (deallocated)** (portalda *Stop*) | ✅ **yok** | 💰 var (+ statik public IP) |
| Silindi | yok | Disk/IP ayrıca silinmediyse 💰 sürer |

**Availability set ↔ zone ↔ scale set**

- **Availability set**, "aynı rafta olmasınlar". Tek datacenter içinde korur.
  - **Fault domain** = ortak güç ve ağ anahtarını paylaşan **raf**; en çok **3** tane.
  - **Update domain** = planlı bakımda birlikte yeniden başlatılan grup; Azure bunları **sırayla** günceller. Varsayılan **5**, en çok **20**.
  - Ek ücreti yok. VM set'e yalnızca **oluşturulurken** yerleştirilir.
- **Availability zone**, "aynı binada olmasınlar". Datacenter arızasına karşı korur. Microsoft yeni dağıtımlarda zone'ları önerir.
- **VM Scale Set (VMSS)**, "yüke göre çoğalsınlar". Aynı yapılandırmadaki VM'leri **tek kaynak** gibi yönetir.
  - Metriğe veya zamana göre **otomatik** scale out/in yapar.
  - Zone ve fault domain'lere yayılabilir; **1.000**'e kadar VM taşır.
  - Set'in kendisi ücretsizdir. ⚠️ VMSS kendi başına HA değildir, **ölçek** aracıdır.
- **Diğer tasarruf yolları:** reservation, spot, Azure Hybrid Benefit, otomatik kapatma (auto-shutdown), doğru boyutlandırma (→ C1.11).

**🔑 Senaryo → cevap**

| İfade | Cevap |
|---|---|
| "Planlı bakımda tüm VM'ler aynı anda yeniden başlamasın" | **Availability set** (update domain) |
| "Raf/donanım arızası tüm VM'leri etkilemesin, aynı datacenter" | **Availability set** (fault domain) |
| "Datacenter arızasına karşı koru" | **Availability zone** |
| "Talebe göre VM sayısı **otomatik** artsın" | **VM Scale Set** |
| "Aynı yapılandırmadaki yüzlerce VM'i tek kaynak gibi yönet" | **VM Scale Set** |
| "Kullanılmayan VM için compute ücreti ödeme" | **Deallocate** (tuzak: OS'tan kapatmak) |
| "OS üzerinde tam kontrol" | **VM** (tuzak: App Service) |

#### C1.6 Uygulama barındırma

📖 [Konu](2.3-app-hosting-containers-functions-avd/README.md) · 📝 [Quiz](2.3-app-hosting-containers-functions-avd/quiz.md)

> **🔥 · ~1-2 soru.** Derinlik değil, senaryo eşleştirmesi sorulur. 🎯 Sık çıkan kalıplar:
> - **Senaryoya servis:** web app, OS yönetimi yok → App Service · olay tetiklemeli kısa kod → Functions · tek container → ACI · orkestrasyon → AKS · uzaktan masaüstü → AVD.
> - **Container ↔ VM:** "OS'u sanallaştırır, saniyede açılır" → container.
> - **AVD multi-session:** birden çok kullanıcı aynı Windows VM'i paylaşır.

```text
OS tam kontrol / özel yazılım / lift-and-shift        → Virtual Machines (C1.5)
Uzaktan Windows masaüstü veya uygulama                 → Azure Virtual Desktop
Kısa, olay tetiklemeli kod (timer, queue, blob, HTTP)  → Azure Functions
OS yönetmeden web uygulaması / API                     → App Service
Container:
  tek container, hızlı, orkestrasyon yok               → Container Instances (ACI)
  mikroservis, serverless, sıfıra ölçek                → Container Apps
  çok sayıda container, tam Kubernetes kontrolü        → AKS
```

- **App Service** (PaaS): web app, API app, mobil backend, WebJobs barındırır.
  - Platformlar: .NET, Java, Node.js, Python, PHP; Windows ve Linux; container da çalıştırır.
  - Yerleşik özellikler: otomatik OS ve runtime yaması, autoscale, özel domain + TLS, yerleşik kimlik doğrulama.
  - ⭐ **App Service plan = ücretlendirilen compute birimi** (katman + instance sayısı). Aynı plandaki uygulamalar kaynakları paylaşır. Katmanlar: Free/Shared → Basic → Standard → Premium → Isolated.
- **Container ↔ VM:**
  - VM **donanımı** sanallaştırır: her VM'de tam OS, GB'larca boyut, dakikalarda açılış.
  - Container **işletim sistemini** sanallaştırır: host çekirdeğini paylaşır, MB'larca boyut, saniyelerde açılış, her yerde aynı çalışır.
- **ACI:** tek container en basit yoldan çalışır; saniye bazında ücret; **orkestrasyon ve otomatik ölçek yok**.
- **Container Apps:** serverless container. Sıfıra ölçeklenir; HTTP ingress, trafik bölme ve revizyonlar sunar; Kubernetes karmaşıklığını gizler.
- **AKS:** yönetilen Kubernetes. Control plane Microsoft'ta, node'lar (VM'ler) senin aboneliğinde. En fazla kontrolü verir, en fazla bilgiyi ister.
- **Functions:** HTTP, timer, queue ve blob gibi **tetikleyicilerle** çalışır; otomatik ölçeklenir. Serverless planlarda çağrı + süre kadar ödersin, boşta ücret yok. Cold start ve süre sınırı vardır, uzun süren işler için uygun değildir.
  - Functions = olaya tepki veren **kısa kod** · App Service = **sürekli** çalışan web/API.
- **Azure Virtual Desktop (AVD):** bulutta masaüstü ve uygulama sanallaştırma; her cihazdan (Windows, macOS, iOS, Android, tarayıcı) bağlanılır.
  - **Windows 11/10 Enterprise multi-session:** birden çok kullanıcı **aynı VM'i** paylaşır.
  - Kimlik Entra ID üzerinden; MFA ve Conditional Access uygulanabilir. Veri cihazda değil **bulutta** kalır.
  - Oturum host'ları senin aboneliğindeki VM'lerdir.

**🔑 Senaryo → cevap**

| İfade | Cevap |
|---|---|
| "Web uygulaması/API, **OS yönetmeden**, otomatik yama ve autoscale" | **App Service** |
| "App Service'te ne ücretlendirilir?" · "aynı compute'u paylaşan uygulamalar" | **App Service plan** |
| "**Tek bir container**'ı hızlıca, VM/orkestratör yönetmeden" | **Container Instances** |
| "**Binlerce container**, orkestrasyon, Kubernetes" | **AKS** |
| "Serverless container, mikroservis, **sıfıra ölçek**" | **Container Apps** |
| "**Zamanlayıcıyla** / kuyruk mesajıyla / dosya yüklenince çalışan kısa kod" | **Azure Functions** |
| "Her cihazdan Windows masaüstü, veri cihazda kalmasın" | **Azure Virtual Desktop** |
| "Birden çok kullanıcı aynı VM'de Windows 11 oturumu" | AVD **multi-session** |

#### C1.7 Ağ

📖 [Konu](2.4-networking/README.md) · 📝 [Quiz](2.4-networking/quiz.md)

> **🔥🔥 · ~2 soru.** 🎯 Sık çıkan kalıplar:
> - **VPN Gateway ↔ ExpressRoute** (konunun en klasik sorusu): "does not traverse the public internet" → ExpressRoute · "encrypted over the internet" → VPN.
> - **Peering Yes/No:** Microsoft omurgasından geçer ✅ · geçişlidir ❌ · gateway gerekir ❌.
> - **Private endpoint:** "access a PaaS service by using a private IP address" · "disable public access".
> - **Azure DNS:** kayıtları barındırır, domain **satmaz**.

```text
Laptop  ── Point-to-site VPN ──┐
Ofis    ══ Site-to-site VPN ═══╡  internet üzerinden, ŞİFRELİ tünel (VPN Gateway)
DC      ━━ ExpressRoute ━━━━━━━┥  ÖZEL hat, internete çıkmaz (varsayılan şifresiz)
                               ▼
                           [VNet A] ◄── peering ──► [VNet B]     (Microsoft omurgası)
                               │                    A↔B + B↔C ≠ A↔C (geçişli değil)
                               └─ private endpoint (özel IP) → Storage / SQL (public erişim kapalı)
```

- **VNet:** Azure'da izole, özel ağ.
  - **Tek region**'dadır (o region'ın zone'larına yayılır) ve tek subscription'a aittir.
  - Adres alanı CIDR ile verilir (`10.0.0.0/16`). Bağlanacağı ağlarla **çakışmamalıdır**.
  - Yetenekleri: izolasyon/segmentasyon · internet iletişimi · Azure kaynakları arası iletişim · on-prem ile iletişim · trafik yönlendirme ve filtreleme.
- **Subnet:** VNet'i web / uygulama / veri gibi segmentlere böler. Defense in depth'in **ağ** katmanıdır (→ C1.10).
- **Private IP:** yalnızca VNet içinden (ve peering/VPN/ER ile bağlı ağlardan) erişilir; dinamik veya statik. **Public IP:** internetten erişilir; isteğe bağlı, ayrı bir kaynaktır, VM silinse bile ücretlenmeye devam edebilir.
- **VNet peering** ⭐: iki VNet'i **Microsoft omurgası** üzerinden bağlar; trafik internete çıkmaz, gateway gerekmez.
  - Aynı region'da **regional**, farklı region'larda **global** peering.
  - **İki yönlü** tanımlanır (yalnız bir yön tanımlıysa durum `Initiated` kalır) ve **geçişli değildir**.
  - Adres alanları çakışmamalı. Farklı subscription ve hatta farklı tenant'taki VNet'ler de peering yapabilir.
  - Peering'in kendisi değil, üzerinden geçen **veri transferi** ücretlidir.
- **Azure DNS:** domain'lerin DNS kayıtlarını **barındırır**, domain **satmaz** (domain bir registrar'dan alınır).
  - Anycast ile en yakın ad sunucusu yanıt verir.
  - RBAC, activity log ve resource lock ile yönetilir.
  - **Private DNS zone** = VNet içinde, internete kapalı isim çözümleme.
- **VPN Gateway:** internet üzerinden **IPsec/IKE ile şifreli** tünel. **S2S** = ofis ağı ↔ VNet · **P2S** = tek cihaz ↔ VNet.
- **ExpressRoute:** bir bağlantı sağlayıcısı üzerinden **özel** hat; trafik public internete çıkmaz.
  - Faydaları: yüksek bant genişliği, öngörülebilir gecikme; Microsoft 365'e de bağlanır.
  - ⚠️ Varsayılan olarak **şifreli tünel değildir**. Pahalıdır, kurulumu haftalar sürer.
- **Public endpoint ↔ private endpoint:**
  - Public endpoint: servisin internete açık adresi.
  - **Private endpoint** (Private Link): PaaS servisine VNet'ten **özel IP** ile erişim. Trafik Microsoft ağında kalır, servisin **public erişimi kapatılabilir**.
  - DNS: servis adı private DNS zone ile özel IP'ye çözülür (`privatelink.blob.core.windows.net`).

| | VPN Gateway | ExpressRoute |
|---|---|---|
| Trafik nereden geçer? | Public internet, **şifreli** | **Özel hat**, internete çıkmaz |
| Kurulum | Hızlı | Sağlayıcı sözleşmesi, haftalar |
| Performans | İnternete bağlı, değişken | Yüksek, öngörülebilir |
| Maliyet | Düşük | Yüksek |
| Tipik kullanım | Küçük ofis, geliştirici (P2S) | Büyük veri, kritik hybrid, regülasyon |

**🔑 Senaryo → cevap**

| İfade | Cevap |
|---|---|
| "On-prem ↔ Azure, **internetten geçmeyen**, özel, yüksek bant genişlikli" | **ExpressRoute** |
| "On-prem ↔ Azure, **şifreli**, internet üzerinden, ucuz" | **VPN Gateway (site-to-site)** |
| "Tek geliştiricinin dizüstünden VNet'e" | **Point-to-site VPN** |
| "İki Azure VNet'ini Microsoft omurgası üzerinden bağla" | **VNet peering** |
| "Farklı region'lardaki iki VNet" | **Global VNet peering** |
| "Kaynakları ağda gruplayıp ayrı kurallar uygula" | **Subnet** (segmentasyon) |
| "DNS kayıtlarını Azure'da barındır, RBAC ile yönet" | **Azure DNS** |
| "VNet içinde özel isim çözümleme" | **Private DNS zone** |
| "PaaS'a **özel IP** ile, trafik Microsoft ağında, public erişim kapalı" | **Private endpoint** (Private Link) |

#### C1.8 Storage

📖 [Konu](2.5-storage/README.md) · 📝 [Quiz](2.5-storage/quiz.md)

> **🔥🔥🔥 · ~4 soru.** 🎯 Sık çıkan kalıplar:
> - **Redundancy merdiveni** (en çok sorulan): datacenter arızası → ZRS · bölgesel felaket → GRS · ikisi birden → GZRS · "felakette de okuyabilmeliyim" → RA-.
> - **Access tier seçimi:** "infrequently accessed, kept for 30 days" → Cool · "rarely accessed, can tolerate hours of latency" → Archive · ⚠️ Archive'dan hemen okunmaz.
> - **Servis eşleştirmesi:** dosya paylaşımı (SMB) → Files · görsel/video/yedek → Blob · mesaj → Queue · NoSQL → Table · VM diski → Disks.
> - **Taşıma aracı:** komut satırı → AzCopy · grafik → Storage Explorer · sürekli senkron → File Sync · değerlendir + taşı → Migrate · offline / TB'larca → Data Box.
> - **Hesap türü Yes/No:** Premium yalnızca LRS/ZRS · varsayılan seçim Standard GPv2.

**Storage account:** adı **3–24 karakter**, yalnızca küçük harf ve rakam, Azure genelinde benzersiz. Her servis bu adla bir endpoint alır: `https://<ad>.blob.core.windows.net`. Veri varsayılan olarak şifrelidir.

- **Blob:** nesne, yani yapılandırılmamış veri (görsel, video, yedek, log, statik site). Hiyerarşi: account → **container** → blob. Üç türü var:
  - **Block blob** en yaygın türdür; access tier'lar bu türde kullanılır.
  - **Append blob** yalnızca sona ekleme yapar (log).
  - **Page blob** 512 B'lık sayfalarla rastgele okuma/yazma yapar (VM diskleri).
- **Azure Files:** tam yönetilen **SMB** (Premium'da NFS) dosya paylaşımı. Ağ sürücüsü olarak bağlanır, birden çok VM paylaşır.
- **Queue:** basit mesaj kuyruğu (mesaj **≤ 64 KB**).
- **Table:** NoSQL anahtar-değer deposu.
- **Disks:** VM'e bağlanan **blok** depolama (managed disk). VM silinse bile ayrı bir kaynak olarak kalır.
- **Hesap türleri:**
  - **Standard general-purpose v2:** varsayılan seçim. Blob, Files, Queue, Table'ı ve **tüm** redundancy seçeneklerini destekler; HDD tabanlıdır.
  - **Premium** (block blobs / file shares / page blobs): SSD tabanlı, düşük gecikme, ⚠️ **yalnızca LRS/ZRS**.

**Redundancy** ⭐

```text
LRS      [Region A: tek datacenter, 3 kopya]
ZRS      [Region A: Zone1 · Zone2 · Zone3]
GRS      [Region A: LRS]   ~~asenkron~~>   [Pair B: LRS]    = 6 kopya
GZRS     [Region A: ZRS]   ~~asenkron~~>   [Pair B: LRS]    = 6 kopya
RA-GRS / RA-GZRS  = GRS / GZRS + ikincil bölgeden HER ZAMAN okuma
```

| | Raf/disk arızası | Zone/DC arızası | Bölgesel felakette veri | Felakette okuma |
|---|---|---|---|---|
| **LRS** | ✅ | ❌ | ❌ | ❌ |
| **ZRS** | ✅ | ✅ | ❌ | ❌ |
| **GRS** | ✅ | ⏳ | ✅ | ⏳ |
| **GZRS** | ✅ | ✅ | ✅ | ⏳ |
| **RA-GRS** | ✅ | ⏳ | ✅ | ✅ |
| **RA-GZRS** | ✅ | ✅ | ✅ | ✅ |

⏳ = ancak **failover** sonrası (müşteri veya Microsoft başlatır). İkincil bölge her zaman **region pair**'dir; replikasyon asenkron olduğundan felakette son saniyelerin verisi kaybolabilir. Maliyet sırası: LRS < ZRS < GRS < RA-GRS ≈ GZRS < RA-GZRS.

**Access tier'ları** ⭐ (blob düzeyinde ayarlanır; hesabın varsayılan tier'ı Archive olamaz)

| Tier | Ne zaman? | En az süre | Erişim |
|---|---|---|---|
| **Hot** | Sık erişilen, aktif içerik | — | Anında |
| **Cool** | Seyrek erişim (kısa vadeli yedek) | **30 gün** | Anında |
| **Cold** | Nadir ama hızlı okunmalı | **90 gün** | Anında |
| **Archive** | Çok nadir (uzun arşiv, uyumluluk) | **180 gün** | **Çevrimdışı**: önce **rehydrate**, saatler sürer (standart ~15 saate kadar) |

Depolama ucuzladıkça erişim pahalılaşır: Hot'ta depolama pahalı, erişim ucuz; Archive'da tam tersi. En az süre dolmadan silmek veya tier değiştirmek **erken silme ücreti** doğurur.

**Taşıma ve senkron araçları**

- **AzCopy:** **komut satırı** aracı. Betikli/toplu kopyalama, `sync`, bulutlar arası kopya (ör. S3'ten).
- **Storage Explorer:** **grafik** masaüstü uygulaması (arka planda AzCopy kullanır).
- **Azure File Sync:** Windows Server ↔ Azure Files arasında **sürekli, iki yönlü** senkron. Şube sunucusu bulutun önbelleği olur. **Cloud tiering** ile seyrek kullanılan dosyalar yalnızca bulutta tutulur.
- **Azure Migrate:** buluta taşıma **hub'ı**: **keşfet → değerlendir** (boyut, uyumluluk, maliyet) **→ taşı**. Sunucu, veritabanı, web uygulaması ve VDI için kullanılır.
- **Azure Data Box:** veriyi **fiziksel cihazla** taşır. Çok büyük veri (onlarca TB ile PB arası) ve yavaş, pahalı ya da hiç olmayan ağ için. Hem içe hem dışa aktarım yapar. Cihaz iş bitince NIST standardına göre silinir.
- Online (ağ üzerinden): AzCopy, Storage Explorer, File Sync, Migrate · offline (cihazla): Data Box.

**🔑 Senaryo → cevap**

| İfade | Cevap |
|---|---|
| "En ucuz redundancy" · "tek datacenter yeterli" | **LRS** |
| "Zone/datacenter düşse de erişim sürsün, veri bölgeden çıkmasın" | **ZRS** |
| "Bölgesel felakete dayan" (+ zone koruması da) | **GRS** (**GZRS**) |
| "Birincil bölge çökse bile veriyi **okuyabilmeliyim**" | **RA-GRS / RA-GZRS** |
| "30 gün+ saklanan, seyrek okunan yedek" | **Cool** |
| "Yıllarca saklanacak, gecikmeyle okunabilir arşiv" | **Archive** |
| "Archive'daki dosyayı hemen oku" | **Mümkün değil**: önce rehydrate |
| "Görsel, video, yedek (yapılandırılmamış veri)" | **Blob** |
| "SMB ile bağlanan paylaşılan klasör" | **Azure Files** |
| "On-prem dosya sunucusu bulutla senkron, sık dosyalar yerelde" | **Azure File Sync** |
| "Komut satırından blob kopyala" / "grafik araçla yönet" | **AzCopy** / **Storage Explorer** |
| "Taşımadan önce keşif, değerlendirme, maliyet" | **Azure Migrate** |
| "Terabaytlarca veri, ağ yetersiz" | **Azure Data Box** |

#### C1.9 Kimlik ve erişim

📖 [Konu](2.6-identity-access-rbac/README.md) · 📝 [Quiz](2.6-identity-access-rbac/quiz.md)

> **🔥🔥 · ~3 soru.** 🎯 Sık çıkan kalıplar:
> - **SSO ↔ MFA ↔ passwordless ↔ Conditional Access:** "sign in once" → SSO · "second verification method" → MFA · "require MFA only from untrusted locations" → Conditional Access.
> - **Entra ID ↔ Entra Domain Services:** "LDAP / Kerberos / domain join, DC yönetmeden" → Domain Services.
> - **RBAC:** rol seçimi (Owner / Contributor / Reader), kapsam ve miras · "least privilege".
> - **External identities:** "partner kendi kimliğiyle" → B2B guest.
> - **AuthN ↔ AuthZ** tanım sorusu.

Bulutta güvenliğin sınırı ağ değil **kimliktir** ("identity is the new perimeter").

| | Authentication (AuthN) | Authorization (AuthZ) |
|---|---|---|
| Soru | "**Sen kimsin?**" | "**Ne yapabilirsin?**" |
| Benzetme | Pasaport kontrolü | Biniş kartı |
| Araç | Şifre, MFA, passwordless | Azure RBAC, Entra rolleri |
| Sıra | Önce | Sonra |

**Directory servisleri**

- **Microsoft Entra ID** (eski adı Azure AD): **bulut tabanlı** kimlik ve erişim yönetimi.
  - Global bir servistir. Kuruluşun Entra ID örneğine **tenant** denir.
  - Modern HTTP tabanlı protokoller kullanır: **SAML, OAuth 2.0, OpenID Connect**. Microsoft 365, Azure ve binlerce SaaS uygulamasına giriş buradan yönetilir.
  - Faydaları: authentication (**SSPR**, MFA, yasaklı şifre listesi, **smart lockout**) · SSO · uygulama ve cihaz yönetimi · Conditional Access · sign-in/audit log'ları.
- **On-prem AD DS:** Kerberos, NTLM, LDAP, Group Policy, domain join; forest/domain/OU yapısı.
- **Microsoft Entra Domain Services:** AD DS'in bu klasik özelliklerini **yönetilen hizmet** olarak sunar. Domain controller'ları Microsoft kurar ve yamalar; Entra ID'den **tek yönlü** senkronize olur. Senaryo: "eski uygulama LDAP/Kerberos/domain join istiyor ama **DC yönetmek istemiyoruz**".
- **Hibrit kimlik:** on-prem AD kullanıcıları Entra ID'ye senkronize edilir; aynı kimlik hem yerelde hem bulutta çalışır.

**Kimlik doğrulama yöntemleri** (güç sırası: şifre < şifre + MFA < passwordless)

- **SSO:** tek kimlik ve tek girişle birçok uygulama. Politika tek yerden uygulanır; ayrılan çalışanın tek hesabı kapatılır. ⚠️ SSO giriş **sayısını** azaltır, MFA kimliğin **gücünü** artırır; biri diğerinin alternatifi değildir.
- **MFA:** iki veya daha fazla **farklı türde** faktör:
  - **bildiğin** bir şey (şifre, PIN)
  - **sahip olduğun** bir şey (telefon, donanım anahtarı)
  - **olduğun** bir şey (parmak izi, yüz)

  ⚠️ İki şifre istemek MFA değildir. SMS ve sesli arama en zayıf yöntemlerdir.
- **Passwordless:** şifre tamamen kalkar; hem **daha güvenli** hem **daha kolaydır**. Üç seçenek:
  - **Windows Hello for Business:** kendi Windows cihazında biyometri veya PIN.
  - **Microsoft Authenticator:** phone sign-in veya passkey.
  - **FIDO2 güvenlik anahtarı / passkey:** **phishing'e dayanıklı**; paylaşılan cihazlar için uygun.
- **External ID / B2B collaboration:** dış kullanıcı (iş ortağı, tedarikçi) **kendi kimliğiyle**, **guest** olarak davet edilir. Parolasını kendi kimlik sağlayıcısı yönetir; gruplara ve rollere atanabilir. Erişimi tek yerden kaldırılır.

**Conditional Access** (Entra ID **Premium** özelliği)

```text
SİNYAL (if)                        KARAR           UYGULAMA (then)
kullanıcı/grup · konum/IP     →   değerlendir  →   erişime izin ver
cihaz (uyumlu mu?) · uygulama                      MFA iste
oturum/kullanıcı riski                             uyumlu/kurumsal cihaz iste
                                                   erişimi engelle
```

Conditional Access MFA'yı her zaman değil, **koşula bağlı** ister. **Girişe/erişime** karar verir; kaynak üzerinde hangi işlemin yapılacağına RBAC karar verir.

**Azure RBAC** ⭐

```text
Role assignment = Security principal (KİM?) + Role definition (NE?) + Scope (NEREDE?)
                  user, group, service        Owner, Contributor,    MG, subscription,
                  principal, managed identity Reader, custom…        RG, resource
```

| Rol | Görüntüle | Oluştur/değiştir/sil | Erişim ver (rol ata) |
|---|---|---|---|
| **Owner** | ✅ | ✅ | ✅ |
| **Contributor** | ✅ | ✅ | ❌ |
| **Reader** | ✅ | ❌ | ❌ |

- Rol atamaları alt kapsamlara **miras** kalır. İzinler **toplanır**: subscription'da Reader + bir RG'de Contributor olan kullanıcı o RG'de Contributor'dır.
- **Least privilege:** en düşük rolü, en dar kapsamda ver; kişilere değil **gruplara** ata.
- Servise özel built-in roller (ör. *Virtual Machine Contributor*) ve custom roller de vardır. RBAC her istekte **ARM** üzerinden uygulanır.
- **Azure RBAC ↔ Entra rolleri ↔ Policy:**
  - **Azure RBAC** → Azure **kaynakları** üzerinde kim ne yapabilir.
  - **Entra rolleri** (Global Administrator, User Administrator) → **directory** işlemleri: kullanıcı oluştur, şifre sıfırla, lisans ata.
  - **Azure Policy** → **kaynak** nasıl olmalı (→ C1.12).

**🔑 Senaryo → cevap**

| İfade | Cevap |
|---|---|
| "Bulut tabanlı kimlik ve erişim yönetimi" | **Microsoft Entra ID** |
| "Eski uygulama domain join / LDAP / Kerberos istiyor, DC yönetmek istemiyoruz" | **Entra Domain Services** (tuzak: Entra ID) |
| "Kimliğini kanıtla" / "hangi kaynağa erişebilir?" | **Authentication** / **Authorization** |
| "Tek girişle birçok uygulama" | **SSO** (tuzak: MFA) |
| "Şifre + telefona gelen bildirim" | **MFA** |
| "Şifresiz, biyometri/güvenlik anahtarıyla giriş" | **Passwordless** |
| "İş ortağı **kendi hesabıyla** misafir olarak girsin" | **External ID / B2B (guest user)** |
| "Konuma/cihaza/riske göre MFA iste veya engelle" | **Conditional Access** (tuzak: RBAC) |
| "Yalnızca görüntüle" / "her şeyi yönet ama erişim veremesin" / "kaynak + erişim tam yönetim" | **Reader** / **Contributor** / **Owner** |
| "Rolü birçok subscription'a birden uygula" | **Management group** kapsamında rol ataması |

#### C1.10 Güvenlik

📖 [Konu](2.7-security-zero-trust-defender/README.md) · 📝 [Quiz](2.7-security-zero-trust-defender/quiz.md)

> **🔥🔥 · ~2 soru.** 🎯 Sık çıkan kalıplar:
> - **Zero Trust'ın 3 ilkesi:** hangi uygulama hangi ilkeye ait? (just-in-time → least privilege · segmentasyon → assume breach).
> - **Defense in depth katmanı:** "DDoS → perimeter" · "segmentasyon → network" · "en içteki katman → data".
> - **Defender for Cloud:** Azure + on-prem + AWS/GCP · secure score · Advisor ve Policy ile karışan şıklar.

**Zero Trust** nasıl **düşündüğünü** anlatır · **Defense in depth** kontrolleri **nereye** koyduğunu anlatır · **Defender for Cloud** bunların ne kadar iyi **uygulandığını** ölçer.

**Zero Trust** ⭐: "**never trust, always verify**". Bir model ve felsefedir, satın alınacak bir ürün değildir. Ağın içi de güvenli sayılmaz.

- **Verify explicitly:** her isteği **tüm sinyallerle** doğrula (kimlik, konum, cihaz durumu, iş yükü, veri, anomali) → Entra ID + MFA + Conditional Access.
- **Use least privilege access:** yalnızca gerektiği kadar (**just-enough-access**) ve yalnızca gerektiği süre (**just-in-time**) yetki ver → dar kapsamlı RBAC.
- **Assume breach:** ihlal olmuş gibi tasarla. Etki alanını **segmentasyonla** küçült, uçtan uca **şifrele**, analitikle **tespit et** → VNet/subnet, private endpoint, Defender.

**Defense in depth** ⭐: amaç tek bir kontrole güvenmemek. Saldırgan bir katmanı aşsa bile sıradaki katman onu yavaşlatır, durdurur veya tespit eder. Katmanlar **dıştan içe** sıralanır:

```text
1 Fiziksel güvenlik  kartlı/biyometrik giriş, kamera, disk imhası               [Microsoft]
2 Kimlik ve erişim   SSO, MFA, Conditional Access, denetim log'ları
3 Çevre (perimeter)  büyük ölçekli saldırı (DDoS) koruması, çevre firewall     [paylaşımlı]
4 Ağ                 segmentasyon, trafik kuralları, varsayılan engelle, private endpoint
5 Compute            VM erişimini kısıtla, yamalar, antimalware                [IaaS'ta müşteri]
6 Uygulama           güvenli kod, parola/anahtar koda gömülmez, yalnızca HTTPS
7 Veri               şifreleme (durağan + aktarımda), erişim, sınıflandırma    [her zaman müşteri]
```

Hatırlatma (dıştan içe): **F**iziksel → **K**imlik → **Ç**evre → **A**ğ → **C**ompute → **U**ygulama → **V**eri. En içteki **veri**, saldırganın asıl hedefidir.

**Microsoft Defender for Cloud**: bir CNAPP'tir (cloud-native application protection platform).

- **CSPM** (cloud security posture management): kaynakların yapılandırmasını değerlendirir; öneri ve **secure score** üretir. "Kapı kilitli mi?" sorusunu cevaplar.
- **CWP** (cloud workload protection): çalışan iş yüklerindeki tehditleri **tespit eder** ve **uyarı** üretir. "Biri kapıyı zorluyor mu?" sorusunu cevaplar.
- **Kapsam** ⭐: Azure (yerleşik, PaaS için ajan gerekmez) + **on-prem** sunucular (**Azure Arc** ile) + **AWS ve GCP** (connector'larla).
- **Assess → Secure → Defend:**
  - **Assess:** zafiyet taraması.
  - **Secure:** Microsoft cloud security benchmark'a (MCSB) göre öneriler; regulatory compliance panosu.
  - **Defend:** güvenlik uyarıları.
- **Secure score** = önerilerin uygulanma **yüzdesi**. Bir kontrolün puanı, o kontroldeki **tüm** kaynaklar düzeltilince gelir. Yüksek puan daha iyi duruş demektir, ama %100 "güvendeyim" demek değildir.
- **Ücret:** foundational CSPM (öneriler, secure score) **ücretsizdir** ve varsayılan açıktır. Workload protection planları **ücretlidir**.
- Advisor'ın **Security** kategorisindeki öneriler Defender for Cloud'dan gelir. Defender önerilerini Policy tanımlarıyla değerlendirir.

**🔑 Senaryo → cevap**

| İfade | Cevap |
|---|---|
| "Asla güvenme, her zaman doğrula" | **Zero Trust** (tuzak: defense in depth) |
| "Her isteği kimlik, konum ve cihaz sinyalleriyle doğrula" | **Verify explicitly** |
| "Just-in-time / just-enough-access" | **Least privilege** |
| "Segmentasyonla etkiyi küçült, şifrele, tespit et" | **Assume breach** |
| "Bir katman aşılsa bile diğerleri korur" | **Defense in depth** |
| "En dış / en iç katman" | **Fiziksel** / **Veri** |
| "DDoS koruması hangi katman?" | **Çevre** (tuzak: ağ) |
| "Segmentasyon, ağ trafiği kuralları, varsayılan engelle" | **Ağ** (tuzak: çevre) |
| "Yamalar, VM erişimini kısıtla, antimalware" | **Compute** |
| "Parolaları koda gömme, güvenli kod" | **Uygulama** |
| "Azure + on-prem + AWS/GCP güvenlik duruşu ve tehdit tespiti" | **Defender for Cloud** (tuzak: Policy, Advisor) |
| "Güvenlik duruşunu yüzde olarak gösteren ölçü" | **Secure score** |

---

### Alan 3: Yönetim ve yönetişim (%30-35)

#### C1.11 Maliyet yönetimi

📖 [Konu](3.1-cost-management/README.md) · 📝 [Quiz](3.1-cost-management/quiz.md)

> **🔥🔥🔥 · ~4 soru · hedef başına en yoğun alanın parçası.** 🎯 Sık çıkan kalıplar:
> - **Pricing Calculator ↔ Cost Management** (konunun en klasik sorusu): "estimate before deploying" ↔ "analyze current spending".
> - **Maliyeti etkileyen faktörler Yes/No:** region fiyatı değiştirir ✅ · ingress ücretlidir ❌ · egress ücretlidir ✅ · Marketplace'te satıcı ücreti ✅.
> - **Tag:** "identify costs by department/project" → tag · ⚠️ tag'ler miras alınmaz.
> - **Budget:** "notify when spending reaches 80%" → budget alert · ⚠️ budget kaynakları durdurmaz.
> - **Tasarruf yolu:** mevcut lisans → Azure Hybrid Benefit · sabit yük → reservation.

```text
ÖNCE (tahmin)          → Pricing Calculator      "Bu mimari ayda kaça mal olur?"
SIRASINDA (izleme)     → Cost Management         "Ne harcıyorum, bütçeyi aşacak mıyım?"
SONRA (iyileştirme)    → Advisor, reservation, Hybrid Benefit, kapat/sil
Hepsini bağlayan       → TAG                     "Kim/hangi proje ne harcıyor?"
```

**Maliyeti etkileyen faktörler** ⭐

- **Kaynak türü ve ayarları:** servis, SKU/boyut, tier, redundancy.
- **Tüketim modeli:** pay-as-you-go ↔ reservation / savings plan.
- **Bakım:** unutulan kaynaklar faturada kalır (VM silinmiş ama **disk, public IP, NIC** duruyor; test ortamı açık kalmış).
- **Coğrafya:** aynı servis region'a göre farklı fiyattadır.
- **Ağ trafiği:** **gelen** (ingress) veri genellikle **ücretsiz**; **giden** (egress) veri ücretli. Bölgeler arası ve zone'lar arası trafik de ücretli.
- **Subscription türü:** ücretsiz hesap kredisi, EA/CSP sözleşme fiyatları.
- **Azure Marketplace:** Azure ücretine ek olarak **satıcının ücreti** ödenir.

**Tasarruf yolları**

- **Reservation:** belirli bir kaynak için (VM boyutu + bölge) 1 veya 3 yıllık taahhüt.
- **Savings plan for compute:** saatlik harcama **tutarına** taahhüt; boyut ve bölge esnektir.
- **Azure Hybrid Benefit:** mevcut (Software Assurance'lı) **Windows Server / SQL Server** lisanslarını Azure'da kullanmak.
- **Spot:** kesintiye dayanıklı işler için · **dev/test fiyatı:** yalnızca üretim dışı.
- **Doğru boyutlandırma ve kapatma:** Advisor önerileri, auto-shutdown, deallocate, kullanılmayanı silme.

| | Pricing Calculator | Cost Management |
|---|---|---|
| Soru | "Bu ne kadar **tutar**?" | "Ne kadar **harcadım**, nereye gidiyor?" |
| Zaman | **Önce** (kaynak kurulmadan) | **Sırasında / sonra** (gerçekleşen) |
| Girdi | Senin seçtiğin servis ve ayarlar | Aboneliğindeki gerçek kullanım |
| Abonelik | **Gerekmez**, herkese açık | Gerekir |

- **Cost Management** (portalda *Cost Management + Billing*; ek ücret yok; Azure'a ek olarak AWS de bağlanabilir):
  - **Cost analysis:** gerçekleşen maliyeti kaynak, servis, region, RG ve **tag** bazında gruplar.
  - **Forecast:** dönem sonu tahmini harcama.
  - **Budgets:** eşik aşılınca uyarı (%50 / %80 / %100). Uyarı e-posta gönderebilir veya bir **action group** üzerinden otomasyon tetikleyebilir.
  - **Cost alerts:** budget, kredi, departman kotası ve anomali uyarıları.
  - Ayrıca Advisor maliyet önerileri ve dışa aktarma.
- **Budget ↔ spending limit** ⭐: budget **yumuşak** sınırdır, yalnızca **uyarır**. Spending limit **sert** sınırdır: kredi bitince kaynaklar **durur**. Spending limit yalnızca ücretsiz/kredili abonelik türlerinde vardır; pay-as-you-go'da yoktur.

**Resource tags** ⭐: kaynağa, RG'ye veya subscription'a eklenen **anahtar-değer** meta verisi (`env=prod`, `costCenter=1001`, `owner=…`, `project=…`).

- **Kullanım:**
  - **Maliyet raporlama** ⭐: cost analysis'te "group by tag" ile departman/proje kırılımı (cost allocation).
  - **Kaynak yönetimi:** `env=dev` olan kaynakları bulmak.
  - **Otomasyon:** `autoShutdown=true` olan VM'leri gece kapatmak.
  - **Güvenlik ve uyumluluk:** `dataClassification=confidential` gibi işaretler.
- ⚠️ **Tag'ler miras alınmaz:** RG'nin tag'i içindeki kaynaklara geçmez. Tag'siz kaynakların maliyeti raporda "(no tag)" satırına düşer.
- **Tag zorunluluğu ve mirası Azure Policy ile sağlanır:**
  - *Require a tag* (**Deny**): tag'siz kaynak oluşturulamaz.
  - *Inherit a tag from the resource group if missing* (**Modify**): eksik tag gruptan kopyalanır; mevcut kaynaklar **remediation** ile düzeltilir.

**🔑 Senaryo → cevap**

| İfade | Cevap |
|---|---|
| "Henüz kurulmamış çözümün aylık maliyeti" | **Pricing Calculator** |
| "Mevcut harcamayı analiz et, departmana göre grupla" | **Cost Management (cost analysis)** + tag |
| "Harcama %80'e ulaşınca e-posta" | **Budget** + uyarı |
| "Ay sonu harcaması ne olacak?" | **Forecast** |
| "Kredi bitince kaynaklar otomatik dursun" | **Spending limit** (tuzak: budget) |
| "Maliyeti departmana/projeye göre raporla" | **Tag** |
| "RG'nin tag'i içindeki kaynaklara otomatik uygulansın" | Varsayılan **olmaz** → **Azure Policy (Modify)** |
| "Mevcut Windows Server/SQL lisansıyla tasarruf" | **Azure Hybrid Benefit** |
| "Gelen mi giden mi trafik ücretli?" | **Giden (egress)** |
| "Aynı servisin fiyatı neden farklı?" | **Region**, SKU, tüketim modeli |

#### C1.12 Yönetişim ve uyumluluk

📖 [Konu](3.2-governance-compliance/README.md) · 📝 [Quiz](3.2-governance-compliance/quiz.md)

> **🔥🔥🔥 · ~3 soru + RBAC ve maliyet sorularının içinde.** 🎯 Sık çıkan kalıplar:
> - **RBAC ↔ Policy ↔ Lock** (sınavın en klasik "hangi araç?" sorusu): "only in specific regions" → Policy · "prevent accidental deletion" → lock · "who can create" → RBAC.
> - **Policy effect'leri:** Audit (raporla) ↔ Deny (engelle) · Deny mevcut kaynakları silmez.
> - **Lock Yes/No:** Owner'ı da durdurur ✅ · ReadOnly değiştirmeyi de engeller ✅ · miras kalır ✅.
> - **Purview:** "discover, classify and map data across on-prem, multicloud and SaaS".

```text
NEREYE uygulanır?        → Management group / subscription / RG  (kapsam + miras)
KİM ne yapabilir?        → Azure RBAC        (C1.9)
Kaynak NASIL olmalı?     → Azure Policy
Silinsin/değişsin mi?    → Resource lock
Kime/neye ait?           → Tag               (C1.11)
VERİ nerede, ne içeriyor → Microsoft Purview
```

**Azure Policy** ⭐: kaynak **özelliklerini** kurallara göre **değerlendirir** ve gerekirse **zorlar**. Değerlendirme kaynak oluşturulurken/güncellenirken ve periyodik olarak yapılır.

- **Yapı taşları:**
  - **Definition:** JSON kural.
  - **Initiative** (policy set): birlikte atanan tanımlar kümesi.
  - **Assignment:** kapsam + parametre + istisna.
  - **Remediation task:** mevcut uyumsuz kaynakları düzeltir.
- **Etkiler (effect):**
  - **Audit** → izin verir, uyumsuz olarak **raporlar** ("raporla, engelleme").
  - **Deny** → **reddeder** (`RequestDisallowedByPolicy`).
  - **Append / Modify** → tag veya özellik **ekler/düzeltir**.
  - **AuditIfNotExists** → ilişkili ayar yoksa raporlar.
  - **DeployIfNotExists** → ilişkili ayar yoksa **dağıtır** ("eksikse otomatik kur").
  - **Disabled** → tanımı devre dışı bırakır.
- **Sık kullanılan built-in tanımlar:** *Allowed locations* · *Allowed resource types* · *Not allowed resource types* · *Allowed virtual machine size SKUs* · *Require a tag on resources* · *Inherit a tag from the resource group*.
- ⚠️ Deny **mevcut** uyumsuz kaynakları **silmez**; yalnızca "Non-compliant" diye raporlar. **Owner bile** Deny'a takılır. Önce **Audit** ile etkiyi gör, sonra **Deny**'a geç. Politikayı management group'a **bir kez** ata.

**Resource lock** ⭐

| Lock (portaldaki adı) | Oku | Değiştir | Sil |
|---|---|---|---|
| **CanNotDelete** (*Delete*) | ✅ | ✅ | ❌ |
| **ReadOnly** (*Read-only*) | ✅ | ❌ | ❌ |

- Lock subscription, RG veya kaynak düzeyinde konur ve alt kapsamlara **miras** kalır.
- **Owner'ı da durdurur:** önce lock'ın kaldırılması gerekir.
- **Kaynağı korur, içindeki veriyi korumaz:** CanNotDelete'li bir storage account silinemez, ama içindeki blob'lar silinebilir.
- ReadOnly beklenenden fazlasını engelleyebilir (anahtar listeleme gibi). Çoğu senaryoda **CanNotDelete** yeterlidir.

**RBAC ↔ Policy ↔ Lock** ⭐

| | Azure RBAC | Azure Policy | Resource lock |
|---|---|---|---|
| Soru | **Kim** ne yapabilir? | Kaynak **nasıl** olmalı? | **Silinsin/değişsin** mi? |
| Neyi kontrol eder? | Kullanıcı/grup/kimlik | Kaynağın özellikleri | Kaynağın kendisi |
| Owner'ı durdurur mu? | — | ✅ (Deny) | ✅ |
| Mevcut kaynaklar | Etkilemez | Silmez, **raporlar** | Korur |
| Örnek | Ali, `rg-dev`'de Contributor | Yalnızca West Europe | Prod RG'de CanNotDelete |

**Microsoft Purview**: **veri** yönetişimi, risk ve uyumluluk çözümleri ailesi.

- On-prem, multicloud ve SaaS veri kaynaklarını **tarar** (data discovery) ve bir **veri haritası** çıkarır.
- **Veri kataloğu**, **lineage** (soy ağacı: veri nereden gelip nereye akıyor) ve hassas verinin otomatik **sınıflandırılmasını** sağlar.
- ⚠️ Kimlik (Entra ID) veya maliyet (Cost Management) aracı değildir.

**🔑 Senaryo → cevap**

| İfade | Cevap |
|---|---|
| "Kaynaklar **yalnızca belirli bölgelerde** oluşturulsun" | **Azure Policy** (*Allowed locations*), RBAC değil |
| "Belirli VM boyutlarına izin ver" · "her kaynağın tag'i olsun" | **Azure Policy** |
| "Uyumsuz kaynakları raporla, engelleme" | Policy **Audit** |
| "Birden çok politikayı tek birim olarak ata" | **Initiative** |
| "Kullanıcının kaynak oluşturma yetkisi" | **RBAC** |
| "Kazara silinmesin (ayarlar değişebilir)" | **CanNotDelete lock** |
| "Ne değiştirilsin ne silinsin" | **ReadOnly lock** |
| "Owner silmeye çalışıyor ama lock var" | Önce lock **kaldırılmalı** |
| "Verinin haritası, sınıflandırma, soy ağacı" | **Microsoft Purview** |

#### C1.13 Yönetim ve dağıtım araçları

📖 [Konu](3.3-management-deployment-tools/README.md) · 📝 [Quiz](3.3-management-deployment-tools/quiz.md)

> **🔥🔥🔥 · ~5 soru · Alan 3'ün en çok hedef içeren konusu.** 🎯 Sık çıkan kalıplar:
> - **Cloud Shell:** "from a browser, without installing anything" · Bash **ve** PowerShell.
> - **Azure Arc:** "manage on-premises / AWS servers from Azure, apply Policy" · ⚠️ taşımaz.
> - **ARM template / IaC faydaları** (çoklu seçim): tekrarlanabilir, tutarlı, deklaratif, idempotent.
> - **ARM ↔ ARM template:** servis ↔ JSON dosya · "every request goes through ARM".
> - **Araç seçimi:** portal (grafik) ↔ CLI (`az`) ↔ PowerShell (`Verb-AzNoun`); hepsi aynı işi yapar.

```text
Azure portal ──┐
Azure CLI ─────┤
PowerShell ────┼──► Azure Resource Manager ──► AuthN + RBAC + Policy + lock + tag ──► resource providers
REST API / SDK ┤    (tek yönetim katmanı)
ARM template ──┘
```

Hangi araçla yapılırsa yapılsın, tüm istekler ARM'dan geçer; bu yüzden sonuç ve kurallar **her araçta aynıdır**.

- **Azure portal:** web tabanlı grafik konsol. Keşif, tek seferlik işler ve özelleştirilebilir dashboard'lar için iyidir. ⚠️ Tekrarlanabilir değildir, ölçeklenmez.
- **Cloud Shell:** tarayıcıda açılır, **kurulum gerektirmez**, kimliği zaten doğrulanmıştır (`az login` gerekmez).
  - **Bash** ve **PowerShell** seçenekleri var; Azure CLI ve Azure PowerShell modülü hazır kurulu gelir.
  - Dosyaların kalıcı olması için bir storage (Azure Files) bağlanır. Bağlanmazsa oturum **ephemeral** olur ve kapanınca dosyalar silinir.
- **Azure CLI ↔ Azure PowerShell:** yetenekleri büyük ölçüde aynı, sözdizimleri farklı. İkisi de Windows, Linux, macOS ve Cloud Shell'de çalışır.
  - CLI komutları `az …` biçimindedir; giriş `az login`, çıktı varsayılan JSON.
  - PowerShell'de `Verb-AzNoun` cmdlet'leri kullanılır; giriş `Connect-AzAccount`, çıktı **nesne**.
  - Örnek: `az group create` ↔ `New-AzResourceGroup`.
- **Azure Arc:** Azure **dışındaki** sunucuları (fiziksel/sanal, on-prem veya AWS/GCP), Kubernetes kümelerini ve veri servislerini **ARM'a yansıtır**. Böylece Policy, RBAC, tag, Defender for Cloud ve Monitor bu kaynaklara da uygulanır. ⚠️ Arc **taşımaz**, kaynak yerinde kalır (taşıma = Azure Migrate).
- **ARM ↔ ARM template** ⭐: **ARM** yönetim ve dağıtım **servisidir**. **ARM template** o servise verilen **JSON dosyasıdır**.
- **IaC (infrastructure as code):** tekrarlanabilirlik · sürüm kontrolü ve inceleme · **idempotentlik** (aynı şablon tekrar uygulanınca yalnızca farklar değişir) · otomasyon.

| | İmperatif (CLI/PowerShell betiği) | Deklaratif (ARM template) |
|---|---|---|
| Ne yazarsın? | **Adımları** ("nasıl") | **Son durumu** ("ne") |
| Sıra/bağımlılık | Betiği yazan belirler | ARM çözer (`dependsOn`) |
| Tekrar çalıştırma | "Zaten var" hatası verebilir | **İdempotent** |

- **ARM template'in bölümleri:**
  - `parameters`: dağıtımda verilen değerler.
  - `variables`: şablon içinde yeniden kullanılan değerler.
  - `resources`: kurulacak kaynaklar.
  - `outputs`: dağıtımdan dönen değerler.
- **ARM template nitelikleri:**
  - `dependsOn` bağımlılıkları doğru sırayla kurar; bağımsız kaynakları paralel dağıtır.
  - **validate** ve **what-if** ile dağıtım öncesi önizleme yapılır.
  - Dağıtım kapsamı: **RG** (en yaygın), subscription, management group veya tenant.
- **Portaldan şablon almak:** *Download a template for automation* dağıtımdan **önce**, *Export template* var olan kaynaktan **sonra** alınır. Dışa aktarılan şablon temizlenip parametrelenmelidir.

**🔑 Senaryo → cevap**

| İfade | Cevap |
|---|---|
| "Aynı ortamı **tekrar tekrar tutarlı** kur" · "altyapıyı kod olarak tanımla" | **ARM template** (IaC) |
| "**Kurulum yapmadan**, tarayıcıdan komut satırı" | **Cloud Shell** |
| "Hem Bash hem PowerShell sunan tarayıcı kabuğu" | **Cloud Shell** |
| "Grafik, web tabanlı yönetim" | **Azure portal** |
| "On-prem / başka buluttaki sunucuyu Azure'dan yönet, Policy uygula" | **Azure Arc** |
| "Tüm yönetim isteklerinin geçtiği katman" | **Azure Resource Manager** |
| "ARM template hangi biçimde?" | **JSON**, deklaratif |
| "Bir kaynak diğerinden **önce** kurulmalı" | **dependsOn** |
| "Dağıtmadan **ne değişeceğini** gör" | **what-if** |

#### C1.14 Monitoring araçları

📖 [Konu](3.4-monitoring-tools/README.md) · 📝 [Quiz](3.4-monitoring-tools/quiz.md)

> **🔥🔥 · ~3 soru.** 🎯 Sık çıkan kalıplar:
> - **Advisor ↔ Service Health ↔ Monitor** (konunun en klasik sorusu): öneri ↔ Azure'un sağlığı ↔ kendi telemetrin.
> - **Azure Status ↔ Service Health ↔ Resource Health:** tüm Azure ↔ senin aboneliğin ↔ tek kaynak.
> - **Monitor bileşeni seçimi:** log sorgusu → Log Analytics · uygulama performansı → Application Insights · bildirim → alert + action group.
> - **Advisor'ın 5 kategorisi** (eşleştirme): Reliability, Security, Performance, Cost, Operational Excellence.

```text
Azure Advisor   "Kaynaklarımı nasıl DAHA İYİ yapılandırırım?"     → ÖNERİ
Service Health  "AZURE'da beni etkileyen sorun/bakım var mı?"     → PLATFORM olayı
Azure Monitor   "Benim kaynağım/uygulamam ŞU AN nasıl, ne oldu?"  → TELEMETRİ
```

**Azure Advisor** (ücretsiz): kişiselleştirilmiş, uygulanabilir öneriler sunar. **5 kategori** ⭐:

- **Reliability** (eski adı High Availability)
- **Security** (öneriler Defender for Cloud'dan gelir)
- **Performance**
- **Cost**
- **Operational Excellence**

Önerileri uygulayabilir, erteleyebilir veya kapatabilirsin. ⚠️ Advisor yalnızca **önerir**; otomatik uygulamaz ve Policy gibi zorlamaz.

**Azure Service Health**: üç kapsam ⭐

```text
Azure Status     → TÜM Azure, herkese açık, giriş gerekmez
Service Health   → SENİN subscription/servis/region'ların (giriş gerekir, kişiselleştirilmiş)
Resource Health  → TEK bir kaynak: Available / Unavailable / Degraded / Unknown
```

- **Olay türleri:**
  - **Service issues:** şu an seni etkileyen **plansız** kesinti.
  - **Planned maintenance:** önceden duyurulan bakım.
  - **Health advisories:** kesinti değil, **aksiyon gerektiren** değişiklik (emekliye ayrılan özellik, desteği biten sürüm).
- Geçmiş olaylar kök neden açıklamalarıyla saklanır. **Service Health alert** bir action group'a bağlanır.
- Resource Health, sorunun Azure platformundan mı yoksa kullanıcı eyleminden mi kaynaklandığını gösterir.

**Azure Monitor**: Azure, on-prem ve diğer bulutlardan telemetri **toplar, analiz eder, harekete geçer**.

- **Metrics ↔ logs:**
  - **Metrics:** sayısal değerler (CPU %, istek sayısı); hafif ve neredeyse gerçek zamanlı; Metrics explorer ile grafik ve eşik uyarısı.
  - **Logs:** zaman damgalı olay kayıtları; zengin bağlam, çok kaynaklı sorgu, kök neden analizi.
- **Log Analytics:** log'lar bir **workspace**'te toplanır ve **KQL** ile sorgulanır (`where`, `summarize`, `order by`). Maliyet **alınan veri** hacmine bağlıdır.
- **Alerts:** bir alert rule = kapsam + koşul + **action group**.
  - **Türler:** **metric alert** (eşik; hızlı, ucuz) · **log search alert** (sorgu sonucu; esnek, biraz gecikmeli) · **activity log alert** (yönetim olayı veya Service Health olayı).
  - **Action group:** e-posta, SMS, push, sesli arama, webhook. ⚠️ Kural kendisi bildirim göndermez, action group'u tetikler.
- **Application Insights** (APM): istek, bağımlılık ve hata izleme · **distributed tracing** (uygulama haritası) · **availability test**. Azure dışındaki uygulamaları da izler; verisi Log Analytics'e akar.
- **Activity Log:** "**Kim**, ne zaman, hangi kaynağı değiştirdi/sildi?"

**🔑 Senaryo → cevap**

| İfade | Cevap |
|---|---|
| "Maliyeti düşürmek / güvenilirliği artırmak için **öneriler**" · "kullanılmayan VM'leri bul" | **Azure Advisor** |
| "Microsoft'un planlı bakımı VM'lerimi etkileyecek mi?" · "bölgemdeki Azure kesintisi" | **Service Health** (+ alert) |
| "**Tek bir VM** neden erişilemez oldu, platform sorunu mu?" | **Resource Health** |
| "Azure'un **genel** durumu, giriş yapmadan" | **Azure Status** |
| "Uygulamanın istek süreleri, hata oranı, bağımlılıkları" | **Application Insights** |
| "Birden çok kaynağın log'larını sorgula" | **Log Analytics** (KQL) |
| "CPU %80'i geçince e-posta/SMS" | **Monitor alert + action group** |
| "Bu kaynağı kim sildi/değiştirdi?" | **Activity Log** |
| "Bir isteğin servisler arası yolculuğu" | **Application Insights** (distributed tracing) |

---

### Son tekrar

#### Ezberlenecek sayılar

- **Sınav:**
  - Geçme puanı **700 / 1000**.
  - Alan ağırlıkları **%25-30 / %35-40 / %30-35**.
  - Fundamentals sertifikasının **süresi dolmaz**.
- **Mimari:**
  - Zone destekleyen region'da **≥ 3** zone; Azure'da **60+** region var.
  - Region pair'ler arası mesafe **≥ ~300 mil (~480 km)**.
- **Management group:**
  - Root ve subscription hariç **6** seviye.
  - Dizin başına **10.000** MG.
  - Tenant başına **1** root; her öğenin **1** ebeveyni olur.
- **VM:**
  - Availability set: fault domain en çok **3**; update domain varsayılan **5**, en çok **20**.
  - VMSS **1.000**'e kadar VM taşır.
  - SSH portu **22**, RDP portu **3389**.
- **Taahhüt:** reservation ve savings plan **1 veya 3** yıl.
- **Storage:**
  - Kopya sayıları: LRS **3** (tek datacenter) · ZRS **3** zone · GRS/GZRS **6**.
  - Tier'larda en az süre: Cool **30** · Cold **90** · Archive **180** gün.
  - Archive rehydrate **saatler** sürer (standart ~15 saate kadar).
  - Hesap adı **3–24** karakter · queue mesajı **≤ 64 KB** · page blob **512 B** sayfa.
- **Sayılan kavramlar:**
  - NIST bulut tanımı **5** nitelik.
  - MFA **3** faktör türü.
  - RBAC ataması **3** parça; temel RBAC rolü **3**.
  - Zero Trust **3** ilke.
  - Defense in depth **7** katman.
  - Advisor **5** kategori.
  - Service Health **3** kapsam + **3** olay türü.
  - Lock **2** tür.

#### Karıştırılan çiftler

| Çift | Ayırt eden |
|---|---|
| Scalability ↔ elasticity | "**Otomatik**" var mı? |
| HA ↔ reliability (DR) | "Kesintisiz **devam etti**" mi, "felaketten **toparlandı**" mı? |
| Scale up ↔ scale out | Daha **güçlü** ↔ daha **çok** |
| Hybrid ↔ multicloud | Kendi altyapın + public cloud ↔ birden çok public cloud |
| CapEx ↔ OpEx | Baştan sabit yatırım ↔ kullandıkça dönemsel harcama |
| Reservation ↔ spot | Taahhüt, kesilmez ↔ taahhütsüz, **kesilebilir** |
| Availability set ↔ zone ↔ region pair | Raf/bakım ↔ datacenter ↔ bütün bölge |
| Availability set ↔ VMSS | Koruma (aynı rafta olmasın) ↔ **otomatik ölçek** |
| VM ↔ container ↔ Functions | Donanımı sanallaştırır ↔ OS'u sanallaştırır ↔ sunucusuz, olay tetiklemeli kod |
| ACI ↔ Container Apps ↔ AKS | Tek container ↔ serverless mikroservis ↔ tam Kubernetes |
| App Service ↔ Functions | Sürekli çalışan web/API ↔ olaya tepki veren kısa kod |
| VPN Gateway ↔ ExpressRoute | İnternet üzerinden şifreli ↔ özel hat |
| Peering ↔ VPN | İki Azure VNet, Microsoft omurgası ↔ internet üzerinden şifreli tünel |
| Public ↔ private endpoint | İnternete açık adres ↔ VNet'te özel IP, public erişim kapatılabilir |
| GRS ↔ RA-GRS | İkincil yalnızca failover sonrası ↔ ikincilden **her zaman** okuma |
| ZRS ↔ GRS | Zone arızası ↔ bölgesel felaket (ikisi birden → GZRS) |
| AzCopy ↔ Storage Explorer ↔ File Sync | Komut satırı ↔ grafik arayüz ↔ sürekli senkron |
| Migrate ↔ Data Box ↔ Arc | Değerlendir + taşı ↔ fiziksel cihazla veri taşı ↔ yerinde bırak, Azure'dan yönet |
| Entra ID ↔ Entra Domain Services | Modern kimlik (OAuth/OIDC/SAML) ↔ klasik domain (LDAP/Kerberos/NTLM) |
| Authentication ↔ authorization | "Kimsin?" ↔ "Ne yapabilirsin?" |
| SSO ↔ MFA | Giriş **sayısını** azaltır ↔ kimliğin **gücünü** artırır |
| Conditional Access ↔ RBAC | **Girişe** karar verir ↔ kaynak **işlemine** karar verir |
| Azure RBAC ↔ Entra rolleri | Azure kaynakları ↔ directory (kullanıcı, lisans) |
| Zero Trust ↔ defense in depth | Model/felsefe ↔ katmanlı mimari |
| Defender for Cloud ↔ Advisor | Güvenlik duruşu + tehdit koruması ↔ 5 kategoride genel öneri |
| RBAC ↔ Policy ↔ lock | Kim ↔ nasıl ↔ silinsin/değişsin mi |
| CanNotDelete ↔ ReadOnly | Değiştirilebilir, silinemez ↔ ne değiştirilir ne silinir |
| Policy ↔ Purview | Kaynak yapılandırması ↔ **veri** |
| Advisor ↔ Policy | Önerir ↔ zorlar |
| Pricing Calculator ↔ Cost Management | Tahmin (önce) ↔ gerçekleşen (sonra) |
| Budget ↔ spending limit | Yalnızca uyarır ↔ kaynakları durdurur (kredili abonelik) |
| ARM ↔ ARM template | Servis ↔ JSON dosya |
| Deklaratif ↔ imperatif | "Ne" (son durum) ↔ "nasıl" (adımlar) |
| Advisor ↔ Service Health ↔ Monitor | Öneri ↔ Azure'un sağlığı ↔ kendi telemetrin |
| Azure Status ↔ Service Health ↔ Resource Health | Tüm Azure ↔ senin aboneliğin ↔ tek kaynak |
| Metrics ↔ logs | Sayısal, hafif ↔ zengin olay kaydı (KQL) |
| Metric alert ↔ log alert | Metrik eşiği ↔ log sorgusu sonucu (ikisi de action group tetikler) |
| Application Insights ↔ Monitor metrikleri | Uygulamanın istek/hata/bağımlılıkları ↔ kaynağın CPU'su |

#### Doğru mu, yanlış mı?

Evet/hayır tablolarında en sık çıkan ifadeler:

**Bulut kavramları**

- ✅ Veri, cihazlar, hesaplar ve kimlikler SaaS'ta da müşterinin sorumluluğundadır.
- ❌ IaaS'ta fiziksel sunucunun bakımı müşterinindir. → Bulutta fiziksel her şey Microsoft'ta.
- ❌ OpEx maliyeti düşürür. → OpEx maliyetin **türüdür**.
- ❌ Bulut her zaman daha ucuzdur. → 7/24 sabit yükte pay-as-you-go pahalı olabilir; reservation kullan.
- ❌ Daha büyük VM almak HA sağlar. → Tek VM, tek arıza noktasıdır.
- ❌ Serverless'te sunucu yoktur. → Sunucu vardır, yönetimi sağlayıcıdadır.
- ❌ PaaS'ta müşteri işletim sistemini yamar.
- ❌ Microsoft 365 bir Azure servisidir. → Microsoft'un SaaS ürünüdür.
- ❌ Hybrid cloud, iki public cloud sağlayıcısını birlikte kullanmaktır. → O **multicloud**'dur.
- ❌ Elasticity, kapasitenin elle artırılmasıdır. → Elle olan scalability; **otomatik** olan elasticity.
- ✅ Spot VM, Azure kapasiteye ihtiyaç duyunca kesilebilir.

**Mimari ve servisler**

- ❌ Her region'ın üç availability zone'u vardır. → Yalnızca zone destekleyen region'larda en az üç.
- ❌ Her region'ın bir eşi vardır. → Bazı yeni region'ların eşi yok, bazı eşleşmeler tek yönlü.
- ❌ Bir region pair'in iki region'ı farklı coğrafyalarda olabilir. → **Aynı** coğrafyadadır.
- ✅ Bir RG'deki kaynaklar farklı region'larda olabilir.
- ❌ Bir kaynak iki RG'ye ait olabilir. · ❌ RG'ler iç içe olabilir.
- ✅ RG silinince içindeki tüm kaynaklar silinir.
- ✅ RBAC, Policy ve lock alt kapsamlara miras kalır. · ❌ Kaynak, RG'sinin tag'lerini otomatik devralır.
- ❌ Management group kaynak içerir. → Subscription'ları gruplar.
- ❌ VM'i işletim sisteminden kapatınca compute ücreti durur. → **Deallocate** gerekir.
- ❌ Mevcut bir VM sonradan availability set'e eklenebilir. → Yalnızca oluşturulurken.
- ❌ Availability set datacenter arızasına karşı korur. → Zone korur.
- ❌ Azure Functions yalnızca HTTP ile tetiklenir. → Timer, queue, blob…
- ❌ App Service'te uygulama başına ödenir. → **Plan** başına.
- ✅ Container işletim sistemini, VM donanımı sanallaştırır.
- ❌ VNet peering geçişlidir. · ❌ Bir VNet birden çok region'a yayılır. · ❌ Peering'de adres alanları çakışabilir.
- ❌ Azure DNS ile domain satın alınır. → Yalnızca barındırır.
- ❌ ExpressRoute trafiği internet üzerinden şifreli taşır. → O tanım VPN'indir.
- ❌ GRS'te ikincil bölgeden her zaman okunur. → Yalnızca **RA-**GRS'te.
- ❌ ZRS bölgesel felakete dayanır. → Üç zone da aynı region'dadır; bölgesel felaket için GRS/GZRS.
- ❌ LRS'in 3 kopyası datacenter felaketine dayanır. → 3 kopyanın üçü de aynı datacenter'da.
- ❌ Redundancy bir yedektir. → Bir kopyadan silinen veri tüm kopyalardan silinir.
- ❌ Archive'daki blob hemen okunur. → Önce rehydrate.
- ❌ Premium storage hesabında GRS seçilebilir. → Yalnızca LRS/ZRS.
- ❌ Data Box ile sunucu taşınır. → Data Box **veri** taşır; sunucu taşıma Azure Migrate'in işi.
- ❌ Entra ID, Kerberos/LDAP ile domain join sağlar. → Entra Domain Services sağlar.
- ❌ MFA, iki farklı şifre istemektir. → İki farklı **faktör türü** gerekir.
- ❌ Contributor başkasına rol atayabilir. → Yalnızca Owner (ve User Access Administrator).
- ✅ RBAC izinleri toplanır (Reader + Contributor = Contributor).
- ❌ Conditional Access, resource group'ta hangi işlemin yapılacağını belirler. → O RBAC'ın işi.
- ❌ Defender for Cloud yalnızca Azure kaynaklarını korur. → On-prem (Arc) ve AWS/GCP de.
- ❌ Zero Trust güvenlik duvarını gereksiz kılar.
- ✅ Defense in depth'te veri katmanı genellikle saldırganın asıl hedefidir.
- ✅ Secure score yükseldikçe güvenlik duruşu iyileşir.

**Yönetim ve yönetişim**

- ❌ Budget aşılınca kaynaklar durur. → Budget yalnızca uyarır.
- ❌ Gelen (ingress) trafik ücretlidir. → Genellikle ücretsizdir; giden (egress) ücretlidir.
- ❌ Pricing Calculator'ı kullanmak için Azure aboneliği gerekir.
- ❌ Pricing Calculator mevcut harcamanı gösterir. → Gerçekleşen harcama Cost Management'tadır.
- ❌ Azure Policy, kullanıcının kaynak üzerinde ne yapabileceğini belirler. → O RBAC'ın işi.
- ❌ Deny politikası mevcut uyumsuz kaynakları siler. → Yalnızca raporlar.
- ❌ Owner, Deny politikasına veya lock'a takılmaz. → İkisi de Owner'ı durdurur.
- ❌ ReadOnly lock yalnızca silmeyi engeller. → Değiştirmeyi de engeller.
- ❌ Lock, kaynağın içindeki veriyi korur. → Kaynağın kendisini korur.
- ❌ Purview kullanıcı kimliklerini veya maliyetleri yönetir. → Konusu **veridir**.
- ❌ ARM ve ARM template aynı şeydir. · ❌ ARM template imperatiftir. → Deklaratif JSON'dır.
- ❌ Azure CLI yalnızca Linux'ta çalışır.
- ❌ Cloud Shell'i kullanmak için bilgisayara Azure CLI kurmak gerekir. → Tarayıcıda çalışır, kurulum yok.
- ❌ Portal, CLI ve PowerShell farklı kurallarla çalışır. → Hepsi ARM'dan geçer.
- ❌ Azure Arc on-prem sunucuları Azure'a taşır. → Yerinde bırakır, yalnızca yönetir.
- ❌ Advisor önerileri otomatik uygular.
- ❌ Azure Status benim kaynaklarımı gösterir. → Kişisel görünüm Service Health'tedir.
- ❌ Resource Health tüm Azure region'larının durumunu gösterir. → **Tek bir** kaynağın durumunu gösterir.
- ❌ Service Health uygulamamın hatalarını gösterir. → Onlar için Application Insights/Monitor.
- ❌ Uyarı kuralı kendi başına bildirim gönderir. → Action group gönderir.
- ❌ Application Insights yalnızca Azure'daki uygulamaları izler.

#### Sınavın diliyle tetikleyiciler

Sınav İngilizcedir. Soru kökündeki şu kalıpları görünce cevap neredeyse kesinleşir:

**Alan 1: Bulut kavramları**

| Soruda geçen ifade | Cevap |
|---|---|
| "minimize administrative effort" + hazır uygulama | **SaaS** |
| "full control over the operating system" · "lift-and-shift" · "without modifying the application" | **IaaS (VM)** |
| "developers focus only on code" | **PaaS** |
| "pay only for the compute time used" · "event-driven" | **Serverless (Azure Functions)** |
| "no upfront costs" · "pay for what you use" | **Consumption-based model / OpEx** |
| "purchase servers / datacenter" | **CapEx** |
| "automatically add or remove resources based on demand" | **Elasticity** |
| "remain available if a component fails" | **High availability** |
| "keep data on-premises and use the cloud for extra capacity" | **Hybrid cloud** |

**Alan 2: Mimari ve servisler**

| Soruda geçen ifade | Cevap |
|---|---|
| "protect against a datacenter failure" | **Availability zone** / **ZRS** |
| "protect against a regional outage" | **Region pair** / **GRS** |
| "read data from the secondary region" | **RA-GRS / RA-GZRS** |
| "apply governance to multiple subscriptions" | **Management group** |
| "infrequently accessed and stored for at least 30 days" | **Cool tier** |
| "rarely accessed and can tolerate several hours of latency" | **Archive tier** |
| "private connection that does not traverse the public internet" | **ExpressRoute** |
| "encrypted connection over the internet" | **VPN Gateway** |
| "connect two virtual networks" | **VNet peering** |
| "access a PaaS service by using a private IP address" | **Private endpoint** |
| "transfer terabytes of data offline" | **Azure Data Box** |
| "discover and assess on-premises servers before migration" | **Azure Migrate** |
| "sign in once to access multiple applications" | **SSO** |
| "verify identity by using a second method" | **MFA** |
| "require MFA only when users sign in from untrusted locations" | **Conditional Access** |
| "partner users sign in with their own credentials" | **External ID (B2B guest)** |
| "grant the least privilege required" | **RBAC**, en dar kapsamda |
| "never trust, always verify" | **Zero Trust** |
| "security posture across Azure, on-premises and AWS" | **Defender for Cloud** |

**Alan 3: Yönetim ve yönetişim**

| Soruda geçen ifade | Cevap |
|---|---|
| "estimate the monthly cost before deploying" | **Pricing Calculator** |
| "analyze current spending" · "create a budget" | **Cost Management** |
| "identify costs by department or project" | **Tags** |
| "ensure resources are created only in specific regions" | **Azure Policy** |
| "prevent accidental deletion" | **Resource lock (CanNotDelete)** |
| "discover and classify sensitive data" | **Microsoft Purview** |
| "manage on-premises servers from the Azure portal" | **Azure Arc** |
| "deploy resources consistently and repeatedly" | **ARM templates (IaC)** |
| "run commands from a browser without installing tools" | **Cloud Shell** |
| "recommendations to reduce costs or improve reliability" | **Azure Advisor** |
| "notified about planned maintenance affecting your resources" | **Service Health** |
| "query logs from multiple resources" | **Log Analytics** |
| "monitor the performance of a web application" | **Application Insights** |

#### Sınav taktiği

- **Önce soru kökünün son cümlesini oku.** "En düşük maliyet", "en az yönetim yükü", "en yüksek erişilebilirlik" gibi kısıtlar cevabı belirler.
- **NOT / EXCEPT sorularında** soruyu olumluya çevir, her şıkkı işaretle, tek yanlışı seç.
- **Mutlak ifadelere dikkat:** "her zaman", "hiçbir zaman", "yalnızca", "tüm" geçen bir ifade tek bir istisnayla çöker mi?
- **Evet/hayır tablosunda her satır bağımsızdır;** "hepsi evet olamaz" gibi bir kural yoktur.
- **"En iyi" cevabı seç.** Birden çok şık çalışabilir; kısıtı en iyi karşılayanı al. Örneğin VM de web uygulaması çalıştırır, ama soru "OS yönetmeden" diyorsa cevap App Service.
- **Çoklu seçimde kaç cevap istendiğini oku** ("Which two…?"). "Each correct answer presents a complete solution" her şıkkın tek başına yeterli olduğunu, "part of the solution" şıkların birlikte çözüm olduğunu söyler.
- **Yes/No ve sürükle-bırakta her satır ayrı puandır** ("Each correct selection is worth one point"). Emin olmadığın tek satır yüzünden soruyu bırakma, kısmi puan al.
- **Senaryo serisinde ("Does this meet the goal?") geri dönülmez.** Her "Solution" bağımsız değerlendirilir; aynı hedefe birden çok doğru çözüm olabilir, hiç olmayabilir de.
- **Zamanını konu ağırlığına göre böl:** [öncelik haritasındaki](#hangi-konudan-kaç-soru-çıkar) 🔥🔥🔥 konular sınavın kabaca üçte ikisidir.
- **Hiçbir soruyu boş bırakma;** yanlış cevaba ceza yok. 60 saniyeyi aşan soruyu işaretle ve geç; ikinci geçişe sürenin en az %15'ini bırak.
- **Sınavda sorulmayanlar:** komut sözdizimi ezberi, fiyat rakamları, hesaplama ağırlıklı sorular, portal ekranlarının yeri.

---

➡️ [📝 50 soruluk deneme sınavı](5-practice-exam/quiz.md) · [Sınav stratejisi](5-practice-exam/README.md) · [AZ-900 İçindekiler](README.md)
