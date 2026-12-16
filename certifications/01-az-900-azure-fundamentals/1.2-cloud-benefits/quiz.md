[← Konu anlatımı](README.md) · [AZ-900 İçindekiler](../README.md)

### 📝 Bölüm 1.2 Quiz Soruları

> Teori: [README.md](README.md) · Sınav alanı: *Describe cloud concepts* (%25-30) · 22 soru
>
> Sorular gerçek sınavdaki gibi **İngilizce**dir ve Microsoft'un resmî soru tiplerini kullanır: multiple choice, multiple answer, Yes/No, hot area (cümle tamamlama), drag and drop (eşleştirme). Gerçek sınav soruları NDA kapsamında olduğu için kullanılmadı; sorular özgündür, kalıp ve ifadeler resmî Practice Assessment'la aynı tarzdadır. Önce cevabını ver, sonra `<details>` içindeki Türkçe gerekçeyi oku. Hedef: **≥ 18/22**.

---

#### Soru 1: Tek seçim
A datacenter that hosts an e-commerce website experiences a power outage. The website remains online without users noticing, because a copy of the website runs in another availability zone.

Which cloud benefit does this demonstrate?

- A) Scalability
- B) High availability
- C) Predictability
- D) Governance

<details><summary>Cevap</summary>

**B.** Arızaya rağmen hizmetin **kesintisiz sürmesi** high availability'dir. Scalability kapasite değişimi, predictability öngörülebilirlik, governance uyumdur.
</details>

#### Soru 2: Tek seçim
After a disaster affects an entire Azure region, an application is brought back online in the paired region, and most of its data is preserved.

Which cloud benefit **best** describes this?

- A) Reliability
- B) Elasticity
- C) Manageability
- D) Security

<details><summary>Cevap</summary>

**A.** Arızadan/felaketten **toparlanıp** çalışmaya devam etmek reliability'dir (felaket kurtarma bunun bir parçasıdır).
</details>

#### Soru 3: Tek seçim
Before a marketing campaign, an administrator changes the size of the virtual machine that runs an application from 2 vCPUs to 8 vCPUs.

What is this action called?

- A) Scaling out
- B) Scaling in
- C) Scaling up
- D) Failover

<details><summary>Cevap</summary>

**C.** Aynı kaynağı **daha güçlü** hale getirmek vertical scaling, yani scale up'tır. Scale out instance **sayısını** artırmaktır.
</details>

#### Soru 4: Tek seçim
The number of instances of an application **automatically** increases from 2 to 6 when CPU usage exceeds 70 percent, and returns to 2 when the load decreases.

Which cloud benefit does this demonstrate?

- A) Elasticity
- B) High availability
- C) Reliability
- D) Predictability

<details><summary>Cevap</summary>

**A.** Ölçeklemenin yüke göre **otomatik** yapılması elasticity'dir. (Scalability bu yeteneğin kendisidir; "automatically" kelimesi elasticity'yi işaret eder.)
</details>

#### Soru 5: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Scaling out means adding more memory to an existing server. — Yes: ☐ · No: ☐
- b) Horizontal scaling means increasing or decreasing the number of resources. — Yes: ☐ · No: ☐
- c) Vertical scaling has an upper limit that is determined by the largest available machine size. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) Yes · c) Yes.** Bellek/CPU eklemek scale **up**'tır; scale out instance sayısını artırır. Vertical scaling en büyük boyutla sınırlıdır.
</details>

#### Soru 6: Cümle tamamlama
Select the answer that correctly completes the sentence.

> The **ability** of a system to add or remove resources based on demand is called **[answer choice 1]**, and doing so **automatically** based on load is called **[answer choice 2]**.

- A) elasticity · scalability
- B) scalability · elasticity
- C) availability · reliability
- D) reliability · scalability

<details><summary>Cevap</summary>

**B.** Scalability yetenek; elasticity onun otomatik kullanımı.
</details>

#### Soru 7: Tek seçim
A finance team can forecast next quarter's cloud spending based on actual usage data and plan without exceeding the budget.

Which cloud benefit does this demonstrate?

- A) Governance
- B) Predictability
- C) Security
- D) Elasticity

<details><summary>Cevap</summary>

**B.** Maliyetin öngörülebilmesi **cost predictability**'dir. Predictability'nin diğer yüzü performans öngörülebilirliğidir.
</details>

#### Soru 8: Tek seçim
The number of users of a website fluctuates tenfold during the day. Because of autoscaling and sufficient capacity, the page response time stays within the same range.

Which cloud benefit **best** describes this?

- A) Performance predictability
- B) Cost predictability
- C) Reliability
- D) Governance

<details><summary>Cevap</summary>

**A.** Yük değişse de performansın **öngörülebilir** kalması. (Autoscale aynı zamanda elasticity'dir; ama sorunun vurgusu "yanıt süresinin aynı kalması" yani performans öngörülebilirliğidir.)
</details>

#### Soru 9: Tek seçim
An organization applies rules that allow resources to be created only in Azure regions in the European Union, and reports any noncompliant resources.

Which cloud benefit does this demonstrate?

- A) Security
- B) Governance
- C) High availability
- D) Scalability

<details><summary>Cevap</summary>

**B.** Kurumsal standartlara ve regülasyonlara **uyum**, uyumsuzluğun tespiti ve raporlanması governance'tır (araç: Azure Policy → C1.12).
</details>

#### Soru 10: Tek seçim
After moving to PaaS, a company benefits from operating system security patches that the cloud provider applies automatically, and from infrastructure protection against DDoS attacks.

Which cloud benefit does this demonstrate?

- A) Security
- B) Governance
- C) Manageability
- D) Predictability

<details><summary>Cevap</summary>

**A.** Tehditlere karşı koruma ve yamaların sağlayıcıda olması security faydasıdır. Bulut, ihtiyaca göre kontrol düzeyi seçtirir: IaaS'ta tam kontrol, PaaS/SaaS'ta bakım sağlayıcıda.
</details>

#### Soru 11: Çoklu seçim (iki doğru cevap)
Which **two** are examples of management **of** the cloud? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) Automatically scaling resources based on demand
- B) Creating resources by using the Azure portal
- C) Sending an alert when a resource has a problem
- D) Running Azure CLI commands

<details><summary>Cevap</summary>

**A ve C.** Bulutun yönetimi: otomatik ölçekleme, şablonla dağıtım, sağlık izleme ve uyarı. Portal ve CLI (B, D) *management in the cloud* — yani yönetim **arayüzleridir**.
</details>

#### Soru 12: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Increasing the size of a virtual machine from 2 vCPUs to 8 vCPUs is an example of horizontal scaling. — Yes: ☐ · No: ☐
- b) Increasing the number of virtual machines from 2 to 6 is an example of scaling out. — Yes: ☐ · No: ☐
- c) Designing an application to be stateless makes horizontal scaling easier. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) Yes · c) Yes.** Aynı kaynağı güçlendirmek **vertical** (scale up) ölçeklemedir. Kaynak **sayısını** artırmak horizontal (scale out) ölçeklemedir; instance'lar arasında oturum durumu tutulmazsa yeni instance'lar yükü sorunsuz paylaşır.
</details>

#### Soru 13: Tek seçim
A company can forecast next month's cloud bill by using Microsoft Cost Management, and the response time of its application stays on target even as the number of users grows.

Which cloud benefit do these two situations demonstrate?

- A) Governance
- B) Predictability
- C) Reliability
- D) Manageability

<details><summary>Cevap</summary>

**B.** Predictability'nin iki yüzü vardır: **performans** (yük değişse de yanıt süresi hedefte) ve **maliyet** (kullanımı izleyip faturayı öngörebilmek).
</details>

#### Soru 14: Tek seçim
An organization wants to enforce that resources are created only in approved regions and to report noncompliant resources.

Which cloud benefit does this requirement relate to?

- A) Security
- B) Scalability
- C) Governance
- D) High availability

<details><summary>Cevap</summary>

**C.** Kurumsal standartlara ve regülasyonlara **uyum** (kural, denetim, uyumsuzluk tespiti) governance'tır. Security ise saldırı/tehdit/koruma kontrolleriyle ilgilidir. Bu amaç için Azure'da **Azure Policy** kullanılır (→ C1.12).
</details>

#### Soru 15: Tek seçim
A team wants to increase the **availability** of an application that runs on a single virtual machine.

Which change will **most** effectively achieve this goal?

- A) Resize the virtual machine to a larger size.
- B) Deploy two copies of the virtual machine to different availability zones.
- C) Restart the virtual machine manually every night.
- D) Reduce the size of the virtual machine disk.

<details><summary>Cevap</summary>

**B.** Erişilebilirliği yükselten şey **yedekliliktir**: birden çok instance'ı farklı zone'lara yaymak tek arıza noktasını kaldırır. Daha büyük VM (A) hâlâ tek arıza noktasıdır.
</details>

#### Soru 16: Tek seçim
Which of the following is an example of management **in** the cloud?

- A) Managing resources by using the Azure portal, the Azure CLI, and the REST API
- B) Automatically scaling resources when the load increases
- C) Automatically replacing a failed resource
- D) Automated, repeatable deployments by using templates

<details><summary>Cevap</summary>

**A.** *Management **in** the cloud*, yönetim **arayüzleridir**: portal, CLI, PowerShell, REST API. B, C ve D (otomatik ölçek, otomatik düzeltme, şablonla dağıtım) *management **of** the cloud* örnekleridir.
</details>

#### Soru 17: Eşleştirme
Match the cloud benefits to the correct scenarios.

To answer, drag the appropriate benefit from the column on the left to its scenario on the right. Each benefit may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Benefits:** High availability · Scalability · Reliability · Manageability

1. Developers manage resources by using the Azure CLI and the REST API. — ☐
2. An administrator manually adds 10 new instances to an application for a campaign. — ☐
3. When a datacenter fails, the application stays online from another zone. — ☐
4. After a regional disaster, the system is brought back online in a backup region. — ☐

<details><summary>Cevap</summary>

**1 → Manageability** (*in* the cloud) · **2 → Scalability** (elle olduğu için elasticity değil) · **3 → High availability** (kesintisiz devam) · **4 → Reliability** (toparlanma).
</details>

#### Soru 18: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Elasticity is the ability to automatically increase or decrease resources based on the workload. — Yes: ☐ · No: ☐
- b) High availability means restoring data from a backup after a disaster. — Yes: ☐ · No: ☐
- c) Governance helps ensure compliance with organizational rules and regulations. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) Yes.** Felaketten sonra geri dönüş reliability/disaster recovery'dir; HA, kesinti **olmadan** çalışmayı sürdürmektir.
</details>

#### Soru 19: Tek seçim
A team deploys the infrastructure of an application from the same **template** for every environment. The team also monitors the health of the resources and receives alerts when there is a problem.

Which cloud benefit does this demonstrate?

- A) Manageability
- B) Elasticity
- C) Predictability
- D) High availability

<details><summary>Cevap</summary>

**A.** Şablonla dağıtım ve izleme/uyarı, *management of the cloud* yani manageability'dir (araçlar: ARM template'leri, Azure Monitor → C1.13, C1.14).
</details>

#### Soru 20: Tek seçim
A news website experiences **unpredictable** traffic spikes during major events. The company wants to avoid outages during the spikes and avoid paying for idle capacity during quiet periods.

What should you recommend?

- A) Run a fixed number of servers sized for peak traffic.
- B) Manually increase the number of servers every morning.
- C) Scale horizontally by using metric-based autoscale rules.
- D) Use a single very large virtual machine.

<details><summary>Cevap</summary>

**C.** Öngörülemeyen yükte maliyeti talebe bağlayan ve insan müdahalesi gerektirmeyen yaklaşım elasticity'dir. A boşta kapasite için öder; B tahmine dayalıdır ve öngörülemeyen sıçramayı kaçırır; D tek arıza noktasıdır ve üst sınırı vardır.
</details>

#### Soru 21: Eşleştirme
Match the cloud benefits to the correct scenarios.

To answer, drag the appropriate benefit from the column on the left to its scenario on the right. Each benefit may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Benefits:** Scalability · Predictability · Security · Governance

1. The organization automatically audits whether all resources comply with corporate naming and region rules. — ☐
2. The team can manually increase the number of resources from 4 to 10 before the load increases. — ☐
3. The provider automatically applies operating system patches for PaaS services and protects the infrastructure against threats. — ☐
4. The finance team confidently forecasts next quarter's cloud spending based on usage data. — ☐

<details><summary>Cevap</summary>

**1 → Governance** (kurallara uyum, denetim) · **2 → Scalability** (elle olduğu için elasticity değil) · **3 → Security** · **4 → Predictability** (maliyet).
</details>

#### Soru 22: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Vertical scaling (scaling up) has an upper limit: you cannot scale beyond the largest virtual machine size. — Yes: ☐ · No: ☐
- b) Horizontal scaling (scaling out) also contributes to high availability because it uses multiple instances. — Yes: ☐ · No: ☐
- c) Reliability is a guarantee that a service will never be interrupted. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) No.** Scale up tek kaynağın sınırına takılır; scale out instance sayısını artırdığı için tek arıza noktasını da kaldırır. Reliability "hiç kesinti olmaz" değil, arızadan **toparlanıp** çalışmaya devam edebilmektir.
</details>

---

**Puanlama:** 20-22 → hazırsın · 16-19 → README 3.1'deki "karıştırılan çiftler"i tekrar et · < 16 → konuyu baştan çalış, sonra bu quiz'i yeniden çöz.

---

➡️ **Sonraki konu:** [1.3 Bulut Hizmet Türleri: IaaS, PaaS, SaaS, Serverless](../1.3-service-types-iaas-paas-saas/README.md) · [AZ-900 İçindekiler](../README.md)
