[← Konu anlatımı](README.md) · [AZ-900 İçindekiler](../README.md)

### 📝 Bölüm 3.4 Quiz Soruları

> Teori: [README.md](README.md) · Sınav alanı: *Describe Azure management and governance* (%30-35) · 21 soru
>
> Sorular gerçek sınavdaki gibi **İngilizce**dir ve Microsoft'un resmî soru tiplerini kullanır: multiple choice, multiple answer, Yes/No, drag and drop (eşleştirme), scenario series ("Does this meet the goal?"). Gerçek sınav soruları NDA kapsamında olduğu için kullanılmadı; sorular özgündür, kalıp ve ifadeler resmî Practice Assessment'la aynı tarzdadır. Önce cevabını ver, sonra `<details>` içindeki Türkçe gerekçeyi oku. Hedef: **≥ 17/21**.

---

#### Soru 1: Tek seçim
Your company wants to receive **personalized recommendations** to identify underutilized virtual machines and reduce costs.

Which service should the company use?

- A) Azure Service Health
- B) Azure Advisor
- C) Azure Monitor alerts
- D) Azure Policy

<details><summary>Cevap</summary>

**B.** Advisor, kullanım verisine dayanarak Cost, Reliability, Security, Performance ve Operational Excellence kategorilerinde öneri verir; "az kullanılan VM'i küçült/kapat" tipik bir Cost önerisidir. Policy kural zorlar, öneri vermez.
</details>

#### Soru 2: Çoklu seçim (üç doğru cevap)
Which **three** are recommendation categories in Azure Advisor? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) Reliability
- B) Compliance
- C) Operational excellence
- D) Cost
- E) Networking

<details><summary>Cevap</summary>

**A, C, D.** Beş kategori: Reliability, Security, Performance, Cost, Operational Excellence. Compliance (uyumluluk) Policy/Defender for Cloud'un, Networking ise bir servis alanının adıdır.
</details>

#### Soru 3: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Azure Advisor automatically applies its recommendations to resources. — Yes: ☐ · No: ☐
- b) Azure Advisor recommendations can be postponed or dismissed. — Yes: ☐ · No: ☐
- c) Azure Advisor also provides security recommendations. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) Yes · c) Yes.** Advisor yalnızca önerir; uygulama kararı kullanıcınındır. Öneriler ertelenebilir/kapatılabilir. Security kategorisi vardır (öneriler Defender for Cloud ile entegredir).
</details>

#### Soru 4: Tek seçim
An administrator wants to be notified by email in advance about planned Microsoft maintenance that will affect the virtual machines **in their subscription** next week.

What should the administrator do?

- A) Check the Azure status page every day.
- B) Create a Service Health alert in Azure Service Health.
- C) Monitor Azure Advisor recommendations.
- D) Create a resource lock.

<details><summary>Cevap</summary>

**B.** Service Health, **senin** subscription'larını ve region'larını etkileyen hizmet sorunlarını ve **planlı bakımı** gösterir ve uyarı (action group ile e-posta) kurulabilir. Azure Status geneldir ve kişiselleştirilmemiştir.
</details>

#### Soru 5: Eşleştirme
Match the Azure Service Health components to the correct requirements.

To answer, drag the appropriate component from the column on the left to its requirement on the right. Each component may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Components:** Azure status · Service Health · Resource Health

1. Determine why a single SQL database was unavailable last night, and whether the issue was caused by the platform — ☐
2. Check, without signing in, whether there is a widespread outage across Azure — ☐
3. View active service issues in the regions and services that you use, and the root cause analysis (RCA) reports of past incidents — ☐

<details><summary>Cevap</summary>

**1 → Resource Health** (tek kaynak) · **2 → Azure status** (genel, herkese açık) · **3 → Service Health** (abonelik/bölge kapsamı, RCA raporları).
</details>

#### Soru 6: Tek seçim
A developer wants to monitor the **request response times, failure rates, and database dependency calls** of a web app.

Which service should the developer use?

- A) Application Insights
- B) Azure Advisor
- C) Resource Health
- D) Azure Arc

<details><summary>Cevap</summary>

**A.** Application Insights, Azure Monitor'un uygulama performans izleme (APM) özelliğidir: istekler, hatalar, bağımlılıklar, exception'lar, availability test'ler.
</details>

#### Soru 7: Tek seçim
Which Azure Monitor tool is used to **query and analyze** log data that is collected from multiple sources?

- A) Metrics explorer
- B) Log Analytics
- C) Azure status
- D) Azure Policy

<details><summary>Cevap</summary>

**B.** Log Analytics, log'ları bir workspace'te toplar ve KQL (Kusto Query Language) ile sorgulatır. Metrics explorer sayısal metriklerin grafiği içindir.
</details>

#### Soru 8: Senaryo serisi
Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

You need to send an **SMS** to the operations team if the CPU usage of a virtual machine stays above 85 percent for 10 minutes.

Solution: You create an Azure Monitor metric alert rule and connect it to an action group that sends an SMS.

Does this meet the goal?

- A) Yes
- B) No

<details><summary>Cevap</summary>

**A (Yes).** Uyarı kuralı (metric alert) koşulu izler; bildirimi (SMS, e-posta, webhook…) **action group** gönderir. Advisor + Policy, Service Health + Azure Status veya Log Analytics + resource lock gibi kombinasyonlar bu hedefi karşılamazdı.
</details>

#### Soru 9: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Azure Monitor can also collect data from resources outside Azure, such as on-premises resources and other clouds. — Yes: ☐ · No: ☐
- b) Application Insights is a feature of Azure Monitor. — Yes: ☐ · No: ☐
- c) Azure Monitor alerts can send notifications only by email. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) No.** Action group'lar e-posta, SMS, push, sesli arama, webhook gibi birçok bildirim ve eylem türünü tetikleyebilir.
</details>

#### Soru 10: Tek seçim
An auditor wants to find out **who deleted** a storage account in a resource group last week.

Where should the auditor look?

- A) Azure Advisor
- B) The Azure activity log
- C) The Azure status page
- D) Application Insights

<details><summary>Cevap</summary>

**B.** Activity Log, subscription düzeyindeki yönetim işlemlerini (kim, ne zaman, hangi kaynağı oluşturdu/değiştirdi/sildi) kaydeder ve Azure Monitor'un bir veri kaynağıdır.
</details>

#### Soru 11: Tek seçim
A team wants to receive an alert when the result of a log query meets the condition "more than 50 error records in the last five minutes."

Which type of alert should the team use?

- A) A metric alert
- B) A log search alert
- C) The Azure status page
- D) A resource lock

<details><summary>Cevap</summary>

**B.** Bir **log sorgusunun** sonucuna dayanan uyarı **log alert**'tir. Metric alert, CPU/istek sayısı gibi **metriklerin** eşiğini izler; Azure Status genel durum sayfasıdır.
</details>

#### Soru 12: Eşleştirme
Match the Application Insights features to the correct descriptions.

To answer, drag the appropriate feature from the column on the left to its description on the right. Each feature may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Features:** Request tracking · Dependency tracking · Exception tracking · Distributed tracing

1. Duration and failure data for the databases and external HTTP services that the app calls — ☐
2. Details of unhandled errors that occur in the app — ☐
3. Viewing the journey of a single user request across multiple services in a single trace — ☐
4. The number and response times of the requests that the app receives — ☐

<details><summary>Cevap</summary>

**1 → Dependency tracking · 2 → Exception tracking · 3 → Distributed tracing · 4 → Request tracking.**
</details>

#### Soru 13: Tek seçim
Users report that an application has become slow. The team first wants to quickly determine **whether the issue is caused by the Azure platform or by its own application**.

Which tool should the team check first?

- A) Azure Service Health
- B) Azure Advisor
- C) The Azure pricing calculator
- D) Azure Policy

<details><summary>Cevap</summary>

**A.** Service Health (ve tek kaynak için Resource Health), kullandığın servis/bölgede Azure kaynaklı bir olay olup olmadığını gösterir. Olay yoksa sorun büyük olasılıkla uygulamadadır → Application Insights ve Log Analytics.
</details>

#### Soru 14: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) The Azure status page shows only the resources of the signed-in user. — Yes: ☐ · No: ☐
- b) Resource Health also shows the past health status of a single resource. — Yes: ☐ · No: ☐
- c) Azure Service Health includes planned maintenance notifications. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) Yes · c) Yes.** Azure Status herkese açık ve geneldir; kişisel görünüm Service Health'tir.
</details>

#### Soru 15: Tek seçim
You need to test **regularly** whether a website is reachable from different locations around the world, and receive an alert if it is not reachable.

Which feature should you use?

- A) Application Insights availability tests
- B) Azure Advisor
- C) A resource lock
- D) Azure DNS

<details><summary>Cevap</summary>

**A.** Availability test'ler uygulamaya belirli aralıklarla farklı konumlardan istek atar ve başarısızlıkta uyarı üretebilir.
</details>

#### Soru 16: Tek seçim
What is the main difference between Azure Advisor and Azure Policy?

- A) Azure Advisor enforces rules, and Azure Policy provides recommendations.
- B) Azure Advisor provides recommendations, and Azure Policy evaluates and enforces rules.
- C) Both are used only for cost.
- D) Both are used only for security.

<details><summary>Cevap</summary>

**B.** Advisor iyi uygulama **önerileri** üretir; Azure Policy kaynakların kurallara uygunluğunu **değerlendirir ve zorlar** (ör. Deny) (→ C1.12).
</details>

#### Soru 17: Eşleştirme
Match the Azure tools to the correct requirements.

To answer, drag the appropriate tool from the column on the left to its requirement on the right. Each tool may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Tools:** Azure Advisor · Application Insights · Log Analytics · Azure Service Health

1. Get a recommendation to spread single-instance virtual machines across availability zones — ☐
2. View the exceptions and slow pages in an application — ☐
3. Read the root cause analysis report of an Azure outage in your region — ☐
4. Filter the error logs of the last 24 hours by using KQL — ☐

<details><summary>Cevap</summary>

**1 → Azure Advisor** (Reliability önerisi) · **2 → Application Insights** · **3 → Azure Service Health** (RCA) · **4 → Log Analytics**.
</details>

#### Soru 18: Çoklu seçim (iki doğru cevap)
Which **two** fundamental types of data does Azure Monitor collect? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) Metrics
- B) Invoices
- C) Logs
- D) Policies

<details><summary>Cevap</summary>

**A ve C.** Metrikler sayısal ve neredeyse gerçek zamanlı değerlerdir; log'lar zaman damgalı olay kayıtlarıdır. Faturalar Cost Management'ın, politikalar Azure Policy'nin konusudur.
</details>

#### Soru 19: Eşleştirme
Match the Azure Service Health event types to the correct notifications.

To answer, drag the appropriate event type from the column on the left to its notification on the right. Each event type may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Event types:** Service issue · Planned maintenance · Health advisory

1. "An API version that you use will be retired in six months. Upgrade to a newer version." — ☐
2. "Errors are currently occurring when accessing Azure Storage in West Europe." — ☐
3. "Updates will be applied to virtual machine hosts next Tuesday. Your virtual machines might be restarted." — ☐

<details><summary>Cevap</summary>

**1 → Health advisory** (kesinti değil, aksiyon gerektiren değişiklik) · **2 → Service issue** (şu anki plansız sorun) · **3 → Planned maintenance** (önceden duyurulan bakım).
</details>

#### Soru 20: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Azure Service Health shows only events that affect the services and regions that you use. — Yes: ☐ · No: ☐
- b) The Operational Excellence category of Azure Advisor provides recommendations for process and deployment best practices. — Yes: ☐ · No: ☐
- c) A metric alert rule does not need an action group to send notifications. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) No.** Service Health kişiselleştirilmiştir (genel durum Azure Status'tadır). Uyarı kuralı koşulu izler; e-posta/SMS gibi bildirimleri **action group** gönderir.
</details>

#### Soru 21: Tek seçim
An order request passes through a web app, a payment service, an inventory service, and a database, in that order. Some requests are slow. The team wants to see how much time **a single request** spends in each of these components **in a single view**.

Which Application Insights capability should the team use?

- A) Availability tests
- B) Distributed tracing
- C) The Azure status page
- D) Metric alerts

<details><summary>Cevap</summary>

**B.** **Distributed tracing**, bir isteğin birden çok servis arasındaki yolculuğunu tek bir izde birleştirir ve yavaşlığın hangi bileşende olduğunu gösterir. Availability test dışarıdan erişilebilirliği ölçer; metric alert eşik uyarısıdır.
</details>

---

**Puanlama:** 19-21 → hazırsın · 15-18 → README 3.2'deki üç Service Health bileşenini ve 5. bölümdeki araç seçimi tablosunu tekrar et · < 15 → konuyu baştan çalış ve 3.6 laboratuvarını yap.

---

➡️ **Sonraki konu:** [5 Deneme Sınavı ve Sınav Stratejisi](../5-practice-exam/README.md) · [AZ-900 İçindekiler](../README.md)
