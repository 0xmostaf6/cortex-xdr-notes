# Advanced Email Security

## Cortex Advanced Email Security

## شرح Cortex Advanced Email Security
الـ **Advanced Email Security (AES)** هو Module داخل Cortex XSIAM هدفه حماية المؤسسة من هجمات الإيميل، خصوصاً Phishing وBEC وEmail-based attacks باستخدام AI وLLMs وربط بيانات الإيميل مع باقي مصادر الـ Security.

خلينا نشرح الـ Architecture والـ Detection Engines والـ Data Flow بطريقة عملية من منظور SOC Analyst.

## 1. المشكلة التي يحلها Advanced Email Security
الهجمات عن طريق الإيميل أصبحت أكثر تطوراً بسبب استخدام Generative AI.

زمان الـ Phishing Email كان ممكن تكتشفه بسبب:

- أخطاء إملائية كثيرة.
- صياغة غير طبيعية.
- روابط معروفة إنها Malicious.
- ال Sender مش موثوق.

لكن حالياً المهاجم يقدر يستخدم LLMs لكتابة إيميلات احترافية ومخصصة لكل موظف، وبالتالي اكتشافها بالـ Static Signatures فقط أصبح أصعب.

**الحل:** AES يحلل مش بس الرابط أو الـ Attachment، لكن كمان معنى الرسالة وهدفها وطريقة كتابتها.

## 2. أهم 3 قدرات في Advanced Email Security
**1. AI-Powered Defense**

![](assets/advanced-email-security-ext-001.jpg)

استخدام Generative AI وLLMs لفهم Email Intent وتحليل Tone وLinguistic Anomalies.

![image](assets/advanced-email-security-001.jpg)

**2. Cross-Domain Data**

![](assets/advanced-email-security-ext-002.jpg)

ربط بيانات Email مع Endpoint وCloud وNetwork وIdentity للحصول على صورة كاملة للهجوم.

**3. Automation**

![](assets/advanced-email-security-ext-003.jpg)

استخدام Policies وAutomation Rules وPlaybooks لتنفيذ Response Actions بسرعة.

## 3. Architecture & Data Flow
أهم نقطة في الدرس هي فهم رحلة الإيميل من Microsoft 365 لحد ما يتحول إلى Issue أو Case ويتنفذ عليه Response.

![image](assets/advanced-email-security-002.jpg)

![image](assets/advanced-email-security-003.jpg)

**معلومة مهمة:** التكامل مع Microsoft 365 بيتم عن طريق Microsoft Graph API، ومش محتاج تغيير Mail Transfer Agent أو الاعتماد على Journaling.

## 4. Data Collection Process
الـ SaaS Collector بيجمع معلومات مختلفة عن كل Email من Microsoft 365.

![image](assets/advanced-email-security-004.jpg)

| **نوع البيانات** | **أمثلة** |
| --- | --- |
| Email Metadata | Headers, Subject, Sender, Recipient |
| Email Content | Body ومحتوى الرسالة |
| URLs | الروابط الموجودة داخل الإيميل |
| Attachments | الملفات المرفقة |
| User Context | Group Membership وPrivilege Levels |
| Authentication Verdicts | نتائج التحقق من المصادقة |

كمان الـ Collector بيدعم **Continuous Collection** وIncremental Deltas، يعني يجمع التغييرات الجديدة بدل الاعتماد على إعادة جمع كل البيانات في كل مرة.

## 5. Detection Engines 
عندنا 3 Engines، وكل واحد بيحلل جانب مختلف من الإيميل.

![image](assets/advanced-email-security-005.jpg)

**1. Artifact-Based Engine**

بيحلل الـ Artifacts الموجودة داخل الإيميل.

- Attachment hashes.
- URL reputation.
- Known malicious indicators.
  ![](assets/advanced-email-security-ext-004.jpg)

**السؤال اللي بيجاوب عليه:** هل الرابط أو الملف معروف إنه Malicious؟

**2. Metadata Analytics Engine**

بيحلل بيانات الإيميل وعلاقة المرسل بالمستلم.

- Sender-recipient history.
- Identity context.
- Impersonation and spoofing.
- Newly seen senders.
- Anomalous communication patterns.

![](assets/advanced-email-security-ext-005.jpg)

**السؤال اللي بيجاوب عليه:** هل طريقة التواصل والمرسل طبيعيين بالنسبة للمستخدم؟

**3. LLM Engine**

بيحلل اللغة والمعنى والهدف من الرسالة.

- Tone.
- Intent.
- Linguistic anomalies.
- Sophisticated phishing attempts.

![](assets/advanced-email-security-ext-006.jpg)

**السؤال اللي بيجاوب عليه:** هل محتوى الرسالة وطريقة صياغتها بيحاولوا يخدعوا المستخدم؟

هنا الـ Engines ممكن تحلل الرسالة كالتالي:

| **Engine** | **ماذا يكتشف؟** |
| --- | --- |
| Artifact-Based | يفحص الـ Attachment والـ URLs والـ Hashes |
| Metadata Analytics | يكتشف إن عنوان المرسل مشابه لعنوان CEO لكنه مختلف، أو إن المرسل جديد |
| LLM | يحلل الاستعجال والسرية والـ Intent لمحاولة دفع الموظف لاتخاذ إجراء |

**ملحوظة:** المثال توضيحي؛ كل Engine بيقدم نوع مختلف من الـ Detection Signals، والنتيجة النهائية تعتمد على التحليل المتكامل.

## 6. Issue Correlation
بعد ما الـ Engines تحلل الإيميلات وتنتج Detection Data، بييجي دور **Issue Correlation Layer**.

وظيفته يربط الـ Related Issues ببعض ويجمعها في Case واحدة.

عندنا 3 طرق للـ Correlation:

**Sender-Based Correlation**

ربط Issues جاية من نفس Sender ولها أنماط إرسال متشابهة لعدة Recipients.

**Artifact-Based Correlation**

ربط Issues بتشارك نفس:

- Attachment Hash
- URL
- Domain

**User-Based Correlation**

ربط Issues تخص نفس Recipient أو Identity خلال فترة زمنية قصيرة.

### مثال SOC عملي
مهاجم أرسل رسائل تصيد إلى 20 موظفاً، وكل الرسائل تحتوي على نفس الرابط الخبيث.

بدلاً من التعامل مع كل رسالة كحادثة منفصلة، الـ Correlation Layer يقدر يربط الـ Issues عن طريق الـ Shared URL ويجمعها في Case واحدة.

وده بيساعد الـ SOC Analyst يشوف الهجوم كـ Campaign بدل ما يحقق في كل Email بمعزل عن الباقي.

## 7. Response Engine
بعد إنشاء الـ Issues والـ Cases، بنوصل لمرحلة الاستجابة.

فيه مسارين:

**Automated Response**

- Policies
- Automation Rules
- Playbooks
- Quick Actions

**Manual Response**

- Analyst Investigation
- Issue War Room
- Quick Actions
- Analyst decision

الفرق ببساطة:

- Automated: النظام ينفذ الإجراءات بناءً على Rules وPolicies مُعدة مسبقاً.
- Manual: الـ Analyst يراجع الـ Case ويقرر الإجراء المناسب.

## Configuration & Management

## 1. Onboarding & Deployment
قبل ما تستخدم Advanced Email Security لازم تتأكد من 3 حاجات:

1. وجود License مناسبة.
2. تفعيل Advanced Email Security على الـ Cortex Unified Platform.
3. إضافة Microsoft 365 Collector وربطه بالـ Tenant.

### License Requirements
الـ Advanced Email Security مدعوم على الـ Unified Cortex Platform، وبيحتاج Variant مدعوم من:

- Cortex Cloud
- Cortex XDR
- Cortex XSIAM

**مهم:** الصورة الخاصة بالـ License Requirements مش موجودة بتفاصيل الجدول في النص المرسل، لذلك مش هحدد أسماء الـ Editions أو الـ License tiers من غير مصدر يؤكدها.

![image](assets/advanced-email-security-006.jpg)

## 2. Microsoft 365 Onboarding
دي أهم خطوة في الـ Deployment.

الـ AES محتاج Microsoft 365 Collector عشان يجمع Email Data من الـ Microsoft 365 environment.

![image](assets/advanced-email-security-007.jpg)

![image](assets/advanced-email-security-008.jpg)

### خطوات الـ Onboarding
1. افتح Setup Wizard.
2. اختار إضافة Microsoft 365 Collector كـ Data Source.
3. النظام هيوجهك إلى Microsoft 365 Instance.
4. أكمل الـ Authentication وامنح الـ Required Permissions.
5. ارجع إلى Cortex وتأكد من إعداد الـ Collector.

**معلومة امتحان مهمة**

لو الـ Email Security License مفعلة لكن مفيش Collector متكون، الـ Wizard هيعرض:

**No collector configured**

يعني تفعيل الـ License وحده مش كفاية؛ لازم تعمل Microsoft 365 Collector Configuration.

## 3. Collector Instances and Scope
Cortex بيسمحلك تعمل أكثر من Microsoft 365 Collector Instance.

كل Instance ممكن يكون ليها Scope مختلف.

مثلاً مؤسسة عندها أقسام متعددة:

**Organization – Microsoft 365**

![image](assets/advanced-email-security-009.jpg)

عندك اختيارين:

- Collector واحد يغطي المؤسسة كلها.
- تقسيم الـ Environment إلى Groups، وكل Collector مسؤول عن Scope معين.

والـ Email Security Configuration Page بتعرض الـ Domains اللي تم إعدادها عن طريق Microsoft 365 Collector وAzure Portal.

![image](assets/advanced-email-security-010.jpg)

## 4. Verifying Data Flow باستخدام XQL
بعد الـ Onboarding، لازم تتأكد إن البيانات بتوصل فعلاً إلى Cortex.

الدرس حدد 3 Datasets:

| Dataset | وظيفته |
| --- | --- |
| `email_data` | Email Security processed data |
| `msft_o365_emails_raw` | Raw Microsoft 365 email data |
| `msft_o365_users_raw` | Raw Microsoft 365 user data |

### XQL Queries
افتح XQL Query Builder ونفذ:

**1. Email Security Data**

```txt
dataset = email_data
```

**2. Raw Emails**

```txt
dataset = msft_o365_emails_raw
```

**3. Raw Users**

```txt
dataset = msft_o365_users_raw
```

**إزاي تستفيد منها كـ SOC Analyst؟**

- لو `msft_o365_emails_raw` فيه Records، يبقى عندك دليل على وصول Raw Email Data.
- لو `msft_o365_users_raw` فيه Records، يبقى User Data وصلت.
- لو `email_data` فيه Records، تقدر تتحقق من وصول بيانات Email Security المعالجة.

**ملاحظة:** وجود Records لا يثبت وحده إن كل الـ Collection مكتمل أو إن Detection شغال؛ لازم تراجع حداثة البيانات والـ Collector Health والـ Rules.

## 5. Email Security Configuration Page
المسار:

`Modules > Email Security > Email Security Configuration`

الصفحة دي فيها 4 Sections أساسية:

**1. Protected Domains**

الدومينات اللي تم إعدادها عن طريق Microsoft 365 Collector وAzure Portal.

**2. Block List**

Indicators معروفة إنها Malicious، زي URLs وHashes وSender Addresses.

**3. Allow List**

Trusted Indicators لتجنب تصنيف رسائل شرعية على إنها Malicious.

**4. Phishing Email Address**

Mailbox مخصص لاستقبال نسخ من الرسائل اللي المستخدمين بيعملوا لها Report as Phishing.

## 6. Protected Domains
الـ Protected Domains هي الدومينات اللي الـ Advanced Email Security بيطبق عليها طبقة الحماية.

مثال:

![image](assets/advanced-email-security-011.jpg)

`company.com`

لو الدومين موجود في الـ Protected Domains، تقدر تراجع إعدادات الحماية الخاصة به من الصفحة.

**خلي بالك:** Protected Domains مش معناها Block List؛ دي قائمة الدومينات التابعة للمؤسسة اللي داخلة ضمن نطاق الحماية.

## 7. Block List vs Allow List
دي نقطة مهمة جداً في الامتحان وفي شغل الـ SOC.

![image](assets/advanced-email-security-012.jpg)

| Feature | Allow List | Block List |
| --- | --- | --- |
| الهدف | السماح بمؤشرات موثوقة | حظر مؤشرات ضارة |
| URLs | Trusted URL | Malicious URL |
| Hashes | Trusted Hash | Malicious Hash |
| Sender | Trusted Sender | Malicious Sender |
| طبيعة القاعدة | Exclusion Rule | Blocking Rule |

### مثال عملي
وصل Alert عن إيميل من:

`attacker@fake-company.com`

وفيه رابط:

`http://malicious-example.com`

بعد التحقيق، قررت تضيف الـ Sender والـ URL إلى Block List.

أما لو عندك Sender شرعي بيتم اكتشافه بالخطأ كـ Phishing، ممكن تضيف Indicator مناسب للـ Allow List بعد التأكد من سلامته.

**SOC Warning**

ما تضيفش Sender أو Domain للـ Allow List لمجرد إنه ظهر في Alert False Positive. لازم تتحقق من هوية المرسل والـ Domain والـ Business Context؛ لأن الـ Allow List ممكن تعمل Exclusion لرسائل ضارة.

## 8. Phishing Email Address
دي ميزة مهمة في User-Reported Phishing.

الفكرة إن الشركة تخصص Mailbox يستقبل الرسائل اللي الموظفين بيعملوا لها Report as Phishing.

**Employee**

Reports suspicious email

**Phishing Reporting Mailbox**

Receives a copy of reported email

**Advanced Email Security**

Generates User Reported Phishing Alert

مهم تعرف 3 نقاط:

1. الـ Phishing Email Address مش لازم يكون ضمن Protected Domains.
2. المستخدم بيبعت نسخة من الرسالة إلى العنوان المخصص عند الإبلاغ عنها.
3. ممكن يتولد Alert حتى لو الرسالة Spam عادية وليست Phishing حقيقية.

## 9. Quick Actions
الـ Quick Actions هي إجراءات Remediation ممكن تكون Automated أو Manual.

أمثلة:

- Block Sender.
- Delete Email.

لكن علشان تستخدم الإجراءات دي، لازم تعمل Onboarding للـ Content Packs والـ Integrations المطلوبة.

### Response Onboarding Flow
**Advanced Email Security Enabled**

**Microsoft 365 Data Ingested**

**Content Packs + Integrations**

**Quick Actions Available**

Block Sender / Delete Email

**نقطة مهمة:** تفعيل الـ AES وجمع البيانات مش معناه إن كل Response Actions أصبحت جاهزة. لازم تجهز الـ Content Packs والـ Integrations المناسبة لكل Action.

## 10. Detection Rules
الـ Email Security Detection Rules Page بتعرض Analytics Rules الخاصة بالـ Email Security.

الـ Rules ممكن تكون في 3 حالات:

| Status | المعنى |
| --- | --- |
| Enabled | القاعدة مفعلة |
| Disabled | القاعدة غير مفعلة |
| Pending Activation | في انتظار التفعيل |

حسب الدرس:

![image](assets/advanced-email-security-013.jpg)

- الـ Rules بتتم إضافتها عن طريق Server-Side Content.
- بيتم ضبطها ديناميكياً بواسطة Engineering.
- تقدر تراجع القواعد وحالاتها من Detection Rules Page.
- يوجد Public Reference Document لمعلومات الـ Analytics Alerts المرتبطة بها.

**معلومة مهمة:** دي مش Rules بتنشئها وتعدل منطقها بنفسك بالطريقة المعتادة في Custom Analytics Rules؛ الدرس بيؤكد إن محتواها Server-Side وبيتم ضبطه بواسطة Engineering.

## Issue Generation

## 1. Multi-Layered Threat Detection
الـ AES مش بيعتمد على Detection Rule واحدة، لكنه بيستخدم أكثر من Detection Engine علشان يكتشف أنواع مختلفة من الهجمات.

عندنا 3 محركات أساسية:

| Detection Engine | وظيفته | مثال |
| --- | --- | --- |
| Artifact-Based | تحليل الـ URLs والـ Attachments والـ Hashes | Attachment معروف إنه Malware |
| Metadata Analytics | تحليل بيانات المرسل والمستقبل وسلوك التواصل | Sender جديد بيبعت رسائل غير معتادة |
| LLM Engine | فهم محتوى الرسالة والـ Intent واللغة المستخدمة | رسالة بتنتحل شخصية المدير وبتطلب تحويل أموال |

**مثال عملي:**

موظف استقبل Email بيقول:

Your Microsoft 365 account will be suspended. Click here to verify your password.

الـ AES ممكن يحلله بأكثر من طريقة:

- Artifact Engine: يفحص الـ URL ويكتشف إنه Malicious.
- Metadata Engine: يلاحظ إن المرسل غير معتاد على التواصل مع الموظف.
- LLM Engine: يفهم إن الرسالة بتستخدم أسلوب استعجال وتهديد للحصول على بيانات الدخول.

النتيجة: زيادة فرص اكتشاف الـ Phishing حتى لو الهجوم مش معروف مسبقاً.

## 2. Threat Detection Categories
الـ AES عنده 3 Detection Engines الأساسية، بالإضافة إلى 4 أنواع Issues إضافية .

![image](assets/advanced-email-security-014.jpg)

**خد بالك من الفرق:**

- Detection Engines = المحركات اللي بتحلل وتكتشف.
- Issue Categories = أنواع الـ Issues اللي ممكن تنتج عن الاكتشاف.

مثلاً WildFire مش هو نفس Artifact-Based Engine؛ الـ Artifact-Based Engine مفهوم أوسع، بينما WildFire Analysis Issue نوع محدد من الـ Issues المرتبطة بنتيجة WildFire.

## 3. يعني إيه Issue؟
الـ **Issue** هي سجل موحّد بيحتوي على معلومات التهديد المكتشف، مش مجرد Alert خام.

بدل ما المحلل يشوف إن فيه Email مشبوه وخلاص، Cortex بيضيف معلومات تساعده يفهم:

- مين المرسل؟
- مين استقبل الرسالة؟
- إيه الـ Subject؟
- إيه الـ URLs والـ Attachments؟
- إيه طبيعة التهديد؟
- إيه الهدف المحتمل للمهاجم؟
- إيه الإجراءات المقترحة للتعامل مع التهديد؟

## مكونات الـ Issue
| Component | معناه |
| --- | --- |
| Issue Name | اسم الـ Detection |
| Description | وصف مفهوم للتهديد |
| Message ID | معرف الرسالة |
| Sender / Recipient | المرسل والمستقبل |
| Subject | عنوان الإيميل |
| URLs | الروابط الموجودة في الرسالة |
| Attachments | الملفات المرفقة |
| Attacker Goals | الهدف المحتمل للهجوم |
| Investigative Actions | إجراءات تساعد المحلل في التحقيق |
| Work Plan | خطة العمل والـ Playbooks لمعالجة الـ Issue |

### Attacker Goals vs Investigative Actions
دي نقطة مهمة:

- **Attacker Goals:** المهاجم بيحاول يعمل إيه؟ زي سرقة Credentials أو تنفيذ Malware أو الاحتيال المالي.
- **Investigative Actions:** المحلل محتاج يعمل إيه علشان يفهم التهديد ويتعامل معاه؟

مثال:

Attacker Goal

**Credential Theft**

المهاجم عايز يسرق Username وPassword.

Investigative Actions

- Analyze the suspicious URL.
- Verify sender identity.
- Check other recipients.
- Review related endpoint activity.

Work Plan

تنفيذ خطوات الاستجابة، مثلاً حذف الرسالة من Mailboxes أو Block للمرسل حسب نتيجة التحقيق والصلاحيات المتاحة.

## 4. Issue Processing and Correlation
دي من أهم أجزاء الدرس.

بعد ما الـ Detection Engines تكتشف التهديد، بيحصل الآتي:

1. **Normalization:** تحويل النتائج المختلفة إلى Standardized Issue Format.
2. **Enrichment:** إضافة Context وMetadata للـ Issue.
3. **Correlation:** ربط الـ Issues اللي بينها علاقة.
4. **Case Creation:** تجميع الـ Issues المرتبطة في Case واحدة.
5. **SmartScore:** إعطاء تقييم يساعد في تحديد أولوية التحقيق.

## شكل الـ Workflow
![image](assets/advanced-email-security-015.jpg)

## Correlation Logic
الـ AES بيستخدم 3 أنواع أساسية من الـ Correlation:

| Type | بيعمل Correlation بناءً على | مثال |
| --- | --- | --- |
| Sender-Based | نفس المرسل | نفس المهاجم بعت Emails لعدة موظفين |
| Artifact-Based | نفس URL أو Hash أو Domain | 5 Emails تحتوي على نفس Malicious URL |
| User-Based | نفس المستخدم أو الـ Identity | عدة Issues مرتبطة بنفس الموظف خلال فترة قصيرة |

**مثال SOC عملي:**

تخيل إن عندك 3 Issues:

- Issue 1: موظف استقبل Email من `attacker@fake-domain.com`.
- Issue 2: موظف آخر استقبل Email من نفس المرسل.
- Issue 3: موظف ثالث استقبل Email يحتوي على نفس الـ Malicious URL.

بدل ما المحلل يتعامل مع 3 تحقيقات منفصلة بالضرورة، الـ Correlation Layer ممكن تربطهم في **Case واحدة** لأنها مرتبطة بنفس Sender والـ Artifact.

![image](assets/advanced-email-security-016.jpg)

مهم: الـ Correlation مش معناها إن كل Issues هتتحول تلقائياً إلى Case واحدة؛ لازم يكون فيه ارتباط وفق منطق الـ Correlation.

## 5. Issue Investigation and Response
من صفحة:

**Email Security Issues**

تقدر تشوف الـ Issues الخاصة بالـ Email، والصفحة بتستخدم Email Detector Tag لتسهيل الفلترة.

لما تختار Issue وتفتحها، هتلاقي Card View فيها معلومات التحقيق.

أهم جزئين:

### A. War Room
ده عبارة عن **Chronological Journal** بيسجل أحداث التحقيق بترتيب زمني.

مثلاً:

| Time | Activity |
| --- | --- |
| 10:00 | Email detected |
| 10:02 | URL analysis completed |
| 10:05 | Issue generated |
| 10:10 | Analyst started investigation |
| 10:15 | Email removal initiated |

### B. Causality Chain
دي Interactive Visualization بتوضح الأحداث المرتبطة بالـ Issue، وتساعدك تفهم العلاقة بين الأحداث اللي أدت لاكتشاف التهديد.

الفرق بينهم:

- **War Room:** سجل زمني لأنشطة التحقيق.
- **Causality Chain:** Visualization للعلاقات وتسلسل الأحداث المرتبطة بالـ Issue.

## Response Actions
بعد تحديد التهديد، ممكن تستخدم Automated أو Manual Response.

| Action | الاستخدام |
| --- | --- |
| Message Removal | حذف الرسالة من Mailbox |
| Sender Blocking | حظر المرسل |
| Allow Listing | اعتبار Indicator موثوقاً واستثناؤه وفق الإعداد |
| Tagging False Positive | تصنيف الاكتشاف كـ False Positive |

ملحوظة SOC: ما تعملش Allow Listing لمجرد إن المستخدم قال إن الرسالة سليمة. لازم تتحقق من الـ Sender والـ URL والـ Content الأول.

## 6. External Analytics Issue Reference
ده مرجع مهم للمحلل علشان يفهم الـ Analytics-Based Detections.

بيحتوي على:

- Issue Name.
- Trigger Conditions.
- Associated MITRE ATT&CK TTPs.
- Recommended Response Actions.
