[← Konu anlatımı](README.md) · [AZ-900 İçindekiler](../README.md)

### 5.2 50 Soruluk AZ-900 Deneme Sınavı

> Strateji ve kullanım: [5.1 Sınav Stratejisi](README.md) · Müfredat: *skills measured as of July 20, 2026*
>
> **Kurallar:** 45 dakika, kapalı kitap. Cevaplarını ayrı bir yere yaz; `<details>` bloklarını sınav bitene kadar açma. Her sorunun etiketi, sorunun **konusunu** (C1.x) ve **alanını** gösterir: **A** = Describe cloud concepts · **B** = Describe Azure architecture and services · **C** = Describe Azure management and governance.
>
> Dağılım resmî ağırlıklara göre: **A 14 soru (%28) · B 19 soru (%38) · C 17 soru (%34)**. Sorular gerçek sınavdaki gibi **İngilizce**dir ve Microsoft'un resmî soru tiplerini kullanır (multiple choice, multiple answer, Yes/No, hot area, drag and drop, scenario series); gerekçeler Türkçedir. Gerçek sınav soruları NDA kapsamında olduğu için kullanılmadı; sorular özgündür. Gerçek sınavın puanı ölçeklenmiştir (geçme 700/1000); buradaki yüzde yalnızca bir göstergedir.

---

#### Soru 1: `[A · C1.1]` Tek seçim
Which of the following is an example of **operational expenditure (OpEx)**?

- A) Constructing a new datacenter building
- B) Purchasing a storage unit that will be used for five years
- C) An Azure virtual machine that is billed for the hours that it is used
- D) Purchasing a generator for a server room

<details><summary>Cevap</summary>

**C.** Kullanıma göre dönem dönem ödenen bulut hizmeti OpEx'tir. A, B, D fiziksel altyapıya baştan yapılan yatırımlardır (CapEx).
</details>

#### Soru 2: `[B · C1.4]` Tek seçim
You need to ensure that an application is not affected if **a single datacenter** within an Azure region becomes completely unavailable.

What should you use?

- A) Region pairs
- B) Availability zones
- C) Resource groups
- D) Management groups

<details><summary>Cevap</summary>

**B.** Availability zone'lar bir region içinde fiziksel olarak ayrı (bağımsız güç, soğutma, ağ) datacenter gruplarıdır; datacenter arızasına karşı korur. Region pair **bölgesel** felakete karşıdır.
</details>

#### Soru 3: `[C · C1.12]` Tek seçim
Your company wants employees to be able to create resources only in the **West Europe and North Europe** regions. Attempts to create resources in other regions must be **denied**.

What should the company use?

- A) Resource locks
- B) Azure Policy
- C) Azure role-based access control (Azure RBAC)
- D) Resource tags

<details><summary>Cevap</summary>

**B.** *Allowed locations* politikası (Deny etkisi) izin verilmeyen bölgede oluşturma isteğini reddeder. RBAC **kimin** ne yapabileceğini belirler, kaynağın **özelliğini** (bölgesini) kısıtlamaz.
</details>

#### Soru 4: `[A · C1.3]` Eşleştirme
Match the Azure services to the correct cloud service types.

To answer, drag the appropriate cloud service type from the column on the left to its service on the right. Each cloud service type may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Cloud service types:** IaaS · PaaS · SaaS

1. Azure Functions — ☐
2. Azure Virtual Machine Scale Sets — ☐
3. Microsoft 365 — ☐
4. Azure App Service — ☐

<details><summary>Cevap</summary>

**1 → PaaS · 2 → IaaS · 3 → SaaS · 4 → PaaS.** Serverless (Functions) ve web platformu (App Service) PaaS türündedir; VM grupları IaaS; hazır ofis uygulamaları SaaS.
</details>

#### Soru 5: `[B · C1.8]` Tek seçim
The data in a storage account must withstand a **zone failure** in the primary region and must remain **readable during a regional disaster**.

Which redundancy option should you use?

- A) Locally redundant storage (LRS)
- B) Zone-redundant storage (ZRS)
- C) Geo-redundant storage (GRS)
- D) Read-access geo-zone-redundant storage (RA-GZRS)

<details><summary>Cevap</summary>

**D.** GZRS birincil bölgede zone'lara (ZRS) ve ikincil bölgeye kopyalar; **RA-** ön eki ikincil bölgeden sürekli okuma erişimi verir. GRS'de birincil bölge LRS'tir (zone arızasına karşı korumaz) ve ikincil failover olmadan okunamaz.
</details>

#### Soru 6: `[C · C1.14]` Tek seçim
An administrator wants to receive information and notifications about **planned maintenance** that Microsoft will perform and that will affect the resources **in their subscription**.

Which service should the administrator use?

- A) Azure Advisor
- B) Azure Service Health
- C) Microsoft Defender for Cloud
- D) Azure Policy

<details><summary>Cevap</summary>

**B.** Service Health, abonelik ve region kapsamında hizmet sorunlarını, planlı bakımı ve sağlık tavsiyelerini gösterir; Service Health alert'leri ile bildirim gönderir.
</details>

#### Soru 7: `[B · C1.9]` Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Authentication is the process of verifying the identity of a user. — Yes: ☐ · No: ☐
- b) Authorization determines which resources an authenticated user can access and at what level. — Yes: ☐ · No: ☐
- c) Using a password together with a security question is an example of authentication that uses two different types of factors. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) No.** Şifre ve güvenlik sorusu ikisi de **bildiğin** şeydir — aynı faktör türü. MFA farklı türlerden faktör ister (bildiğin + sahip olduğun + olduğun).
</details>

#### Soru 8: `[A · C1.2]` Tek seçim
A video platform **automatically** increases the number of servers as the number of viewers grows in the evening, and **automatically** decreases it at night.

Which cloud benefit does this demonstrate?

- A) Elasticity
- B) Reliability
- C) Governance
- D) Predictability

<details><summary>Cevap</summary>

**A.** Ölçeklemenin yüke göre otomatik yapılması elasticity'dir.
</details>

#### Soru 9: `[C · C1.11]` Tek seçim
An administrator wants to analyze the **actual spending to date** in an Azure subscription, grouped by resource group and tag, and view the **forecasted spending** for the end of the month.

Which tool should the administrator use?

- A) The Azure pricing calculator
- B) Cost analysis in Microsoft Cost Management
- C) Azure Advisor
- D) Azure Monitor

<details><summary>Cevap</summary>

**B.** Cost Management, **gerçekleşen** maliyeti analiz eder ve geçmiş kullanıma göre tahmin (forecast) üretir. Pricing Calculator ise henüz kurulmamış bir iş yükünün tahmini maliyetini verir.
</details>

#### Soru 10: `[B · C1.5]` Tek seçim
You need to prevent Azure from restarting all your virtual machines at the same time during **planned maintenance**, and distribute the virtual machines so that they do not share common power and network hardware.

What should you use?

- A) An availability set
- B) A resource group
- C) An Azure Storage account
- D) Azure Arc

<details><summary>Cevap</summary>

**A.** Availability set, VM'leri **update domain**'lere (planlı bakımda ayrı yeniden başlatma) ve **fault domain**'lere (ayrı güç/ağ donanımı) dağıtır. Resource group yalnızca mantıksal bir kaptır; fiziksel yerleşimi değiştirmez.
</details>

#### Soru 11: `[C · C1.13]` Tek seçim
Your company wants to view its Linux servers that run in its own datacenter and in another cloud provider in the Azure portal, and to apply **Azure Policy** to them.

What should the company use?

- A) Azure Arc
- B) Azure Virtual Desktop
- C) Azure VPN Gateway
- D) Azure Migrate

<details><summary>Cevap</summary>

**A.** Azure Arc, Azure dışındaki sunucuları, Kubernetes kümelerini ve veri servislerini Azure Resource Manager'a yansıtır; Policy, RBAC, Defender for Cloud ve Monitor bu kaynaklara uygulanabilir.
</details>

#### Soru 12: `[A · C1.1]` Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) With IaaS, operating system updates are the responsibility of the customer. — Yes: ☐ · No: ☐
- b) With SaaS, the security of devices (mobile devices and PCs) is the responsibility of Microsoft. — Yes: ☐ · No: ☐
- c) With PaaS, the security of the physical network is the responsibility of Microsoft. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) Yes.** Cihazlar, veri ve hesaplar her modelde müşteride; fiziksel katmanlar bulutun her modelinde Microsoft'ta; OS IaaS'ta müşteride.
</details>

#### Soru 13: `[B · C1.7]` Tek seçim
A bank wants a high-bandwidth connection with predictable latency between its datacenter and Azure. The connection must **not traverse the public internet**.

What should the bank use?

- A) A site-to-site VPN by using Azure VPN Gateway
- B) A point-to-site VPN
- C) Azure ExpressRoute
- D) Virtual network peering

<details><summary>Cevap</summary>

**C.** ExpressRoute, bağlantı sağlayıcısı üzerinden **özel** bir bağlantıdır. VPN Gateway şifrelidir ama public internet üzerinden geçer; peering iki VNet'i bağlar.
</details>

#### Soru 14: `[C · C1.12]` Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) The settings of a resource that has a CanNotDelete (Delete) lock can be modified. — Yes: ☐ · No: ☐
- b) A lock that is applied to a resource group is inherited by the resources in the resource group. — Yes: ☐ · No: ☐
- c) A user who has the Owner role can delete a resource that has a ReadOnly lock without removing the lock. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) No.** Delete lock yalnızca silmeyi engeller; lock'lar alt kapsamlara miras kalır ve rol yetkisinden bağımsızdır — Owner bile önce lock'ı kaldırmalıdır.
</details>

#### Soru 15: `[B · C1.4]` Çoklu seçim (iki doğru cevap)
Which **two** statements about resource groups are true? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) A resource can belong to two resource groups at the same time.
- B) When a resource group is deleted, all the resources in it are deleted.
- C) Resource groups can be nested.
- D) The resources in a resource group can be in different regions.

<details><summary>Cevap</summary>

**B ve D.** Bir kaynak yalnızca bir gruptadır (A yanlış); gruplar iç içe olmaz (C yanlış); grup silinince içindekiler silinir; gruptaki kaynaklar farklı bölgelerde olabilir.
</details>

#### Soru 16: `[A · C1.2]` Tek seçim
An application **automatically** increases the number of virtual machines when the load increases, and decreases it when the load decreases.

Which cloud benefit **best** describes this capability?

- A) Elasticity
- B) Governance
- C) Reliability
- D) Security

<details><summary>Cevap</summary>

**A.** Ölçeklemenin yüke göre **otomatik** yapılması elasticity'dir (altta yatan yetenek scalability'dir). Governance uyum, reliability toparlanma, security korumadır.
</details>

#### Soru 17: `[B · C1.6]` Tek seçim
A developer wants to run a single container image in Azure in the **fastest and simplest** way, without deploying virtual machines or an orchestrator.

Which service should the developer use?

- A) Azure Kubernetes Service (AKS)
- B) Azure Container Instances
- C) Azure Virtual Desktop
- D) Azure Virtual Machines

<details><summary>Cevap</summary>

**B.** Container Instances tek container'ı saniye bazında ücretle, orkestrasyonsuz çalıştırır. AKS çok sayıda container'ın orkestrasyonu içindir.
</details>

#### Soru 18: `[C · C1.11]` Tek seçim
The finance team wants to report Azure costs **by department and cost center**.

What should you add to the resources?

- A) Resource locks
- B) Tags
- C) Availability zones
- D) Management groups

<details><summary>Cevap</summary>

**B.** `department`, `costCenter` gibi tag'ler Cost Management'ta maliyeti filtreleyip gruplamaya olanak tanır. (Tag'ler varsayılan olarak resource group'tan miras alınmaz; Policy ile zorunlu kılınabilir.)
</details>

#### Soru 19: `[B · C1.10]` Cümle tamamlama
Select the answer that correctly completes the sentence.

> In the defense-in-depth model, the **[answer choice]** layer is located between the identity and access layer and the network layer.

- A) perimeter
- B) compute
- C) application
- D) data

<details><summary>Cevap</summary>

**A.** Katmanlar dıştan içe: **Fiziksel güvenlik → Kimlik ve erişim → Çevre (perimeter) → Ağ → Compute → Uygulama → Veri.** En içteki katman, saldırganın asıl hedefi olan veridir.
</details>

#### Soru 20: `[C · C1.13]` Tek seçim
A team wants to deploy its development, test, and production environments **identically and repeatably every time**, and keep the infrastructure definition in source control.

What should the team use?

- A) Create the resources manually in the Azure portal.
- B) Infrastructure as code by using ARM template files
- C) Implement Azure Advisor recommendations.
- D) Use resource locks.

<details><summary>Cevap</summary>

**B.** Deklaratif şablonlar (ARM template'leri) aynı sonucu tekrar tekrar (idempotent) üretir, kod gibi sürümlenir ve incelenir. Portal tekrarlanabilir otomasyon için uygun değildir.
</details>

#### Soru 21: `[A · C1.3]` Çoklu seçim (iki doğru cevap)
Which **two** statements about serverless computing are true? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) Code runs only when an event triggers it.
- B) The customer patches the operating system of the servers that run the code.
- C) Charges are typically based on the number of executions and the execution time.
- D) There are no physical servers at all.

<details><summary>Cevap</summary>

**A ve C.** Serverless olay tetiklemelidir ve kullanım kadar ücretlendirilir; sunucular vardır ama sağlanmaları ve yönetimleri sağlayıcıdadır (B ve D yanlış).
</details>

#### Soru 22: `[B · C1.8]` Tek seçim
Your company plans to migrate **80 TB** of archive data to Azure from a location where the internet connection is slow and expensive.

What should you recommend?

- A) AzCopy
- B) Azure Storage Explorer
- C) Azure Data Box
- D) Azure File Sync

<details><summary>Cevap</summary>

**C.** Data Box, büyük veriyi **fiziksel cihazla** taşır; ağ yetersizken tercih edilir. AzCopy ve Storage Explorer ağ üzerinden kopyalar; File Sync sürekli senkronizasyon içindir.
</details>

#### Soru 23: `[C · C1.14]` Eşleştirme
Match the Azure tools to the correct requirements.

To answer, drag the appropriate tool from the column on the left to its requirement on the right. Each tool may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Tools:** Azure Advisor · Application Insights · Log Analytics · Resource Health

1. Monitor slow requests and exceptions in a web app — ☐
2. View the past availability of a single virtual machine and whether an issue was caused by the platform — ☐
3. Query logs that are collected from multiple resources by using KQL — ☐
4. Get personalized recommendations for reliability and cost — ☐

<details><summary>Cevap</summary>

**1 → Application Insights · 2 → Resource Health · 3 → Log Analytics · 4 → Azure Advisor.**
</details>

#### Soru 24: `[A · C1.3]` Tek seçim
Your company's accounting software requires a specific operating system version and a custom hardware driver. The code of the software cannot be changed. The company wants to migrate the software to the cloud.

Which cloud service type should the company use?

- A) Software as a service (SaaS)
- B) Platform as a service (PaaS)
- C) Serverless computing
- D) Infrastructure as a service (IaaS)

<details><summary>Cevap</summary>

**D.** OS ve sürücü üzerinde tam kontrol ve kod değişikliği olmadan taşıma (lift-and-shift) IaaS'tır (Azure Virtual Machines).
</details>

#### Soru 25: `[A · C1.1]` Tek seçim
A hospital will continue to keep patient records in its own datacenter due to legal requirements. The hospital will run its appointment website in Azure so that the website can scale based on demand.

Which cloud model is this?

- A) Public cloud
- B) Private cloud
- C) Hybrid cloud
- D) Multicloud

<details><summary>Cevap</summary>

**C.** Kurum içi altyapı ile public cloud'un birlikte kullanımı hybrid cloud'dur.
</details>

#### Soru 26: `[B · C1.4]` Tek seçim
An organization has 40 subscriptions. The security team wants to apply an Azure Policy assignment and an RBAC role assignment to **all the subscriptions at once**.

At which scope should the assignments be made?

- A) Each resource group separately
- B) A management group
- C) Each resource separately
- D) An availability zone

<details><summary>Cevap</summary>

**B.** Management group'lar subscription'ları gruplar; burada yapılan Policy ve RBAC atamaları altındaki tüm subscription'lara miras kalır.
</details>

#### Soru 27: `[C · C1.12]` Tek seçim
Your company wants to **automatically discover and classify sensitive data**, such as credit card numbers, in on-premises databases, Azure data stores, and SaaS applications, and to build a map of the data.

Which solution should you recommend?

- A) Microsoft Purview
- B) Azure Policy
- C) Microsoft Entra ID
- D) Azure Advisor

<details><summary>Cevap</summary>

**A.** Purview; veri yönetişimi, risk ve uyumluluk çözümleri ailesidir: veri haritası/kataloğu, otomatik keşif ve sınıflandırma, lineage.
</details>

#### Soru 28: `[B · C1.7]` Tek seçim
Resources in two virtual networks that are in different regions of the same Azure subscription must communicate with each other by using **private IP addresses over the Microsoft backbone**.

What is the simplest solution?

- A) Azure DNS
- B) Global virtual network peering
- C) Azure ExpressRoute
- D) A public endpoint

<details><summary>Cevap</summary>

**B.** VNet peering (farklı bölgelerde global peering) iki VNet'i internete çıkmadan bağlar. Peering transitive değildir ve adres alanları çakışmamalıdır.
</details>

#### Soru 29: `[A · C1.2]` Eşleştirme
Match the cloud benefits to the correct scenarios.

To answer, drag the appropriate benefit from the column on the left to its scenario on the right. Each benefit may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Benefits:** Governance · Security · Manageability · Predictability

1. Cloud spending for the next six months was forecast based on usage history. — ☐
2. Resources are deployed by using standard templates, and resources that do not comply with corporate rules are reported. — ☐
3. Resources are managed by using the Azure CLI and the REST API. — ☐
4. The infrastructure is protected against DDoS attacks by the provider. — ☐

<details><summary>Cevap</summary>

**1 → Predictability** (maliyet) · **2 → Governance** · **3 → Manageability** (*in* the cloud) · **4 → Security**.
</details>

#### Soru 30: `[C · C1.11]` Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) The same Azure service can have different prices in different regions. — Yes: ☐ · No: ☐
- b) Outbound (egress) data transfer from Azure can be charged. — Yes: ☐ · No: ☐
- c) When a budget that is defined in Microsoft Cost Management is exceeded, resources are stopped automatically. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) No.** Budget yalnızca uyarı üretir (e-posta, action group); harcamayı kendiliğinden durdurmaz.
</details>

#### Soru 31: `[B · C1.5]` Tek seçim
A developer wants to **stop compute charges** for a test virtual machine that will not be used over the weekend, while keeping its disks and configuration.

What should the developer do?

- A) Shut down the virtual machine from the operating system.
- B) Stop the virtual machine from Azure so that it is **deallocated**.
- C) Delete the resource group of the virtual machine.
- D) Add a ReadOnly lock to the virtual machine.

<details><summary>Cevap</summary>

**B.** Deallocate edilen VM compute ücreti almaz; disk ücreti sürer. Yalnızca OS içinden kapatmak, VM'in ayrılmış kalmasına ve ücretlenmeye devam etmesine yol açabilir; grubu silmek her şeyi siler.
</details>

#### Soru 32: `[C · C1.13]` Tek seçim
An administrator wants to run Azure CLI or Azure PowerShell commands from a browser, in an **already authenticated** command line, without installing any tools on their computer.

What should the administrator use?

- A) Azure Cloud Shell
- B) Azure Arc
- C) Azure Advisor
- D) Azure Storage Explorer

<details><summary>Cevap</summary>

**A.** Cloud Shell portal'dan veya `shell.azure.com`'dan erişilen, Bash (Azure CLI) ve PowerShell seçenekli, kurulum gerektirmeyen etkileşimli kabuktur.
</details>

#### Soru 33: `[A · C1.3]` Tek seçim
A software team will publish a web app that it developed. The team does not want to deal with operating system patches, server setup, or runtime management.

Which cloud service type meets this requirement with the **least administrative effort**?

- A) Infrastructure as a service (IaaS)
- B) Platform as a service (PaaS)
- C) Software as a service (SaaS)
- D) On-premises

<details><summary>Cevap</summary>

**B.** Kendi kodunu çalıştıran ekip için en az yönetim yükü PaaS'tır (ör. App Service). SaaS hazır uygulamadır; kendi uygulamanı yayınlamaya uygun değildir.
</details>

#### Soru 34: `[B · C1.9]` Tek seçim
A user must be able to **create and manage all the resources** in a resource group but must **not be able to grant access to others**.

Which built-in role should you assign?

- A) Owner
- B) Contributor
- C) Reader
- D) User Access Administrator

<details><summary>Cevap</summary>

**B.** Contributor erişim yönetimi hariç her şeyi yapabilir. Owner erişim de verebilir; Reader yalnızca görüntüler; User Access Administrator yalnızca erişimi yönetir.
</details>

#### Soru 35: `[B · C1.6]` Tek seçim
Your company wants employees to access **Windows desktops** from their personal laptops and tablets. Company data must remain in the cloud, not on the devices.

Which service should you recommend?

- A) Azure App Service
- B) Azure Virtual Desktop
- C) Azure Functions
- D) Azure Container Apps

<details><summary>Cevap</summary>

**B.** Azure Virtual Desktop bulutta masaüstü ve uygulama sanallaştırmasıdır; Windows çok oturumlu desteği ve Entra ID ile kimlik/MFA sunar.
</details>

#### Soru 36: `[C · C1.14]` Tek seçim
A development team wants to collect telemetry about the **request durations, failure rates, and external service dependencies** of web apps that run in Azure and in its own datacenter.

What should the team use?

- A) Azure Service Health
- B) Application Insights
- C) Azure Advisor
- D) The Azure status page

<details><summary>Cevap</summary>

**B.** Application Insights, Azure Monitor'un uygulama performans izleme özelliğidir ve Azure dışında çalışan uygulamaları da izleyebilir.
</details>

#### Soru 37: `[A · C1.1]` Tek seçim
A research team wants to run a large, time-flexible compute job **at the lowest cost**. If the job is interrupted, it can resume from where it stopped.

Which option should the team use?

- A) Azure Spot Virtual Machines
- B) Three-year Azure reservations
- C) Standard pay-as-you-go virtual machines
- D) Azure Dedicated Host

<details><summary>Cevap</summary>

**A.** Spot VM'ler Azure'un boşta kapasitesini büyük indirimle sunar; Azure kapasiteye ihtiyaç duyunca kesilebilir — kesintiye dayanıklı işler için idealdir.
</details>

#### Soru 38: `[B · C1.4]` Tek seçim
Which Azure cloud instance is **physically and logically isolated** from the global Azure cloud to meet the specific compliance requirements of US federal agencies?

- A) An availability zone
- B) Azure Government (a sovereign region)
- C) A region pair
- D) A management group

<details><summary>Cevap</summary>

**B.** Azure Government, ABD kamu kurumları için ayrılmış bir **sovereign region**'dır. Diğer örnek: 21Vianet tarafından işletilen Azure China.
</details>

#### Soru 39: `[C · C1.12]` Tek seçim
A user who has the **Owner** role on a subscription attempts to create a virtual machine of a size that is prohibited by an Azure Policy with the **Deny** effect, assigned to the subscription.

What is the result?

- A) The virtual machine is created because the Owner role overrides the policy.
- B) The request is denied, because the policy is enforced regardless of the user's role.
- C) The virtual machine is created, but Azure Advisor generates a warning.
- D) The virtual machine is created and then deleted automatically.

<details><summary>Cevap</summary>

**B.** RBAC kullanıcının **ne yapabileceğini**, Policy kaynağın **nasıl olabileceğini** belirler; Deny etkisi Owner'ın isteğini de reddeder.
</details>

#### Soru 40: `[B · C1.8]` Tek seçim
A user tries to access a blob in the **Archive** access tier immediately.

Which statement is true?

- A) The blob is read immediately, the same as in the Hot tier.
- B) The blob must first be **rehydrated** to a warmer tier, which can take hours.
- C) Blobs in the Archive tier cannot be read; they can only be deleted.
- D) The Archive tier applies only to Azure Files.

<details><summary>Cevap</summary>

**B.** Archive çevrimdışı bir katmandır; okumak için Hot/Cool/Cold'a rehydrate gerekir ve saatler alabilir. Depolaması en ucuz, erişimi en pahalı/yavaş katmandır.
</details>

#### Soru 41: `[A · C1.2]` Tek seçim
After a disaster affects the entire region in which an application runs, the application is **brought back online** in another region and continues to serve users.

Which cloud benefit **best** describes this?

- A) Scalability
- B) Reliability
- C) Elasticity
- D) Manageability

<details><summary>Cevap</summary>

**B.** Arızadan/felaketten **toparlanıp** çalışmaya devam etmek reliability'dir. "Kesinti olmadan sürdü" denseydi high availability olurdu.
</details>

#### Soru 42: `[C · C1.13]` Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Requests from the Azure portal, the Azure CLI, and Azure PowerShell are processed by Azure Resource Manager. — Yes: ☐ · No: ☐
- b) ARM templates are declarative templates in JSON format. — Yes: ☐ · No: ☐
- c) Azure Resource Manager orchestrates the deployment of interdependent resources so that they are created in the correct order. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) Yes.** Tüm yönetim istekleri ARM'dan geçer (RBAC, Policy, lock, tag burada uygulanır); ARM template JSON ve deklaratiftir; kaynak bağımlılıkları `dependsOn` ile belirtilir ve ARM doğru sırada dağıtır (*orchestration*).
</details>

#### Soru 43: `[B · C1.7]` Tek seçim
Your company wants the applications in its virtual network to access a storage account by using a **private IP address**, and wants to **disable internet access** to the storage account.

What should the company use?

- A) A public endpoint
- B) A private endpoint (Azure Private Link)
- C) An Azure DNS public zone
- D) A point-to-site VPN

<details><summary>Cevap</summary>

**B.** Private endpoint, PaaS servisine VNet içinden özel IP ile erişim sağlar; trafik Microsoft ağında kalır ve public erişim kapatılabilir.
</details>

#### Soru 44: `[C · C1.11]` Senaryo serisi
Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

A project manager wants to receive an **email when the monthly Azure spending reaches 80 percent** of a defined limit.

Solution: You configure an Azure Service Health alert.

Does this meet the goal?

- A) Yes
- B) No

<details><summary>Cevap</summary>

**B (No).** Service Health alert'leri Azure platform olaylarını (hizmet sorunu, planlı bakım) bildirir; harcamayı izlemez. Doğru çözüm **Microsoft Cost Management'ta bir budget ve %80 uyarı eşiği** tanımlamaktır; budget tanımlanan eşiklerde (ör. %80, %100) bildirim gönderir.
</details>

#### Soru 45: `[B · C1.9]` Tek seçim
Your company wants users to be verified by MFA **only when they sign in from outside the corporate network**. MFA must not be required when users sign in from the corporate network.

Which feature should you use?

- A) Azure role-based access control (Azure RBAC)
- B) Microsoft Entra Conditional Access
- C) Resource locks
- D) Azure Policy

<details><summary>Cevap</summary>

**B.** Conditional Access, sinyallere (konum/IP, cihaz, uygulama, risk) göre karar verir: izin ver, MFA iste veya engelle.
</details>

#### Soru 46: `[C · C1.14]` Tek seçim
An administrator wants to find out whether a single Azure SQL database that was unavailable for 40 minutes last night was affected by **an issue in the Azure platform**.

Where should the administrator look?

- A) Resource Health
- B) The Azure pricing calculator
- C) The Azure Advisor score
- D) The Azure Policy compliance dashboard

<details><summary>Cevap</summary>

**A.** Resource Health, tek bir kaynağın mevcut ve geçmiş sağlık durumunu ve sorunun platform kaynaklı olup olmadığını gösterir.
</details>

#### Soru 47: `[A · C1.1]` Tek seçim
Which statement **best** describes a **private cloud**?

- A) Infrastructure that is owned by a provider and shared by multiple organizations
- B) Cloud infrastructure that is dedicated to a single organization
- C) The combined use of multiple public cloud providers
- D) An environment that consists only of SaaS applications

<details><summary>Cevap</summary>

**B.** Private cloud tek bir kuruluşa ayrılmıştır (kendi datacenter'ı veya ayrılmış barındırma). A public cloud'u, C multicloud'u tanımlar.
</details>

#### Soru 48: `[B · C1.5]` Tek seçim
A web tier must **automatically** run between 2 and 20 **identically configured** virtual machines based on CPU usage, and the load must be distributed across the virtual machines.

What should you use?

- A) An availability set
- B) Azure Virtual Machine Scale Sets
- C) An Azure Storage account
- D) A single large virtual machine

<details><summary>Cevap</summary>

**B.** VM Scale Sets aynı yapılandırmadaki VM'leri tek kaynak gibi yönetir ve autoscale kurallarıyla sayıyı otomatik değiştirir.
</details>

#### Soru 49: `[C · C1.12]` Tek seçim
A security team wants to assign **30 different policy definitions** that must be applied together to a management group as a single package.

What is this package called?

- A) A resource lock
- B) A policy initiative
- C) A role assignment
- D) A blueprint lock

<details><summary>Cevap</summary>

**B.** Initiative (policy set), birlikte yönetilen policy tanımlarının grubudur (ör. bir güvenlik benchmark'ı) ve tek atamayla uygulanır.
</details>

#### Soru 50: `[A · C1.2]` Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Adding more CPU and memory to a virtual machine is an example of scaling up (vertical scaling). — Yes: ☐ · No: ☐
- b) Increasing the number of virtual machines from 2 to 6 is an example of scaling out (horizontal scaling). — Yes: ☐ · No: ☐
- c) Scalability and elasticity are the same thing, and both always occur automatically. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) No.** Aynı kaynağı güçlendirmek scale up, kaynak sayısını artırmak scale out'tur. Scalability **yetenektir** (elle de olabilir); elasticity ise ölçeklemenin yüke göre **otomatik** yapılmasıdır.
</details>

---

## Puan tablosu

Her doğru cevabı ilgili satıra işaretle (çoklu seçim, Yes/No ve eşleştirmede **tümü** doğruysa 1 puan say; gerçek sınavda bu tiplerde her doğru seçim ayrı puan getirir, bu yüzden buradaki sayım daha katıdır).

- **A** — Describe cloud concepts
  - Ağırlık: %25-30
  - Soru numaraları: 1, 4, 8, 12, 16, 21, 24, 25, 29, 33, 37, 41, 47, 50
  - Doğru: ___ / 14 · Yüzde: ___
- **B** — Describe Azure architecture and services
  - Ağırlık: %35-40
  - Soru numaraları: 2, 5, 7, 10, 13, 15, 17, 19, 22, 26, 28, 31, 34, 35, 38, 40, 43, 45, 48
  - Doğru: ___ / 19 · Yüzde: ___
- **C** — Describe Azure management and governance
  - Ağırlık: %30-35
  - Soru numaraları: 3, 6, 9, 11, 14, 18, 20, 23, 27, 30, 32, 36, 39, 42, 44, 46, 49
  - Doğru: ___ / 17 · Yüzde: ___
- **Toplam** — Ağırlık: — · Soru numaraları: — · Doğru: ___ / 50 · Yüzde: ___

**Yorum:** ≥ 42 (%84) → resmî Practice Assessment'a geç, sonra sınav tarihi al · 35-41 → zayıf alanı tekrar et, bir hafta sonra yeniden çöz · < 35 → zayıf konuların README + laboratuvar + quiz döngüsüne geri dön.

## Yanlışlarını C1.x ile eşleştir

- **C1.1 Cloud computing, modeller, fiyatlandırma**
  - Bu sınavdaki sorular: 1, 12, 25, 37, 47 · Yanlış sayın: ___
  - Tekrar edilecek: [README](../1.1-cloud-computing-models-pricing/README.md) · [quiz](../1.1-cloud-computing-models-pricing/quiz.md)
- **C1.2 Cloud'un faydaları**
  - Bu sınavdaki sorular: 8, 16, 29, 41, 50 · Yanlış sayın: ___
  - Tekrar edilecek: [README](../1.2-cloud-benefits/README.md) · [quiz](../1.2-cloud-benefits/quiz.md)
- **C1.3 IaaS, PaaS, SaaS, serverless**
  - Bu sınavdaki sorular: 4, 21, 24, 33 · Yanlış sayın: ___
  - Tekrar edilecek: [README](../1.3-service-types-iaas-paas-saas/README.md) · [quiz](../1.3-service-types-iaas-paas-saas/quiz.md)
- **C1.4 Temel mimari bileşenler**
  - Bu sınavdaki sorular: 2, 15, 26, 38 · Yanlış sayın: ___
  - Tekrar edilecek: [README](../2.1-core-architecture/README.md) · [quiz](../2.1-core-architecture/quiz.md)
- **C1.5 Compute ve VM'ler**
  - Bu sınavdaki sorular: 10, 31, 48 · Yanlış sayın: ___
  - Tekrar edilecek: [README](../2.2-compute-virtual-machines/README.md) · [quiz](../2.2-compute-virtual-machines/quiz.md)
- **C1.6 Uygulama barındırma**
  - Bu sınavdaki sorular: 17, 35 · Yanlış sayın: ___
  - Tekrar edilecek: [README](../2.3-app-hosting-containers-functions-avd/README.md) · [quiz](../2.3-app-hosting-containers-functions-avd/quiz.md)
- **C1.7 Ağ servisleri**
  - Bu sınavdaki sorular: 13, 28, 43 · Yanlış sayın: ___
  - Tekrar edilecek: [README](../2.4-networking/README.md) · [quiz](../2.4-networking/quiz.md)
- **C1.8 Storage**
  - Bu sınavdaki sorular: 5, 22, 40 · Yanlış sayın: ___
  - Tekrar edilecek: [README](../2.5-storage/README.md) · [quiz](../2.5-storage/quiz.md)
- **C1.9 Kimlik ve erişim**
  - Bu sınavdaki sorular: 7, 34, 45 · Yanlış sayın: ___
  - Tekrar edilecek: [README](../2.6-identity-access-rbac/README.md) · [quiz](../2.6-identity-access-rbac/quiz.md)
- **C1.10 Güvenlik**
  - Bu sınavdaki sorular: 19 · Yanlış sayın: ___
  - Tekrar edilecek: [README](../2.7-security-zero-trust-defender/README.md) · [quiz](../2.7-security-zero-trust-defender/quiz.md)
- **C1.11 Maliyet yönetimi**
  - Bu sınavdaki sorular: 9, 18, 30, 44 · Yanlış sayın: ___
  - Tekrar edilecek: [README](../3.1-cost-management/README.md) · [quiz](../3.1-cost-management/quiz.md)
- **C1.12 Yönetişim ve uyumluluk**
  - Bu sınavdaki sorular: 3, 14, 27, 39, 49 · Yanlış sayın: ___
  - Tekrar edilecek: [README](../3.2-governance-compliance/README.md) · [quiz](../3.2-governance-compliance/quiz.md)
- **C1.13 Yönetim ve dağıtım araçları**
  - Bu sınavdaki sorular: 11, 20, 32, 42 · Yanlış sayın: ___
  - Tekrar edilecek: [README](../3.3-management-deployment-tools/README.md) · [quiz](../3.3-management-deployment-tools/quiz.md)
- **C1.14 İzleme araçları**
  - Bu sınavdaki sorular: 6, 23, 36, 46 · Yanlış sayın: ___
  - Tekrar edilecek: [README](../3.4-monitoring-tools/README.md) · [quiz](../3.4-monitoring-tools/quiz.md)

**Tekrar planı:** Her yanlış için *bilgi eksiği* mi *dikkat hatası* mı olduğunu not et. Bir konuda **2 veya daha fazla** bilgi eksiği varsa o konunun README'sini ve laboratuvarını baştan yap, ardından konu quiz'ini ≥ %80 olana kadar çöz. Dikkat hataları için [5.1 Sınav Stratejisi](README.md#32-soru-çözme-teknikleri)'deki teknikleri tekrar oku.

---

## 📚 Resmî Kaynaklar ve Sınav Taktikleri

### Resmî Microsoft Kaynakları

- [AZ-900 Study Guide (Skills Measured)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900)
- [Microsoft Learn — AZ-900 Öğrenme Yolu](https://learn.microsoft.com/en-us/training/paths/azure-fundamentals-describe-cloud-concepts/)
- [Microsoft Practice Assessment (Ücretsiz Resmî Deneme)](https://learn.microsoft.com/en-us/credentials/certifications/azure-fundamentals/practice/assessment?assessment-type=practice&assessmentId=23)
- [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/)

### Sınavda En Çok Hayat Kurtaran Kurallar

1. **Veri ve Kimlik Kuralı:** Hangi bulut modeli olursa olsun (SaaS dahil) **veri, cihazlar ve kimlikler HER ZAMAN müşteridedir**.
2. **Fiziksel Donanım Kuralı:** Bulutun her modelinde fiziksel datacenter, host sunucular ve fiziksel ağ **HER ZAMAN Microsoft'tadır**.
3. **Otomatik = Elasticity:** Eğer soruda 'yüke göre kendiliğinden/otomatik arttı/azaldı' diyorsa cevap kesinlikle **elasticity**'dir.
4. **Kesinti vs Toparlanma:** 'Sistem arızaya rağmen kesintisiz çalıştı' → **High Availability (HA)**. 'Sistem çöktü ama hızla toparlandı' → **Reliability**.
5. **Daha Güçlü vs Daha Çok:** Tek sunucunun CPU/RAM'ini artırmak → **Scale Up (Vertical)**. Sunucu sayısını artırmak → **Scale Out (Horizontal)**.
6. **Miras Alma:** Azure Policy, RBAC ve Resource Lock üst kapsamdan alt kapsama **miras kalır**. **Tag'ler (etiketler) varsayılan olarak miras KALMAZ**.
7. **ARM ↔ ARM template:** **ARM** yönetim ve dağıtım **servisidir** (her istek ondan geçer); **ARM template** ise ona verilen deklaratif **JSON dosyasıdır**.
8. **Stopped vs Deallocated:** Bir VM'i OS içinden kapatırsanız durumu 'Stopped' olur ve compute ücreti **ödenmeye devam eder**. Ücreti durdurmak için Azure Portal/CLI üzerinden 'Deallocate' edilmelidir.

---

🏁 Son bölüm · [AZ-900 İçindekiler](../README.md)
