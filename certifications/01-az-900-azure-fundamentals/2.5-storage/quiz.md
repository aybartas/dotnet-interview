[← Konu anlatımı](README.md) · [AZ-900 İçindekiler](../README.md)

### 📝 Bölüm 2.5 Quiz Soruları

> Teori: [README.md](README.md) · Sınav alanı: *Describe Azure architecture and services* (%35-40) · 24 soru
>
> Sorular gerçek sınavdaki gibi **İngilizce**dir ve Microsoft'un resmî soru tiplerini kullanır: multiple choice, multiple answer, Yes/No, hot area (cümle tamamlama), drag and drop (eşleştirme). Gerçek sınav soruları NDA kapsamında olduğu için kullanılmadı; sorular özgündür, kalıp ve ifadeler resmî Practice Assessment'la aynı tarzdadır. Önce cevabını ver, sonra `<details>` içindeki Türkçe gerekçeyi oku. Hedef: **≥ 20/24**.

---

#### Soru 1: Tek seçim
An application will store photos and videos that users upload.

Which Azure Storage service should you use?

- A) Azure Files
- B) Azure Blob Storage
- C) Azure Queue Storage
- D) Azure Table Storage

<details><summary>Cevap</summary>

**B.** Görsel, video, yedek gibi yapılandırılmamış veri (nesne) Blob Storage'ın işidir. Files dosya paylaşımı, Queue mesaj kuyruğu, Table anahtar-değer verisidir.
</details>

#### Soru 2: Tek seçim
Your company needs a managed file share that multiple Windows and Linux virtual machines can **mount at the same time by using the SMB protocol**.

Which service should the company use?

- A) Azure Files
- B) Azure Blob Storage
- C) Azure managed disks
- D) Azure Queue Storage

<details><summary>Cevap</summary>

**A.** Azure Files, SMB (ve NFS) ile bağlanan tam yönetilen dosya paylaşımıdır. Managed disk tek bir VM'e bağlı blok depolamadır.
</details>

#### Soru 3: Eşleştirme
Match the Azure Storage services to the correct requirements.

To answer, drag the appropriate service from the column on the left to its requirement on the right. Each service may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Services:** Azure Blob Storage · Azure Files · Azure Queue Storage · Azure Table Storage · Azure Disk Storage

1. The operating system disk of a virtual machine — ☐
2. Passing work items to a background service that processes orders — ☐
3. Schemaless device metadata in a key-value format — ☐
4. Storing log files and backup files — ☐
5. A shared folder that is mounted as a network drive — ☐

<details><summary>Cevap</summary>

**1 → Disks · 2 → Queue · 3 → Table · 4 → Blob · 5 → Files.**
</details>

#### Soru 4: Tek seçim
Which redundancy option keeps **three copies of the data within a single datacenter**?

- A) Zone-redundant storage (ZRS)
- B) Geo-redundant storage (GRS)
- C) Locally redundant storage (LRS)
- D) Geo-zone-redundant storage (GZRS)

<details><summary>Cevap</summary>

**C.** LRS (locally redundant storage) birincil bölgede tek datacenter içinde 3 kopya tutar; datacenter felaketine dayanmaz.
</details>

#### Soru 5: Tek seçim
Due to regulations, your company's data must remain **in a single Azure region**. The data must remain accessible **without interruption** if a datacenter (availability zone) in the region fails completely.

Which redundancy option should you recommend?

- A) Locally redundant storage (LRS)
- B) Zone-redundant storage (ZRS)
- C) Geo-redundant storage (GRS)
- D) Read-access geo-zone-redundant storage (RA-GZRS)

<details><summary>Cevap</summary>

**B.** ZRS veriyi tek bölgedeki üç availability zone'a yayar: zone arızasında erişim sürer ve veri bölgeden çıkmaz. GRS/RA-GZRS veriyi ikinci bir bölgeye kopyalar (gereksinime aykırı); LRS zone arızasına dayanmaz.
</details>

#### Soru 6: Tek seçim
Your company wants to continue reading its data **without waiting for a failover**, even if the primary Azure region becomes completely unavailable.

Which redundancy option should the company choose?

- A) Geo-redundant storage (GRS)
- B) Zone-redundant storage (ZRS)
- C) Read-access geo-redundant storage (RA-GRS)
- D) Locally redundant storage (LRS)

<details><summary>Cevap</summary>

**C.** RA-GRS (read-access geo-redundant), ikincil bölgeden sürekli okuma izni verir. GRS'te ikincil bölge ancak failover sonrası erişilebilir olur.
</details>

#### Soru 7: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) With GRS, the data in the secondary region can always be read without a failover. — Yes: ☐ · No: ☐
- b) GZRS spreads data across availability zones in the primary region and also copies the data to a secondary region. — Yes: ☐ · No: ☐
- c) ZRS protects against a regional disaster. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) Yes · c) No.** Sürekli okuma yalnızca RA- seçeneklerinde vardır; GZRS = ZRS (birincil) + ikincil bölgede LRS; ZRS tek bölgededir.
</details>

#### Soru 8: Tek seçim
With GRS and GZRS, how is the secondary region determined?

- A) The customer selects any region in the world.
- B) The paired region of the primary region is used.
- C) Another zone in the same region is always used.
- D) Azure selects a different region every month.

<details><summary>Cevap</summary>

**B.** Coğrafi redundancy'de ikincil bölge, birincil bölgenin eşleşik bölgesidir (region pair → C1.4).
</details>

#### Soru 9: Tek seçim
Your company must retain compliance records for years. The records might **not be read even once a year**.

Which access tier provides the **lowest storage cost** for the records?

- A) Hot
- B) Cool
- C) Cold
- D) Archive

<details><summary>Cevap</summary>

**D.** Archive en ucuz depolama tier'ıdır; karşılığında veri çevrimdışıdır ve okumadan önce rehydrate gerekir — nadiren okunan uyumluluk kaydı için uygundur.
</details>

#### Soru 10: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) A blob in the Archive tier can be downloaded immediately, the same as a blob in the Hot tier. — Yes: ☐ · No: ☐
- b) To read a blob in the Archive tier, you must first rehydrate it to the Hot, Cool, or Cold tier, which can take hours. — Yes: ☐ · No: ☐
- c) Deleting a blob in the Cool tier before 30 days can incur an additional charge. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) No · b) Yes · c) Yes.** Archive çevrimdışıdır; rehydrate standart öncelikte saatler sürebilir; Cool (30), Cold (90), Archive (180 gün) için erken silme ücreti vardır.
</details>

#### Soru 11: Cümle tamamlama
Select the answer that correctly completes the sentence.

> When compared to the Hot access tier, the Cool access tier has **[answer choice]**.

- A) a lower storage cost and a higher data access cost
- B) a higher storage cost and a lower data access cost
- C) a higher storage cost and a higher data access cost
- D) the same storage cost and the same data access cost

<details><summary>Cevap</summary>

**A.** Depolama maliyeti en yüksekten en düşüğe: **Hot → Cool → Cold → Archive.** Erişim (okuma) maliyeti ise ters yönde artar. Cool, Hot'a göre daha ucuz depolar ama okuması daha pahalıdır.
</details>

#### Soru 12: Tek seçim
The home page images of a website are read tens of thousands of times per day.

In which access tier should the images be stored?

- A) Hot
- B) Cool
- C) Cold
- D) Archive

<details><summary>Cevap</summary>

**A.** Sık erişilen veri için erişim maliyeti en düşük olan Hot tier doğrudur; Cool/Cold/Archive'da okuma ücretleri yüksek olur ve Archive'da veri anında okunamaz.
</details>

#### Soru 13: Tek seçim
An administrator wants to copy thousands of files from a local folder to a blob container **from the command line by using a script**.

Which tool should the administrator use?

- A) Azure Storage Explorer
- B) AzCopy
- C) Azure File Sync
- D) Azure Data Box

<details><summary>Cevap</summary>

**B.** AzCopy, blob/dosya kopyalamak için komut satırı aracıdır (`azcopy copy … --recursive`). Storage Explorer grafik araçtır; File Sync Windows Server ↔ Azure Files senkronudur; Data Box fiziksel cihazdır.
</details>

#### Soru 14: Tek seçim
A user wants to browse blob containers and file shares, and upload and download files, by using a **graphical desktop application**.

Which tool should the user use?

- A) AzCopy
- B) Azure Storage Explorer
- C) Azure Migrate
- D) Azure Cloud Shell

<details><summary>Cevap</summary>

**B.** Azure Storage Explorer; Windows, macOS ve Linux'ta çalışan grafik yönetim aracıdır (arka planda AzCopy kullanır).
</details>

#### Soru 15: Tek seçim
Your company has Windows Server file servers in its branch offices. The company wants to store the files centrally in Azure. Users in the branch offices must have **fast access to frequently used files from the local server**, and infrequently used files must not consume local disk space.

What should the company use?

- A) A nightly copy by using AzCopy
- B) Azure File Sync with cloud tiering
- C) Azure Data Box
- D) The Archive tier of Azure Blob Storage

<details><summary>Cevap</summary>

**B.** Azure File Sync, Windows Server'ı Azure Files'ın önbelleği yapar; iki yönlü senkron ve cloud tiering (seyrek dosyalar yalnızca bulutta) sağlar.
</details>

#### Soru 16: Tek seçim
Your company plans to migrate 250 TB of data to Azure. The internet connection is slow, and transferring the data over the network would take months.

What should you recommend?

- A) AzCopy
- B) Azure Storage Explorer
- C) Azure Data Box
- D) Azure File Sync

<details><summary>Cevap</summary>

**C.** Büyük veri + yetersiz ağ = Azure Data Box: veri fiziksel cihaza kopyalanır, cihaz Azure datacenter'ına gönderilir ve storage account'a yüklenir.
</details>

#### Soru 17: Tek seçim
Your company needs a central tool to **discover** hundreds of servers in its datacenter, **assess** their appropriate sizes and estimated costs in Azure, and then migrate them.

Which tool should the company use?

- A) Azure Data Box
- B) Azure Migrate
- C) AzCopy
- D) Azure Advisor

<details><summary>Cevap</summary>

**B.** Azure Migrate, keşif (discovery), değerlendirme (assessment) ve taşıma için merkezi hub'dır. Data Box veri taşıma cihazıdır; Advisor zaten Azure'da olan kaynaklar için öneri verir.
</details>

#### Soru 18: Çoklu seçim (iki doğru cevap)
Which **two** statements about Azure Data Box are true? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) It can be used to import data to Azure and to export data from Azure.
- B) It discovers servers and generates sizing recommendations.
- C) It is suitable for large data migrations when network connectivity is insufficient or expensive.
- D) It provides continuous synchronization between Windows Server and Azure Files.

<details><summary>Cevap</summary>

**A ve C.** Data Box içe ve dışa aktarmayı destekler ve büyük, ağdan taşınması zor veri için tasarlanmıştır. B Azure Migrate'i, D Azure File Sync'i anlatır.
</details>

#### Soru 19: Tek seçim
A team wants to use Blob, Files, Queue, and Table services **in a single account** and be able to switch to GRS later.

Which type of storage account should the team choose?

- A) Premium block blobs
- B) Premium file shares
- C) Standard general-purpose v2
- D) Premium page blobs

<details><summary>Cevap</summary>

**C.** Standard general-purpose v2; tüm servisleri ve tüm redundancy seçeneklerini (LRS'ten RA-GZRS'e) destekleyen, çoğu senaryo için önerilen türdür. Premium türler belirli bir servise özeldir ve yalnızca LRS/ZRS sunar.
</details>

#### Soru 20: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) The name of a storage account must be globally unique across Azure. — Yes: ☐ · No: ☐
- b) Premium storage accounts support geo-redundant storage (GRS). — Yes: ☐ · No: ☐
- c) The access tier of a blob can be changed at the blob level. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) Yes.** Ad, endpoint URL'sinin parçasıdır (`<ad>.blob.core.windows.net`); Premium türler yalnızca LRS/ZRS sunar; tier blob düzeyinde ayarlanabilir (`az storage blob set-tier`, `SetAccessTier`).
</details>

#### Soru 21: Eşleştirme
Match the blob types to the correct use cases.

To answer, drag the appropriate blob type from the column on the left to its use case on the right. Each blob type may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Blob types:** Block blob · Append blob · Page blob

1. A log file to which an application continuously adds new lines at the end — ☐
2. Photos and PDF documents that users upload — ☐
3. A virtual machine disk that requires random read and write operations — ☐

<details><summary>Cevap</summary>

**1 → Append blob** (yalnızca sona ekleme) · **2 → Block blob** (dosyalar; en yaygın tür) · **3 → Page blob** (512 baytlık sayfalarda rastgele erişim; VM disklerinin altyapısı).
</details>

#### Soru 22: Tek seçim
An application has the following requirements:

- The web tier places order messages in an **asynchronous work list**, and a background job retrieves and processes them in order.
- Order metadata is stored as **schemaless key-value** data.

Which services should you use, in order?

- A) Azure Files, and then Azure Blob Storage
- B) Azure Queue Storage, and then Azure Table Storage
- C) A managed disk, and then Azure Files
- D) Azure Table Storage, and then Azure Queue Storage

<details><summary>Cevap</summary>

**B.** Bileşenler arası mesaj kuyruğu **Queue Storage**; şemasız NoSQL anahtar-değer verisi **Table Storage**'dır. Files paylaşılan klasör, Blob nesne depolama, managed disk VM diskidir.
</details>

#### Soru 23: Tek seçim
A team is choosing a storage account for an application that must access very small objects with **very low latency** and high transaction rates. Geo-redundancy (GRS) is not required.

What should the team choose?

- A) A standard general-purpose v2 account and the Archive tier
- B) A premium block blob storage account (SSD-based)
- C) A standard general-purpose v2 account with RA-GZRS
- D) Azure Data Box

<details><summary>Cevap</summary>

**B.** **Premium** hesaplar SSD tabanlıdır, düşük gecikme ve yüksek işlem hızı sağlar; yalnızca LRS/ZRS sunar (burada sorun değil). Standard GPv2 çoğu senaryo için varsayılandır ama premium performans sağlamaz; Archive çevrimdışıdır; Data Box taşıma cihazıdır.
</details>

#### Soru 24: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) A blob in the Archive tier cannot be read directly without being rehydrated. — Yes: ☐ · No: ☐
- b) The Hot tier has the highest storage cost and the lowest data access cost. — Yes: ☐ · No: ☐
- c) Storing infrequently accessed data in the Cool tier instead of the Hot tier always increases the total cost. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) No.** Tier seçimi bir dengedir: depolama ucuzladıkça erişim pahalılaşır. **Seyrek** okunan veride Cool/Cold daha ucuz depolama sayesinde toplam maliyeti genellikle **düşürür**; sık okunan veride ise Hot daha ucuzdur.
</details>

---

**Puanlama:** 22-24 → hazırsın · 17-21 → README 3.2 (redundancy) ve 3.3 (tier) tablolarını tekrar et · < 17 → konuyu baştan çalış, sonra bu quiz'i yeniden çöz.

---

➡️ **Sonraki konu:** [2.6 Kimlik ve Erişim: Entra ID, MFA, Conditional Access, RBAC](../2.6-identity-access-rbac/README.md) · [AZ-900 İçindekiler](../README.md)
