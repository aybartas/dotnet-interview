[← Konu anlatımı](README.md) · [AZ-900 İçindekiler](../README.md)

### 📝 Bölüm 1.1 Quiz Soruları

> Teori: [README.md](README.md) · Sınav alanı: *Describe cloud concepts* (%25-30) · 22 soru
>
> Sorular gerçek sınavdaki gibi **İngilizce**dir ve Microsoft'un resmî soru tiplerini kullanır: multiple choice, multiple answer, Yes/No, hot area (cümle tamamlama), drag and drop (eşleştirme). Gerçek sınav soruları NDA kapsamında olduğu için kullanılmadı; sorular özgündür, kalıp ve ifadeler resmî Practice Assessment'la aynı tarzdadır. Önce cevabını ver, sonra `<details>` içindeki Türkçe gerekçeyi oku. Hedef: **≥ 18/22**.

---

#### Soru 1: Tek seçim
Which statement **best** describes cloud computing?

- A) Consolidating a company's own servers onto a single physical host by using virtualization
- B) The delivery of computing services over the internet, on demand, with pay-as-you-go pricing
- C) Running applications only through a web browser
- D) Backing up data to more than one datacenter

<details><summary>Cevap</summary>

**B.** Tanımın üç ayağı: internet üzerinden, ihtiyaç anında (on-demand), kullanım kadar ücret (measured service). A sanallaştırmadır (bulutun bir teknolojisi, kendisi değil); C yalnızca SaaS'ın bir özelliği; D yedeklemedir.
</details>

#### Soru 2: Çoklu seçim (iki doğru cevap)
Which **two** are characteristics of cloud computing? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) On-demand self-service
- B) Dedicated single-tenant hardware
- C) Measured service
- D) Long-term hardware contracts

<details><summary>Cevap</summary>

**A ve C.** Bulutun beş temel niteliği (NIST): on-demand self-service, broad network access, resource pooling (çok kiracılı havuz — B'nin tersi), rapid elasticity, measured service. D, bulutun ortadan kaldırdığı şeydir.
</details>

#### Soru 3: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) With SaaS, managing user accounts and access permissions is the responsibility of the customer. — Yes: ☐ · No: ☐
- b) With IaaS, maintaining the physical servers is the responsibility of the customer. — Yes: ☐ · No: ☐
- c) With PaaS, operating system patches are the responsibility of Microsoft. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) Yes.** Hesaplar ve kimlikler her modelde müşteride; fiziksel katmanlar bulutun her modelinde Microsoft'ta; işletim sistemi IaaS'ta müşteride, PaaS'ta Microsoft'ta.
</details>

#### Soru 4: Tek seçim
Your company runs an Azure virtual machine (IaaS). Which of the following is the responsibility of **Microsoft**?

- A) Applying security patches to the operating system of the virtual machine
- B) Ensuring that users who access the virtual machine use multifactor authentication (MFA)
- C) Replacing failed hardware on the physical host that runs the virtual machine
- D) Configuring the firewall rules of the application on the virtual machine

<details><summary>Cevap</summary>

**C.** IaaS'ta Microsoft fiziksel host, fiziksel ağ ve datacenter'dan sorumludur. OS (A), kimlik/MFA (B) ve uygulama/ağ kuralları (D) müşteridedir.
</details>

#### Soru 5: Tek seçim
According to the shared responsibility model, for which of the following is the customer **always** responsible, regardless of the deployment type?

- A) Operating systems
- B) Network controls
- C) Information and data
- D) Applications

<details><summary>Cevap</summary>

**C.** Her zaman müşteride kalan üçlü: bilgi ve veri; cihazlar (mobil ve PC); hesaplar ve kimlikler. OS PaaS'ta, ağ kontrolleri ve uygulamalar SaaS'ta Microsoft'a geçer.
</details>

#### Soru 6: Cümle tamamlama
Select the answer that correctly completes the sentence.

> According to the shared responsibility model, **[answer choice]** places the most management responsibility on the customer.

- A) Infrastructure as a service (IaaS)
- B) Platform as a service (PaaS)
- C) Software as a service (SaaS)
- D) Serverless computing

<details><summary>Cevap</summary>

**A.** Müşterinin sorumluluğu en fazladan en aza: **On-prem → IaaS → PaaS → SaaS.** Bulut hizmet türleri arasında en fazla yönetim yükü IaaS'tadır (OS, runtime, uygulama, ağ kontrolleri müşteride). Her adımda bir katman grubu Microsoft'a geçer: IaaS'ta fiziksel katman, PaaS'ta işletim sistemi, SaaS'ta uygulama. Serverless (D) PaaS'ın bir alt türüdür.
</details>

#### Soru 7: Cümle tamamlama
Select the answer that correctly completes the sentence.

> With PaaS, responsibility for the identity and directory infrastructure is **[answer choice]**.

- A) assigned entirely to the customer
- B) shared between the customer and Microsoft
- C) assigned entirely to Microsoft
- D) assigned to neither the customer nor Microsoft

<details><summary>Cevap</summary>

**B.** Kimlik altyapısı IaaS'ta müşteride, PaaS ve SaaS'ta **paylaşımlıdır**: altyapıyı (ör. Entra ID) Microsoft işletir, doğru yapılandırmayı (politikalar, roller) müşteri yapar.
</details>

#### Soru 8: Tek seçim
A bank must keep customer data in its own datacenter to meet regulatory requirements. The bank also wants the front end of its mobile banking app to scale quickly during marketing campaigns.

Which cloud model should the bank use?

- A) Public cloud
- B) Private cloud
- C) Hybrid cloud
- D) Multicloud

<details><summary>Cevap</summary>

**C.** Hassas veri kurum içinde (private/on-prem), ölçeklenmesi gereken ön yüz public cloud'da → ikisinin birlikte kullanımı hybrid cloud'dur. B ölçek ihtiyacını karşılamaz; A veri yerleşimi gereksinimini karşılamaz; D birden çok public sağlayıcı demektir.
</details>

#### Soru 9: Tek seçim
A company runs workloads in Azure and in another public cloud provider. The company does **not** have its own datacenter.

Which term describes this approach?

- A) Hybrid cloud
- B) Private cloud
- C) Multicloud
- D) Community cloud

<details><summary>Cevap</summary>

**C.** Birden çok public cloud sağlayıcısı = multicloud. Hybrid, kurum içi (private) altyapı ile public cloud'un birlikte kullanımıdır; burada kurum içi altyapı yok.
</details>

#### Soru 10: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) A private cloud is cloud infrastructure dedicated to a single organization. — Yes: ☐ · No: ☐
- b) To use a public cloud, you must first purchase server hardware. — Yes: ☐ · No: ☐
- c) A hybrid cloud lets you move excess workload to the public cloud when on-premises capacity is insufficient. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) Yes.** Public cloud'da ön yatırım yoktur; donanım sağlayıcınındır. Fazla yükü public cloud'a taşımak (cloud bursting), hybrid'in klasik kullanım senaryosudur.
</details>

#### Soru 11: Tek seçim
Which of the following is an example of **capital expenditure (CapEx)**?

- A) A monthly Azure invoice
- B) Purchasing servers and storage units for an on-premises datacenter
- C) A per-user monthly Microsoft 365 subscription
- D) A virtual machine that is billed per hour

<details><summary>Cevap</summary>

**B.** CapEx, fiziksel altyapıya baştan yapılan, amortismanla yıllara yayılan yatırımdır. A, C, D dönemsel, kullanıma bağlı giderlerdir → OpEx.
</details>

#### Soru 12: Çoklu seçim (iki doğru cevap)
Which **two** are benefits of the consumption-based model? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) No upfront costs
- B) A fixed monthly bill
- C) No payment for capacity that is not used
- D) Ownership of the hardware transfers to the customer

<details><summary>Cevap</summary>

**A ve C.** Tüketim bazlı modelde maliyet kullanımla orantılıdır, dolayısıyla fatura **değişkendir** (B yanlış); donanım sağlayıcıda kalır (D yanlış).
</details>

#### Soru 13: Cümle tamamlama
Select the answer that correctly completes the sentence.

> Migrating from an on-premises datacenter to a public cloud typically shifts IT spending **[answer choice]**.

- A) from operational expenditure (OpEx) to capital expenditure (CapEx)
- B) from capital expenditure (CapEx) to operational expenditure (OpEx)
- C) from capital expenditure (CapEx) to capital expenditure (CapEx)
- D) No change is required

<details><summary>Cevap</summary>

**B.** Donanım yatırımı (CapEx) yerine dönemsel hizmet bedeli (OpEx) ödenir.
</details>

#### Soru 14: Tek seçim
Your company has an accounting application that will run 24/7 for the next three years. The workload is steady and predictable.

You need to minimize the compute costs for the application.

Which pricing option should you recommend?

- A) Pay-as-you-go
- B) Azure Spot Virtual Machines
- C) Azure reservations (three-year term) or an Azure savings plan
- D) An Azure free account

<details><summary>Cevap</summary>

**C.** Sabit ve uzun süreli yükte taahhüt karşılığı indirim en ucuzudur. Spot (B) kesilebildiği için 7/24 kritik iş için uygun değildir; pay-as-you-go (A) esneklik için ödenen primdir; ücretsiz hesap (D) üretim yükü için değildir.
</details>

#### Soru 15: Tek seçim
A film studio runs a nightly rendering job that processes thousands of frames. The job can resume from where it stopped if it is interrupted. Cost is the most important requirement.

Which compute option should you recommend?

- A) Azure Spot Virtual Machines
- B) Azure reservations (three-year term)
- C) Standard pay-as-you-go virtual machines
- D) Servers purchased for an on-premises datacenter

<details><summary>Cevap</summary>

**A.** Kesintiye dayanıklı, esnek zamanlı toplu iş = spot VM'in tipik kullanımı; Azure'un boşta kapasitesi çok düşük fiyata kullanılır, karşılığında VM geri alınabilir (eviction).
</details>

#### Soru 16: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) When you purchase an Azure reservation, you pay for the commitment even if the virtual machine is stopped. — Yes: ☐ · No: ☐
- b) Azure Spot Virtual Machines can be evicted when Azure needs the capacity back. — Yes: ☐ · No: ☐
- c) The pay-as-you-go pricing model requires a long-term commitment. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) No.** Reservation bir taahhüttür (kullanım değil, rezerve edilen kapasite ödenir); spot kesilebilir kapasitedir; pay-as-you-go'nun tanımı taahhütsüzlüktür.
</details>

#### Soru 17: Tek seçim
A developer is starting to learn Azure and wants to avoid an unexpected invoice.

What should the developer do **first**?

- A) Purchase an Azure reservation.
- B) Create a budget with alert thresholds for the subscription.
- C) Deploy all resources to a single Azure region.
- D) Use Azure Spot Virtual Machines.

<details><summary>Cevap</summary>

**B.** Cost Management bütçesi, harcama eşiğe yaklaşınca uyarı gönderir. Dikkat: bütçe harcamayı **durdurmaz**, yalnızca bildirir. Her laboratuvarı kaynakları silerek (`az group delete`) bitirmek ikinci kuraldır.
</details>

#### Soru 18: Tek seçim
Your company migrates its email from on-premises Exchange servers to Microsoft 365 (SaaS).

After the migration, which task remains the responsibility of **your company**?

- A) Patching the operating systems of the email servers
- B) Replacing the server hardware in the datacenter
- C) Enforcing MFA for user accounts and classifying mailbox data correctly
- D) Upgrading the email application to a new version

<details><summary>Cevap</summary>

**C.** SaaS'ta uygulama, OS ve fiziksel katman Microsoft'tadır (A, B, D); hesaplar/kimlikler ve veri her modelde müşteride kalır.
</details>

#### Soru 19: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) With IaaS, the virtualization layer (hypervisor) that runs the virtual machines is the responsibility of Microsoft. — Yes: ☐ · No: ☐
- b) With PaaS, the security of the physical datacenter is shared between the customer and Microsoft. — Yes: ☐ · No: ☐
- c) With IaaS, patching the operating system of a virtual machine is the responsibility of the customer. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) Yes.** Fiziksel datacenter, fiziksel ağ, host'lar ve üzerlerindeki sanallaştırma katmanı bulutun **her** modelinde tamamen Microsoft'tadır (paylaşılmaz). İşletim sistemi IaaS'ta müşteride, PaaS ve SaaS'ta Microsoft'tadır.
</details>

#### Soru 20: Tek seçim
A healthcare organization has the following requirements:

- Patient data must remain under the **physical control** of the organization.
- The appointment website must scale quickly during campaigns.

Which deployment model meets **both** requirements?

- A) Public cloud only
- B) Hybrid cloud, with patient data in on-premises private infrastructure and the website in the public cloud
- C) Multicloud, with two different public cloud providers
- D) SaaS applications only

<details><summary>Cevap</summary>

**B.** "Verinin fiziksel kontrolde kalması" private altyapıyı, "hızla ölçeklenme" public cloud'u gerektirir; ikisinin birlikte kullanımı **hybrid cloud**'dur. Yalnızca "veri belirli bir ülkede kalsın" denseydi, o coğrafyadaki bir Azure region'ını seçmek yeterli olabilirdi; ancak fiziksel kontrol şartı bunu dışarıda bırakır. Multicloud birden çok public cloud'dur ve fiziksel kontrol sağlamaz.
</details>

#### Soru 21: Tek seçim
Which of the following is a **limitation** of a private cloud?

- A) The organization has no control over the physical infrastructure.
- B) Capacity is limited to the hardware that the organization owns, and the organization pays for hardware, maintenance, and staff.
- C) Resources share the same physical infrastructure with other organizations.
- D) The pay-as-you-go model is mandatory.

<details><summary>Cevap</summary>

**B.** Private cloud tam kontrol ve uyumluluk sağlar; bedeli **CapEx**, bakım/personel yükü ve donanımla sınırlı ölçektir. A ve C public cloud'un özellikleridir; D tüketim bazlı modeldir.
</details>

#### Soru 22: Çoklu seçim (iki doğru cevap)
Your company plans to move from its on-premises datacenter to a consumption-based cloud model.

Which **two** outcomes are a direct result of the move? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) The company no longer needs to purchase hardware in advance for peak load.
- B) The company stops paying for a resource when the resource is deleted.
- C) The monthly bill is always fixed and known in advance.
- D) The physical security of the datacenter becomes the responsibility of the company.

<details><summary>Cevap</summary>

**A ve B.** Tüketim bazlı modelde ön yatırım yoktur, kapasite talebi izler ve kullanılmayan kaynak için ödenmez. Fatura kullanıma göre **değişir** (C yanlış; öngörmek için bütçe ve forecast kullanılır). Fiziksel güvenlik bulutta Microsoft'tadır (D yanlış).
</details>

---

**Puanlama:** 20-22 → hazırsın · 16-19 → README'nin 3.2 ve 3.4 bölümlerini tekrar et · < 16 → konuyu baştan çalış, sonra bu quiz'i yeniden çöz.

---

➡️ **Sonraki konu:** [1.2 Bulutun Temel Faydaları](../1.2-cloud-benefits/README.md) · [AZ-900 İçindekiler](../README.md)
