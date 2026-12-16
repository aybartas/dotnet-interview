[← Konu anlatımı](README.md) · [AZ-900 İçindekiler](../README.md)

### 📝 Bölüm 2.2 Quiz Soruları

> Teori: [README.md](README.md) · Sınav alanı: *Describe Azure architecture and services* (%35-40) · 21 soru
>
> Sorular gerçek sınavdaki gibi **İngilizce**dir ve Microsoft'un resmî soru tiplerini kullanır: multiple choice, multiple answer, Yes/No, drag and drop (eşleştirme), scenario series ("Does this meet the goal?"). Gerçek sınav soruları NDA kapsamında olduğu için kullanılmadı; sorular özgündür, kalıp ve ifadeler resmî Practice Assessment'la aynı tarzdadır. Önce cevabını ver, sonra `<details>` içindeki Türkçe gerekçeyi oku. Hedef: **≥ 17/21**.

---

#### Soru 1: Tek seçim
Your company plans to migrate an on-premises application to Azure. The application requires a custom driver, so the company needs full control of the operating system.

Which compute option should you recommend?

- A) Azure Functions
- B) Azure App Service
- C) Azure Virtual Machines
- D) Azure Container Apps

<details><summary>Cevap</summary>

**C.** OS üzerinde tam kontrol ve özel sürücü = IaaS, Azure VM. Diğerleri OS erişimi vermez.
</details>

#### Soru 2: Çoklu seçim (iki doğru cevap)
You plan to create an Azure virtual machine.

Which **two** resources are **required** for the virtual machine to run? Each correct answer presents part of the solution.

NOTE: Each correct selection is worth one point.

- A) A network interface (NIC)
- B) A public IP address
- C) A virtual network and subnet
- D) An App Service plan

<details><summary>Cevap</summary>

**A ve C.** VM bir NIC ile bir VNet'teki subnet'e bağlanır (ayrıca boyut, image ve OS diski gerekir). Public IP isteğe bağlıdır (prod'da genellikle verilmez); App Service plan VM ile ilgisizdir.
</details>

#### Soru 3: Tek seçim
Which of the following is **optional** for an Azure virtual machine?

- A) An OS disk
- B) A virtual machine size
- C) A public IP address
- D) An image

<details><summary>Cevap</summary>

**C.** Public IP yalnızca VM'e internetten doğrudan erişim gerekiyorsa eklenir; prod'da çoğu zaman verilmez.
</details>

#### Soru 4: Tek seçim
A developer has test virtual machines that are not used at night. The developer wants to **stop paying compute charges** for the virtual machines at night but keep their disks and configuration.

What should the developer do?

- A) Shut down the operating system from inside the virtual machines.
- B) Stop (deallocate) the virtual machines.
- C) Delete the virtual machines.
- D) Resize the virtual machines to a smaller size.

<details><summary>Cevap</summary>

**B.** Deallocate edilen VM'in donanımı serbest bırakılır ve compute ücreti durur; diskler korunur (ve disk ücreti sürer). OS'tan kapatmak VM'i *Stopped* yapar ama donanım ayrılmış kaldığı için ücret sürer. Silmek yapılandırmayı korumaz.
</details>

#### Soru 5: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) You continue to pay for the managed disks of a virtual machine that is deallocated. — Yes: ☐ · No: ☐
- b) You are not charged for compute for a virtual machine that is shut down from the operating system (Stopped). — Yes: ☐ · No: ☐
- c) The size of a virtual machine can be changed after the virtual machine is created. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) Yes.** Diskler deallocate sonrası da depolama ücreti üretir. *Stopped* durumunda donanım ayrılmış kaldığından compute ücreti sürer. Boyut değiştirilebilir (genellikle yeniden başlatma ile).
</details>

#### Soru 6: Tek seçim
The traffic of a web application fluctuates significantly during the day. The company wants the number of **identically configured** virtual machines to increase and decrease **automatically** based on CPU usage.

What should the company use?

- A) An availability set
- B) An availability zone
- C) Azure Virtual Machine Scale Sets
- D) A single large virtual machine

<details><summary>Cevap</summary>

**C.** Scale set aynı VM'lerden oluşan grubu tek kaynak gibi yönetir ve autoscale kurallarıyla instance sayısını otomatik değiştirir.
</details>

#### Soru 7: Tek seçim
In an availability set, what does a **fault domain** represent?

- A) A group of virtual machines that are restarted at the same time during planned maintenance
- B) A group of hardware (a rack) that shares a common power source and network switch
- C) A separate datacenter within an Azure region
- D) The resource groups in a subscription

<details><summary>Cevap</summary>

**B.** Fault domain fiziksel donanım arızasının etki alanıdır. A update domain'in tanımıdır; C availability zone'dur.
</details>

#### Soru 8: Tek seçim
Which availability set concept prevents Azure from restarting all the virtual machines of an application **at the same time** during planned maintenance?

- A) Fault domains
- B) Update domains
- C) Availability zones
- D) Scale sets

<details><summary>Cevap</summary>

**B.** Update domain'ler planlı bakımda **sırayla** güncellenir; VM'ler farklı UD'lerde olduğu için aynı anda yeniden başlamaz.
</details>

#### Soru 9: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) You pay an additional charge, on top of the virtual machine charges, to use an availability set. — Yes: ☐ · No: ☐
- b) An availability set protects against the complete failure of a datacenter. — Yes: ☐ · No: ☐
- c) An availability set can contain up to three fault domains. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) No · c) Yes.** Availability set'in kendisi ücretsizdir. Set tek bir datacenter içindedir; datacenter arızası için availability zone gerekir. Fault domain sayısı en çok 3'tür (update domain varsayılan 5, en çok 20).
</details>

#### Soru 10: Senaryo serisi
Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

Your company has an application that runs on two Azure virtual machines in a single Azure region. You need to ensure that the application remains available if a **datacenter** fails. The application must remain in the same region.

Solution: You deploy the two virtual machines to the **same availability set**.

Does this meet the goal?

- A) Yes
- B) No

<details><summary>Cevap</summary>

**B (No).** Availability set VM'leri tek bir datacenter **içinde** farklı raflara (fault domain) ve update domain'lere dağıtır; datacenter'ın tamamı çökerse iki VM de etkilenir. Doğru çözüm VM'leri **iki farklı availability zone**'a dağıtmaktır — zone'lar region içinde fiziksel olarak ayrı datacenter gruplarıdır. Aynı resource group'a koymak (mantıksal kap) veya VM'i büyütmek de hedefi karşılamaz.
</details>

#### Soru 11: Tek seçim
When you create a virtual machine, what does the **image** that you select determine?

- A) The subnet to which the virtual machine connects
- B) The operating system and any preinstalled software of the virtual machine
- C) The monthly budget limit of the virtual machine
- D) The availability zone in which the virtual machine is located

<details><summary>Cevap</summary>

**B.** Image, VM'in kurulacağı işletim sistemini (Windows Server, Ubuntu…) ve varsa hazır yazılımı belirler; Azure Marketplace'ten veya kendi özel image'ından seçilebilir. Subnet NIC/VNet ile, zone ise yerleşim ayarıyla belirlenir.
</details>

#### Soru 12: Eşleştirme
Match the Azure features to the correct requirements.

To answer, drag the appropriate feature from the column on the left to its requirement on the right. Each feature may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Features:** Availability set · Availability zone · Virtual Machine Scale Sets · Deallocate

1. New virtual machines must be added automatically when the load increases. — ☐
2. Virtual machines must stay in the same datacenter but must not be affected by the same rack failure. — ☐
3. The application must keep running even if a datacenter is destroyed. — ☐
4. No compute charges must be incurred for a virtual machine that is not used at night. — ☐

<details><summary>Cevap</summary>

**1 → Virtual Machine Scale Sets · 2 → Availability set · 3 → Availability zone · 4 → Deallocate** (yalnızca işletim sisteminden kapatmak yetmez; donanım ayrılmış kalır).
</details>

#### Soru 13: Tek seçim
Which component connects a virtual machine to a subnet in a virtual network and holds the **private IP address** of the virtual machine?

- A) A network interface (NIC)
- B) A managed disk
- C) An availability set
- D) A resource group

<details><summary>Cevap</summary>

**A.** **NIC**, VM'i subnet'e bağlar ve özel IP'yi taşır; bir VM'de birden çok NIC olabilir. Managed disk depolama, availability set yerleşim, resource group ise mantıksal kap bileşenidir.
</details>

#### Soru 14: Çoklu seçim (iki doğru cevap)
Which **two** statements about Azure Virtual Machine Scale Sets are true? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) The virtual machines in a scale set are created from the same configuration and are managed centrally.
- B) Using a scale set requires a separate license fee in addition to the virtual machine charges.
- C) Scale set instances can be spread across availability zones.
- D) Scale sets support only Windows virtual machines.

<details><summary>Cevap</summary>

**A ve C.** Scale set'in kendisi ek ücretli değildir (B yanlış); Windows ve Linux'u destekler (D yanlış).
</details>

#### Soru 15: Tek seçim
An administrator deletes a virtual machine. At the end of the month, the invoice still shows disk and public IP address charges related to the virtual machine.

What is the most likely cause?

- A) Deallocated virtual machines continue to be billed.
- B) The associated resources, such as the OS disk and the public IP address, were not deleted separately.
- C) Azure delays deletions by 30 days.
- D) Availability sets incur charges.

<details><summary>Cevap</summary>

**B.** VM'in diskleri, NIC ve public IP ayrı kaynaklardır; VM'i silmek onları her zaman silmez. Bütün ortamı silmenin temiz yolu resource group'u silmektir.
</details>

#### Soru 16: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) A virtual machine scale set can automatically change the number of instances based on scaling rules. — Yes: ☐ · No: ☐
- b) An availability set also protects against the complete failure of a datacenter. — Yes: ☐ · No: ☐
- c) An existing, running virtual machine can be added to an availability set later. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) No.** Availability set tek datacenter içindedir; datacenter arızası için availability zone gerekir. VM availability set'e oluşturulurken yerleştirilir.
</details>

#### Soru 17: Tek seçim
A database server of your company requires high disk performance (IOPS) and low latency.

Which disk type should you use for the virtual machine?

- A) Standard HDD
- B) Standard SSD
- C) Premium SSD
- D) No disk is required

<details><summary>Cevap</summary>

**C.** Premium SSD (veya daha uç ihtiyaçlarda Premium SSD v2 / Ultra Disk) üretim veritabanları için yüksek IOPS ve düşük gecikme sağlar.
</details>

#### Soru 18: Tek seçim
The web tier of an e-commerce website has the following requirements:

- The number of virtual machines must increase automatically when traffic increases.
- The website must remain available if a datacenter fails.

Which design meets **both** requirements?

- A) Two virtual machines in a single availability set
- B) A virtual machine scale set that spans availability zones and has an autoscale rule
- C) Four data disks attached to the same virtual machine
- D) A single large virtual machine and a daily backup

<details><summary>Cevap</summary>

**B.** Scale set + autoscale otomatik ölçeği, zone'lara yayılma datacenter arızasına dayanıklılığı sağlar. A otomatik ölçek ve datacenter koruması sunmaz; C yalnızca depolama kapasitesini artırır; D tek arıza noktasıdır.
</details>

#### Soru 19: Eşleştirme
Match the virtual machine components to the correct capabilities.

To answer, drag the appropriate component from the column on the left to its capability on the right. Each component may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Components:** VM size · Image · Managed disk · Network interface (NIC)

1. The operating system and preinstalled software of the virtual machine — ☐
2. The amount of vCPUs, memory, and network bandwidth — ☐
3. Block storage that persistently stores the operating system and data — ☐
4. A virtual network card that connects the virtual machine to a subnet and holds the private IP address — ☐

<details><summary>Cevap</summary>

**1 → Image · 2 → VM size · 3 → Managed disk · 4 → NIC.** Boyut **compute**, disk **storage**, NIC/VNet **networking** bileşenidir; image ise VM'in başlangıç işletim sistemini belirler.
</details>

#### Soru 20: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) During planned maintenance, the virtual machines in an availability set are restarted sequentially, based on **update domains**. — Yes: ☐ · No: ☐
- b) Virtual machines in different **fault domains** share the same power source and network switch. — Yes: ☐ · No: ☐
- c) The size of a virtual machine can be increased or decreased later when requirements change. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) Yes.** Fault domain, ortak güç ve ağ donanımını paylaşan raf grubudur; VM'leri **farklı** fault domain'lere koymak, bir raf arızasının hepsini etkilemesini önler. Boyut değişikliği genellikle yeniden başlatma gerektirir.
</details>

#### Soru 21: Tek seçim
Your company wants all its virtual machines to be deployed from the **same starting state**, with the security settings and software that the company has approved.

What should you use?

- A) A different image from Azure Marketplace for each virtual machine
- B) A **custom virtual machine image** that contains the approved configuration, used to deploy all the virtual machines
- C) Virtual machines deployed to different regions
- D) Public IP addresses assigned to the virtual machines

<details><summary>Cevap</summary>

**B.** Image, VM'in işletim sistemini ve kurulu yazılımını belirler; kurumsal bir **custom image**, her VM'in aynı onaylı durumla başlamasını sağlar. Marketplace image'ları hazır işletim sistemleri/ürünler sunar ama kurumun özel ayarlarını içermez.
</details>

---

**Puanlama:** 19-21 → hazırsın · 15-18 → README 3.2 (VM kaynakları ve ücretlendirme) ile 3.4'teki karşılaştırma tablosunu tekrar et · < 15 → konuyu baştan çalış ve 3.5 laboratuvarını yap.

---

➡️ **Sonraki konu:** [2.3 Uygulama Barındırma: App Service, Container'lar, Functions, AVD](../2.3-app-hosting-containers-functions-avd/README.md) · [AZ-900 İçindekiler](../README.md)
