[← Konu anlatımı](README.md) · [AZ-900 İçindekiler](../README.md)

### 📝 Bölüm 2.7 Quiz Soruları

> Teori: [README.md](README.md) · Sınav alanı: *Describe Azure architecture and services* (%35-40) · 20 soru
>
> Sorular gerçek sınavdaki gibi **İngilizce**dir ve Microsoft'un resmî soru tiplerini kullanır: multiple choice, multiple answer, Yes/No, hot area (cümle tamamlama), drag and drop (eşleştirme). Gerçek sınav soruları NDA kapsamında olduğu için kullanılmadı; sorular özgündür, kalıp ve ifadeler resmî Practice Assessment'la aynı tarzdadır. Önce cevabını ver, sonra `<details>` içindeki Türkçe gerekçeyi oku. Hedef: **≥ 16/20**.

---

#### Soru 1: Tek seçim
Which security model is described by the phrase "never trust, always verify"?

- A) Defense in depth
- B) Zero Trust
- C) The shared responsibility model
- D) The perimeter (castle-and-moat) model

<details><summary>Cevap</summary>

**B.** Zero Trust, ağın içi dahil hiçbir isteğe otomatik güvenmez ve her isteği doğrular. Perimeter modeli (D) tam tersine iç ağa güvenir.
</details>

#### Soru 2: Eşleştirme
Match the Zero Trust principles to the correct practices.

To answer, drag the appropriate principle from the column on the left to its practice on the right. Each principle may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Principles:** Verify explicitly · Use least privilege access · Assume breach

1. Granting an administrator access to the production environment only on request and only for two hours — ☐
2. Evaluating the user identity, location, and device compliance at every sign-in — ☐
3. Segmenting the network so that a compromised server cannot spread the attack to other servers — ☐
4. Encrypting traffic end-to-end and using analytics to detect anomalous behavior — ☐

<details><summary>Cevap</summary>

**1 → Use least privilege access** (gerektiği kadar ve gerektiği süre yetki) · **2 → Verify explicitly** (tüm sinyallerle doğrula) · **3 → Assume breach** (etki alanını küçült) · **4 → Assume breach** (şifrele, tespit et).
</details>

#### Soru 3: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) In the Zero Trust model, requests that originate from the corporate network are trusted automatically. — Yes: ☐ · No: ☐
- b) Zero Trust is a single Microsoft product that you purchase and install. — Yes: ☐ · No: ☐
- c) Conditional Access helps implement the "verify explicitly" principle of Zero Trust. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) No · c) Yes.** Zero Trust konuma göre güven vermez; bir model/stratejidir, ürün değildir. Conditional Access kimlik, konum, cihaz ve risk sinyallerini değerlendirir.
</details>

#### Soru 4: Tek seçim
What is the **main objective** of a defense-in-depth strategy?

- A) To concentrate all security in a single, very strong firewall
- B) To use multiple layers of security so that if one layer is breached, the other layers slow down or stop the attack
- C) To transfer all security responsibility to the cloud provider
- D) To allow users to access multiple applications by signing in once

<details><summary>Cevap</summary>

**B.** Katmanlı savunmada hiçbir kontrol tek arıza noktası değildir. A tam tersidir; D SSO'dur.
</details>

#### Soru 5: Cümle tamamlama
Select the answer that correctly completes the sentence.

> In the defense-in-depth model, the **[answer choice]** layer is the outermost layer and the first line of defense.

- A) physical security
- B) perimeter
- C) network
- D) data

<details><summary>Cevap</summary>

**A.** Katmanlar dıştan içe: **Fiziksel güvenlik → Kimlik ve erişim → Çevre (perimeter) → Ağ → Compute → Uygulama → Veri.** İlk savunma hattı datacenter binasına ve donanıma fiziksel erişimin kısıtlanmasıdır; en içte, saldırganın asıl hedefi olan veri bulunur.
</details>

#### Soru 6: Tek seçim
In the defense-in-depth model, which layer includes protection against large-scale distributed denial-of-service (DDoS) attacks?

- A) Data
- B) Application
- C) Perimeter
- D) Compute

<details><summary>Cevap</summary>

**C.** Çevre katmanı ağın dış sınırını büyük ölçekli saldırılardan (DDoS) ve çevre güvenlik duvarlarıyla korur.
</details>

#### Soru 7: Eşleştirme
Match the defense-in-depth layers to the correct controls.

To answer, drag the appropriate layer from the column on the left to its control on the right. Each layer may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Layers:** Identity and access · Network · Compute · Application · Data

1. Keeping operating system patches on virtual machines up to date — ☐
2. Not embedding passwords and keys in application code — ☐
3. Segmenting the network into subnets and denying traffic by default — ☐
4. Requiring MFA for all administrators — ☐
5. Encrypting a database at rest — ☐

<details><summary>Cevap</summary>

**1 → Compute · 2 → Application · 3 → Network · 4 → Identity and access · 5 → Data.**
</details>

#### Soru 8: Tek seçim
In the defense-in-depth model, which layer typically contains the **main target** of attackers, and who is responsible for protecting it in the cloud?

- A) Physical security — Microsoft
- B) Data — always the customer
- C) Perimeter — Microsoft
- D) Compute — always Microsoft

<details><summary>Cevap</summary>

**B.** En içteki veri katmanı asıl hedeftir. Shared responsibility'ye göre bilgi ve veri her modelde müşteridedir (→ C1.1).
</details>

#### Soru 9: Tek seçim
Which statement **best** describes the purpose of Microsoft Defender for Cloud?

- A) It enforces the regions in which resources can be created.
- B) It continuously assesses the security posture of resources, provides recommendations, and detects threats to workloads.
- C) It monitors cloud spending and sends budget alerts.
- D) It allows users to access applications by signing in once.

<details><summary>Cevap</summary>

**B.** Defender for Cloud = CSPM (duruş yönetimi, öneriler, secure score) + CWP (iş yükü koruması, tehdit uyarıları). A Azure Policy, C Cost Management, D SSO'dur.
</details>

#### Soru 10: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Microsoft Defender for Cloud can monitor only resources that run in Azure. — Yes: ☐ · No: ☐
- b) On-premises servers can be connected to Microsoft Defender for Cloud by using Azure Arc. — Yes: ☐ · No: ☐
- c) Microsoft Defender for Cloud can also assess the security posture of AWS and Google Cloud resources. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) Yes · c) Yes.** Defender for Cloud hybrid ve multicloud'dur: on-prem için Azure Arc, AWS/GCP için connector'lar.
</details>

#### Soru 11: Tek seçim
In Microsoft Defender for Cloud, which measurement shows the security posture of a subscription as a **percentage**, based on how many recommendations have been implemented?

- A) Advisor score
- B) Secure score
- C) Cost score
- D) Compliance score

<details><summary>Cevap</summary>

**B.** Secure score, güvenlik kontrolleri altındaki önerilerin ne kadarının uygulandığını gösterir. Yükseldikçe duruş iyileşir.
</details>

#### Soru 12: Çoklu seçim (iki doğru cevap)
Which **two** are capabilities of Microsoft Defender for Cloud? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) Generating a security alert for brute-force sign-in attempts against a virtual machine
- B) Locking resources to prevent accidental deletion
- C) Providing security recommendations for misconfigured resources
- D) Storing user passwords in plain text

<details><summary>Cevap</summary>

**A ve C.** A tehdit tespiti (Defend/CWP), C duruş önerisidir (Secure/CSPM). B resource lock'ın (→ C1.12) işidir; D ise bir güvenlik özelliği değil, kötü bir uygulamadır.
</details>

#### Soru 13: Tek seçim
Your company runs servers in Azure, in its own datacenter, and in AWS. The security team wants to view the vulnerabilities and threats of **all these environments** from a **single dashboard**.

What should you recommend?

- A) Azure Advisor
- B) Azure Policy
- C) Microsoft Defender for Cloud, with Azure Arc for the on-premises servers and an AWS connector
- D) Azure Service Health

<details><summary>Cevap</summary>

**C.** Defender for Cloud; Azure, kurum içi (Arc) ve AWS/GCP (connector) kaynaklarını tek panelde değerlendirir ve korur. Advisor yalnızca Azure kaynakları için genel öneri verir; Service Health Azure platform olaylarını bildirir.
</details>

#### Soru 14: Tek seçim
Where do the recommendations in the **Security** category of Azure Advisor come from?

- A) Azure Service Health
- B) Microsoft Defender for Cloud
- C) Microsoft Cost Management
- D) Microsoft Purview

<details><summary>Cevap</summary>

**B.** Advisor'ın güvenlik önerileri Defender for Cloud değerlendirmelerinden beslenir; Advisor bunları diğer dört kategoriyle (reliability, performance, cost, operational excellence) birlikte gösterir (→ C1.14).
</details>

#### Soru 15: Tek seçim
A security vulnerability was found in an application. However, a simulated attacker could reach only limited data because the database is behind a private endpoint, the application runs with an identity that has read-only permissions, and the data is encrypted.

Which concept does this **best** illustrate?

- A) Single sign-on (SSO)
- B) Defense in depth
- C) The consumption-based model
- D) High availability

<details><summary>Cevap</summary>

**B.** Uygulama katmanı aşılsa bile ağ (private endpoint), kimlik (en az yetki) ve veri (şifreleme) katmanları hasarı sınırladı. Katmanlı savunmanın amacı budur (bu kontrollerin bir kısmı Zero Trust'ın "least privilege" ve "assume breach" ilkeleriyle de örtüşür).
</details>

#### Soru 16: Eşleştirme
Match the Microsoft Defender for Cloud capabilities to the correct tasks.

To answer, drag the appropriate capability from the column on the left to its task on the right. Each capability may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Capabilities:** Cloud security posture management (CSPM) · Cloud workload protection (CWP)

1. Detecting that a storage account allows public access and recommending that it be disabled — ☐
2. Generating a security alert for an unusual number of failed sign-in attempts against a virtual machine — ☐
3. Calculating the secure score based on the percentage of recommendations implemented — ☐
4. Detecting a suspicious process on a running server — ☐

<details><summary>Cevap</summary>

**1 → CSPM · 2 → CWP · 3 → CSPM · 4 → CWP.** CSPM **yapılandırmayı** değerlendirir ("kapı kilitli mi?"); CWP çalışan iş yüklerine yönelik **tehditleri** tespit eder ("biri kapıyı zorluyor mu?").
</details>

#### Soru 17: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) The foundational security assessment, recommendations, and secure score of Microsoft Defender for Cloud are provided free of charge. — Yes: ☐ · No: ☐
- b) In the defense-in-depth model, the compute layer includes keeping virtual machines patched and restricting access to virtual machines. — Yes: ☐ · No: ☐
- c) In the cloud, the physical security layer of defense in depth is the responsibility of the customer. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) No.** Temel CSPM ücretsizdir; gelişmiş iş yükü koruması ücretlidir. Fiziksel güvenlik (datacenter binası, donanım) bulutta **Microsoft'tadır** (→ C1.1).
</details>

#### Soru 18: Tek seçim
A security team designs its environment based on the assumption that "a server might already be compromised." The team segments the network, encrypts all traffic, and implements continuous monitoring to detect anomalous behavior.

Which Zero Trust principle does this approach represent?

- A) Verify explicitly
- B) Use least privilege access
- C) Assume breach
- D) The physical layer of defense in depth

<details><summary>Cevap</summary>

**C.** **Assume breach**: ihlal olmuş gibi tasarla — etki alanını segmentasyonla küçült, uçtan uca şifrele, analitikle tespit et. Verify explicitly her isteği sinyallerle doğrulamak, least privilege yalnızca gereken kadar yetki vermektir.
</details>

#### Soru 19: Tek seçim
In the defense-in-depth model, what is the purpose of the **perimeter** layer?

- A) Encrypting data
- B) Protecting the outer boundary of the network from large-scale attacks, such as DDoS, and filtering malicious traffic before it enters
- C) Requiring MFA for users
- D) Fixing vulnerabilities in application code

<details><summary>Cevap</summary>

**B.** Çevre katmanı ağın **dış sınırını** korur. A veri, C kimlik ve erişim, D uygulama katmanıdır.
</details>

#### Soru 20: Tek seçim
Which principle describes granting an application only the **minimum** permissions it needs to do its job, at the **narrowest** possible scope, and only for as **long** as needed?

- A) Use least privilege access
- B) Verify explicitly
- C) Assume breach
- D) Shared responsibility

<details><summary>Cevap</summary>

**A.** **Least privilege**: just-enough ve just-in-time erişim. Azure'daki karşılığı dar kapsamlı RBAC rol atamalarıdır (→ C1.9).
</details>

---

**Puanlama:** 18-20 → hazırsın · 14-17 → README 3.1 (üç ilke) ve 3.2 (katman tablosu) bölümlerini tekrar et · < 14 → konuyu baştan çalış ve 3.2'deki alıştırmayı yap.

---

➡️ **Sonraki konu:** [3.1 Maliyet Yönetimi: Pricing Calculator, Cost Management, Tag'ler](../3.1-cost-management/README.md) · [AZ-900 İçindekiler](../README.md)
