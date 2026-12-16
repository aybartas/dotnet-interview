[← Konu anlatımı](README.md) · [AZ-900 İçindekiler](../README.md)

### 📝 Bölüm 3.1 Quiz Soruları

> Teori: [README.md](README.md) · Sınav alanı: *Describe Azure management and governance* (%30-35) · 23 soru
>
> Sorular gerçek sınavdaki gibi **İngilizce**dir ve Microsoft'un resmî soru tiplerini kullanır: multiple choice, multiple answer, Yes/No, drag and drop (eşleştirme), scenario series ("Does this meet the goal?"). Gerçek sınav soruları NDA kapsamında olduğu için kullanılmadı; sorular özgündür, kalıp ve ifadeler resmî Practice Assessment'la aynı tarzdadır. Önce cevabını ver, sonra `<details>` içindeki Türkçe gerekçeyi oku. Hedef: **≥ 19/23**.

---

#### Soru 1: Tek seçim
A team wants to estimate the monthly Azure cost of a web app that it **has not deployed yet**. The app will use Azure App Service, Azure SQL Database, and Azure Storage.

Which tool should the team use?

- A) Cost analysis in Microsoft Cost Management
- B) The Azure pricing calculator
- C) Azure Advisor
- D) Azure Service Health

<details><summary>Cevap</summary>

**B.** Pricing Calculator, kurulmamış bir mimarinin tahmini maliyetini hesaplar. Cost analysis gerçekleşen maliyeti gösterir; Advisor mevcut kaynaklar için öneri verir; Service Health olayları bildirir.
</details>

#### Soru 2: Tek seçim
An administrator wants to group the **actual spending to date** in an Azure subscription by resource group and tag, and to view the **forecasted spending** for the end of the month.

Which tool should the administrator use?

- A) The Azure pricing calculator
- B) Cost analysis in Microsoft Cost Management
- C) Azure Policy
- D) Azure Service Health

<details><summary>Cevap</summary>

**B.** Cost Management, **gerçekleşen** maliyeti analiz eder ve geçmiş kullanıma göre **forecast** üretir. Pricing Calculator kurulmamış mimarinin tahminini yapar; Policy kural zorlar; Service Health platform olaylarını bildirir.
</details>

#### Soru 3: Çoklu seçim (iki doğru cevap)
Which **two** factors **directly** affect the cost of an Azure resource? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) The region to which the resource is deployed
- B) The name of the resource
- C) The SKU or size of the resource
- D) The role of the user who created the resource

<details><summary>Cevap</summary>

**A ve C.** Coğrafya (bölge) ve kaynak türü/ayarları (SKU, boyut, tier) maliyet faktörleridir. Ad ve oluşturanın rolü fiyatı değiştirmez.
</details>

#### Soru 4: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Inbound data transfer into Azure datacenters is generally free. — Yes: ☐ · No: ☐
- b) Outbound data transfer (egress) from an Azure region to the internet can be charged. — Yes: ☐ · No: ☐
- c) The price of the same virtual machine size is the same in all Azure regions. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) No.** Ingress genellikle ücretsiz, egress ücretlidir; fiyatlar bölgeye göre değişir.
</details>

#### Soru 5: Senaryo serisi
Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

Your company wants an email to be sent automatically to the finance team when the monthly Azure spending reaches **80 percent** of a defined limit.

Solution: You create an Azure Policy definition that has the Deny effect.

Does this meet the goal?

- A) Yes
- B) No

<details><summary>Cevap</summary>

**B (No).** Policy kaynak kurallarını zorlar; maliyet eşiğinde uyarı göndermez. Doğru çözüm **Cost Management'ta bir budget ve %80 uyarı eşiği** tanımlamaktır (e-posta veya action group). Resource lock ve Pricing Calculator da maliyet uyarısı üretmez.
</details>

#### Soru 6: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) When a budget in Microsoft Cost Management is exceeded, Azure resources are stopped automatically. — Yes: ☐ · No: ☐
- b) A budget alert can be connected to an action group to trigger automation. — Yes: ☐ · No: ☐
- c) Cost analysis can group costs by resource group or tag. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) Yes · c) Yes.** Budget yalnızca uyarır; kapatma gibi eylemler action group üzerinden kurulan otomasyonla yapılır.
</details>

#### Soru 7: Tek seçim
Your company wants to report costs **by department**.

What should you add to the resources?

- A) A resource lock
- B) A **tag**, such as `costCenter`
- C) An additional subscription role
- D) A different region

<details><summary>Cevap</summary>

**B.** Tag'ler (anahtar-değer meta veri) cost analysis'te gruplama ve filtreleme için kullanılır. (Ayrı subscription'lar da bir yöntemdir, ama şıklardaki "rol" yöntem değildir.)
</details>

#### Soru 8: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Tags that are added to a resource group are applied automatically to the resources in the group by default. — Yes: ☐ · No: ☐
- b) Azure Policy can be used to copy missing tags from a resource group to its resources. — Yes: ☐ · No: ☐
- c) Tags consist of name-value pairs. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) Yes · c) Yes.** Tag'ler miras alınmaz; Policy (Modify etkisi, ör. *Inherit a tag from the resource group if missing*) bunu sağlar.
</details>

#### Soru 9: Tek seçim
Your company wants to reduce costs by using its existing **Windows Server and SQL Server licenses** that have Software Assurance on Azure virtual machines.

What should the company use?

- A) Azure Spot Virtual Machines
- B) Azure Hybrid Benefit
- C) Dev/Test pricing
- D) Azure Marketplace

<details><summary>Cevap</summary>

**B.** Azure Hybrid Benefit, mevcut lisansların Azure'da kullanılmasıyla lisans maliyetini düşürür.
</details>

#### Soru 10: Tek seçim
The database server of an application will run 24/7 at the same size for the next three years.

Which option provides the **largest discount**?

- A) Pay-as-you-go
- B) A three-year Azure reservation
- C) Azure Spot Virtual Machines
- D) An Azure free account

<details><summary>Cevap</summary>

**B.** Sabit, uzun süreli yükte taahhütlü indirim en ucuzudur. Spot kesilebilir olduğu için 7/24 kritik veritabanına uygun değildir.
</details>

#### Soru 11: Tek seçim
A developer deleted a virtual machine, but the next month's invoice still shows **disk and public IP address** charges for the virtual machine.

Which cost factor does this illustrate?

- A) Geography
- B) Maintenance (orphaned or unused resources)
- C) Azure Marketplace
- D) Subscription type

<details><summary>Cevap</summary>

**B.** VM'i silmek bağlı kaynakları her zaman silmez; kullanılmayan kaynaklar faturalanmaya devam eder. Çözüm: resource group düzeyinde temizlik, Advisor önerileri.
</details>

#### Soru 12: Eşleştirme
Match the tools to the correct requirements.

To answer, drag the appropriate tool from the column on the left to its requirement on the right. Each tool may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Tools:** Azure pricing calculator · Cost analysis (Microsoft Cost Management) · Budgets (Microsoft Cost Management) · Azure Advisor

1. View last month's actual cost per service — ☐
2. Get a recommendation to resize underutilized virtual machines — ☐
3. Estimate the monthly cost of a new project — ☐
4. Receive an alert when a spending threshold is exceeded — ☐

<details><summary>Cevap</summary>

**1 → Cost analysis · 2 → Azure Advisor · 3 → Pricing calculator · 4 → Budgets.**
</details>

#### Soru 13: Tek seçim
Your company deploys a virtual machine from a paid, third-party software image in Azure Marketplace.

Which statement about the billing is true?

- A) Only the Microsoft virtual machine charge is paid.
- B) The vendor's software charge can be paid in addition to the virtual machine charge.
- C) Azure Marketplace products are always free.
- D) Azure Marketplace products can be purchased only through an Enterprise Agreement.

<details><summary>Cevap</summary>

**B.** Marketplace ürünlerinde Azure altyapı ücreti + yayıncının (satıcının) ürün ücreti olabilir.
</details>

#### Soru 14: Tek seçim
The virtual machines in your company's development environment are used only during business hours on weekdays.

What should you do to reduce costs?

- A) Purchase three-year reservations for the virtual machines.
- B) Automatically stop (deallocate) the virtual machines outside business hours and use Dev/Test pricing.
- C) Move the virtual machines to another region.
- D) Add more tags to the virtual machines.

<details><summary>Cevap</summary>

**B.** Haftada ~60 saat kullanılan VM'i kalan ~108 saat kapatmak compute ücretini yarıdan fazla düşürür; dev/test fiyatlandırması üretim dışı ortamlarda ek indirim sağlar. Reservation, çoğu zaman kapalı duran bir VM için boşa ödeme olur.
</details>

#### Soru 15: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) The result of the Azure pricing calculator is an estimate, and the actual invoice can differ based on usage. — Yes: ☐ · No: ☐
- b) You must have an Azure subscription to use the Azure pricing calculator. — Yes: ☐ · No: ☐
- c) The Azure pricing calculator can show the effect of options such as reservations and Azure Hybrid Benefit. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) Yes.** Calculator herkese açıktır; satın alma seçeneklerini karşılaştırmaya izin verir; sonuç tahmindir.
</details>

#### Soru 16: Tek seçim
An organization wants to ensure that nobody can create resources without a `costCenter` tag.

What should the organization use?

- A) A budget in Microsoft Cost Management
- B) Azure Policy (*Require a tag on resources*, with the Deny effect)
- C) A ReadOnly resource lock
- D) Azure Advisor

<details><summary>Cevap</summary>

**B.** Tag'i zorunlu kılmak Azure Policy'nin işidir (→ C1.12). Budget uyarır; lock silme/değiştirmeyi engeller; Advisor öneri verir.
</details>

#### Soru 17: Çoklu seçim (iki doğru cevap)
Your company is comparing the three-year cost of running a workload in its own datacenter with the cost of running the same workload in Azure.

Which **two** costs should be included for the **on-premises** option to make a fair comparison? Each correct answer presents part of the solution.

NOTE: Each correct selection is worth one point.

- A) Server hardware purchases
- B) Power, cooling, and datacenter staff
- C) Azure outbound data transfer charges
- D) Azure reservation commitments

<details><summary>Cevap</summary>

**A ve B.** Adil bir karşılaştırma için on-prem tarafında donanım + yazılım lisansı + enerji/soğutma + personel gibi **tüm** sahip olma maliyetleri toplanır; Azure tarafında ise yıllık işletme gideri. C ve D Azure tarafının kalemleridir. Örnek: on-prem 380.000 $ (1. yıl, donanım peşin) + 2 × 100.000 $ = 580.000 $; Azure 3 × 90.000 $ = 270.000 $. On-prem'de harcama 1. yılda yığılır (CapEx), Azure'da yıllara eşit yayılır (OpEx).
</details>

#### Soru 18: Tek seçim
Your company wants to **minimize** the cost of interruptible batch data-processing jobs that run at night. The jobs can be restarted if they are interrupted.

Which option should you recommend?

- A) Azure Spot Virtual Machines
- B) A three-year Azure reservation
- C) Azure Hybrid Benefit
- D) Premium SSD disks

<details><summary>Cevap</summary>

**A.** Spot VM, Azure'un boşta kapasitesini büyük indirimle sunar; karşılığında VM geri alınabilir — kesintiye dayanıklı toplu işler için idealdir.
</details>

#### Soru 19: Tek seçim
A student uses free Azure credits and wants **resources to be disabled automatically** when the credits run out, so that no additional charges are incurred.

Which mechanism provides this?

- A) A budget in Microsoft Cost Management (email alert only)
- B) The Azure pricing calculator
- C) The **spending limit** of the subscription
- D) Resource tags

<details><summary>Cevap</summary>

**C.** Spending limit, kredili/ücretsiz abonelik türlerinde kredi bitince kaynakları durdurur (sert sınır). **Budget** harcamayı durdurmaz, yalnızca uyarır; Pricing Calculator tahmin aracıdır; tag'ler raporlama içindir.
</details>

#### Soru 20: Eşleştirme
Match the tags to the correct reporting requirements.

To answer, drag the appropriate tag from the column on the left to its requirement on the right. Each tag may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Tags:** env · costCenter · project · owner

1. Know whom to contact when a resource has a problem — ☐
2. View the costs of the production and test environments separately — ☐
3. Allocate the invoice to department budgets — ☐
4. Calculate the total cloud cost of an e-commerce initiative — ☐

<details><summary>Cevap</summary>

**1 → owner** (sahiplik) · **2 → env** (ortam bazlı) · **3 → costCenter** (departman bazlı maliyet dağıtımı) · **4 → project** (proje bazlı).
</details>

#### Soru 21: Çoklu seçim (iki doğru cevap)
Which **two** factors directly affect the **monthly storage cost** of a storage account? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) The selected redundancy option, such as GZRS instead of LRS
- B) The display names in Microsoft Entra ID of the users who access the account
- C) The access tier of the data (Hot, Cool, Cold, or Archive)
- D) The number of tags assigned to the account

<details><summary>Cevap</summary>

**A ve C.** Storage maliyeti; saklanan veri miktarı, **redundancy** (daha çok kopya = daha pahalı), **access tier** ve işlem sayısıyla belirlenir. Kullanıcı adları ve tag sayısı ücreti etkilemez.
</details>

#### Soru 22: Çoklu seçim (iki doğru cevap)
Your company wants to reduce its Azure bill.

Which **two** actions are valid **cost optimization** steps? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) Resize underutilized virtual machines to a smaller size (right-sizing).
- B) Upgrade all storage accounts from LRS to RA-GZRS.
- C) Delete unused disks and public IP addresses.
- D) Purchase a three-year reservation for every resource, regardless of usage.

<details><summary>Cevap</summary>

**A ve C.** Doğru boyutlandırma ve kullanılmayan kaynakların silinmesi doğrudan tasarruftur. RA-GZRS maliyeti **artırır** (B); reservation yalnızca **sürekli çalışacak, sabit** yüklerde mantıklıdır — her kaynağa uygulamak kısa süreli/değişken yüklerde boşa ödeme demektir (D).
</details>

#### Soru 23: Tek seçim
Your company notices that its invoice increases as the amount of data that its application sends from Azure **to the internet** increases. Data uploaded into Azure does not affect the invoice.

Which cost factor does this illustrate?

- A) Price differences between regions
- B) Network bandwidth: outbound (egress) traffic is charged, and inbound traffic is generally free
- C) Subscription type
- D) Missing tags

<details><summary>Cevap</summary>

**B.** Ağ trafiğinde **gelen** (ingress) veri genellikle ücretsiz, **giden** (egress) — internete, bölgeler arası — veri ücretlidir.
</details>

---

**Puanlama:** 21-23 → hazırsın · 17-20 → README 3.2–3.3 (araç ayrımı, Cost Management) ve 3.4 (tag kuralları) bölümlerini tekrar et · < 17 → konuyu baştan çalış, sonra bu quiz'i yeniden çöz.

---

➡️ **Sonraki konu:** [3.2 Yönetişim ve Uyumluluk: Policy, Locks, Tags, Purview](../3.2-governance-compliance/README.md) · [AZ-900 İçindekiler](../README.md)
