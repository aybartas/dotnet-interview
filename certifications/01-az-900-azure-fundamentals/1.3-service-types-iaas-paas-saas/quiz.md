[← Konu anlatımı](README.md) · [AZ-900 İçindekiler](../README.md)

### 📝 Bölüm 1.3 Quiz Soruları

> Teori: [README.md](README.md) · Sınav alanı: *Describe cloud concepts* (%25-30) · 20 soru
>
> Sorular gerçek sınavdaki gibi **İngilizce**dir ve Microsoft'un resmî soru tiplerini kullanır: multiple choice, multiple answer, Yes/No, hot area (cümle tamamlama), drag and drop (eşleştirme). Gerçek sınav soruları NDA kapsamında olduğu için kullanılmadı; sorular özgündür, kalıp ve ifadeler resmî Practice Assessment'la aynı tarzdadır. Önce cevabını ver, sonra `<details>` içindeki Türkçe gerekçeyi oku. Hedef: **≥ 16/20**.

---

#### Soru 1: Tek seçim
Your company plans to migrate an on-premises application to the cloud **without making any code changes**. The company must retain full control of the operating system.

Which cloud service type should you recommend?

- A) Software as a service (SaaS)
- B) Platform as a service (PaaS)
- C) Infrastructure as a service (IaaS)
- D) Serverless computing

<details><summary>Cevap</summary>

**C.** Lift-and-shift ve OS üzerinde tam kontrol = IaaS (Azure Virtual Machines). PaaS ve serverless OS erişimi vermez; SaaS hazır uygulamadır.
</details>

#### Soru 2: Eşleştirme
Match the products to the correct cloud service types.

To answer, drag the appropriate cloud service type from the column on the left to its product on the right. Each cloud service type may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Cloud service types:** IaaS · PaaS · SaaS

1. Azure Virtual Machines — ☐
2. Azure SQL Database — ☐
3. Microsoft 365 — ☐
4. Azure App Service — ☐
5. Dynamics 365 — ☐

<details><summary>Cevap</summary>

**1 → IaaS · 2 → PaaS · 3 → SaaS · 4 → PaaS · 5 → SaaS.**
</details>

#### Soru 3: Tek seçim
A development team plans to publish a web API. The team does not want to patch operating systems, configure servers, or install runtimes. The team wants to focus only on its code.

Which cloud service type should the team use?

- A) Infrastructure as a service (IaaS)
- B) Platform as a service (PaaS)
- C) Software as a service (SaaS)
- D) On-premises

<details><summary>Cevap</summary>

**B.** Kendi kodunu çalıştırıp OS/runtime yönetmemek PaaS'tır (ör. App Service). SaaS hazır uygulama olduğundan kendi API'lerini yayınlamaya uygun değildir.
</details>

#### Soru 4: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) With PaaS, operating system updates are the responsibility of the customer. — Yes: ☐ · No: ☐
- b) Of the three cloud service types, IaaS gives the customer the most control. — Yes: ☐ · No: ☐
- c) With SaaS, the customer must install new versions of the application. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) Yes · c) No.** PaaS'ta OS Microsoft'ta; IaaS en fazla kontrolü verir; SaaS'ta uygulama güncellemeleri sağlayıcıdadır.
</details>

#### Soru 5: Tek seçim
A company installs and runs SQL Server on an Azure virtual machine.

Which cloud service type is this deployment?

- A) Infrastructure as a service (IaaS)
- B) Platform as a service (PaaS)
- C) Software as a service (SaaS)
- D) Serverless computing

<details><summary>Cevap</summary>

**A.** VM üzerinde SQL Server = IaaS: OS ve SQL Server yamaları müşteride. Yönetilen bir Azure SQL Database olsaydı PaaS olurdu.
</details>

#### Soru 6: Tek seçim
An organization wants its 300 employees to use email, calendar, and office applications **immediately**. The organization does not want to manage any servers or applications.

Which cloud service type should the organization use?

- A) Infrastructure as a service (IaaS)
- B) Platform as a service (PaaS)
- C) Software as a service (SaaS)
- D) Hybrid cloud

<details><summary>Cevap</summary>

**C.** Hazır uygulamayı abonelikle kullanmak SaaS'tır (ör. Microsoft 365). D bir dağıtım modelidir, hizmet türü değildir.
</details>

#### Soru 7: Çoklu seçim (iki doğru cevap)
Which **two** are characteristics of serverless computing? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) The customer selects the size of the virtual machines that run the code and patches them.
- B) Code is triggered by an event, such as an HTTP request, a queue message, or a file upload.
- C) Resources scale automatically based on load, and there is no charge when the code is idle.
- D) Resources run 24/7 on dedicated capacity for a fixed price.

<details><summary>Cevap</summary>

**B ve C.** Serverless: olay tetiklemeli, otomatik ölçekleme (sıfıra kadar), kullanım kadar ücret, altyapı yönetimi yok. A IaaS'ı, D sabit kapasiteli planları anlatır.
</details>

#### Soru 8: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) With serverless computing, there are no physical servers that run the code. — Yes: ☐ · No: ☐
- b) Azure Functions is a serverless compute service. — Yes: ☐ · No: ☐
- c) With serverless computing, you typically pay only for the executions and the time that the code runs. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) Yes · c) Yes.** Sunucular vardır; sağlanmaları ve yönetimleri sağlayıcıdadır. Functions Azure'un serverless bilgi işlem hizmetidir; serverless'te ücret genellikle çağrı ve çalışma süresine göre ölçülür, boşta ücret yoktur.
</details>

#### Soru 9: Tek seçim
An application must create a thumbnail of each photo that users upload to an Azure Blob Storage account. Uploads arrive irregularly during the day, and there are almost none at night. The company wants to pay only when processing occurs.

Which solution should you recommend?

- A) A virtual machine that runs 24/7
- B) Azure Functions
- C) Microsoft 365
- D) An on-premises server

<details><summary>Cevap</summary>

**B.** Olay (blob yükleme) ile tetiklenen, düzensiz yük ve "yalnızca çalışırken ödeme" = serverless, Azure Functions. VM (A) boşta da ücretlidir.
</details>

#### Soru 10: Cümle tamamlama
Select the answer that correctly completes the sentence.

> When compared to IaaS and PaaS, SaaS **[answer choice]**.

- A) requires the least management effort from the customer
- B) gives the customer the most control over the operating system
- C) requires the customer to patch the application
- D) requires the customer to manage the runtime

<details><summary>Cevap</summary>

**A.** Müşterinin yönetim yükü en fazladan en aza: **IaaS → PaaS → SaaS.** Kontrol de aynı sırayla azalır; OS üzerinde en fazla kontrol IaaS'tadır (B). SaaS'ta uygulama yamaları ve runtime sağlayıcıdadır (C, D).
</details>

#### Soru 11: Tek seçim
Which scenario is the **most** typical use case for IaaS?

- A) Providing employees with a ready-to-use CRM application
- B) Creating test environments with custom software that developers can deploy in minutes and delete when they are finished
- C) Subscribing to a ready-to-use email and office suite
- D) Publishing a web API without managing an operating system

<details><summary>Cevap</summary>

**B.** Hızla açılıp kapatılan, özel yapılandırmalı test/geliştirme ortamları IaaS'ın klasik senaryosudur. A → SaaS, C → SaaS, D → PaaS.
</details>

#### Soru 12: Tek seçim
A company wants to run a small piece of code when an event occurs. The company does **not** want to manage servers and wants to pay only for the time that the code runs.

Which option meets these requirements?

- A) Azure Virtual Machines (IaaS)
- B) Azure Functions (serverless)
- C) Microsoft 365 (SaaS)
- D) An on-premises server

<details><summary>Cevap</summary>

**B.** Olay tetiklemeli kodu sunucu yönetmeden ve kullanım kadar ücretle çalıştırmak **Azure Functions**'tır (serverless). VM'ler (A) 7/24 açıkken boşta da ücretlenir ve OS yönetimi gerektirir.
</details>

#### Soru 13: Cümle tamamlama
Select the answer that correctly completes the sentence.

> With **[answer choice]**, the cloud provider manages the hardware, the operating system, and the runtime, and the customer manages the application and its data.

- A) Infrastructure as a service (IaaS)
- B) Platform as a service (PaaS)
- C) Software as a service (SaaS)
- D) On-premises

<details><summary>Cevap</summary>

**B.** PaaS'ın tanımı: platform (OS, runtime, ara katman) sağlayıcıda, uygulama ve veri müşteride.
</details>

#### Soru 14: Tek seçim
A software team will run an application that it developed. The team wants to **minimize administrative effort**.

Which service should the team use?

- A) Azure Virtual Machines
- B) Azure App Service
- C) Microsoft 365
- D) Servers in the team's own datacenter

<details><summary>Cevap</summary>

**B.** "En az yönetim yükü" sorusunda SaaS (C) ancak ihtiyaç **hazır bir uygulamayla** karşılanıyorsa doğrudur; burada ekip **kendi uygulamasını** çalıştıracak, bu yüzden en az yükü PaaS (App Service) verir.
</details>

#### Soru 15: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) A workload can first be migrated to IaaS by using lift-and-shift, and later be refactored to PaaS. — Yes: ☐ · No: ☐
- b) With SaaS, managing user accounts and access permissions is the responsibility of the provider. — Yes: ☐ · No: ☐
- c) For a very high and constant workload, a resource that runs 24/7 can be more cost-effective than serverless computing. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) Yes.** Kademeli taşıma (önce rehost, sonra refactor) yaygın bir stratejidir. Hesaplar ve kimlikler her modelde müşteridedir (→ C1.1). Serverless düşük/düzensiz yükte ucuzdur; sürekli yüksek yükte çağrı + GB-saniye toplamı sabit bir plandan fazla olabilir.
</details>

#### Soru 16: Eşleştirme
Match the cloud service types to the correct scenarios.

To answer, drag the appropriate cloud service type from the column on the left to its scenario on the right. Each cloud service type may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Cloud service types:** IaaS · PaaS · SaaS

1. A team wants to publish its own web API without managing an operating system. — ☐
2. A company wants to migrate a legacy application that requires a custom driver without changing it. — ☐
3. Employees will be provided with a ready-to-use email and calendar application. — ☐
4. Developers need custom-configured test servers that they can deploy in minutes and delete when they are finished. — ☐

<details><summary>Cevap</summary>

**1 → PaaS** (App Service) · **2 → IaaS** (VM, lift-and-shift) · **3 → SaaS** (Microsoft 365) · **4 → IaaS** (test/geliştirme ortamı VM'leri).
</details>

#### Soru 17: Tek seçim
An application runs in **Azure App Service**.

Which of the following remains the responsibility of the **customer**?

- A) Patching the operating systems of the servers that run App Service
- B) The application code and the data that the application stores
- C) Hardware failures of the physical servers
- D) Installing and maintaining the runtime (such as .NET) at the platform level

<details><summary>Cevap</summary>

**B.** PaaS'ta Microsoft altyapıyı, işletim sistemini ve runtime'ı yönetir; müşteri **kodunu, verisini** ve uygulama yapılandırmasını yönetir. A, C ve D Microsoft'tadır.
</details>

#### Soru 18: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Azure Virtual Machines is an IaaS offering that gives the customer full control of the operating system. — Yes: ☐ · No: ☐
- b) A company that uses Microsoft 365 is not responsible for the security of its user accounts and data. — Yes: ☐ · No: ☐
- c) A serverless function typically incurs no compute charges when it is not running. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) Yes.** SaaS'ta bile hesaplar, kimlikler ve veri müşteride kalır (→ C1.1). Serverless'te ücret çağrı ve çalışma süresine göredir; boşta ücret yoktur.
</details>

#### Soru 19: Tek seçim
Which of the following is a **disadvantage** of PaaS when compared to IaaS?

- A) The customer must apply operating system patches.
- B) You cannot install a custom component or change an operating system setting that the platform does not support.
- C) The application cannot be scaled.
- D) The customer must purchase the physical servers.

<details><summary>Cevap</summary>

**B.** PaaS daha az yönetim yükü getirir ama **daha az kontrol** demektir: OS'a erişim yoktur, platformun izin vermediği bileşen kurulamaz. A IaaS'ın yüküdür; PaaS yerleşik ölçekleme sunar (C yanlış); fiziksel sunucular hiçbir bulut modelinde müşteride değildir (D yanlış).
</details>

#### Soru 20: Tek seçim
A team wants to run short, event-triggered code. The service must **not require provisioning servers**, must **scale automatically** when the load increases, and must **charge only for the time that the code runs**.

Which model and Azure service meet these requirements?

- A) IaaS — Azure Virtual Machines
- B) Serverless — Azure Functions
- C) SaaS — Microsoft 365
- D) Private cloud — an on-premises server

<details><summary>Cevap</summary>

**B.** Olay tetiklemeli çalışma, otomatik ölçekleme (sıfıra kadar), kullanım kadar ücret ve altyapı yönetiminin olmaması **serverless**'in nitelikleridir; Azure'daki örneği **Azure Functions**'tır. Serverless, PaaS'ın en "yönetimsiz" biçimidir.
</details>

---

**Puanlama:** 18-20 → hazırsın · 14-17 → README 3.6'daki karar sırasını ve "aynı teknoloji, farklı tür" tablosunu tekrar et · < 14 → konuyu baştan çalış, sonra bu quiz'i yeniden çöz.

---

➡️ **Sonraki konu:** [2.1 Azure Temel Mimari Bileşenleri](../2.1-core-architecture/README.md) · [AZ-900 İçindekiler](../README.md)
