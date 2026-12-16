[← Konu anlatımı](README.md) · [AZ-900 İçindekiler](../README.md)

### 📝 Bölüm 3.3 Quiz Soruları

> Teori: [README.md](README.md) · Sınav alanı: *Describe Azure management and governance* (%30-35) · 21 soru
>
> Sorular gerçek sınavdaki gibi **İngilizce**dir ve Microsoft'un resmî soru tiplerini kullanır: multiple choice, multiple answer, Yes/No, hot area (cümle tamamlama), drag and drop (eşleştirme). Gerçek sınav soruları NDA kapsamında olduğu için kullanılmadı; sorular özgündür, kalıp ve ifadeler resmî Practice Assessment'la aynı tarzdadır. Önce cevabını ver, sonra `<details>` içindeki Türkçe gerekçeyi oku. Hedef: **≥ 17/21**.

---

#### Soru 1: Tek seçim
Your company wants its development, test, and production environments to be deployed **identically and consistently every time**, and wants the infrastructure definitions to be versioned in Git.

What should the company use?

- A) The Azure portal
- B) Azure Resource Manager (ARM) templates (infrastructure as code)
- C) Azure Advisor
- D) Azure Service Health

<details><summary>Cevap</summary>

**B.** Tekrarlanabilir, sürüm kontrollü, deklaratif dağıtım = infrastructure as code (ARM template). Portal elle ve tekrarlanamaz; Advisor ve Service Health izleme araçlarıdır (→ C1.14).
</details>

#### Soru 2: Tek seçim
An administrator cannot install any tools on their computer. The administrator wants to manage Azure resources **from a browser** by using a command line that is already authenticated.

What should the administrator use?

- A) Azure Cloud Shell
- B) Azure Arc
- C) An Azure Resource Manager template
- D) The Azure mobile app

<details><summary>Cevap</summary>

**A.** Cloud Shell tarayıcı tabanlıdır, kurulum gerektirmez, kimlik hazırdır ve Azure CLI/PowerShell yüklü gelir.
</details>

#### Soru 3: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Azure Cloud Shell provides both a Bash experience and a PowerShell experience. — Yes: ☐ · No: ☐
- b) The Azure CLI runs only on the Linux operating system. — Yes: ☐ · No: ☐
- c) You can perform largely the same management tasks by using the Azure CLI and Azure PowerShell. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) Yes.** Azure CLI Windows, macOS ve Linux'ta çalışır; iki araç aynı yetenekleri farklı sözdizimiyle sunar.
</details>

#### Soru 4: Tek seçim
Your company has servers that run in its own datacenter and in another cloud provider. The company wants to apply **Azure Policy** to these servers and view them as inventory in the Azure portal.

Which service should the company use?

- A) Azure Migrate
- B) Azure Arc
- C) Azure Cloud Shell
- D) Azure Virtual Desktop

<details><summary>Cevap</summary>

**B.** Arc, Azure dışındaki sunucuları ve Kubernetes kümelerini ARM'a yansıtıp Policy, RBAC, Defender ve Monitor'ü uygulanabilir kılar. Azure Migrate (A) sunucuları Azure'a **taşır**; burada taşıma değil yerinde yönetim isteniyor.
</details>

#### Soru 5: Tek seçim
Which component receives all the resource management requests from the Azure portal, the Azure CLI, Azure PowerShell, and the REST API, and applies authentication and authorization?

- A) Microsoft Entra ID
- B) Azure Resource Manager (ARM)
- C) Azure Monitor
- D) Azure Policy

<details><summary>Cevap</summary>

**B.** ARM, Azure'un dağıtım ve yönetim servisidir; tüm araçlar aynı ARM API'sini kullanır, bu yüzden RBAC, Policy ve lock her araçta tutarlı uygulanır. Entra ID (A) kimliği doğrular ama yönetim isteklerini işleyen katman ARM'dır.
</details>

#### Soru 6: Tek seçim
In which format are Azure Resource Manager (ARM) templates written?

- A) YAML
- B) XML
- C) JSON
- D) A PowerShell script

<details><summary>Cevap</summary>

**C.** ARM template'leri **JSON** biçimindedir ve deklaratiftir.
</details>

#### Soru 7: Çoklu seçim (iki doğru cevap)
Which **two** are benefits of infrastructure as code (IaC)? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) Infrastructure definitions can be stored in source control and reviewed.
- B) Resources are never charged.
- C) The same environment can be deployed repeatedly and consistently.
- D) Using the Azure portal becomes mandatory.

<details><summary>Cevap</summary>

**A ve C.** IaC tekrarlanabilirlik, sürüm kontrolü/inceleme, idempotent dağıtım ve otomasyon sağlar. Maliyeti ortadan kaldırmaz; portala bağımlılığı tersine azaltır.
</details>

#### Soru 8: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) ARM templates are declarative: you define the final state that you want to deploy. — Yes: ☐ · No: ☐
- b) Deploying the same ARM template to the same resource group a second time creates copies of the resources. — Yes: ☐ · No: ☐
- c) Azure Resource Manager can deploy independent resources in a template in parallel. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) Yes.** Şablon dağıtımı **idempotenttir**: aynı ad ve ayarlarla tekrar uygulandığında kopya oluşmaz, değişiklik yoksa hiçbir şey değişmez. ARM bağımlılıkları çözer, bağımsız kaynakları paralel dağıtır.
</details>

#### Soru 9: Cümle tamamlama
Select the answer that correctly completes the sentence.

> **[answer choice]** is the ARM template benefit that means you do not have to worry about the order in which interdependent resources are deployed, because Azure Resource Manager deploys them in the correct order.

- A) Orchestration
- B) Modular files
- C) Extensibility
- D) Repeatable results

<details><summary>Cevap</summary>

**A.** ARM template faydaları: **declarative syntax, repeatable results, orchestration, modular files, extensibility.** *Orchestration*: ARM birbirine bağımlı kaynakları doğru sırada kurar (şablonda `dependsOn` ile belirtilir), bağımsızları paralel dağıtır. Modular files şablonları küçük parçalara bölmek, extensibility dağıtıma betik eklemek, repeatable results aynı şablonun her seferinde aynı sonucu vermesidir.
</details>

#### Soru 10: Eşleştirme
Match the Azure tools to the correct requirements.

To answer, drag the appropriate tool from the column on the left to its requirement on the right. Each tool may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Tools:** Azure portal · Azure Cloud Shell · ARM template · Azure Arc

1. Explore resources in a graphical interface and create a personal dashboard — ☐
2. Apply Azure tags and policies to virtual machines in AWS — ☐
3. Run `az` commands from a browser without installing anything — ☐
4. Deploy 50 customer environments from the same definition — ☐

<details><summary>Cevap</summary>

**1 → Azure portal · 2 → Azure Arc · 3 → Azure Cloud Shell · 4 → ARM template**.
</details>

#### Soru 11: Tek seçim
Before deploying an ARM template, an engineer wants to see which resources in the existing environment will be created, modified, or deleted.

What should the engineer use?

- A) Export template
- B) The what-if operation
- C) Azure Advisor
- D) A resource lock

<details><summary>Cevap</summary>

**B.** `az deployment group what-if`, dağıtımın etkisini (Create / Modify / NoChange / Delete) önceden gösterir. Export template (A) mevcut durumun şablonunu verir.
</details>

#### Soru 12: Tek seçim
An administrator created a web app manually in the Azure portal and wants a **starting template** to turn the same configuration into automation.

What is the fastest way to achieve this?

- A) Delete the resource and re-create it.
- B) Use the **Export template** option of the resource group or resource to get an ARM template of the current state.
- C) Download a report from Azure Service Health.
- D) Connect the resource to Azure Arc.

<details><summary>Cevap</summary>

**B.** Export template (veya oluşturma sırasında *Download a template for automation*) portalda yapılan işin ARM JSON karşılığını verir; otomasyon için parametrelenip temizlenmesi gerekir.
</details>

#### Soru 13: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Azure Arc moves on-premises servers to Azure datacenters. — Yes: ☐ · No: ☐
- b) Azure Arc can also manage Kubernetes clusters that run outside Azure. — Yes: ☐ · No: ☐
- c) Microsoft Defender for Cloud can be applied to servers that are connected by using Azure Arc. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) Yes · c) Yes.** Arc kaynağı yerinde bırakır ve Azure'dan yönetilebilir kılar; taşıma Azure Migrate'in işidir (→ C1.8).
</details>

#### Soru 14: Tek seçim
A user tries to delete a resource by using the Azure CLI, but the resource has a CanNotDelete lock.

What happens if the same user tries the same operation from the Azure portal?

- A) The deletion succeeds because the portal ignores locks.
- B) The deletion is still denied, because both the portal and the CLI send requests through Azure Resource Manager.
- C) The portal removes the lock automatically.
- D) The resource is moved to another resource group.

<details><summary>Cevap</summary>

**B.** Tüm araçlar ARM'dan geçer; lock, RBAC ve Policy hangi araç kullanılırsa kullanılsın aynı şekilde uygulanır (→ C1.12).
</details>

#### Soru 15: Tek seçim
A user runs Azure Cloud Shell **without mounting a storage account** (an ephemeral session).

Which statement is true?

- A) Files created during the session are deleted when the session ends.
- B) Cloud Shell does not open at all.
- C) The Azure CLI cannot be used; only PowerShell works.
- D) Files are automatically backed up to OneDrive.

<details><summary>Cevap</summary>

**A.** Ephemeral oturumda dosyalar kalıcı değildir; kalıcılık için bir storage account (Azure Files paylaşımı) bağlanmalıdır. Her iki kabuk da çalışır.
</details>

#### Soru 16: Tek seçim
Your company's current process requires an engineer to follow a 40-step document and click through the Azure portal for each new environment. This causes differences and errors between environments.

Which change will **best** solve this problem?

- A) Assign a more experienced engineer.
- B) Define the environment by using an ARM template and deploy every environment from the same template.
- C) Apply a ReadOnly lock to each environment.
- D) Review Azure Advisor recommendations weekly.

<details><summary>Cevap</summary>

**B.** Elle yapılan çok adımlı kurulumun kalıcı çözümü IaC'dir: deklaratif şablon, tekrarlanabilir ve sürüm kontrollü dağıtım. Lock (C) değişikliği engeller ama doğru kurulumu sağlamaz.
</details>

#### Soru 17: Tek seçim
Which statement correctly describes the difference between **Azure Resource Manager (ARM)** and an **ARM template**?

- A) ARM is a JSON file, and an ARM template is a service.
- B) ARM is the deployment and management service that processes all requests from the portal, CLI, PowerShell, and APIs, and an ARM template is a JSON file, passed to ARM, that defines resources.
- C) They are different names for the same thing.
- D) ARM is used only in the portal, and ARM templates are used only in the CLI.

<details><summary>Cevap</summary>

**B.** **ARM** servistir (her yönetim isteği ondan geçer, RBAC/Policy/lock'ı uygular); **ARM template** ise dağıtılacak kaynakları deklaratif olarak tarif eden JSON dosyasıdır. Template, ARM'ın deklaratif dağıtım yeteneğine verilen girdidir.
</details>

#### Soru 18: Tek seçim
An administrator compares the following two commands:

- `az group create --name rg-demo --location westeurope`
- `New-AzResourceGroup -Name rg-demo -Location westeurope`

Which statement is true?

- A) The first is an Azure PowerShell cmdlet, and the second is an Azure CLI command.
- B) The first is an Azure CLI (`az`) command, and the second is an Azure PowerShell **cmdlet**; both perform the same task through Azure Resource Manager.
- C) Both commands run only on Windows.
- D) The second command can be run only from the portal.

<details><summary>Cevap</summary>

**B.** Azure CLI komutları `az` ile başlar; Azure PowerShell **cmdlet**'leri `Verb-AzNoun` biçimindedir. İkisi de Windows, Linux, macOS ve Cloud Shell'de çalışır ve aynı ARM katmanını kullanır.
</details>

#### Soru 19: Eşleştirme
Match the approaches to the correct descriptions.

To answer, drag the appropriate approach from the column on the left to its description on the right. Each approach may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Approaches:** Imperative · Declarative

1. Writing step-by-step commands: "First create the resource group, then the storage account, and then the web app." — ☐
2. Defining the final state: "This resource group must contain this storage account and this web app." — ☐
3. When the same definition is applied a second time and nothing has changed, nothing is modified (idempotent). — ☐
4. A Bash script that consists of `az` commands — ☐

<details><summary>Cevap</summary>

**1 → Imperative · 2 → Declarative · 3 → Declarative** (ARM template) · **4 → Imperative.**
</details>

#### Soru 20: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Azure Cloud Shell provides both a Bash experience and a PowerShell experience. — Yes: ☐ · No: ☐
- b) Azure Arc lets you manage Kubernetes clusters and servers in other cloud providers from Azure. — Yes: ☐ · No: ☐
- c) An ARM template can be deployed only at the resource group scope, not at the subscription or management group scope. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) No.** Şablonlar resource group, **subscription**, **management group** veya tenant kapsamına dağıtılabilir (deployment scopes); resource group en yaygın olanıdır.
</details>

#### Soru 21: Tek seçim
For which task is the Azure portal the **most** appropriate tool?

- A) Deploying the same 50 environments identically every time, with version control
- B) Exploring, configuring, deploying, and monitoring resources by using a web-based graphical interface
- C) Applying Azure Policy to on-premises servers
- D) Defining resource dependencies by using a template

<details><summary>Cevap</summary>

**B.** Portal web tabanlı, grafik yönetim konsoludur: kaynak oluşturma, yapılandırma, dağıtım ve izleme. Tekrarlanabilir kurulum için IaC/ARM template (A, D), kurum içi sunucular için Azure Arc (C) kullanılır.
</details>

---

**Puanlama:** 19-21 → hazırsın · 15-18 → README 3.4–3.6'yı (ARM, IaC, şablonlar) tekrar et · < 15 → konuyu baştan çalış, 3.7'deki ARM template laboratuvarını uygula.

---

➡️ **Sonraki konu:** [3.4 İzleme Araçları: Monitor, Log Analytics, Alerts, Application Insights, Service Health, Advisor](../3.4-monitoring-tools/README.md) · [AZ-900 İçindekiler](../README.md)
