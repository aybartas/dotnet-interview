[← Konu anlatımı](README.md) · [AZ-900 İçindekiler](../README.md)

### 📝 Bölüm 3.2 Quiz Soruları

> Teori: [README.md](README.md) · Sınav alanı: *Describe Azure management and governance* (%30-35) · 21 soru
>
> Sorular gerçek sınavdaki gibi **İngilizce**dir ve Microsoft'un resmî soru tiplerini kullanır: multiple choice, multiple answer, Yes/No, hot area (cümle tamamlama), drag and drop (eşleştirme), scenario series ("Does this meet the goal?"). Gerçek sınav soruları NDA kapsamında olduğu için kullanılmadı; sorular özgündür, kalıp ve ifadeler resmî Practice Assessment'la aynı tarzdadır. Önce cevabını ver, sonra `<details>` içindeki Türkçe gerekçeyi oku. Hedef: **≥ 17/21**.

---

#### Soru 1: Tek seçim
Your company wants employees to be able to create resources only in the **West Europe** and **North Europe** regions.

Which Azure feature should the company use?

- A) Azure role-based access control (Azure RBAC)
- B) Resource locks
- C) Azure Policy
- D) Microsoft Purview

<details><summary>Cevap</summary>

**C.** Bölge bir **kaynak özelliğidir**; kaynağın özelliklerini kısıtlayan araç Azure Policy'dir (*Allowed locations*). RBAC kullanıcının hangi işlemleri yapabileceğini belirler, bölgeyi kısıtlamaz.
</details>

#### Soru 2: Tek seçim
An administrator wants to prevent the resources in a production resource group from being **deleted accidentally**, while still allowing teams to change their settings.

What should the administrator do?

- A) Apply a ReadOnly lock to the resource group.
- B) Apply a CanNotDelete (Delete) lock to the resource group.
- C) Assign the Reader role to the teams.
- D) Assign a policy that has the Audit effect.

<details><summary>Cevap</summary>

**B.** CanNotDelete okumaya ve değiştirmeye izin verir, silmeyi engeller. ReadOnly (A) değişikliği de engeller; Reader (C) ekiplerin ayar değiştirmesini de engeller; Audit (D) yalnızca raporlar.
</details>

#### Soru 3: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) A user who has the Owner role can delete a resource that has a CanNotDelete lock without removing the lock. — Yes: ☐ · No: ☐
- b) A lock that is applied to a resource group is inherited by the resources in the resource group. — Yes: ☐ · No: ☐
- c) A ReadOnly lock allows a resource to be read but prevents it from being modified or deleted. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) Yes · c) Yes.** Lock'lar rol yetkisinden bağımsızdır; Owner da önce lock'ı kaldırmak zorundadır. Lock'lar alt kapsamlara miras kalır.
</details>

#### Soru 4: Tek seçim
Which statement **best** describes the difference between Azure Policy and Azure RBAC?

- A) Azure Policy manages user permissions, and Azure RBAC manages resource properties.
- B) Azure Policy ensures that resource properties comply with rules, and Azure RBAC manages which actions users can perform.
- C) They do the same thing; Azure Policy is just newer.
- D) Azure Policy manages only cost, and Azure RBAC manages only security.

<details><summary>Cevap</summary>

**B.** RBAC = **kim** ne yapabilir; Policy = kaynak **nasıl** olabilir. Owner bile Deny politikasına aykırı kaynak oluşturamaz.
</details>

#### Soru 5: Tek seçim
An organization wants to assign the **20 policy definitions** that make up its security standard to many subscriptions as a single unit, and to monitor compliance from one place.

What should the organization use?

- A) A resource lock
- B) A policy initiative
- C) A management group
- D) A tag

<details><summary>Cevap</summary>

**B.** Initiative (policy set), birlikte yönetilen politika tanımları kümesidir. Management group (C) **kapsamdır** — initiative'i oraya atamak, "birçok subscription" gereksinimini karşılar; ama birim olarak gruplayan şey initiative'dir.
</details>

#### Soru 6: Tek seçim
Your company wants to see whether a new policy would break existing deployments. Noncompliant resources must **not be blocked**; they must only be **reported**.

Which policy effect should you use?

- A) Deny
- B) Audit
- C) Modify
- D) DeployIfNotExists

<details><summary>Cevap</summary>

**B.** Audit kaynağa izin verir ve uyumsuz olarak raporlar. Deny engeller; Modify ve DeployIfNotExists değişiklik yapar.
</details>

#### Soru 7: Eşleştirme
Match the Azure Policy effects to the correct behaviors.

To answer, drag the appropriate effect from the column on the left to its behavior on the right. Each effect may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Effects:** Deny · Audit · Modify · DeployIfNotExists

1. Automatically deploys a missing diagnostic setting. — ☐
2. Rejects a create request that violates the rule. — ☐
3. Adds a missing tag during creation. — ☐
4. Allows a noncompliant resource but reports it. — ☐

<details><summary>Cevap</summary>

**1 → DeployIfNotExists · 2 → Deny · 3 → Modify · 4 → Audit.**
</details>

#### Soru 8: Tek seçim
Your company wants all resources in all its subscriptions to have a mandatory `costCenter` tag. The company currently has 40 subscriptions and adds new subscriptions every month.

To **minimize administrative effort**, where should you assign the policy?

- A) To each resource group separately
- B) To each subscription separately
- C) To the management group that contains the subscriptions
- D) To each resource separately

<details><summary>Cevap</summary>

**C.** Management group'a yapılan atama altındaki **tüm mevcut ve yeni** subscription'lara miras kalır; tek noktadan yönetilir.
</details>

#### Soru 9: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) When a policy that has the Deny effect is assigned, **existing** resources that violate the rule are deleted automatically. — Yes: ☐ · No: ☐
- b) Azure Policy shows the compliance state of existing resources in a dashboard. — Yes: ☐ · No: ☐
- c) You can assign Azure Policy at the management group, subscription, or resource group scope. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) Yes · c) Yes.** Mevcut uyumsuz kaynaklar silinmez, "non-compliant" olarak raporlanır; düzeltme için remediation task veya elle müdahale gerekir.
</details>

#### Soru 10: Tek seçim
After applying a **ReadOnly** lock to a critical storage account, an administrator notices that an application can no longer list the access keys of the account.

What is the cause?

- A) The lock encrypted all the blobs in the storage account.
- B) A ReadOnly lock also blocks some POST operations through Azure Resource Manager, such as listing keys.
- C) The role of the application was automatically downgraded to Reader.
- D) The lock moved the storage account to another region.

<details><summary>Cevap</summary>

**B.** ReadOnly lock yalnızca "değiştirmeyi" değil, anahtar listeleme gibi bazı işlemleri de engeller. Bu yüzden ReadOnly beklenmedik yan etkiler doğurabilir; çoğu durumda CanNotDelete yeterlidir. Lock rolleri değiştirmez (C).
</details>

#### Soru 11: Tek seçim
A data team wants to create a **single map** of the data in Azure SQL Database, Azure Data Lake, on-premises SQL Server, and Amazon S3, **automatically classify** sensitive data, and see where the data came from (lineage).

Which solution should the team use?

- A) Azure Policy
- B) Microsoft Purview
- C) Azure Monitor
- D) Microsoft Defender for Cloud

<details><summary>Cevap</summary>

**B.** Veri haritası, katalog, sınıflandırma ve lineage Microsoft Purview'un veri yönetişimi yetenekleridir. Policy kaynak yapılandırmasını, Monitor metrik/log'ları, Defender güvenlik duruşunu yönetir.
</details>

#### Soru 12: Çoklu seçim (iki doğru cevap)
Which **two** tasks can you perform by using Microsoft Purview? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) Automatically discover and classify sensitive data, such as credit card numbers
- B) Require MFA for users
- C) Scan data sources to build a searchable data catalog and data lineage
- D) Automatically increase the size of virtual machines

<details><summary>Cevap</summary>

**A ve C.** Purview veri keşfi, sınıflandırma, veri kataloğu ve lineage sağlar. MFA Entra ID'nin (→ C1.9), ölçekleme autoscale'in işidir.
</details>

#### Soru 13: Tek seçim
An auditor wants to see which resources in a subscription **do not comply** with the company rule that "resources can be created only in West Europe."

Which report should the auditor review?

- A) The Azure Policy compliance dashboard
- B) Azure RBAC role assignments
- C) The list of resource locks
- D) Resource tags

<details><summary>Cevap</summary>

**A.** Azure Policy, kaynakların kurallara uyumunu değerlendirir ve uyumsuz kaynakları compliance panosunda listeler. RBAC kimin ne yapabileceğini, lock silme/değiştirme korumasını, tag meta veriyi gösterir.
</details>

#### Soru 14: Senaryo serisi
Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

A team runs a pipeline that automatically deletes and re-creates a test resource group every night. After an administrator applies a CanNotDelete lock to the resource group, the pipeline starts to fail. You need to ensure that the pipeline succeeds.

Solution: You assign the Owner role to the identity that the pipeline uses.

Does this meet the goal?

- A) Yes
- B) No

<details><summary>Cevap</summary>

**B (No).** Lock rol yetkisinden bağımsızdır; Owner olmak silmeyi sağlamaz. Doğru çözüm **lock'ı test RG'sinden kaldırmaktır** (lock'ı kalıcı/üretim kaynaklarında tutmak). ReadOnly'ye çevirmek durumu kötüleştirir; Audit politikası lock'ı etkilemez.
</details>

#### Soru 15: Cümle tamamlama
Select the answer that correctly completes the sentence.

> In Azure Policy, the effect that **automatically deploys** a related resource or setting when it does not exist is called **[answer choice]**.

- A) Append
- B) AuditIfNotExists
- C) DeployIfNotExists
- D) Disabled

<details><summary>Cevap</summary>

**C.** DeployIfNotExists eksik ilişkili kaynağı dağıtır; AuditIfNotExists (B) yalnızca raporlar.
</details>

#### Soru 16: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Resource locks can be applied at the subscription, resource group, or individual resource level. — Yes: ☐ · No: ☐
- b) The blobs in a storage account that has a CanNotDelete lock cannot be deleted. — Yes: ☐ · No: ☐
- c) Even a user who has the Owner role cannot delete a locked resource without removing the lock. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) Yes.** Lock kaynağın kendisini (storage account'u) korur, içindeki veriyi değil. Lock rol yetkisinden bağımsızdır: Owner bile önce lock'ı kaldırmalıdır.
</details>

#### Soru 17: Eşleştirme
Match the Azure tools to the correct requirements.

To answer, drag the appropriate tool from the column on the left to its requirement on the right. Each tool may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Tools:** Azure Policy · Azure RBAC · Resource locks · Microsoft Purview

1. The marketing team must be able to manage only the resources in its own resource group. — ☐
2. Only approved virtual machine sizes must be allowed. — ☐
3. Core network resources must not be deleted accidentally. — ☐
4. The company must know which data sources contain personal data. — ☐

<details><summary>Cevap</summary>

**1 → Azure RBAC** (kim ne yapabilir, RG kapsamında Contributor) · **2 → Azure Policy** (izin verilen SKU'lar) · **3 → Resource locks** (CanNotDelete) · **4 → Microsoft Purview** (veri keşfi ve sınıflandırma).
</details>

#### Soru 18: Tek seçim
Your company wants the `env` tag to be **copied automatically from the resource group** to its resources, and wants existing resources that lack the tag to be fixed as well.

What should you do?

- A) Add the tag to the resource group; tags are inherited automatically.
- B) Assign a policy that has the **Modify** effect, such as *Inherit a tag from the resource group*, and run a **remediation task** for existing resources.
- C) Apply a ReadOnly lock to the resource group.
- D) Assign the Contributor role to all users.

<details><summary>Cevap</summary>

**B.** Tag'ler varsayılan olarak miras **alınmaz** (A yanlış; → C1.11). Modify etkili politika yeni/güncellenen kaynaklara tag'i ekler; mevcut kaynakları remediation task düzeltir.
</details>

#### Soru 19: Tek seçim
Your company wants to allow only **virtual machines, virtual networks, and storage accounts** to be created in a development subscription. All other resource types, such as databases, must be blocked.

What should you do?

- A) Assign the *Allowed resource types* Azure Policy definition with the Deny effect at the subscription scope.
- B) Apply a CanNotDelete lock to the subscription.
- C) Assign the Reader role to the developers.
- D) Add the `env=dev` tag to all resources.

<details><summary>Cevap</summary>

**A.** *Allowed resource types* politikası, izin verilen listede olmayan **kaynak türlerinin** oluşturulmasını engeller (Owner dahil herkes için). Lock silmeyi engeller, Reader her şeyi yasaklar, tag yalnızca meta veridir.
</details>

#### Soru 20: Eşleştirme
Match the Azure Policy concepts to the correct descriptions.

To answer, drag the appropriate concept from the column on the left to its description on the right. Each concept may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Concepts:** Policy definition · Policy assignment · Initiative · Compliance

1. Applying a rule to a specific scope (management group, subscription, or resource group) — ☐
2. A rule that contains a condition and an effect, such as Deny — ☐
3. The evaluation result that shows whether resources comply with the rules — ☐
4. A group of multiple rule definitions that are managed together — ☐

<details><summary>Cevap</summary>

**1 → Policy assignment · 2 → Policy definition · 3 → Compliance** (uyumlu / uyumsuz kaynaklar) · **4 → Initiative.**
</details>

#### Soru 21: Eşleştirme
Match the Microsoft Purview capabilities to the correct requirements.

To answer, drag the appropriate capability from the column on the left to its requirement on the right. Each capability may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Capabilities:** Data discovery · Data catalog · Data classification · Data lineage

1. Understanding which source the data in a report came from and which processes it went through — ☐
2. Automatically scanning sources to answer the question "Which systems in the organization contain data?" — ☐
3. Allowing users to find data assets in a searchable list — ☐
4. Automatically labeling columns that contain credit card numbers — ☐

<details><summary>Cevap</summary>

**1 → Data lineage** (soy ağacı) · **2 → Data discovery** (keşif) · **3 → Data catalog** (katalog) · **4 → Data classification** (sınıflandırma).
</details>

---

**Puanlama:** 19-21 → hazırsın · 15-18 → README 3.2'deki etkiler tablosunu ve 3.3'teki lock türlerini tekrar et · < 15 → konuyu baştan çalış, 3.5'teki laboratuvarı uygula.

---

➡️ **Sonraki konu:** [3.3 Kaynak Yönetme ve Dağıtma Araçları: Portal, CLI, PowerShell, Arc, ARM Template'leri](../3.3-management-deployment-tools/README.md) · [AZ-900 İçindekiler](../README.md)
