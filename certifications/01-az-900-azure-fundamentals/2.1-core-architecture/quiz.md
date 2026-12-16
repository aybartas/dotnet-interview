[← Konu anlatımı](README.md) · [AZ-900 İçindekiler](../README.md)

### 📝 Bölüm 2.1 Quiz Soruları

> Teori: [README.md](README.md) · Sınav alanı: *Describe Azure architecture and services* (%35-40) · 24 soru
>
> Sorular gerçek sınavdaki gibi **İngilizce**dir ve Microsoft'un resmî soru tiplerini kullanır: multiple choice, multiple answer, Yes/No, hot area (cümle tamamlama), drag and drop (eşleştirme). Gerçek sınav soruları NDA kapsamında olduğu için kullanılmadı; sorular özgündür, kalıp ve ifadeler resmî Practice Assessment'la aynı tarzdadır. Önce cevabını ver, sonra `<details>` içindeki Türkçe gerekçeyi oku. Hedef: **≥ 20/24**.

---

#### Soru 1: Tek seçim
Your company needs to ensure that an application is not affected by a power outage in a single datacenter **within the same Azure region**.

What should you use?

- A) Region pairs
- B) Availability zones
- C) Sovereign regions
- D) Management groups

<details><summary>Cevap</summary>

**B.** Availability zone'lar bir region içinde bağımsız güç, soğutma ve ağa sahip fiziksel olarak ayrı datacenter gruplarıdır; kaynakları zone'lara yaymak datacenter arızasına karşı korur. Region pair bölgesel felaket içindir.
</details>

#### Soru 2: Tek seçim
Your company needs a copy of its data in another region, even if a disaster affects an **entire Azure region**. The data must remain within the same geography.

Which Azure feature supports this requirement?

- A) Availability zones
- B) Region pairs
- C) Resource groups
- D) Availability sets

<details><summary>Cevap</summary>

**B.** Region pair'ler aynı coğrafyada, birbirinden uzak iki bölgedir; GRS gibi servisler ikincil kopyayı eşleşik bölgede tutar ve veri coğrafya içinde kalır.
</details>

#### Soru 3: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) An Azure region that supports availability zones has at least three zones. — Yes: ☐ · No: ☐
- b) Every Azure region supports availability zones. — Yes: ☐ · No: ☐
- c) Each availability zone has independent power, cooling, and networking. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) Yes.** Zone'lar yalnızca zone destekleyen region'larda vardır; orada en az üç tanedir ve her biri bağımsız altyapıya sahiptir.
</details>

#### Soru 4: Çoklu seçim (iki doğru cevap)
Which **two** are benefits of Azure region pairs? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) Planned Azure system updates are rolled out to paired regions sequentially.
- B) All traffic between paired regions is free of charge.
- C) During a broad outage, the recovery of one region in each pair is prioritized.
- D) Paired regions share the same datacenter.

<details><summary>Cevap</summary>

**A ve C.** Sıralı güncelleme ve kurtarma önceliği region pair'in temel faydalarıdır. Bölgeler arası trafik ücretlidir (B); eşleşik bölgeler mümkün olduğunca ~300 mil uzaktadır, datacenter paylaşmaz (D).
</details>

#### Soru 5: Tek seçim
A US government agency needs a cloud that is physically and network-isolated from the global Azure cloud, is operated by screened US personnel, and meets government compliance requirements.

What should the agency use?

- A) Azure Government
- B) Azure operated by 21Vianet (Azure China)
- C) An availability zone
- D) A separate subscription

<details><summary>Cevap</summary>

**A.** Azure Government, ABD kamu kurumları için bir **sovereign region**'dır. Ayrı bir subscription (D) yalnızca mantıksal ayrımdır; fiziksel ve yasal ayrım sağlamaz.
</details>

#### Soru 6: Tek seçim
Which Azure service is a **global** service that is used without selecting a specific region?

- A) Azure Virtual Machines
- B) Azure SQL Database
- C) Microsoft Entra ID
- D) An Azure Storage account

<details><summary>Cevap</summary>

**C.** Entra ID (ve Azure DNS) global servislerdir. VM, SQL Database ve storage account bir region'da oluşturulur.
</details>

#### Soru 7: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) A resource can belong to two resource groups at the same time. — Yes: ☐ · No: ☐
- b) A resource group can be nested inside another resource group. — Yes: ☐ · No: ☐
- c) The resources in a resource group can be located in different Azure regions. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) No · c) Yes.** Her kaynak tam olarak bir gruptadır; gruplar iç içe olmaz; RG'nin konumu yalnızca meta veri içindir, kaynaklar farklı region'larda olabilir.
</details>

#### Soru 8: Tek seçim
An administrator deletes a resource group named `rg-test` that contains a virtual machine, a virtual network, and a storage account.

What is the result?

- A) Only the resource group is deleted, and the resources are moved to a default resource group.
- B) The resource group and all the resources in it are deleted.
- C) A resource group that contains resources cannot be deleted.
- D) Only the virtual machine is deleted.

<details><summary>Cevap</summary>

**B.** Bir resource group silindiğinde içindeki tüm kaynaklar da silinir. Bu yüzden önemli gruplara resource lock konur (→ C1.12).
</details>

#### Soru 9: Tek seçim
Your company has 30 Azure subscriptions. The security team wants to apply a policy that allows resources to be created only in specific regions in **all subscriptions** by using a **single assignment**.

To what should the policy be assigned?

- A) Each resource group
- B) A management group
- C) Each resource
- D) An availability zone

<details><summary>Cevap</summary>

**B.** Management group'a atanan Policy ve RBAC, altındaki tüm subscription'lara ve onların kaynaklarına miras kalır.
</details>

#### Soru 10: Cümle tamamlama
Select the answer that correctly completes the sentence.

> In the Azure resource hierarchy, **[answer choice]** can contain subscriptions.

- A) management groups
- B) resource groups
- C) resources
- D) availability zones

<details><summary>Cevap</summary>

**A.** Hiyerarşi en genişten en dara: **Management group → Subscription → Resource group → Resource.** (En üstte Entra tenant ve onun root management group'u bulunur.) Resource group'lar subscription'ın **içindedir**, tersi değil; zone bir fiziksel kavramdır, yönetim kapsamı değildir.
</details>

#### Soru 11: Tek seçim
Your company wants to track the Azure costs of each department with **separate invoices** and to isolate the access of each department from the others.

What should you recommend?

- A) A separate availability zone for each department
- B) A separate subscription for each department
- C) A single resource group that contains all the resources
- D) A separate region for each department

<details><summary>Cevap</summary>

**B.** Subscription hem **billing boundary** hem **access control boundary**'dir. (Maliyeti tek subscription içinde de tag'lerle raporlamak mümkündür → C1.11, ama ayrı fatura ve erişim sınırı subscription ile sağlanır.)
</details>

#### Soru 12: Çoklu seçim (iki doğru cevap)
Which **two** are valid reasons for an organization to use **multiple subscriptions**? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) To separate development, test, and production environments for billing and access
- B) To nest a resource group inside another resource group
- C) To work around per-subscription resource limits (quotas)
- D) To enable availability zones

<details><summary>Cevap</summary>

**A ve C.** Ortam/departman ayrımı, faturalama ve kota/limitler birden çok subscription'ın klasik nedenleridir. RG'ler iç içe olmaz (B); zone kullanımı subscription sayısından bağımsızdır (D).
</details>

#### Soru 13: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Each Microsoft Entra tenant has a single root management group. — Yes: ☐ · No: ☐
- b) A subscription can be in two management groups at the same time. — Yes: ☐ · No: ☐
- c) A management group hierarchy can support up to six levels of depth, not including the root level or the subscription level. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) Yes.** Her management group ve subscription tek bir ebeveyne bağlıdır; derinlik root ve subscription hariç 6 seviyedir.
</details>

#### Soru 14: Tek seçim
A user is assigned the **Reader** role on a resource group.

What does the assignment affect?

- A) Only the resource group object itself
- B) The resource group and all the resources in it
- C) All the resource groups in the subscription
- D) No resources, because roles can be assigned only at the resource level

<details><summary>Cevap</summary>

**B.** RBAC atamaları kapsamdan **aşağı** miras alınır: resource group'a verilen rol içindeki tüm kaynaklarda geçerlidir, ama üstteki subscription'a yayılmaz (→ C1.9).
</details>

#### Soru 15: Tek seçim
A company wants to create resources by selecting a specific Azure datacenter.

How is this handled in Azure?

- A) You select the name of the datacenter when you create the resource.
- B) Customers cannot select a datacenter; they select a region and, if supported, an availability zone.
- C) A datacenter can be selected only in Azure Government.
- D) A datacenter is assigned by using a management group.

<details><summary>Cevap</summary>

**B.** Datacenter'lar müşteriye doğrudan açılmaz; region'lar ve availability zone'lar halinde gruplanır.
</details>

#### Soru 16: Eşleştirme
Match the Azure components to the correct requirements.

To answer, drag the appropriate component from the column on the left to its requirement on the right. Each component may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Components:** Availability zone · Region pair · Resource group · Management group · Subscription

1. Delete all the resources of an application's test environment by using a single command. — ☐
2. Apply the same RBAC assignment to 25 subscriptions across the company. — ☐
3. Withstand a datacenter failure within the same region. — ☐
4. Provide a separate invoice for the marketing department. — ☐
5. Continue operations from a second region after a regional disaster. — ☐

<details><summary>Cevap</summary>

**1 → Resource group · 2 → Management group · 3 → Availability zone · 4 → Subscription · 5 → Region pair.**
</details>

#### Soru 17: Tek seçim
What is the difference between a **zone-redundant** service and a **zonal** service?

- A) The customer pins a zone-redundant service to a single zone, and the platform automatically replicates a zonal service.
- B) The customer pins a zonal service to a specific zone, and the platform automatically replicates a zone-redundant service across zones.
- C) They are the same.
- D) Zonal services are available only in sovereign regions.

<details><summary>Cevap</summary>

**B.** Zonal: VM, disk, public IP gibi kaynakları sen bir zone'a yerleştirirsin (dayanıklılık için birden çok zone'a ayrı kopyalar koyarsın). Zone-redundant: ZRS storage veya zone-redundant SQL Database gibi servislerde platform kopyaları zone'lara kendisi dağıtır.
</details>

#### Soru 18: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Every Azure region has a paired region. — Yes: ☐ · No: ☐
- b) A resource can be moved from one resource group to another resource group. — Yes: ☐ · No: ☐
- c) Tags applied to a resource group are automatically inherited by the resources in the resource group. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) Yes · c) No.** Bazı yeni region'ların eşi yoktur. Kaynaklar RG ve subscription'lar arasında taşınabilir (bazı türlerde kısıtlarla). Tag'ler varsayılan olarak miras alınmaz; bunun için Azure Policy kullanılır (→ C1.11, C1.12).
</details>

#### Soru 19: Çoklu seçim (iki doğru cevap)
Your company is selecting an Azure region for a new application.

Which **two** factors should you consider when selecting the region? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) Network latency to users
- B) The name of the subscription
- C) Regulations that require data to remain in a specific country
- D) The number of resource groups

<details><summary>Cevap</summary>

**A ve C.** Gecikme ve veri ikametgâhı/regülasyon temel kriterlerdir; servis uygunluğu, fiyat ve zone/pair durumu da dikkate alınır. Subscription adı ve RG sayısı region seçimini etkilemez.
</details>

#### Soru 20: Tek seçim
Your company has the following Azure hierarchy:

- A root management group that has an **Allowed locations** policy assigned
- A management group named `MG-Prod` under the root
- A subscription named `sub-prod` under `MG-Prod`
- A resource group named `rg-api` in `sub-prod`

A user who has the **Owner** role on `sub-prod` attempts to create a virtual machine in `rg-api` in a region that is not allowed.

What is the result?

- A) The virtual machine is created because the user is an Owner.
- B) The request is denied because the policy is inherited from the parent scope.
- C) The policy affects only the management group itself.
- D) The virtual machine is created and then automatically moved to an allowed region.

<details><summary>Cevap</summary>

**B.** Management group'a atanan Policy, tüm alt subscription, RG ve kaynaklara miras kalır. Policy **kaynağın** nasıl olabileceğini belirler; RBAC'taki Owner rolü onu aşmaz (→ C1.12).
</details>

#### Soru 21: Tek seçim
A developer creates one virtual machine by using the Azure portal, another by using the Azure CLI, and a third by using the REST API.

Which Azure component receives **all** these requests, performs authentication and authorization, and forwards each request to the appropriate service?

- A) Azure Resource Manager (ARM)
- B) Azure Advisor
- C) Azure Monitor
- D) Microsoft Purview

<details><summary>Cevap</summary>

**A.** Portal, CLI, PowerShell, REST API ve SDK'lardan gelen **tüm** kaynak yönetimi istekleri **Azure Resource Manager**'dan geçer; bu yüzden hangi araç kullanılırsa kullanılsın sonuç ve izinler aynıdır. Advisor öneri, Monitor izleme, Purview veri yönetişimi servisidir.
</details>

#### Soru 22: Eşleştirme
Match the scopes to the correct tasks. Select the **most appropriate** scope for each task.

To answer, drag the appropriate scope from the column on the left to its task on the right. Each scope may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Scopes:** Management group · Subscription · Resource group · Resource

1. Apply an "EU regions only" policy to all the subscriptions of the company. — ☐
2. Delete all the resources of an application's test environment by using a single command. — ☐
3. Apply a delete lock to a single production database server only. — ☐
4. Provide a separate invoice and a separate budget for the resources of a department. — ☐

<details><summary>Cevap</summary>

**1 → Management group** (tüm alt aboneliklere miras) · **2 → Resource group** (birlikte yaşayan kaynakların kabı) · **3 → Resource** (yalnızca o kaynak) · **4 → Subscription** (faturalama sınırı).
</details>

#### Soru 23: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Availability zones are physically separate groups of datacenters **within** an Azure region. — Yes: ☐ · No: ☐
- b) The two regions in a region pair are typically in the same geography, such as Europe. — Yes: ☐ · No: ☐
- c) An Azure region is a single datacenter that spans multiple geographies. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) No.** Region, bir coğrafi alanda düşük gecikmeli ağla bağlı **bir veya daha çok** datacenter'dır; zone'lar region'ın içindedir; eşleşik bölgeler veri ikametgâhı için aynı coğrafyada tutulur.
</details>

#### Soru 24: Tek seçim
A company that will provide services in China needs an Azure environment that complies with Chinese regulations and is operated separately from the global Azure cloud.

What meets this requirement?

- A) An availability zone
- B) A region pair
- C) Azure operated by 21Vianet (Azure China), a sovereign region
- D) A separate management group

<details><summary>Cevap</summary>

**C.** Sovereign region'lar ana Azure'dan yasal ve işletimsel olarak ayrılmıştır: **Azure Government** (ABD kamu) ve **Azure China** (21Vianet işletir). Zone, pair ve management group bu tür yasal ayrım sağlamaz.
</details>

---

**Puanlama:** 22-24 → hazırsın · 17-21 → README 3.3 (zone vs pair) ve 3.5 (RG kuralları) tablolarını tekrar et · < 17 → konuyu baştan çalış ve 3.8 laboratuvarını yap.

---

➡️ **Sonraki konu:** [2.2 Azure Compute ve Virtual Machines](../2.2-compute-virtual-machines/README.md) · [AZ-900 İçindekiler](../README.md)
