[← Konu anlatımı](README.md) · [AZ-900 İçindekiler](../README.md)

### 📝 Bölüm 2.4 Quiz Soruları

> Teori: [README.md](README.md) · Sınav alanı: *Describe Azure architecture and services* (%35-40) · 21 soru
>
> Sorular gerçek sınavdaki gibi **İngilizce**dir ve Microsoft'un resmî soru tiplerini kullanır: multiple choice, multiple answer, Yes/No, drag and drop (eşleştirme), scenario series ("Does this meet the goal?"). Gerçek sınav soruları NDA kapsamında olduğu için kullanılmadı; sorular özgündür, kalıp ve ifadeler resmî Practice Assessment'la aynı tarzdadır. Önce cevabını ver, sonra `<details>` içindeki Türkçe gerekçeyi oku. Hedef: **≥ 17/21**.

---

#### Soru 1: Tek seçim
Your company wants to connect its headquarters to Azure by using a private, high-bandwidth connection that **does not traverse the public internet**.

Which Azure service should you use?

- A) Azure VPN Gateway (site-to-site)
- B) Azure ExpressRoute
- C) Virtual network peering
- D) Azure DNS

<details><summary>Cevap</summary>

**B.** ExpressRoute, bağlantı sağlayıcısı üzerinden kurulan, internete çıkmayan özel bağlantıdır. VPN Gateway şifrelidir ama trafiği public internet üzerinden taşır.
</details>

#### Soru 2: Tek seçim
A small office needs a **low-cost**, **encrypted** connection to its Azure virtual network. It is acceptable for the connection to traverse the internet.

What should you recommend?

- A) ExpressRoute Direct
- B) A site-to-site VPN by using Azure VPN Gateway
- C) Virtual network peering
- D) A private endpoint

<details><summary>Cevap</summary>

**B.** Site-to-site VPN, internet üzerinden IPsec/IKE ile şifreli tünel kurar; hızlı ve ucuzdur.
</details>

#### Soru 3: Tek seçim
A developer needs to connect securely from a laptop at home to test virtual machines in an Azure virtual network.

Which type of VPN connection should the developer use?

- A) Site-to-site
- B) Point-to-site
- C) VNet-to-VNet
- D) ExpressRoute

<details><summary>Cevap</summary>

**B.** Point-to-site, tek bir istemciyi VNet'e bağlar; site-to-site bütün bir ağı (ofis/datacenter) bağlar.
</details>

#### Soru 4: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Traffic between virtual networks that are connected by peering stays on the Microsoft backbone network. — Yes: ☐ · No: ☐
- b) If VNet-A is peered with VNet-B, and VNet-B is peered with VNet-C, VNet-A can communicate directly with VNet-C. — Yes: ☐ · No: ☐
- c) Two virtual networks in different Azure regions can be connected by using peering. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) Yes.** Peering internete çıkmaz; **geçişli değildir** (A↔C ayrı peering ister); farklı region'lar için **global peering** vardır.
</details>

#### Soru 5: Tek seçim
You need to connect two Azure virtual networks in the same subscription with low latency and **without deploying a gateway**.

What is the simplest solution?

- A) A site-to-site VPN
- B) Azure ExpressRoute
- C) Virtual network peering
- D) A public endpoint

<details><summary>Cevap</summary>

**C.** Peering iki VNet'i doğrudan Microsoft omurgası üzerinden bağlar; gateway gerekmez. VNet-to-VNet VPN de mümkündür ama gateway gerektirir ve daha yavaştır.
</details>

#### Soru 6: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) An Azure virtual network can span multiple Azure regions. — Yes: ☐ · No: ☐
- b) A virtual network lets you segment resources by dividing its address space into subnets. — Yes: ☐ · No: ☐
- c) The address spaces of two virtual networks that will be peered can overlap. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) Yes · c) No.** VNet tek bir region'dadır (o region'ın zone'larına yayılır); peering için adres alanları çakışmamalıdır.
</details>

#### Soru 7: Çoklu seçim (iki doğru cevap)
Which **two** capabilities are provided by Azure Virtual Network? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) Isolation and segmentation of a network by dividing it into subnets
- B) Purchasing domain names
- C) Communication with on-premises networks by using VPN or ExpressRoute
- D) Compiling application code

<details><summary>Cevap</summary>

**A ve C.** VNet: izolasyon/segmentasyon, internet iletişimi, Azure kaynakları arası iletişim, on-prem ile iletişim, trafik yönlendirme, trafik filtreleme. Domain satın almak VNet'in (veya Azure DNS'in) işi değildir.
</details>

#### Soru 8: Tek seçim
Your company wants to host the DNS records of the `contoso.com` domain in Azure and use **Azure role-based access control (Azure RBAC)** to manage who can change the records.

Which service should the company use?

- A) Azure DNS
- B) Azure Virtual Network
- C) Azure VPN Gateway
- D) Azure ExpressRoute

<details><summary>Cevap</summary>

**A.** Azure DNS, DNS zone'larını barındırır; RBAC, activity log ve resource lock ile yönetilir.
</details>

#### Soru 9: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) You can purchase a new domain name by using Azure DNS. — Yes: ☐ · No: ☐
- b) A private DNS zone provides custom name resolution within a virtual network. — Yes: ☐ · No: ☐
- c) Azure DNS records can be managed by using the Azure portal and the Azure CLI. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) Yes · c) Yes.** Azure DNS domain **barındırır**, satmaz; domain bir registrar'dan alınır ve NS kayıtları Azure DNS'e yönlendirilir.
</details>

#### Soru 10: Senaryo serisi
Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

An application team uses an Azure SQL database. You need to ensure that the database can be accessed only from a virtual network by using a **private IP address**, and that **public access to the database is disabled**.

Solution: You create a private endpoint for the database by using Azure Private Link, and you disable public network access.

Does this meet the goal?

- A) Yes
- B) No

<details><summary>Cevap</summary>

**A (Yes).** Private endpoint, PaaS servisine VNet'ten özel IP ile erişim sağlar; trafik Microsoft ağında kalır. Public erişim ayrıca kapatıldığı için hedef tam karşılanır. VNet peering (iki VNet'i bağlar) veya public DNS zone bu hedefi karşılamazdı.
</details>

#### Soru 11: Tek seçim
A private endpoint was added to a storage account, but the virtual machines in the virtual network still resolve the storage account name to a **public IP address**.

What is most likely missing?

- A) The redundancy option of the storage account
- B) A private DNS zone (`privatelink.blob.core.windows.net`) that is linked to the virtual network
- C) An Azure VPN gateway
- D) A larger virtual machine size

<details><summary>Cevap</summary>

**B.** Private endpoint'in isimle çalışması için servis adının VNet içinde özel IP'ye çözülmesi gerekir; bunu private DNS zone ve VNet bağlantısı sağlar.
</details>

#### Soru 12: Eşleştirme
Match the connectivity options to the correct requirements.

To answer, drag the appropriate option from the column on the left to its requirement on the right. Each option may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Options:** Virtual network peering · Site-to-site VPN · ExpressRoute · Point-to-site VPN

1. Connect the company datacenter to Azure without traversing the internet, with predictable latency — ☐
2. Connect an office network to Azure by using an encrypted tunnel over the internet — ☐
3. Connect an Azure virtual network to another Azure virtual network over the Microsoft backbone — ☐
4. Connect a single user's computer to an Azure virtual network — ☐

<details><summary>Cevap</summary>

**1 → ExpressRoute · 2 → Site-to-site VPN · 3 → Virtual network peering · 4 → Point-to-site VPN.**
</details>

#### Soru 13: Tek seçim
Your company wants servers in a virtual network to reach each other by using names such as `db.internal.contoso.com` that are resolved **only within the internal network**. The names must not be exposed to the internet.

What should you use?

- A) An Azure private DNS zone
- B) A public DNS zone
- C) A public IP address
- D) Azure ExpressRoute

<details><summary>Cevap</summary>

**A.** **Private DNS zone**, VNet içinde internete açık olmayan özel isim çözümleme sağlar. Public DNS zone isimleri internete açar; public IP ve ExpressRoute isim çözümleme servisi değildir.
</details>

#### Soru 14: Tek seçim
A virtual machine does **not** need to be directly accessible from the internet. It will communicate only with other virtual machines in the same virtual network.

What is the correct approach for this virtual machine?

- A) Assign only a private IP address to the virtual machine (do not add a public IP address).
- B) Always add a static public IP address to the virtual machine.
- C) Move the virtual machine to another region.
- D) Create an ExpressRoute circuit for the virtual machine.

<details><summary>Cevap</summary>

**A.** Private IP, VNet içi (ve bağlı ağlardan) iletişim içindir; **public IP isteğe bağlıdır** ve yalnızca internetten erişim gereken kaynaklara eklenir. Gereksiz public IP saldırı yüzeyini ve maliyeti artırır.
</details>

#### Soru 15: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) ExpressRoute can also be used to connect to Microsoft cloud services such as Microsoft 365. — Yes: ☐ · No: ☐
- b) A site-to-site VPN connects an on-premises network to Azure by using an encrypted tunnel over the internet. — Yes: ☐ · No: ☐
- c) ExpressRoute carries traffic over the public internet by using an encrypted tunnel. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) No.** ExpressRoute özel bir bağlantıdır; trafik public internete çıkmaz. "İnternet üzerinden şifreli tünel" VPN Gateway'in tanımıdır.
</details>

#### Soru 16: Tek seçim
You need to separate the web servers and the database servers in a virtual network into different groups and apply different network security rules to each group.

What should you use?

- A) Separate subnets (network segmentation)
- B) Separate Azure DNS zones
- C) ExpressRoute circuits
- D) Separate resource groups

<details><summary>Cevap</summary>

**A.** Subnet'ler ağ segmentasyonu sağlar; her subnet'e ayrı güvenlik kuralları uygulanabilir. Resource group ağ izolasyonu sağlamaz (→ C1.4).
</details>

#### Soru 17: Tek seçim
Which of the following is an example of a **public endpoint**?

- A) The address `mystorage.blob.core.windows.net` of a storage account that is accessible from the internet
- B) A private endpoint that has the private IP address `10.1.2.5` in a virtual network
- C) The network interface of a virtual machine that is accessible only from within its subnet
- D) An A record in a private DNS zone

<details><summary>Cevap</summary>

**A.** Public endpoint, kaynağa internetten erişilen genel adrestir. B, C ve D özel ağ içi adreslemedir.
</details>

#### Soru 18: Tek seçim
Your company has three Azure virtual networks named Hub, Spoke1, and Spoke2. Hub is peered with Spoke1, and Hub is peered with Spoke2. The virtual machines in Spoke1 cannot reach the virtual machines in Spoke2.

What is the cause?

- A) Virtual network peering works only between different regions.
- B) Virtual network peering is not transitive; a separate peering is required between Spoke1 and Spoke2.
- C) The spoke virtual networks do not have DNS zones.
- D) ExpressRoute is required for peering.

<details><summary>Cevap</summary>

**B.** Peering transitive (geçişli) değildir. Çözüm: Spoke1↔Spoke2 arasında doğrudan ayrı bir peering tanımlamaktır.
</details>

#### Soru 19: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) A private endpoint provides access to a PaaS service by using a private IP address in a virtual network. — Yes: ☐ · No: ☐
- b) A service that uses a public endpoint is reachable from the internet, and access can be restricted by using authentication and access rules. — Yes: ☐ · No: ☐
- c) When you add a private endpoint to a service, public access to the service is always disabled automatically. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) No.** Private endpoint özel erişim yolu ekler; public erişim ayrıca ve bilinçli olarak **kapatılmalıdır**. Amaç izolasyonsa private endpoint + public erişimin kapatılması birlikte uygulanır.
</details>

#### Soru 20: Tek seçim
Your company divides a virtual network into **separate subnets** for the web, application, and data tiers. The data subnet will be accessible only from the application subnet.

What is the **main security benefit** of this approach?

- A) All resources are accessible from the internet.
- B) Network segmentation: if one tier is compromised, the attacker's ability to move to other tiers is limited.
- C) Virtual machines start faster.
- D) Storage costs decrease.

<details><summary>Cevap</summary>

**B.** Subnet'lerle **ağ segmentasyonu**, her segmente ayrı kurallar uygulanmasını ve yatay hareketin sınırlanmasını sağlar; defense in depth'in **ağ** katmanıdır (→ C1.10).
</details>

#### Soru 21: Tek seçim
Your company has the following requirements:

- Transfer large volumes of ERP data between the on-premises datacenter and Azure with **predictable latency**. The traffic must **not traverse the public internet**.
- Allow a few managers who work from home to connect securely from their laptops to an Azure virtual network.

Which combination should you recommend?

- A) A point-to-site VPN for the datacenter and ExpressRoute for the managers
- B) ExpressRoute for the datacenter and a point-to-site VPN for the managers
- C) Virtual network peering for both
- D) Azure DNS for both

<details><summary>Cevap</summary>

**B.** İnternete çıkmayan, öngörülebilir gecikmeli kurumsal bağlantı **ExpressRoute**'tur; tek cihazların güvenli bağlantısı **point-to-site VPN**'dir. Peering yalnızca Azure VNet'leri arasındadır; Azure DNS isim çözümleme servisidir.
</details>

---

**Puanlama:** 19-21 → hazırsın · 15-18 → README 3.5'teki "VPN Gateway vs ExpressRoute" tablosunu ve peering kurallarını tekrar et · < 15 → konuyu baştan çalış ve 3.7'deki laboratuvarı uygula.

---

➡️ **Sonraki konu:** [2.5 Azure Storage: Blob, Files, Redundancy, Tiering](../2.5-storage/README.md) · [AZ-900 İçindekiler](../README.md)
