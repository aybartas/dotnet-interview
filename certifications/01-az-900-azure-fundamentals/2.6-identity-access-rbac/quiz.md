[← Konu anlatımı](README.md) · [AZ-900 İçindekiler](../README.md)

### 📝 Bölüm 2.6 Quiz Soruları

> Teori: [README.md](README.md) · Sınav alanı: *Describe Azure architecture and services* (%35-40) · 25 soru
>
> Sorular gerçek sınavdaki gibi **İngilizce**dir ve Microsoft'un resmî soru tiplerini kullanır: multiple choice, multiple answer, Yes/No, hot area (cümle tamamlama), drag and drop (eşleştirme). Gerçek sınav soruları NDA kapsamında olduğu için kullanılmadı; sorular özgündür, kalıp ve ifadeler resmî Practice Assessment'la aynı tarzdadır. Önce cevabını ver, sonra `<details>` içindeki Türkçe gerekçeyi oku. Hedef: **≥ 20/25**.

---

#### Soru 1: Tek seçim
Which Microsoft service is a cloud-based identity and access management service?

- A) Microsoft Entra Domain Services
- B) Microsoft Entra ID
- C) Azure Policy
- D) Microsoft Defender for Cloud

<details><summary>Cevap</summary>

**B.** Entra ID (eski adı Azure AD), kullanıcı, grup, uygulama ve cihaz kimliklerini yöneten bulut kimlik servisidir. Domain Services klasik AD özelliklerini yönetilen olarak sunar; Policy kaynak kurallarıdır; Defender güvenlik duruşudur.
</details>

#### Soru 2: Tek seçim
Your company plans to migrate a legacy application to Azure virtual machines. The application uses **LDAP and Kerberos** and requires the servers to be **joined to a domain**. The company does not want to deploy, patch, or back up domain controllers.

Which service should the company use?

- A) Microsoft Entra ID
- B) Microsoft Entra Domain Services
- C) Microsoft Entra External ID
- D) Azure role-based access control (Azure RBAC)

<details><summary>Cevap</summary>

**B.** Entra Domain Services; domain join, Group Policy, LDAP ve Kerberos/NTLM'i domain controller yönetimi olmadan, **yönetilen** olarak sunar. Entra ID bu klasik protokolleri sunmaz.
</details>

#### Soru 3: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Microsoft Entra ID uses modern protocols such as OAuth 2.0, OpenID Connect, and SAML. — Yes: ☐ · No: ☐
- b) Microsoft Entra ID directly provides the traditional domain join of virtual machines. — Yes: ☐ · No: ☐
- c) Microsoft Entra ID is the cloud-based identity service that is used by Microsoft 365 and Azure. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) No · c) Yes.** Geleneksel domain join (Kerberos/LDAP/GPO) Entra **Domain Services**'tır. Entra ID, Microsoft'un bulut tabanlı kimlik ve erişim yönetimi servisidir.
</details>

#### Soru 4: Tek seçim
Which statement correctly describes the difference between **Microsoft Entra ID** and **on-premises Active Directory Domain Services (AD DS)**?

- A) Entra ID provides domain join by using Kerberos and LDAP, and AD DS runs only in the cloud.
- B) Entra ID is a cloud identity service that uses modern HTTP/HTTPS-based protocols (SAML, OAuth 2.0, OpenID Connect), and AD DS is a traditional directory service that uses Kerberos and LDAP and runs on your own domain controllers.
- C) They are different names for exactly the same service.
- D) Entra ID manages only physical servers.

<details><summary>Cevap</summary>

**B.** Entra ID bulutta çalışan, modern web protokolleriyle SSO/MFA sağlayan kimlik servisidir; AD DS ise kurum içindeki domain controller'larda çalışan, Kerberos/LDAP/Group Policy kullanan dizin servisidir. Klasik protokollere ihtiyaç duyan uygulamalar için bulutta **Entra Domain Services** vardır.
</details>

#### Soru 5: Çoklu seçim (iki doğru cevap)
Which **two** are benefits of Microsoft Entra ID? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) Self-service password reset
- B) Virtual machine backup
- C) Single sign-on (SSO) to SaaS applications
- D) Storage account redundancy

<details><summary>Cevap</summary>

**A ve C.** Entra ID'nin faydaları: authentication (self-service password reset, MFA), SSO, uygulama ve cihaz yönetimi, Conditional Access. B ve D kimlik özelliği değildir.
</details>

#### Soru 6: Eşleştirme
Match the concepts to the correct descriptions.

To answer, drag the appropriate concept from the column on the left to its description on the right. Each concept may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Concepts:** Authentication · Authorization

1. A user proves that they are who they claim to be. — ☐
2. A user has the Reader role on a resource group. — ☐
3. A user signs in by using a password and a Microsoft Authenticator notification. — ☐
4. The system decides whether a user can delete a virtual machine. — ☐

<details><summary>Cevap</summary>

**1 → Authentication · 2 → Authorization · 3 → Authentication · 4 → Authorization.** AuthN "sen kimsin?", AuthZ "ne yapabilirsin?" sorusunu cevaplar. AuthN önce gelir.
</details>

#### Soru 7: Tek seçim
Which feature allows users to sign in **once** and then access Microsoft 365, Salesforce, and internal web applications without entering a password again?

- A) Multifactor authentication (MFA)
- B) Conditional Access
- C) Single sign-on (SSO)
- D) Passwordless authentication

<details><summary>Cevap</summary>

**C.** SSO, tek kimlikle birçok uygulamaya tek giriştir. MFA kimliğin gücünü artırır, girişlerin sayısını azaltmaz.
</details>

#### Soru 8: Tek seçim
Which of the following is an example of **multifactor authentication (MFA)**?

- A) A user enters a password and then the answer to a security question.
- B) A user enters a password and then approves a Microsoft Authenticator notification on their phone.
- C) A user enters two different passwords.
- D) A user uses a single long passphrase.

<details><summary>Cevap</summary>

**B.** MFA **farklı türde** faktör ister: şifre (bildiğin) + telefon (sahip olduğun). A ve C'deki iki faktör de "bildiğin" türündendir; bu yüzden MFA değildir.
</details>

#### Soru 9: Eşleştirme
Match the authentication factors to the correct factor types.

To answer, drag the appropriate factor type from the column on the left to its authentication factor on the right. Each factor type may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Factor types:** Something you know · Something you have · Something you are

1. A fingerprint — ☐
2. A PIN — ☐
3. A FIDO2 security key — ☐
4. Facial recognition — ☐
5. A password — ☐

<details><summary>Cevap</summary>

**1 → Something you are · 2 → Something you know · 3 → Something you have · 4 → Something you are · 5 → Something you know.**
</details>

#### Soru 10: Çoklu seçim (üç doğru cevap)
Which **three** are passwordless authentication options that Microsoft provides? Each correct answer presents a complete solution.

NOTE: Each correct selection is worth one point.

- A) Windows Hello for Business
- B) A one-time code sent by SMS, combined with a password
- C) Microsoft Authenticator (phone sign-in or passkey)
- D) FIDO2 security keys
- E) Security questions

<details><summary>Cevap</summary>

**A, C ve D.** B şifre kullanır (passwordless değildir, klasik MFA'dır); E zayıf bir "bildiğin" faktörüdür.
</details>

#### Soru 11: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Passwordless authentication is more resistant to phishing attacks than passwords. — Yes: ☐ · No: ☐
- b) Windows Hello for Business uses biometrics or a PIN that is bound to the user's device. — Yes: ☐ · No: ☐
- c) Passwordless methods are recommended only for administrators because they make the user experience more difficult. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) No.** Passwordless hem daha güvenli hem daha kolaydır; tüm kullanıcılar için önerilir.
</details>

#### Soru 12: Tek seçim
Your company wants employees of an external consulting firm to sign in **by using their own corporate accounts** to access the company's SharePoint site and an Azure resource group. The consultants will not be given new passwords.

What should you use?

- A) Microsoft Entra External ID B2B collaboration (guest user invitations)
- B) Azure Policy
- C) Microsoft Entra Domain Services
- D) A new user account for each consultant in the company's tenant

<details><summary>Cevap</summary>

**A.** B2B collaboration, iş ortaklarını kendi kimlikleriyle **misafir (guest)** olarak davet eder. Erişimleri senin tenant'ında grup ve rollerle yönetilir; ayrı şifre vermen gerekmez. Azure Policy kaynak kurallarıdır, Domain Services klasik AD protokolleridir.
</details>

#### Soru 13: Tek seçim
Which statement about a **guest user** in Microsoft Entra External ID is true?

- A) A guest user signs in by using their own identity (such as their organization's account or a Microsoft account) and is managed by group and role assignments in the inviting tenant.
- B) A guest user must always be given a new password by the inviting organization.
- C) Guest users cannot be assigned Azure RBAC roles.
- D) A guest user can access only physical datacenters.

<details><summary>Cevap</summary>

**A.** B2B'de dış kullanıcı **kendi kimliğiyle** gelir; davet eden tenant'ta diğer kullanıcılar gibi gruplara ve rollere (ör. Reader) atanabilir ve Conditional Access/MFA ile sınırlanabilir.
</details>

#### Soru 14: Tek seçim
Which statement **best** describes the function of Microsoft Entra Conditional Access?

- A) It restricts the Azure regions in which resources can be created.
- B) It evaluates signals such as user, location, device, and risk to allow access, require MFA, or block access.
- C) It prevents resources from being deleted accidentally.
- D) It backs up user passwords to Azure Storage.

<details><summary>Cevap</summary>

**B.** Conditional Access, sinyal → karar → uygulama mantığıyla çalışan if-then politika motorudur. A Azure Policy, C resource lock, D ise bir senkronizasyon aracıdır.
</details>

#### Soru 15: Tek seçim
Your company wants users who sign in **from the office network** to use only a password, and users who sign in **from outside the office** to also complete MFA.

What should you configure?

- A) Assign the Owner role to each user.
- B) A Conditional Access policy that requires MFA based on a location condition
- C) The Allowed locations policy in Azure Policy
- D) A Reader role assignment on a resource group

<details><summary>Cevap</summary>

**B.** Konuma bağlı, koşullu MFA Conditional Access'tir. Azure Policy'nin *Allowed locations* kuralı kullanıcı konumunu değil, **kaynakların** bölgesini kısıtlar.
</details>

#### Soru 16: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) Conditional Access can use whether a device is compliant with corporate policies as a signal. — Yes: ☐ · No: ☐
- b) Conditional Access can require MFA or block access based on location. — Yes: ☐ · No: ☐
- c) Conditional Access determines whether a user has permission to restart a virtual machine. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) No.** Kaynak üzerindeki işlem izni Azure RBAC'ın işidir; Conditional Access girişe ve uygulamaya erişime karar verir.
</details>

#### Soru 17: Tek seçim
A user must be able to **view** all the resources in a resource group but must not be able to change anything.

Which built-in role should you assign?

- A) Owner
- B) Contributor
- C) Reader
- D) The Global Administrator role in Microsoft Entra ID

<details><summary>Cevap</summary>

**C.** Reader yalnızca okuma (`*/read`) izni verir.
</details>

#### Soru 18: Tek seçim
A development team must be able to create and delete resources in a resource group but must **not be able to assign roles to other users**.

Based on the principle of least privilege, which role should you assign?

- A) Owner
- B) Contributor
- C) Reader
- D) Global Administrator

<details><summary>Cevap</summary>

**B.** Contributor, erişim yönetimi (`Microsoft.Authorization/*/Write`, `*/Delete`) dışında her şeyi yapar. Owner erişim de yönetebilir (fazla yetki). Global Administrator bir Entra (directory) rolüdür.
</details>

#### Soru 19: Evet / Hayır
For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

NOTE: Each correct selection is worth one point.

- a) A role that is assigned at the subscription scope is inherited by all the resource groups and resources in the subscription. — Yes: ☐ · No: ☐
- b) A role assignment consists of a security principal, a role definition, and a scope. — Yes: ☐ · No: ☐
- c) Azure RBAC roles can be assigned only to individual users, not to groups. — Yes: ☐ · No: ☐

<details><summary>Cevap</summary>

**a) Yes · b) Yes · c) No.** Roller kullanıcı, grup, service principal ve managed identity'ye atanabilir. En iyi uygulama gruplara atamaktır.
</details>

#### Soru 20: Tek seçim
Your company has 40 subscriptions. A security audit team must be able to view the resources in **all the subscriptions**, and must automatically get access to any subscriptions that are added later.

What is the most efficient solution?

- A) Assign the Reader role to the audit team separately in each subscription.
- B) Place the subscriptions under a management group, and assign the Reader role to the audit team's group at the management group scope.
- C) Assign the Global Administrator role in the tenant to the audit team.
- D) Assign the Reader role on each resource group.

<details><summary>Cevap</summary>

**B.** Management group kapsamındaki atama, altındaki tüm subscription'lara (yenileri dahil) miras kalır. C hem yanlış türde (Entra rolü) hem en az yetki ilkesine aykırıdır.
</details>

#### Soru 21: Tek seçim
A user has the **Reader** role at the subscription scope and the **Contributor** role on a resource group named `rg-web` in the same subscription.

What can the user do in `rg-web`?

- A) Only view resources, because the more restrictive role applies
- B) Create, modify, and delete resources, because the permissions are additive
- C) Nothing, because conflicting roles cancel each other out
- D) Assign roles

<details><summary>Cevap</summary>

**B.** Azure RBAC **additive**'dir: etkin izin, atamaların toplamıdır. `rg-web`'de Contributor geçerlidir. Contributor rol atayamaz (D yanlış).
</details>

#### Soru 22: Tek seçim
Which requirement is met by using Azure Policy, **not** Azure RBAC?

- A) Developers can create resources only in `rg-dev`.
- B) Auditors can only view resources.
- C) Nobody, including Owners, can create resources in any region other than West Europe.
- D) A team can manage only role assignments.

<details><summary>Cevap</summary>

**C.** RBAC **kullanıcının** ne yapabileceğini, Policy **kaynağın** nasıl olabileceğini (bölge, SKU, tag) belirler. Policy'nin Deny etkisi Owner'ı da durdurur (→ C1.12). A, B ve D rol atamalarıyla çözülür.
</details>

#### Soru 23: Cümle tamamlama
Select the answer that correctly completes the sentence.

> When compared to a password combined with MFA, passwordless authentication by using a FIDO2 security key or Windows Hello for Business **[answer choice]**.

- A) is more secure and more convenient for users
- B) is less secure because no password is used
- C) requires users to remember more passwords
- D) can be used only by administrators

<details><summary>Cevap</summary>

**A.** Güvenlik düzeyi en düşükten en yükseğe: **Yalnızca parola → Parola + MFA → Passwordless.** Parola tek başına tahmin edilir, tekrar kullanılır ve phishing ile çalınır; MFA ikinci bir faktör ekler; passwordless parolayı tamamen kaldırır ve phishing'e dayanıklı, zaten çok faktörlü yöntemler kullanır.
</details>

#### Soru 24: Tek seçim
Your company wants to require additional verification when a user's sign-in is considered **risky** (for example, suspected leaked credentials or a sign-in from an unusual location), and to **block** access when the risk is very high.

Which feature should you use?

- A) Azure Policy
- B) A Microsoft Entra Conditional Access policy that uses the risk signal
- C) A resource lock
- D) The Reader role in Azure RBAC

<details><summary>Cevap</summary>

**B.** Conditional Access; kullanıcı/grup, konum, cihaz, uygulama ve **risk** sinyallerine göre erişime izin verir, **MFA ister** veya **engeller**. Policy kaynak kurallarıdır, lock silme korumasıdır, RBAC kaynak işlemlerini yetkilendirir.
</details>

#### Soru 25: Eşleştirme
Match the parts of a role assignment to the correct examples.

To answer, drag the appropriate part from the column on the left to its example on the right. Each part may be used once, more than once, or not at all.

NOTE: Each correct match is worth one point.

**Parts:** Security principal · Role definition · Scope

1. The `rg-web-prod` resource group — ☐
2. A Microsoft Entra ID group named Auditors — ☐
3. The list of permissions in the Reader role (read-only) — ☐

<details><summary>Cevap</summary>

**1 → Scope** (NEREDE) · **2 → Security principal** (KİM — kullanıcı, grup, service principal veya managed identity) · **3 → Role definition** (NE — izinlerin listesi). Üçü birlikte bir **role assignment** oluşturur.
</details>

---

**Puanlama:** 23-25 → hazırsın · 18-22 → README 3.4–3.10'daki karşılaştırma tablolarını tekrar et · < 18 → konuyu baştan çalış ve 3.11 laboratuvarını yap.

---

➡️ **Sonraki konu:** [2.7 Güvenlik: Zero Trust, Defense in Depth, Defender for Cloud](../2.7-security-zero-trust-defender/README.md) · [AZ-900 İçindekiler](../README.md)
