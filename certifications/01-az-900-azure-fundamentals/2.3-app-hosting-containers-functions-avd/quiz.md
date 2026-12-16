[← Konu anlatımı](README.md) · [AZ-900 İçindekiler](../README.md)

### 📝 Bölüm 2.3 Quiz Soruları

> Teori: [README.md](README.md) · Sınav alanı: *Describe Azure architecture and services* (%35-40) · 21 soru
>
> Sorular gerçek sınavdaki gibi **İngilizce**dir ve Microsoft'un resmî soru tiplerini kullanır: multiple choice, multiple answer, Yes/No, hot area (cümle tamamlama), drag and drop (eşleştirme). Gerçek sınav soruları NDA kapsamında olduğu için kullanılmadı; sorular özgündür, kalıp ve ifadeler resmî Practice Assessment'la aynı tarzdadır. Önce cevabını ver, sonra `<details>` içindeki Türkçe gerekçeyi oku. Hedef: **≥ 17/21**.

---

#### Soru 1: Tek seçim
A team plans to publish an ASP.NET Core web app. The team does not want to patch operating systems. The team wants built-in autoscaling and patch management.

Which Azure service should the team use?

- A) Azure Virtual Machines
- B) Azure App Service
- C) Azure Container Instances
- D) Azure Virtual Desktop

<details><summary>Cevap</summary>

**B.** App Service, OS yönetmeden web/API barındıran PaaS'tır; otomatik yama ve autoscale yerleşik özelliklerdir. VM OS yönetimi gerektirir; ACI orkestrasyonsuz tek container içindir; AVD masaüstü sanallaştırmadır.
</details>

#### Soru 2: Tek seçim
In Azure App Service, what defines the compute resources that run the app and is the **unit of billing**?

- A) A storage account
- B) A resource group
- C) An App Service plan
- D) A WebJob

<details><summary>Cevap</summary>

**C.** App Service plan (katman + instance sayısı) ücretlendirilir; birden çok uygulama aynı planı paylaşabilir.
</details>

#### Soru 3: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Azure App Service can run apps on both Windows and Linux. — Yes: ☐ · No: ☐
- b) In Azure App Service, the customer applies the operating system patches. — Yes: ☐ · No: ☐
- c) WebJobs lets you run background tasks in Azure App Service. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) Yes.** App Service PaaS'tır; OS yamaları Microsoft'tadır.
</details>

#### Soru 4: Tek seçim
Which characteristic distinguishes containers from virtual machines?

- A) Containers virtualize the hardware, and each container runs its own kernel.
- B) Containers virtualize the operating system, share the kernel of the host, and start in seconds.
- C) Containers run only on Windows.
- D) Containers always provide stronger isolation than virtual machines.

<details><summary>Cevap</summary>

**B.** VM donanımı sanallaştırır (tam OS); container OS'u sanallaştırır — hafif, taşınabilir, hızlı başlar. İzolasyon VM'de daha güçlüdür (D yanlış).
</details>

#### Soru 5: Tek seçim
A data team needs to run a single container once a month. The container runs for about 10 minutes. The team wants the **simplest** solution and does not want to manage virtual machines or an orchestrator.

Which service should the team use?

- A) Azure Kubernetes Service (AKS)
- B) Azure Container Instances
- C) Azure Virtual Machine Scale Sets
- D) Azure Virtual Desktop

<details><summary>Cevap</summary>

**B.** Tek container, kısa süre, orkestrasyon gerekmiyor → ACI; saniye bazında ücretlenir. AKS orkestrasyon için ağır bir seçimdir.
</details>

#### Soru 6: Tek seçim
Your company will run a microservices platform that consists of hundreds of containers. The company requires rolling updates, service discovery, and full access to the Kubernetes API.

Which service should you recommend?

- A) Azure Container Instances
- B) Azure Functions
- C) Azure Kubernetes Service (AKS)
- D) Azure App Service

<details><summary>Cevap</summary>

**C.** Çok sayıda container'ın orkestrasyonu ve Kubernetes API'si = AKS (yönetilen Kubernetes).
</details>

#### Soru 7: Tek seçim
A team wants to run container-based APIs. The team does not want to manage Kubernetes. The apps must **scale to zero** when there is no traffic, and the team wants to pay only for usage.

Which service should the team use?

- A) Azure Container Apps
- B) Azure Virtual Machines
- C) Azure Kubernetes Service (AKS)
- D) Azure Virtual Desktop

<details><summary>Cevap</summary>

**A.** Container Apps serverless container platformudur: otomatik ölçek (sıfıra kadar), HTTP ingress, mikroservis özellikleri; Kubernetes karmaşıklığını gizler.
</details>

#### Soru 8: Eşleştirme
Match the Azure services to the correct requirements.

To answer, drag the appropriate service from the column on the left to its requirement on the right. Each service may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Services:** Azure App Service · Azure Container Instances · Azure Kubernetes Service (AKS) · Azure Functions

1. Cleanup code that runs for three minutes every night at 02:00 — ☐
2. A corporate website that runs continuously, without operating system management — ☐
3. Quickly starting a single test container — ☐
4. Large-scale container orchestration — ☐

<details><summary>Cevap</summary>

**1 → Functions** (zamanlayıcı tetikleyici) · **2 → App Service** · **3 → Container Instances** · **4 → AKS**.
</details>

#### Soru 9: Çoklu seçim (iki doğru cevap)
Which **two** events can trigger an Azure function? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) A file is uploaded to an Azure Blob Storage container.
- B) A user opens the menu in the Azure portal to resize a virtual machine.
- C) A timer (a CRON expression) fires.
- D) A user shuts down their office computer.

<details><summary>Cevap</summary>

**A ve C.** Blob yüklemesi, zamanlayıcı, HTTP isteği ve kuyruk mesajı gibi olaylar tetikleyicidir.
</details>

#### Soru 10: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Azure Functions can be triggered only by HTTP requests. — Yes: ☐ · No: ☐
- b) When you use Azure Functions, the customer does not manage servers or operating systems. — Yes: ☐ · No: ☐
- c) In serverless plans, Azure Functions incurs compute charges even when no code is running. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) Yes · c) No.** Birçok tetikleyici vardır; Functions serverless olduğundan sunucu/OS yönetimi yoktur; serverless planlarda boşta compute ücreti yoktur.
</details>

#### Soru 11: Tek seçim
A platform team wants to orchestrate **a large number of** containers and manage them with full access to the Kubernetes API.

Which service should the team use?

- A) Azure Container Instances
- B) Azure Kubernetes Service (AKS)
- C) Azure Functions
- D) Azure App Service

<details><summary>Cevap</summary>

**B.** Çok sayıda container'ın orkestrasyonu ve Kubernetes'e tam erişim = AKS. ACI tek/basit container içindir ve orkestrasyon sunmaz; Functions olay tetiklemeli koddur; App Service web/API barındırır.
</details>

#### Soru 12: Tek seçim
Your company wants contractors to access company applications from their personal devices. Company data must **not be stored on the devices**, and MFA must be required for authentication.

Which Azure service should you recommend?

- A) Azure Virtual Desktop
- B) Azure Container Instances
- C) Azure Functions
- D) Azure App Service

<details><summary>Cevap</summary>

**A.** AVD, masaüstü ve uygulamaları Azure'da çalıştırır; cihaz yalnızca bağlanır, veri bulutta kalır; kimlik Entra ID ve MFA ile yapılır.
</details>

#### Soru 13: Tek seçim
Which Azure Virtual Desktop capability allows multiple users to get a full Windows 11 desktop experience **on the same virtual machine** at the same time?

- A) Availability sets
- B) Windows 11 Enterprise multi-session
- C) Azure Blob Storage
- D) Virtual Machine Scale Sets

<details><summary>Cevap</summary>

**B.** Windows 11/10 Enterprise multi-session, AVD'ye özgü çok oturumlu Windows sürümüdür ve VM başına maliyeti düşürür.
</details>

#### Soru 14: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) In Azure Virtual Desktop, user desktops run on virtual machines in Azure. — Yes: ☐ · No: ☐
- b) Azure Virtual Desktop supports authentication by using Microsoft Entra ID and MFA. — Yes: ☐ · No: ☐
- c) You can connect to Azure Virtual Desktop only from Windows devices. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) No.** Windows, macOS, iOS, Android istemcileri ve web tarayıcısı desteklenir.
</details>

#### Soru 15: Tek seçim
What is the main difference between containers and virtual machines?

- A) Containers virtualize the hardware, and virtual machines virtualize the operating system.
- B) Containers share the kernel of the host operating system, and each virtual machine has its own full operating system.
- C) Containers run only on Windows.
- D) Virtual machines start faster than containers.

<details><summary>Cevap</summary>

**B.** Container işletim sistemini sanallaştırır ve çekirdeği paylaşır; bu yüzden küçük (MB) ve hızlı başlar (saniyeler). VM donanımı sanallaştırır ve her VM tam bir işletim sistemi taşır (GB, dakikalar).
</details>

#### Soru 16: Cümle tamamlama
Select the answer that correctly completes the sentence.

> When compared to Azure App Service and Azure Functions, Azure Virtual Machines **[answer choice]**.

- A) requires the most management effort from the customer
- B) requires the least management effort from the customer
- C) cannot run Linux workloads
- D) cannot be scaled

<details><summary>Cevap</summary>

**A.** Yönetim yükü en fazladan en aza: **Virtual Machines → App Service → Azure Functions.** VM'de OS sende; App Service'te platform Microsoft'ta ama planı sen boyutlandırırsın; serverless Functions'ta kapasite yönetimi de yoktur. VM'ler Linux çalıştırır ve scale set ile ölçeklenir (C, D yanlış).
</details>

#### Soru 17: Tek seçim
An application depends on a specific operating system version and a custom driver. The code cannot be changed.

Which hosting option **must** you use?

- A) Azure Virtual Machines
- B) Azure App Service
- C) Azure Container Apps
- D) Azure Functions

<details><summary>Cevap</summary>

**A.** OS üzerinde tam kontrol ve özel sürücü kurulumu yalnızca IaaS'ta (VM) mümkündür (→ C1.5).
</details>

#### Soru 18: Tek seçim
A team wants to run a single container in the simplest possible way, **without managing virtual machines or an orchestrator**, and with per-second billing.

Which service should the team use?

- A) Azure Kubernetes Service (AKS)
- B) Azure Container Instances
- C) Azure Virtual Desktop
- D) Virtual Machine Scale Sets

<details><summary>Cevap</summary>

**B.** Tek container'ı en hızlı ve en basit biçimde çalıştırmak **Azure Container Instances**'tır. AKS çok sayıda container'ın orkestrasyonu içindir; AVD masaüstü sanallaştırmadır; scale set VM grubudur.
</details>

#### Soru 19: Tek seçim
Your company wants to host its corporate website and the **REST API** of its mobile app on the same platform, without managing operating systems. The company must be able to choose Windows or Linux and use .NET, Java, Node.js, or Python.

Which Azure service should you recommend?

- A) Azure App Service
- B) Azure Virtual Desktop
- C) Azure Container Instances
- D) Azure Virtual Machines

<details><summary>Cevap</summary>

**A.** App Service, **web uygulamalarını** (Web Apps), **REST API**'leri ve mobil backend'leri OS yönetmeden barındıran PaaS'tır; Windows/Linux ve birçok dili destekler. VM OS yönetimi ister; ACI tek container içindir; AVD masaüstü sanallaştırmadır.
</details>

#### Soru 20: Tek seçim
A task runs once a day for about 30 seconds. A team compares two options:

- A small virtual machine that runs 24/7
- An Azure function that has a timer trigger

Which statement is **true**?

- A) The virtual machine is always cheaper because it has a fixed price.
- B) The function is billed only for the time that it runs and requires no server management, whereas the virtual machine is billed while it is idle and requires operating system management.
- C) You must create a virtual machine before you can use the function.
- D) Both options require the same management effort.

<details><summary>Cevap</summary>

**B.** Seyrek ve kısa çalışan, olay/zamanlayıcı tetiklemeli işte **Functions** boşta ücret üretmez ve altyapı yönetimi yoktur. VM sürekli çalıştığı sürece (deallocate edilmedikçe) ücretlenir ve işletim sistemi bakımı müşteridedir.
</details>

#### Soru 21: Tek seçim
A team wants to run a portable application that **runs continuously** for long periods and packages its own dependencies. The application must run **the same way** in every environment: developer machines, test, and the cloud.

Which option is more suitable, and why?

- A) Azure Functions, because it is designed for long-running, continuous workloads
- B) Containers, because the application and its dependencies are packaged as a single image that runs the same way in every environment and has no execution time limit
- C) Both options are the same.
- D) Neither option; only virtual machines can be used.

<details><summary>Cevap</summary>

**B.** **Container**, uygulamayı bağımlılıklarıyla birlikte taşınabilir bir image'a paketler ve sürekli çalışabilir. **Functions** ise olay tetiklemeli **kısa** kod içindir; tek bir çağrının süresi sınırlıdır.
</details>

---

**Puanlama:** 19-21 → hazırsın · 15-18 → README 3.5'teki karar ağacını tekrar et · < 15 → konuyu baştan çalış ve 3.6'daki laboratuvarı uygula.

---

➡️ **Sonraki konu:** [2.4 Ağ Servisleri: VNet, Peering, VPN, ExpressRoute, DNS](../2.4-networking/README.md) · [AZ-900 İçindekiler](../README.md)
