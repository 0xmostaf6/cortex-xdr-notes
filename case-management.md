# Case Management

## Working with Issues

## Issue Objects, Attributes, and Actions
شغل الـ **SOC Analyst** إزاي تتعامل مع الـ Issues داخل Cortex XDR، وتفهم تفاصيل الـ Alert، وتحدد هل هو هجوم حقيقي ولا False Positive، وإيه الإجراءات اللي ممكن تعملها للتحقيق والاستجابة.

خلينا نشرحه خطوة بخطوة مع أمثلة عملية.

## 1. الفرق بين Issue و Case و Log
دي أهم 3 Objects أساسية في Cortex، وموجودة مع كل أنواع الـ Licenses.

**ال Issue :**

إشعار بوجود نشاط مشبوه أو حدث أمني يحتاج إلى مراجعة.

Example: PowerShell executed a suspicious command.

**Case**

Container بيجمع Issues مرتبطة ببعض، بالإضافة إلى بيانات التحقيق والهجوم.

Example: Case يحتوي على عدة Issues مرتبطة بنفس الـ Attack.

**الLog**

بيانات مسجلة على شكل Name-Value Pairs.

Example: EventName=ProcessStart, User=Mostafa, Process=powershell.exe.

**مثال SOC عملي:**

مستخدم شغّل PowerShell لتنفيذ أمر مشبوه:

1. الـ Endpoint يسجل Logs عن العملية.
2. Cortex يكتشف النشاط ويولد Issue.
3. لو فيه Issues مرتبطة بنفس الهجوم، ممكن تتجمع في Case.
4. الـ Analyst يبدأ التحقيق من الـ Case والـ Issues المرتبطة بها.

احفظ الفرق:

| Object | وظيفته |
| --- | --- |
| Issue | Suspicious activity notification |
| Case | Container for related issues |
| Log | Raw or structured event data |

## 2. Objects المتاحة مع XDR Pro Endpoints
فيه 3 مفاهيم إضافية مهمة:

### A. Stitched Issues
XDR Pro

الـ Stitched Issue هو Issue قام Cortex بتحسينها وربطها تلقائياً بالـ Logs والبيانات المرتبطة بها، عشان يديك رؤية أوضح للهجوم.

يعني بدل ما تشوف Alert منفصل، تقدر تشوف الأحداث والعمليات المرتبطة به.

**مثال:**

**winword.exe**

User opens a malicious document

**powershell.exe**

Suspicious command execution

**malicious.exe**

Payload execution

**Stitched Issue**

Correlated attack activity with better visibility

الفكرة: Cortex بيربط الأحداث ببعض عشان تقدر تفهم تسلسل الهجوم، مش مجرد Alert واحد.

### B. Causality Group Owner (CGO)
هو الـ Process اللي تم تحديده باعتباره الـ Root Cause أو Initiator لمجموعة الأحداث المرتبطة بالهجوم.

مثلاً:

- `winword.exe` فتح ملف Word.
- الملف شغّل `powershell.exe`.
- PowerShell شغّل `malicious.exe`.

في السيناريو ده، ممكن يكون `winword.exe` هو الـ CGO لأنه العملية اللي بدأت سلسلة الأحداث.

**مهم:** الـ CGO مش بالضرورة يكون الـ Malicious Process نفسه؛ هو العملية التي بدأت سلسلة النشاط المرتبطة بالهجوم.

### C. Causality View
دي صفحة داخل Cortex Management Console بتعرض العلاقات بين العمليات والأحداث المرتبطة بالـ Issue.

بتساعدك تعرف:

- مين بدأ الهجوم؟
- إيه الـ Parent Process؟
- إيه الـ Child Processes؟
- إيه العمليات والملفات المرتبطة؟
- إزاي الهجوم اتطور؟

![image](assets/case-management-001.jpg)

## 3. Working with Issues
تقدر تفتح صفحة الـ Issues من المسار:

`Cases and Issues > Issues`

أو من الرابط الداخلي:

`/issues`

![image](assets/case-management-002.jpg)

الـ Issues Table بتعرض الـ Issues اللي استقبلها النظام خلال آخر **30 يوم افتراضياً**.

لما تضغط على Issue، بيفتح لك Summary Pane فيها ملخص عن الـ Issue وتفاصيلها.

من أهم استخدامات الجدول إنك تقدر تعمل:

- مراجعة الـ Alerts.
- البحث عن Issue معينة.
- ترتيب وتصفية النتائج.
- فتح تفاصيل الـ Issue.
- اختيار Actions مناسبة للتحقيق والاستجابة.

## 4. Key Issue Attributes
الـ Issue Attributes هي المعلومات اللي بتوصف الـ Issue وتساعدك تفهم طبيعتها ومصدرها.

أمثلة على البيانات اللي ممكن تراجعها:

| Attribute | معناها |
| --- | --- |
| Issue ID | المعرف الخاص بالـ Issue داخل النظام |
| External ID | المعرف القادم من مصدر الـ Issue |
| Severity | مستوى خطورة الـ Issue |
| Status | الحالة الحالية |
| Source | مصدر الـ Issue |
| Host | الجهاز المرتبط بالنشاط |
| User | المستخدم المرتبط بالنشاط |
| Category | تصنيف الـ Issue |

قد تختلف الحقول المتاحة حسب نوع الـ Issue ومصدرها.

### External ID Attribute
دي نقطة مهمة في الدرس.

الـ **External ID** هو ID بيتم إنشاؤه بواسطة مصدر الـ Issue، مش بواسطة Cortex نفسه.

مثلاً لو مصدر الـ Issue هو Cortex XDR Agent، الـ External ID بيكون معروف باسم:

**Prevention ID**

إيه أهميته؟

الـ Cortex XDR Agent ممكن ينشئ Folder داخل Prevention directory على الـ Endpoint، ويكون اسم الـ Subfolder مطابق للـ External ID الموجود في Issues Table.

![image](assets/case-management-003.jpg)

يعني تقدر تستخدم الـ Prevention ID لربط الـ Issue بالبيانات المحلية الموجودة على الجهاز.

**معلومة مهمة:** عمود External ID مخفي افتراضياً، وتقدر تظهره من خلال Layout Manager.

## 5. Issue Attributes in JSON
![image](assets/case-management-004.jpg)

لو عايز تشوف تفاصيل الـ Issue بشكل أعمق، Cortex بيوفر لك Debug Issue.

الخطوات:

1. افتح `Cases and Issues > Issues`.
2. اختار الـ Issue المطلوبة.
3. اضغط باستمرار على `Alt`.
4. اعمل Right-click على الـ Issue.
5. اختار `Debug issue`.

هيظهر Dialog يحتوي على Attributes بصيغة JSON.

**ليه JSON مهم للـ SOC Analyst؟**

لأنك ممكن تحتاج تشوف Attributes مش ظاهرة في الـ Summary Pane، وتراجع القيم الأصلية للـ Issue.

مثال توضيحي لشكل JSON:

```txt
{
  "issue_id": "12345",
  "external_id": "67890",
  "severity": "High",
  "host": "WIN-CLIENT01",
  "user": "mostafa",
  "process": "powershell.exe",
  "status": "New"
}
```

ده مثال تعليمي، مش بيانات حقيقية من Cortex.

## 6. Actions on Issues
ودي أهم جزئية عملية في الدرس.

لما تعمل Right-click على Issue، هتلاقي Shortcut Menu فيها مجموعة Actions.

الـ Actions المتاحة بتختلف حسب:

- Issue Source.
- Issue Category.
- هل الـ Issue Stitched ولا لأ؟
- هل فيه Endpoint Data مرتبطة بالـ Issue؟

خلينا نفهم كل Action.

### A. Investigate Causality Chain
![image](assets/case-management-005.jpg)

بتسمح لك تفتح الـ Issue في:

1. **Causality View:** لمراجعة العلاقات بين العمليات ومعرفة أصل الهجوم.
2. **Timeline View:** لمراجعة الأحداث بترتيبها الزمني.

وتقدر تفتح العرض في نفس Browser Tab أو Tab جديدة.

**مثال SOC:**

اكتشفت Issue بسبب `powershell.exe`.

تفتح Causality View عشان تعرف مين شغّل PowerShell، وبعدها Timeline View عشان تعرف إمتى حصل كل Event.

### B. Manage Issue
تحت Manage Issue هتلاقي إجراءات مهمة:

**1. Create Exclusion Rule**

بتنشئ Exclusion Rule تخلي الـ Rule اللي تسببت في إصدار الـ Issue تدخل في Silent Mode، وبالتالي ما تستمرش في إصدار Issues بسبب النشاط المطابق.

مثال:

عندك Internal Security Tool بيعمل Behavior مشابه لنشاط مشبوه، والنظام بيصدر Alerts متكررة بسببه.

بعد التحقق والتأكد من إنه نشاط موثوق، ممكن تعمل Exclusion Rule مناسبة.

Important

لا تستخدم Exclusion Rule لمجرد إن الـ Alerts كثيرة؛ لازم تتأكد إن النشاط آمن، لأن الاستثناء ممكن يخفي اكتشافات حقيقية مستقبلاً.

**2. Exclude Issue**

بتستبعد الـ Issue من الـ Investigation.

خلي بالك من الفرق:

| Action | النتيجة |
| --- | --- |
| Create Exclusion Rule | يمنع الـ Rule المطابقة من إصدار Issues |
| Exclude Issue | يستبعد الـ Issue المحددة من التحقيق |

Exclude Issue مش معناها إنك عملت Block للـ Malware أو أوقفت الـ Process.

### C. Retrieve Additional Data
دي من أهم Actions في عملية الـ Investigation.

بتوفر اختيارين:

**1. Retrieve issue data**

بتطلب بيانات إضافية عن النشاط من الـ Endpoint، زي Process Memory Dump لو كانت متاحة ومدعومة.

**تستخدمها إمتى؟**

لما تحتاج تفحص تفاصيل أعمق عن الـ Process أو النشاط المشبوه.

**2. Retrieve related files**

بتبدأ عملية استرجاع الملفات المرتبطة بالهجوم، وخصوصاً Executable Files.

**تستخدمها إمتى؟**

لما تحتاج تحصل على الملف المشبوه عشان تعمل Malware Analysis أو Static Analysis أو Dynamic Analysis.

![image](assets/case-management-006.jpg)

مثال عملي:

لو اكتشفت `malicious.exe` على جهاز موظف:

- Retrieve related files: للحصول على الملف وتحليله.
- Retrieve issue data: للحصول على بيانات إضافية عن النشاط، مثل Memory Dump إذا كان متاحاً.

### D. Pivots to Views
دي بتساعدك تنتقل من الـ Issue إلى صفحات تانية فيها معلومات أوسع.

في الدرس عندنا اختيارين:

**1. Investigate**

بتفتح تفاصيل التحقيق الخاصة بالـ Issue، وتقدر تراجع البيانات المرتبطة بها وتدير عملية التحقيق.

**2. Open Host Risk View**

بتفتح صفحة Host Risk View عشان تشوف معلومات إضافية عن مستوى المخاطر الخاص بالـ Endpoint.

مثلاً:

- هل الجهاز عليه Security Issues أخرى؟
- هل الجهاز عنده High Risk؟
- هل توجد أنشطة مشبوهة مرتبطة بنفس الجهاز؟

## Issue Starring

 إزاي تعمل **Prioritization للـ Issues** في Cortex XDR باستخدام Starred Issues Rules.

بمعنى أبسط: إزاي تخلي Cortex يميز الـ Issues المهمة جداً بعلامة ⭐، بحيث الـ SOC Analyst يقدر يركز عليها الأول بدل ما يراجع كل الـ Alerts بنفس الأولوية.

## 1. What are Starred Issues?
الـ **Issue Starring** عبارة عن Rule بتحدد مجموعة من الـ Issues بناءً على شروط معينة، ولما Issue تطابق الشروط دي، Cortex بيضيف لها علامة ⭐.

والأهم إن الـ Starred Issue بتدي أولوية كمان للـ **Case المرتبطة بيها**.

مثال SOC:

عندك 100 Issue في النظام:

- 50 Low Severity.
- 30 Medium Severity.
- 15 High Severity.
- 5 Issues مرتبطة بأجهزة Critical.

ممكن تعمل Starring Rule بالشروط التالية:

- Severity = High.
- Host = Critical Asset.
- Category = Malware.

أي Issue تحقق الشروط دي هتظهر كـ Starred Issue.

![image](assets/case-management-007.jpg)

**الهدف:** تسهيل تحديد الأولويات وتقليل الوقت اللازم للوصول للـ High-priority incidents.

## 2. Where can you configure Starred Issues?
المسار داخل Cortex:

**Cases & Issues**

**Case Configuration**

**Starred Issues**

من هنا تقدر تضيف وتدير Starring Policies.

## 3. How does a Starring Rule work?
كل Rule بتعتمد على Criteria باستخدام Filters.

مثلاً عايز تعمل Rule تميز أي Issue مرتبطة بـ Critical Server.

**Example: Critical Server Issues**

Example rule

**Filter Criteria**

Severity

**High**

Host Group

**Critical Servers**

Category

**Malware**

If issue matches the rule

**Issue gets starred**

Its hosting Case is prioritized too

*الشروط هنا مثال تعليمي، وليست Rule جاهزة من النظام.*

## 4. Important: Exclusion Rule vs Starring Rule
دي أهم نقطة في الدرس وغالباً ممكن تيجي في الامتحان.

الـ **Issue Exclusion Rule takes precedence over Issue Starring Rule**.

يعني لو نفس الـ Issue حققت شروط الاتنين:

- Starring Rule: المفروض تعمل لها Star.
- Exclusion Rule: تستبعدها.

النتيجة: **Exclusion Rule لها الأولوية**.

**Example**

![image](assets/case-management-008.jpg)

احفظها:

**Exclusion > Starring**

## 5. Starred Issues in Issues Table
بعد إنشاء الـ Rules، تقدر تميز الـ Issues اللي عليها Star من خلال:

- Star Icon بجوار اسم الـ Issue في Name Column.
- Sort by Starred.
- Filter by Starred.

وده بيساعد الـ Analyst يعرض الـ Issues المهمة بسرعة.

## 6. Creating New Issue Starring Rules
عندك طريقتين لإنشاء Starring Rule.

**الطريقة الأولى: من Configuration**

1. افتح `Cases & Issues`.
2. اختار `Case Configuration`.
3. افتح `Starred Issues`.
4. اضغط `+ Add Starring Configuration`.
5. حدد Criteria باستخدام Filter Button.
6. اختار Issue Attributes والقيم المطلوبة.
7. احفظ الـ Configuration.

![image](assets/case-management-009.jpg)

**معلومة:** الـ Configuration Name أو Rule Name بيتملأ تلقائياً أثناء إنشاء الـ Rule.

**الطريقة الثانية: من Issues Table**

ممكن تختار Issue موجودة بالفعل وتستخدم Shortcut Menu:

- **Add issues with:** إنشاء Starring Rule باستخدام شروط تشمل الـ Issue المحددة.
- **Add issues without:** إنشاء Starring Rule باستخدام شروط تستبعد الـ Issue المحددة.

الفكرة إنك بدل ما تبدأ من الصفر، تقدر تستخدم Issue موجودة كنقطة بداية لتكوين الـ Criteria.

## Featured Issue Fields

## Cortex XDR – Featured Issue Fields, Tags, Status & Severity
الدرس ده مهم في إدارة الـ Issues والـ Cases داخل Cortex XDR؛ لأنه بيعلمك إزاي تميز الـ Assets المهمة، وتوصل للـ Issues المرتبطة بيها بسرعة، وتتحكم في الـ Status والـ Severity يدوياً.

هنقسمه إلى 4 أجزاء:

1. Featured Issue Fields.
2. Prioritizing Issues with Featured Values.
3. Filtering with Tags.
4. Manually Changing Status and Severity.

## 1. Featured Issue Fields
الـ **Featured Issue Fields** هي خاصية بتسمح لك تحدد قيم معينة تعتبرها مهمة، بحيث Cortex يميز أي Issue تحتوي على واحدة من القيم دي.

عندنا 3 أنواع أساسية:

**Hosts**

أسماء الأجهزة المهمة

مثال: DC01, SQL-SERVER01

**Users**

حسابات المستخدمين المهمة

مثال: Administrator, Domain Admin

**IP Addresses**

عناوين IP المهمة

مثال: IP الخاص بـ Critical Server

### ليه نستخدمها؟
تخيل إن عندك شركة فيها 100 Hostname، وعندك 500 Issue.

بدل ما تعمل Filter معقد كل مرة عشان تكتشف الـ Issues المرتبطة بالـ Domain Controllers، تقدر تضيف أسماء الأجهزة المهمة مرة واحدة في Featured Hosts.

بعد كده Cortex يميز أي Issue مرتبطة بالأجهزة دي.

**الفرق بين Normal Filtering و Featured Fields:**

| Normal Filtering | Featured Fields |
| --- | --- |
| تعمل Filter حسب شروط كل مرة | تحفظ القيم المهمة مسبقاً |
| ممكن تحتاج شروط كثيرة | أسهل في تحديد Assets المهمة |
| مناسب للبحث العام | مناسب للأولويات المتكررة |

## 2. How to Prioritize Issues Containing Featured Values
بعد إضافة القيم، Cortex بيعرض علامات تساعدك تكتشف الـ Issues المرتبطة بيها.

عندنا طريقتين أساسيتين.

### A. Red Flag in Issue Name
لو الـ Issue تحتوي على Featured Value، هيظهر بجوار اسمها **Red Flag**.

![](assets/case-management-ext-001.jpg)

مثال:

عندك Featured Host اسمه `DC01`.

لو Cortex اكتشف Issue على الجهاز ده، هتلاحظ علامة Red Flag بجوار اسم الـ Issue.

وده بيساعد الـ SOC Analyst يلاحظ إن الـ Alert مرتبط بجهاز مهم.

### B. Contains Featured Fields
في الـ Issues Table هتلاقي 3 Fields إضافية:

- Contains Featured Host
- Contains Featured User
- Contains Featured IP Address

كل واحد منهم بيحدد هل الـ Issue تحتوي على قيمة Featured مطابقة أم لا.

| Field | وظيفته |
| --- | --- |
| Contains Featured Host | هل الـ Issue مرتبطة بـ Featured Host؟ |
| Contains Featured User | هل الـ Issue مرتبطة بـ Featured User؟ |
| Contains Featured IP Address | هل الـ Issue تحتوي على Featured IP؟ |

القيم بتكون:

- **Yes:** يوجد Match مع قيمة Featured.
- **No:** لا يوجد Match.

![](assets/case-management-ext-002.jpg)

ممكن تعمل Sort أو Filter باستخدام Yes وNo.

**معلومة مهمة جداً:**

Featured Active Directory values بتظهر في:

- Contains Featured User لو القيمة مرتبطة بمستخدم.
- Contains Featured Host لو القيمة مرتبطة بجهاز.

يعني مش كل القيم الخاصة بـ Active Directory بتظهر في نفس العمود؛ الموضوع حسب نوع القيمة.

## 3. Add New Featured Field Values
لو عايز تضيف Host أو User أو IP Address جديد، اتبع الخطوات دي:

المسار:

`Cases & Issues > Case Configuration > Featured Fields`

![](assets/case-management-ext-003.jpg)

هتلاقي 3 اختيارات:

- Hosts
- Users
- IP Addresses

### مثال: إضافة Featured Host
1. افتح Featured Fields.
2. اختار Hosts من القائمة الجانبية.
3. اضغط `+ Add featured Hosts`.
4. اختار طريقة الإضافة:
   - Create New
   - Upload from File
5. أضف الـ Hostnames المطلوبة.
6. لو عايز تضيف أكثر من قيمة اضغط Add.

![](assets/case-management-ext-004.jpg)

### مثال عملي في SOC
افترض إن عندك الأجهزة دي:

| Hostname | Importance |
| --- | --- |
| DC01 | Critical |
| DC02 | Critical |
| SQL01 | High |
| EXCHANGE01 | High |
| HR-PC01 | Normal |

ممكن تضيف الأجهزة المهمة إلى Featured Hosts.

بعدها أي Issue تحتوي على واحد من الأجهزة دي هتظهر كـ Featured Issue.

**نقطة مهمة:** Featured Fields مش معناها إن Cortex هيعمل Block للجهاز أو يعزل المستخدم. هي وسيلة لتسهيل التعرف على الـ Issues المهمة وتحديد أولوياتها.

## 4. Filtering Cases and Issues with Tags
الجزء الثاني هو الـ Tags.

الـ **Tags** عبارة عن Metadata Labels بتستخدم لتنظيم وتصنيف والبحث عن:

- Cases
- Issues
- Endpoints

مثلاً ممكن تعمل Tags زي:

- `Critical-Asset`
- `Phishing`
- `Malware`
- `VIP-User`
- `Under-Investigation`

![](assets/case-management-ext-005.jpg)

### مثال SOC عملي
عندك Case مرتبطة بهجوم Phishing.

ممكن تستخدم Tag اسمها:

`Phishing-Investigation`

ولو عندك Case تانية مرتبطة بـ Ransomware:

`Ransomware`

بكده تقدر تعمل Filter حسب Tag وتوصل بسرعة للحالات اللي بتدور عليها.

### الفرق بين Tags و Featured Fields
دي نقطة مهمة عشان متخلطش بينهم:

| Featured Fields | Tags |
| --- | --- |
| Host, User, IP Address | Labels لتنظيم البيانات |
| بتحدد قيم مهمة مسبقاً | بتصنف Cases وIssues وEndpoints |
| بتظهر Red Flag عند وجود Match | بتساعد في البحث والتصنيف |
| فيها Contains Featured Fields | تستخدم كـ Metadata Labels |

مثال:

- `DC01` في Featured Hosts.
- `Critical-Asset` كـ Tag.

الأول بيحدد جهاز مهم، والتاني بيصنف عنصر داخل Cortex.

## 5. Manually Changing Issue and Case Status
Cortex بيسمح لك تغير Status للـ Issue أو Case بشكل يدوي.

الطريقة:

1. افتح Issues أو Cases.
2. اعمل Right-click على العنصر.
3. اختار Change Status.
4. اختار الحالة الجديدة.

عندك 3 حالات:

New

**New**

Issue أو Case جديدة ولم يبدأ التعامل معها بعد.

In Progress

**In Progress**

الـ Analyst بدأ التحقيق أو التعامل مع الحالة.

Resolved

**Resolved**

تم التعامل مع الحالة وحلها وفق إجراءات التحقيق.

**مثال:**

وصل Alert بسبب Suspicious PowerShell Execution.

- أول ما يوصل: New.
- لما تبدأ التحقيق: In Progress.
- بعد انتهاء التحقيق ومعالجة المشكلة: Resolved.

خلي بالك: تغيير Status إلى Resolved مش دليل تقني بحد ذاته إن الـ Malware اتشال أو إن الجهاز أصبح آمن؛ لازم تتأكد من نجاح الـ Remediation.

## 6. Manually Changing Severity
الـ Severity بتحدد مستوى خطورة الـ Issue أو Case.

تقدر تغيرها بطريقتين:

**الطريقة الأولى:**

Right-click على Issue أو Case واختار:

`Change Severity`

**الطريقة الثانية:**

اضغط على Severity Icon الموجودة على يسار الـ Star، وبعدها اختار Severity جديدة من Dropdown.

![](assets/case-management-ext-006.jpg)

مثال:

كان عندك Case Severity = High.

بعد التحقيق اكتشفت إن النشاط طبيعي ومفيش Threat حقيقي، فممكن تقللها إلى Medium أو Low حسب سياسة المؤسسة ونتائج التحقيق.

**مهم:** Severity وStatus حاجتين مختلفتين:

| Status | Severity |
| --- | --- |
| حالة التعامل مع الـ Issue | مستوى خطورتها |
| New / In Progress / Resolved | Low / Medium / High / Critical حسب الإعدادات المتاحة |
| بتتغير مع تقدم التحقيق | بتتغير بناءً على تقييم الخطورة |

## Create Cases

## 1. What is a Case?
الـ **Case** هو Container بيمثل هجوم واحد مستقل (Single, Self-contained Attack).

بيجمع كل العناصر المرتبطة بنفس الـ Root Cause، علشان الـ SOC Analyst يقدر يحقق في الهجوم بالكامل من مكان واحد.

[selecthub.com](https://www.selecthub.com/p/xdr-software/cortex-xdr/?utm_source=chatgpt.com)

الـ Case بيتكون من 4 عناصر أساسية:

| Component | Meaning |
| --- | --- |
| Case | Container بيجمع عناصر الهجوم |
| Issues | Notifications عن suspicious activities |
| Assets | الأجهزة والمستخدمين المتأثرين |
| Artifacts | خصائص وعناصر مرتبطة بالهجوم |

### مثال عملي
تخيل إن جهاز Employee اتعرض لهجوم Phishing:

1. المستخدم فتح ملف خبيث.
2. الملف شغّل PowerShell.
3. PowerShell عمل اتصال بـ Malicious IP.
4. Cortex اكتشف Malware وSuspicious Process وNetwork Activity.

ممكن Cortex يجمع الـ Issues المرتبطة بنفس الهجوم داخل Case واحدة.

![image](assets/case-management-010.jpg)

## 2. الفرق بين Case و Issue و Assets و Artifacts
**ال Case**

- بيمثل الهجوم ككل.
- بيجمع كل المعلومات المرتبطة بنفس Root Cause.
- كل Case تحتاج تحقيق مستقل.

**ال Issue**

- Notification عن Suspicious Activity أو Security Event.
- هو نقطة بداية التحقيق.

**Assets**

- الأجهزة والمستخدمين المتأثرين.
- مثال: `PC-USER01` أو `mostafa@company.com`.

**Artifacts**

- Technical attributes مرتبطة بالهجوم.
- أمثلة:
  - File names
  - File signers
  - Processes
  - Domains
  - IP addresses

## 3. Case Management
في Cortex Management Console تقدر تعمل Assign للـ Case أو Issue إلى Investigator واحد.

**Best Practice:**

الأفضل تعمل Assign للـ Case إلى Investigator، بدل ما تعمل Assign لكل Issue بشكل منفصل.

ليه؟

لأن الـ Investigator المسؤول عن الـ Case بيكون مسؤول عن متابعة الـ Issues المرتبطة بيها، وده بيساعد على توحيد التحقيق ومنع تشتت المسؤوليات.

## 4. Case ID in the Issues Table
كل Issue عندها:

- Issue ID خاص بيها.
- Case ID بيوضح الـ Case اللي بتنتمي ليها.

مثال:

| Issue ID | Issue Name | CID | Case ID |
| --- | --- | --- | --- |
| 1001 | Malware Detection | 5001 | 2594 |
| 1002 | Suspicious PowerShell | 5001 | 2594 |
| 1003 | Network Connection | 5001 | 2594 |

لاحظ إن الـ Issues الثلاثة ليها نفس Case ID.

**CID = Causality Instance ID**

لو Issues مرتبطة بنفس Causality Instance، ده ممكن يكون سبب لربطها داخل نفس Case.

## 5. Binding Issues to Matching Cases
دي من أهم النقاط في الدرس.

لما Issue جديدة توصل إلى Cortex، النظام بيحاول يعرف هل هي مرتبطة بـ Case موجودة بالفعل ولا محتاجة Case جديدة.

Cortex بيعتمد على Cyber Attributes وMachine Learning Algorithms.

## Cyber Attributes
هي Security-related attributes بتساعد Cortex يربط الـ Issues ببعض.

أمثلة:

- Causality ID
- IP Address
- Domain
- File Name
- Process Name

كل Issue Category ليها مجموعة Cyber Attributes وأوزان مختلفة.

## مراحل Issue Binding
1. **Extract**
   

   استخراج الـ Cyber Attributes من الـ New Issue.
   

2. **Search**
   

   البحث عن Case موجودة عندها Attributes متشابهة.
   

3. **Bind**
   

   لو فيه Case مناسبة، Cortex يربط الـ Issue الجديدة بيها.
   

4. **Create**
   

   لو مفيش Case مناسبة، Cortex ينشئ Case جديدة ويربط الـ Issue بيها.
   

**احفظ الترتيب ده للامتحان:**

Extract → Search → Bind → Create

## مثال عملي
عندنا Case موجودة:

- Domain: `malicious-site.com`
- Process: `powershell.exe`
- Causality ID: `5001`

وصلت Issue جديدة فيها:

- Domain: `malicious-site.com`
- Process: `powershell.exe`
- Causality ID: `5001`

Cortex هيقارن الـ Cyber Attributes ويحدد مدى تطابقها مع الـ Case الموجودة، وبعدها يقرر الربط المناسب.

## 6. Issue Matching and Weights
Cortex بيستخدم Matching Algorithms علشان يحدد مدى ارتباط Issue جديدة بـ Case موجودة.

لو فيه أكثر من Case ممكن تكون مناسبة، النظام بيستخدم **Weights** لتحديد أنسب Case بناءً على درجة التطابق.

مهم تفهم:

- كل Issue Category ليها Cyber Attributes مختلفة.
- كل Attribute ليه Weight.
- الـ Matching مش مجرد تطابق اسم أو IP واحد.
- Cortex بيستخدم مجموعة من الخصائص والخوارزميات لتحديد العلاقة.

## 7. When Does Cortex Create a New Case?
في حالتين أساسيتين:

**1. No Match Found**

لو مفيش Case مناسبة للـ Issue الجديدة، Cortex ينشئ Case جديدة.

**2. Match Found but Case Reached Its Limit**

حتى لو فيه Case مناسبة، ممكن Cortex ينشئ Case جديدة لو الـ Case الموجودة وصلت للحد الأقصى المسموح به من Issues.

Important exam point

الحد المذكور في الدرس هو **1,000 Issues per Case**، وده قابل للتغيير في التحديثات.

الحد ده هدفه منع مشكلة اسمها **Starvation**.

### What is Starvation?
يعني Case واحدة تفضل تستقبل كل الـ New Issues، وده يمنع Cases تانية من استقبال Issues المرتبطة بيها.

الـ Auto-limit بيقلل المشكلة دي.

**ملاحظة:** الحد المذكور لا يؤثر على عملية نقل Issues يدويًا بين Cases.

## WORK WITH CASES

## Viewing Cases
لما تفتح صفحة **Cases** في Cortex Management Console، هتلاقي طريقتين لعرض الـ Cases:

![image](assets/case-management-011.jpg)

**Table View**

العرض الافتراضي، وبيظهر الـ Cases في شكل جدول. مناسب لما تحتاج تشوف وتقارن عدد كبير من الـ Cases.

![image](assets/case-management-012.jpg)

**Split-Pane View**

بيقسم الشاشة إلى جزئين:

- List Pane على الشمال.
- Details Pane على اليمين.

تختار Case من الشمال وتفحص تفاصيلها على اليمين.

للتبديل إلى Split-Pane View اضغط على الأيقونة الموجودة في أعلى يمين صفحة Cases.

## 2. List Pane
الـ **List Pane** هو الجزء الموجود على الشمال في Split-Pane View.

وظيفته إنه يعرض قائمة الـ Cases مع أهم المعلومات الخاصة بكل Case، علشان تقدر تحدد الأولويات بسرعة بدون فتح كل Case.

فيه مجموعة من العناصر المهمة:

## A. Starred
![image](assets/case-management-013.jpg)

**Starred**

تقدر تضغط على علامة النجمة علشان تعمل Star أو Unstar للـ Case.

الهدف: تمييز الـ Cases المهمة اللي محتاجة اهتمام أو متابعة.

مثال: Case خاصة بـ Critical Server عليها Ransomware Detection.

## B. Case Score
![image](assets/case-management-014.jpg)

**Case Score**

الدرجة أو الـ Score اللي Cortex بيخصصها للـ Case، وبتساعد في تقييم وترتيب الـ Cases.

خلي بالك: Case Score مش هو نفسه Severity.

## C. Case ID
![image](assets/case-management-015.jpg)

**Case ID**

رقم فريد بيتم إنشاؤه للـ Case، وبيستخدم للتعرف عليها والرجوع ليها.

مثال: `Case ID = 2594`

## D. Action Menu
![image](assets/case-management-016.jpg)

**Action Menu**

القائمة اللي بتسمح لك بتنفيذ Actions على الـ Case.

هنتعرف على الـ Actions المتاحة بالتفصيل في باقي الدرس.

## E. Severity
**Severity**

بتوضح مدى خطورة الـ Case، وبتساعد الـ SOC Analyst في تحديد أولوية التحقيق.

مثال على مستويات الخطورة:

- Low
- Medium
- High
- Critical

## F. Status
![image](assets/case-management-017.jpg)

**Status**

بتوضح مرحلة التحقيق الحالية في الـ Case.

أمثلة:

- New
- In Progress
- Resolved

**الفرق بين Severity و Status:**

| Severity | Status |
| --- | --- |
| مدى خطورة الهجوم | مرحلة التحقيق |
| High | In Progress |
| Critical | New |
| Medium | Resolved |

ممكن Case تكون Critical وStatus بتاعها In Progress.

## G. Assigned / Unassigned
![image](assets/case-management-018.jpg)

**Assigned / Unassigned**

تقدر تعيّن الـ Case لنفسك أو لمحقق آخر (Investigator).

مثال:

- Assigned to: SOC Analyst 1
- Unassigned: لم يتم تعيين محقق مسؤول عنها.

## H. Multiselection Checkbox
![image](assets/case-management-019.jpg)

**Multiselection Checkbox**

بتسمح لك تختار أكثر من Case وتنفذ Actions عليها بشكل جماعي (Bulk Actions).

مثال: عندك 10 Cases محتاج تغيّر Status بتاعها، تقدر تختارها مع بعض بدل ما تتعامل مع كل واحدة بشكل منفصل، حسب الـ Actions المتاحة.

## 3. Details Pane
ده الجزء الموجود على اليمين في Split-Pane View.

لما تختار Case من List Pane، الـ Details Pane بيعرض المعلومات التفصيلية الخاصة بيها.

![image](assets/case-management-020.jpg)

من خلاله تقدر تشوف Summary وتعدل معظم الـ Case Attributes الموجودة في Header.

حسب الدرس، تقدر تعدّل:

- Case Severity
- Case Name
- Assignee
- Case Status

لكن فيه حاجة مهمة:

Cannot be changed

**Case ID**

الـ Case ID لا يمكن تعديله.

## Add Name
الدرس وضّح إن الـ Case ممكن يكون ليها ID فقط، وتقدر تضيف لها اسم يساعدك في التعرف عليها.

الخطوات:

1. افتح الـ Case.
2. روح للـ Details Pane.
3. هتلاقي Pen Icon بجوار Case ID.
4. اضغط عليها.
5. اكتب اسم مناسب للـ Case.

مثال:

بدل ما تفضل بتتعامل مع:

`Case #2594`

تقدر تسميها:

`Ransomware Attack - Finance Server`

وده بيسهل على فريق الـ SOC التعرف على طبيعة الحادث.

## Case Scoring

## 1. Prioritizing and Highlighting Cases
في Cortex XDR عندك صفحة اسمها **Case Configuration**، ومنها تقدر تتحكم في إعدادات تساعدك على ترتيب وتحديد الـ Cases المهمة.

الدرس ذكر 4 Configurations أساسية:

**1. Automation Rules**

![](assets/case-management-ext-007.jpg)

تنفيذ إجراءات تلقائية عند حدوث Security Events، لتسريع الـ Security Operations.

**2. Case Scoring**

![](assets/case-management-ext-008.jpg)

إنشاء Rules لتحديد Score لكل Issue وبالتالي التأثير على Case Score.

**3. Starred Issues**

![](assets/case-management-ext-009.jpg)

تحديد Issues مهمة عن طريق Star، وده ممكن يؤدي إلى Star للـ Case المرتبطة بيها.

**4. Featured Fields**

إضافة Hosts وUsers وIP Addresses مهمة علشان Cortex يقدر يميز الـ Issues المرتبطة بيها.

**Important:** القواعد دي بتشتغل على مستوى الـ Issue مش الـ Case مباشرةً. لكن التغييرات اللي بتحصل في الـ Issues ممكن تنعكس على الـ Case المرتبطة بيها.

مثال:

لو عملت Star لـ Issue، فالـ Case اللي تحتوي عليها ممكن تظهر هي كمان كـ Starred.

## 2. What is Case Scoring?
الـ **Case Score** هو Numeric Value بيتم تخصيصه للـ Case علشان يوضح مدى أهميتها أو خطورتها وأولويتها في التحقيق.

الهدف الأساسي:

- تحديد الـ Critical Cases.
- مساعدة الـ SOC Analyst في ترتيب التحقيقات.
- تسهيل معرفة الحوادث اللي محتاجة اهتمام أسرع.

![](assets/case-management-ext-010.jpg)

مثلاً عندك:

| Case | Score | Priority |
| --- | --- | --- |
| Case A – Malware | 13 | حسب إعدادات الـ Scoring |
| Case B – Suspicious Login | 7 | حسب إعدادات الـ Scoring |
| Case C – Ransomware | 25 | حسب إعدادات الـ Scoring |

الـ Score الأعلى هنا بيساعدك تحدد Case تستحق مراجعة الأول، لكن لازم تراجع تفاصيل الحادث والـ Severity كمان.

**مهم:** Case Score مش هو نفسه Severity. الـ Score قيمة رقمية، أما Severity فهي تصنيف للخطورة.

كمان تقدر:

- تشوف Breakdown للـ Score.
- تعمل Manual Override للـ Score.

## 3. Three Case Scoring Methods
دي أهم نقطة في الدرس، ومهمة جداً للامتحان.

Cortex عنده 3 طرق لتحديد Case Score:

**Scoring Priority Hierarchy**

**1. Manual Assignment**

Highest Priority

الـ Analyst بيحدد الـ Score بنفسه.

**2. Rule-Based Scoring**

Cortex بيحسب Score تلقائياً بناءً على Scoring Rules.

**3. SmartScore**

Cortex بيحسب Score باستخدام Machine Learning وStatistical Analysis.

Lowest Priority

احفظ الترتيب:

**Manual → Rule-Based → SmartScore**

يعني لو فيه Manual Score، بيكون له الأولوية على Rule-Based وSmartScore.

## 4. Manual Scoring
الـ Manual Scoring معناه إن الـ SOC Analyst يحدد الـ Score بنفسه من صفحة Cases.

مثال:

عندك Case Score بتاعها 10، وبعد التحقيق اكتشفت إنها مرتبطة بـ Critical Server وRansomware Activity.

تقدر تعمل Manual Override وتغيّر الـ Score للقيمة المناسبة.

![](assets/case-management-ext-011.jpg)

**Key Point:**

Manual Assignment هو أعلى Scoring Priority.

## 5. Rule-Based Scoring
دي طريقة Automatic Scoring.

بتعمل Rules تحدد إزاي يتم تحديث الـ Scores لما Issues جديدة يتم Dispatch ليها داخل Cases.

لكن خلي بالك من نقطة مهمة:

الـ Rule-Based Case Scoring بيأثر على الـ Case بشكل غير مباشر، لأنه بيسند Scores للـ Matching Issues، والـ Issue Scores دي بتساهم في حساب Case Score.

### مثال عملي
تخيل إنك عملت Scoring Rules بالشكل ده:

| Condition | Example Score |
| --- | --- |
| Malware Issue | 5 |
| Suspicious PowerShell | 3 |
| C2 Communication | 8 |

لو Case فيها التلات Issues دول، يبقى عندك مجموع افتراضي 16 لو افترضنا الجمع المباشر.

الأرقام للتوضيح فقط، وليست قيم أو معادلة افتراضية مؤكدة في Cortex.

الفكرة إن الـ Scoring Rules بتساعدك تحدد أهمية الـ Issues تلقائياً، وده ينعكس على Case Score.

## 6. SmartScore
دي طريقة مختلفة عن Rule-Based Scoring.

**SmartScore** بيستخدم:

- Machine Learning
- Statistical Analysis

علشان يحسب Intelligent Scores للـ Issues بشكل تلقائي.

لما Issue جديدة توصل أو Cortex يولّد Issue، النظام بيحسب Smart Score ليها، والـ Scores دي بتساهم في تحديد Score للـ Case اللي تحتوي عليها.

![](assets/case-management-ext-012.jpg)

### SmartScore Requirement
Important

SmartScore يحتاج إن

**Cortex Analytics**

يكون Enabled من Settings.

لو Cortex Analytics مش Enabled، مش هتقدر تعتمد على SmartScore.

### الفرق بين Rule-Based و SmartScore
| Rule-Based | SmartScore |
| --- | --- |
| Based on predefined rules | Based on ML and statistical analysis |
| Administrator defines scoring logic | Cortex calculates intelligent scores |
| Scores matching Issues | Scores Issues intelligently |
| Automatic |  |

## Response Actions

## Cortex Actions 
في Cortex XDR عندنا 3 أنواع رئيسية من الـ Actions:

**1. Instant Response**

Contain & Remediate

![image](assets/case-management-021.jpg)

إجراءات فورية لإيقاف أو احتواء النشاط الخبيث.

**2. Further Investigation**

Investigate

الوصول للجهاز عن بُعد وجمع معلومات إضافية للتحقيق.

**3. Maintenance and Administration**

Manage

إدارة وصيانة الـ Cortex XDR Agents.

## A. Instant Response
ده النوع اللي بتستخدمه لما تكتشف Malicious Activity وعايز تتدخل بسرعة.

أهم الإجراءات:

| Action | الوظيفة |
| --- | --- |
| Quarantine File | عزل الملف الخبيث ومنع استخدامه |
| Terminate Process | إيقاف Process شغال |
| Isolate Endpoint | فصل الجهاز عن الشبكة |
| EDL Response | إضافة IP أو Domain إلى Block List لاستخدامها بواسطة NGFW |

### مثال SOC Scenario
عندك Alert بيقول إن الجهاز `PC-USER01` شغّل Malware.

الـ Investigation وضحت الآتي:

- Process: `malware.exe`
- Destination IP: `203.0.113.10`
- Endpoint: `PC-USER01`

ممكن تعمل:

1. Terminate Process لإيقاف الـ Malware.
2. Quarantine File لعزل الملف.
3. Isolate Endpoint لمنع الجهاز من التواصل مع الشبكة.
4. EDL لإضافة الـ Malicious IP إلى Block List التي تستهلكها الـ NGFW.

![image](assets/case-management-022.jpg)

**مهم:** Isolate Endpoint إجراء على الجهاز بالكامل، بينما Terminate Process وQuarantine File بيستهدفوا Process أو File محدد.

## B. Further Investigation
هنا الهدف مش مجرد إيقاف الهجوم، لكن جمع معلومات إضافية وفهم اللي حصل.

أهم أداة:

**Live Terminal**

بتسمح للـ SOC Analyst يعمل Remote Connection على Endpoint وينفذ أوامر للتحقيق والاستجابة.

مثلاً:

- فحص Running Processes.
- معرفة الملفات الموجودة.
- مراجعة Network Connections.
- تنفيذ أوامر تساعد في اكتشاف آثار الهجوم.

![image](assets/case-management-023.jpg)

مثال: اكتشفت PowerShell مشبوه، وعايز تعرف هل لسه شغال وإيه العمليات المرتبطة بيه. تقدر تستخدم Live Terminal للتحقيق على الجهاز.

## C. Maintenance and Administration
ده خاص بإدارة الـ Cortex XDR Deployment والـ Agents.

أمثلة:

- Uninstall Cortex XDR Agent.
- Upgrade Cortex XDR Agent.

الهدف هنا إدارة وصيانة الـ Security Infrastructure، مش التعامل المباشر مع Incident.

## 2. Targets of Response Actions
دي نقطة مهمة جداً للامتحان.

Response Actions بتأثر على 3 Targets:

**1. Processes and Files**

استهداف Process أو File محدد فقط.

- Quarantine File
- Terminate Process
  

  Other files and processes remain intact
  

**2. Endpoints**

استهداف الجهاز بالكامل.

- Isolate Endpoint
- فصل الجهاز عن الشبكة.

**3. Networks**

التأثير على Network Traffic.

- EDL Response
- Block malicious IPs and Domains through NGFW.

### الفرق في سيناريو عملي
| Situation | Target |
| --- | --- |
| عايز توقف `malware.exe` | Process |
| عايز تعزل `malware.exe` | File |
| عايز تفصل جهاز Employee | Endpoint |
| عايز تمنع الاتصال بـ Malicious IP | Network |

## 3. Server-Initiated Actions
دي من أهم أجزاء الدرس.

السؤال: إزاي Cortex Server بيبعت Action للـ Agent الموجود على الجهاز؟

الإجابة: باستخدام **WebSocket**.

## What is WebSocket?
WebSocket هو Communication Protocol بيسمح بإنشاء اتصال مستمر وBidirectional بين الـ Server والـ Client.

يعني الاتصال بيكون مفتوح، والـ Server يقدر يبعت Commands للـ Agent من غير ما يحتاج يبدأ HTTP Request جديد لكل Action.

![image](assets/case-management-024.jpg)

### WebSocket vs HTTP
| Feature | WebSocket | HTTP |
| --- | --- | --- |
| Connection | Persistent | Usually request/response |
| Communication | Bidirectional | Primarily client initiated |
| Latency | Lower for ongoing communication | More overhead for repeated requests |
| Server push | Yes | Requires additional mechanisms |
| Cortex usage | Immediate agent actions | Fallback option |

## WebSocket Benefits in Cortex
**1. Speed**

Cortex بيقدر يبعت Critical Actions للـ Agents فوراً عبر WebSocket.

مثلاً: لو اكتشفت Malware على Endpoint، تقدر تبعت أمر Isolation بسرعة.

**2. Live Sessions**

بيدعم الاتصالات المستمرة المطلوبة في الـ Live Sessions، زي Live Terminal.

**3. Failover to HTTP Option**

لو WebSocket مش متاح، Cortex عنده إمكانية استخدام HTTP كـ Fallback حسب آلية الاتصال المدعومة.

**احفظها للامتحان**

- WebSocket = Speed
- WebSocket = Live Sessions
- WebSocket = Failover to HTTP option

## 4. Initiating Actions in Management Console
عندك طريقتين أساسيتين لتنفيذ Actions من Management Console.

## Method 1: Action Center
المسار:

`Investigation and Response > Response > Action Center > + New Action`

من هنا تختار الـ Action اللي عايز تنفذها.

![image](assets/case-management-025.jpg)

مناسب لما تكون عايز تبدأ Action بشكل مباشر من Action Center.

## Method 2: Shortcut Menu
تقدر تروح إلى Endpoints Table وتعمل Hover على الجهاز، وبعدها تختار الـ Action المناسبة من الـ Shortcut Menu.

![image](assets/case-management-026.jpg)

### Important: Context-Sensitive Menu
مش كل Actions بتظهر في كل الحالات.

القائمة بتتغير حسب:

1. Object Category: Malware أو Exploit أو Windows/Linux Endpoint.
2. Object Status: Running أو Stopped Process، Connected أو Disconnected Endpoint.

مثال:

لو الـ Process متوقف بالفعل، مش هتلاقي **Terminate** في الـ Shortcut Menu؛ لأنه مش شغال أصلاً.

## 5. Limiting Access to Actions – RBAC
مش كل SOC Analyst المفروض يكون عنده صلاحية تنفيذ كل Actions.

مثلاً:

- SOC T1 ممكن يكون عنده صلاحية Investigation.
- SOC T2 ممكن يكون عنده صلاحيات Response أوسع.
- Administrator ممكن يكون عنده صلاحيات إدارة الـ Agents والـ Configuration.

ده بيتحقق باستخدام **Role-Based Access Control (RBAC)**.

المسار في الدرس:

`Settings > Configurations > Access Management > Roles`

![image](assets/case-management-027.jpg)

من هنا تقدر تحدد الصلاحيات المتاحة لكل Role، وبالتالي تتحكم في الـ Actions اللي يقدر المستخدم ينفذها.

### How to verify your role?
حسب الدرس:

1. اضغط على CSP Username.
2. اختار About.
3. راجع الـ Role الخاص بيك.

**SOC Best Practice:** مبدأ Least Privilege مهم جداً؛ كل مستخدم يحصل على الصلاحيات المطلوبة فقط لتنفيذ مهامه.

## Action Center

## What is Action Center?
الـ **Action Center** هو المكان المركزي اللي بتدير منه الـ Response Actions في Cortex XDR.

من خلاله تقدر تعمل 5 حاجات أساسية:

**Initiating New Actions**

تنفيذ Action على Endpoint واحد أو عدة Endpoints (Bulk Actions).

**Tracking New Actions**

متابعة حالة جميع الـ Actions اللي اتنفذت من Action Center أو Shortcut Menus.

**Currently Applied Actions**

مشاهدة القوائم الخاصة بالإجراءات المطبقة، زي File Quarantine وBlock List.

**Agent Script Library**

الوصول للـ Scripts وتشغيلها عن بُعد على Endpoints.

**Archiving Actions**

أرشفة Action من خلال Right-click ثم Archive.

## 2. Initiating New Actions
تقدر تنفذ Actions على Endpoint واحد أو مجموعة Endpoints في نفس الوقت.

مثلاً عندك 20 جهاز متأثرين بنفس Malware، بدل ما تنفذ الإجراء على كل جهاز بشكل منفصل، تقدر تستخدم Bulk Action.

[10 Must Haves for Detection and Response - Logicom Distribution](https://images.openai.com/static-rsc-4/IFgu_czl4KvxWc1PU4gsPTcahWPhYb3Aaee9sXqN3-dRYzuQFmpnY96XL_XIlp7YCjZgh6t2mys2o_DDd4sVLjXK1tvRP3jcas02TtCszOjJSkLWsPbeZ00Xdbelvz8mO2xeUD66LAtiwTNsTZu-k6DrtPt_3eLnWeNE9Lc1zMc?purpose=inline)

[distribution.logicom.net](https://distribution.logicom.net/cortex-xdr-by-palo-alto-networks/10-must-haves-for-detection-and-response/?utm_source=chatgpt.com)

## أهم Actions الموجودة في Action Center
| Action | الوظيفة |
| --- | --- |
| Files Retrieval | تنزيل حتى 20 ملف من كل Endpoint مستهدف |
| Retrieve Support File | جمع Logs وMemory Dumps وSupport Metadata في ZIP |
| Malware Scan | فحص PE Files وOffice Files التي تحتوي على Macros |
| Abort Malware Scan | إلغاء Malware Scan شغال |
| Isolate | عزل Endpoint عن الشبكة |
| Run Endpoint Script | تشغيل Python Scripts على Endpoints |
| Add to Block List | إضافة File Hashes إلى Block List |
| Add to Allow List | إضافة Malware Verdict للملفات لتجاوز WildFire وLocal Analysis Verdicts |
| Import Hash Exceptions | استيراد Block/Allow List من CSV |
| Agent Upgrade | تحديث Cortex XDR Agent |
| Agent Uninstall | إزالة Cortex XDR Agent |
| File Search | البحث عن ملفات باستخدام SHA256 أو Path أو Wildcard |
| Destroy File | البحث عن جميع نسخ ملف وتدميرها على Endpoint باستخدام Path أو Hash |
| Memory Collection | جمع Memory Image من Windows Endpoint |

**خلي بالك من الفرق بين 3 Actions:**

- Files Retrieval: تنزيل ملفات محددة من الجهاز.
- Retrieve Support File: جمع ملفات الدعم والـ Logs والـ Memory Dumps في ZIP.
- Memory Collection: جمع Memory Image كاملة من Windows Endpoint.

## 3. Tracking Actions
دي من أهم وظائف Action Center.

لما تنفذ Action على مجموعة Endpoints، مش شرط كل الأجهزة تكون متصلة بالـ Cortex Server في نفس الوقت.

مثال:

نفذت Isolate على 10 أجهزة:

- 7 أجهزة Online.
- 3 أجهزة Offline.

الـ 7 أجهزة ممكن تبدأ تنفيذ الإجراء فوراً، أما الـ 3 أجهزة غير المتصلة فقد تستقبل الـ Action لما ترجع تتصل بـ Cortex، بشرط إن الـ Action لم تنتهِ صلاحيتها بعد.

![image](assets/case-management-028.jpg)

كمان بعض الإجراءات بتحتاج وقت، زي Retrieve Support File، واللي ممكن يستغرق حتى 10 دقائق حسب حجم البيانات.

**علشان كده Action Tracking مهم جداً:** مش مجرد معرفة إنك ضغطت على الزر، لكن التأكد من نتيجة التنفيذ الفعلية.

## 4. Action Statuses – حالات تنفيذ الـ Actions
في جدول **All Actions** هتلاقي عمود اسمه Status، وده بيوضح حالة تنفيذ كل Action.

احفظ الحالات السبعة دول كويس:

**1. Pending**

Waiting

لسه مفيش أي Endpoint بدأ تنفيذ الـ Action.

**2. In Progress**

Running

جهاز واحد على الأقل بدأ تنفيذ الـ Action.

**3. Expired**

Timeout

انتهت صلاحية الـ Action قبل ما أي Endpoint يبدأ تنفيذها.

**4. Canceled**

Canceled

تم إلغاء الـ Action قبل ما أي Endpoint يبدأ تنفيذها.

**5. Completed Successfully**

Success

تم تنفيذ الـ Action بنجاح على جميع الـ Endpoints المستهدفة.

**6. Completed with Partial Success**

Partial

تم تنفيذ الـ Action بنجاح على بعض الأجهزة، لكن مش كلها.

**7. Failed**

Failed

فشل تنفيذ الـ Action على جميع الأجهزة المستهدفة.

## مثال عملي على Bulk Action
افترض إنك نفذت Malware Scan على 5 Endpoints:

| Endpoint | Result |
| --- | --- |
| PC-01 | Success |
| PC-02 | Success |
| PC-03 | Success |
| PC-04 | Failed |
| PC-05 | Offline ولم ينفذ |

النتيجة ممكن تظهر **Completed with Partial Success** لأن بعض الأجهزة نجحت وبعضها لم ينجح.

### أهم الفروق في الامتحان
- Pending: ولا جهاز بدأ.
- In Progress: جهاز واحد على الأقل بدأ.
- Expired: انتهت الصلاحية قبل بداية التنفيذ.
- Canceled: تم الإلغاء قبل بداية التنفيذ.
- Completed Successfully: كل الأجهزة نجحت.
- Completed with Partial Success: بعض الأجهزة نجحت.
- Failed: كل الأجهزة فشلت.

## 5. Expiration Timeout
كل Action ليها مدة صلاحية (Expiration Timeout)، وبعدها ممكن تنتهي صلاحيتها لو الـ Endpoint لم يبدأ التنفيذ.

الدرس ذكر مثالين مهمين:

| Action | Expiration |
| --- | --- |
| Quarantine | 4 Days |
| Agent Uninstall | 30 Days |

Exam focus

Quarantine = 4 Days

Agent Uninstall = 30 Days

**سيناريو:** عملت Quarantine لجهاز Offline، والجهاز رجع Online بعد انتهاء الـ 4 أيام.

الـ Action تكون Expired، وبالتالي مش هتتنفذ باعتبارها Action صالحة.

## 6. Follow-Up Actions
بعد ما الـ Action تتنفذ، تقدر تعمل إجراءات إضافية من الـ Shortcut Menu.

أهم 3 Follow-up Actions:

**Restore**

استرجاع File تم عمل Quarantine ليه.

**Move to Allow List**

نقل Hash إلى Allow List للسماح بالملف وفق آلية الـ Allow List.

**Cancel Endpoint Isolation**

إلغاء عزل Endpoint وإرجاع اتصاله بالشبكة.

### مثال SOC Scenario
اكتشفت إن ملف `company_tool.exe` اتعمله Quarantine، وبعد التحقيق اكتشفت إنه ملف شرعي وتم اكتشافه بالخطأ (False Positive).

الخطوات الممكنة:

1. راجع الملف وتأكد من سلامته.
2. استخدم Restore لاسترجاعه.
3. استخدم Move to Allow List إذا كان مطلوباً السماح به مستقبلاً.

**مهم:** Restore وMove to Allow List مش نفس الوظيفة؛ الأولى لاسترجاع الملف، والثانية للتعامل مع Verdict الخاص بالملف.

## 7. Additional Data
لما تفتح Action مكتملة، تقدر تضغط على **Additional Data** علشان تشوف معلومات إضافية مرتبطة بتنفيذها.

أمثلة:

| Action | Additional Data |
| --- | --- |
| Quarantine | File Paths |
| Agent Upgrade | Operating System |
| Retrieve Issue Data | تفاصيل إضافية عن عملية الاسترجاع وتوقيت إتمامها |

وفي بعض الحالات، تقدر تعمل Right-click على البيانات وتختار **Download Files** لتنزيل الملفات المرتبطة بالـ Action.

![image](assets/case-management-029.jpg)

[live.paloaltonetworks.com](https://live.paloaltonetworks.com/t5/cortex-xdr-discussions/can-t-uninstall-damaged-installation-of-cortex-xdr/td-p/420955?utm_source=chatgpt.com)

**Exam tip:** Additional Data = Supplemental information about a completed action.

## 8. Block List Hash Override
دي نقطة مهمة جداً لفهم العلاقة بين Block List وPrevention Profiles.

في الوضع الطبيعي، الـ Prevention Profile ممكن يكون مضبوط على:

**Report Mode**

يعني الـ Agent بيرصد الملفات أو الأنشطة ويعمل Report، من غير ما يمنعها بناءً على إعداد الـ Profile.

لكن Cortex بيوفر اختيار اسمه:

**Override Report mode**

مكانه:

`Investigation & Response > Response > Action Center > Block List`

لما تفعّل الاختيار ده، الـ Hashes الموجودة في Block List ممكن يتم منعها حتى لو الـ Prevention Profile مضبوط على Report.

**Example**

Prevention Profile

Report Mode

File Hash

Block List

**Override Report mode = Enabled**

Block List hash is still blocked

الـ Block List override بيتجاوز تأثير Report Mode بالنسبة للـ Hashes الموجودة في القائمة.

يعني لو عندك Hash معروف إنه Malicious وضفته في Block List، تقدر تفرض منعه حتى لو إعداد الـ Prevention Profile هو Report.

## 9. Agent Isolation on Linux
الدرس أشار إلى إعداد خاص بعزل Linux Endpoints.

عند عزل Linux Endpoint، تقدر تضبط خيار يسمح بإلغاء عزل الـ Agent تلقائياً لو فقد الاتصال بالـ Managing Server لمدة محددة.

المسار:

`Endpoints > Policy Management > Prevention > Profiles`

ثم:

`Linux Profiles > Agent Settings`

الفكرة إن الجهاز لو اتعزل وفقد الاتصال بسيرفر الإدارة، ممكن الإعداد ده يساعده يرجع يتصل بعد الفترة المحددة.

دي نقطة مهمة لأن العزل الكامل ممكن يمنع الجهاز من التواصل مع أنظمة الإدارة حسب إعدادات الاتصال.

## Endpoint Isolation

## What is Endpoint Isolation?
الـ **Isolate Endpoint** هو Response Action بيخلي الجهاز معزول عن باقي الشبكة لمنع انتشار الهجوم أو استمرار الاتصال بالـ Attacker.

مثلاً اكتشفت جهاز عليه Ransomware، وعايز تمنعه من:

- التواصل مع أجهزة الشبكة الداخلية.
- الاتصال بسيرفرات خارجية مش مسموح بيها.
- نشر Malware لأجهزة تانية.

بتنفذ Isolate Endpoint.

![image](assets/case-management-030.jpg)

## نقطة مهمة جداً: Cortex Connection
لما تعمل Isolate للجهاز، الجهاز بيكون معزول عن الشبكة، **لكن Cortex XDR Agent يقدر يفضل متصل بالـ Cortex Instance**.

ليه؟

علشان تقدر:

- تتابع حالة الجهاز.
- تبعت Response Actions إضافية.
- تستخدم Live Terminal.
- تلغي العزل بعد انتهاء التحقيق.

يعني Isolation مش معناه إن الجهاز فقد كل أنواع الاتصال؛ الـ Agent بيحتفظ بالاتصال اللازم بالإدارة.

**Network Isolation Concept**

**Isolated Endpoint**

Restricted Network Access

Agent Management Connection

**Cortex XDR Instance**

Agent can still communicate with Cortex

## How to Isolate an Endpoint?
من الـ Endpoint Shortcut Menu تقدر تختار Isolate.

بعد تنفيذ الـ Action بنجاح، الجهاز هيكون معزول عن الشبكة، مع استمرار اتصال الـ Agent بالـ Cortex Instance.

## 2. Allowing Processes on an Isolated Endpoint
السؤال: هل لما تعمل Isolation للجهاز، كل الـ Processes هتتمنع من الاتصال بالشبكة؟

مش بالضرورة.

Cortex بيسمح إنك تحدد **Allowed Processes** تقدر تتصل بعناوين IP محددة حتى أثناء عزل الجهاز.

الإعداد ده موجود في:

`Agent Settings Profile > Response Actions`

وتقدر تحدد لكل Entry:

- Process Name.
- Wildcard .
- IPv4 Address.
- IPv6 Address.

### Example
افترض إنك عزلت جهاز بسبب Malware، لكن محتاج تسمح لعملية معينة بالاتصال بسيرفر إداري محدد.

ممكن تعمل Allow Rule بالشكل ده:

| Process | Allowed IP |
| --- | --- |
| `company-agent.exe` | `192.168.1.10` |
| `backup*.exe` | `2001:db8::10` |

المعنى:

- `company-agent.exe` مسموح له بالاتصال بالـ IPv4 المحدد.
- `backup*.exe` بيسمح بمطابقة أسماء Processes باستخدام Wildcard، والاتصال بالـ IPv6 المحدد.

**Exam Tip:** Allowed Processes أثناء Isolation بتتحدد باستخدام Process Names + IPv4/IPv6 Addresses داخل Agent Settings Profile.

## 3. Canceling Endpoint Isolation
بعد ما تخلص التحقيق وتتأكد إن الجهاز آمن، تقدر تلغي الـ Isolation بطريقتين:

**Method 1: Action Center**

من Action Center اختار **Cancel Endpoint Isolation**.

الطريقة من خلال Cortex Management Console.

**Method 2: Cytool**

استخدم الأمر:

```txt
cytool isolate stop
```

Cytool command-line utility على الجهاز.

**احفظ الفرق:**

- Isolate = عزل الجهاز.
- `cytool isolate stop` = إلغاء العزل.
- Cancel Endpoint Isolation = نفس وظيفة إلغاء العزل من Action Center.

## 4. Live Terminal Response Action
## What is Live Terminal?
الـ **Live Terminal** عبارة عن Stateful Remote Connection بين Cortex XDR والـ Endpoint.

يعني الـ SOC Analyst يقدر يتصل بالجهاز عن بُعد وينفذ عمليات Investigation وResponse من غير ما يكون موجود فعلياً أمام الجهاز.

بيستخدم في حالتين:

1. **Investigation:** جمع معلومات وفهم طبيعة الهجوم.
2. **Response:** تنفيذ إجراءات تساعد في التعامل مع النشاط الخبيث.

![image](assets/case-management-031.jpg)

## Live Terminal has 4 Interfaces
![image](assets/case-management-032.jpg)

**1. Task Manager**

Process Management

إدارة ومراقبة الـ Processes على الجهاز.

![image](assets/case-management-033.jpg)

**2. File Explorer**

File Management

استعراض وإدارة الملفات والـ Folders عن بُعد.

![image](assets/case-management-034.jpg)

**3. Command Line**

Command Execution

تنفيذ أوامر وتطبيقات لا تعتمد على Web Interface أو التفاعل الرسومي.

![image](assets/case-management-035.jpg)

**4. Python**

Scripting

تنفيذ Python 3 Commands أو تشغيل Python Script بدون تثبيت Python على الجهاز.

## A. Task Manager
بيستخدم لإدارة الـ Processes الموجودة على Endpoint.

تقدر تعمل:

| Action | Meaning |
| --- | --- |
| Terminate | إيقاف Process |
| Suspend | تعليق Process مؤقتاً |
| Resume | استئناف Process متوقفة مؤقتاً |
| Get WildFire Verdict | معرفة Verdict الخاص بالملف من WildFire |
| Open Hash View | فتح معلومات الـ Hash |

### Flat View vs Tree View
في Task Manager عندك طريقتين لعرض الـ Processes:

![image](assets/case-management-036.jpg)

**Flat View**

عرض الـ Processes في قائمة مسطحة.

![image](assets/case-management-037.jpg)

**Tree View**

عرض العلاقة بين Parent وChild Processes.

التحويل بين العرضين بيتم من خلال **Tree Icon** الموجودة في Header الخاص بجدول الـ Processes.

### SOC Scenario
لقيت Process مشبوهة:

```txt
explorer.exe
    └── powershell.exe
          └── malware.exe
```

باستخدام Tree View تقدر تفهم العلاقة بين الـ Parent Process والـ Child Processes.

وده مفيد جداً في تحليل Process Execution واتباع الـ Attack Chain.

## B. File Explorer
بيوفر Remote File Management على الـ Endpoint.

من خلاله تقدر:

- استعراض Directories.
- إعادة تسمية الملفات (Rename).
- نقل الملفات (Move).
- حذف الملفات والـ Folders (Delete).

الـ Right Pane بيعرض Directory Tree، وتقدر تستخدم Shortcut Menu على الملف أو الـ Folder للوصول للإجراءات المتاحة.

### SOC Scenario
اكتشفت ملف مشبوه في:

```txt
C:\Users\User\AppData\Roaming\malware.exe
```

ممكن تستخدم File Explorer علشان تفحص مكان الملف وتدير الملف أو الـ Folder عن بُعد، وفقاً لصلاحياتك والإجراءات المتاحة.

## C. Command Line
بيسمح بتشغيل:

**Non-interactive, non-web interface applications or commands.**

يعني أوامر أو تطبيقات لا تعتمد على واجهة Web أو تفاعل رسومي.

مثلاً في Investigation ممكن تحتاج تستعلم عن إعدادات النظام أو تجمع معلومات باستخدام أوامر مناسبة لنظام التشغيل.

## D. Python
تقدر تستخدم Python 3 داخل Live Terminal بطريقتين:

1. تنفيذ Python Commands مباشرة.
2. تحميل وتشغيل Python Script File.

Important

حسب الدرس، مش محتاج تثبت Python على الـ Endpoint علشان تشغل Python Scripts من خلال Live Terminal.

كمان تقدر تحفظ **Session Report** في ملف Text لما تعمل Disconnect للـ Session.

### مقارنة الأربع Interfaces
| Interface | Main Purpose |
| --- | --- |
| Task Manager | Process Management |
| File Explorer | File and Folder Management |
| Command Line | Run OS Commands and Applications |
| Python | Execute Python 3 Commands and Scripts |

## 5. Disabling Endpoint Capabilities
دي من أخطر النقاط في الدرس.

Cortex بيسمح للـ Administrator إنه يعطل بعض قدرات الـ Endpoint، مثل:

- Live Terminal
- File Retrieval
- Script Execution

المسار:

`Inventory > Endpoints > All Endpoints`

بعد كده:

1. Right-click على Endpoint.
2. اختار `Endpoint Control`.
3. اختار `Disable Capabilities`.
4. حدد الـ Capability اللي عايز تعطلها.
5. اضغط `Set`.

![image](assets/case-management-038.jpg)

## Very Important: Irreversible Action
الدرس بيأكد إن تعطيل الـ Capabilities إجراء **Irreversible**.

يعني لو عطلت Capability، مش هتقدر ترجع تفعّلها من خلال نفس الإعدادات.

علشان تفعّلها تاني، لازم:

1. Uninstall Cortex XDR Agent.
2. Reinstall Cortex XDR Agent.

ليه Palo Alto عاملة كده؟

كإجراء أمني (Security Precaution)، علشان منع إعادة تفعيل القدرات الحساسة بطريقة غير مصرح بيها.

**Exam Warning**

Disable Capabilities ≠ Temporary Disable.

إعادة تفعيل Capability تتطلب Uninstall ثم Reinstall للـ Agent.

## 6. Automated Response Capabilities
Cortex بيدعم أتمتة بعض إجراءات الـ Endpoint Response.

الدرس ذكر 4 قدرات ممكن تعملها Automation:

1. **Isolating Endpoints:** عزل الأجهزة تلقائياً.
2. **Running Scripts:** تشغيل Scripts على الأجهزة.
3. **Conducting Forensics:** تنفيذ إجراءات جمع وتحليل الأدلة.
4. **Performing Malware Scans:** تشغيل Malware Scans تلقائياً.

### مثال SOC Automation
تخيل إن عندك Detection Rule بتكتشف Ransomware Activity.

ممكن تعمل Automated Response Workflow بالشكل ده:

## Advanced Response Actions

**Remediation **

## What is Remediation Suggestions?
الـ **Remediation Suggestions** هي إجراءات بيقترحها Cortex XDR علشان يساعدك تعكس (Revert) التغييرات اللي عملتها عمليات خبيثة على الجهاز.

مثلاً Malware عمل:

- تعديل أو حذف ملفات.
- تغيير Registry Keys.
- تشغيل Processes خبيثة.
- إجراء تغييرات على النظام.

Cortex ممكن يقترح إجراءات لإصلاح التغييرات دي بدلاً من إنك تنفذ كل حاجة يدوياً.

![image](assets/case-management-039.jpg)

[live.paloaltonetworks.com](https://live.paloaltonetworks.com/t5/cortex-xdr-discussions/cortex-xdr-is-unable-to-block-usb-viruses-the-reason-is-unknown/td-p/590161?utm_source=chatgpt.com)

## 2. Advanced Response Action Requirements
مش كل Response Actions متاحة لكل المستخدمين أو الأجهزة. فيه متطلبات لازم تتوفر.

## A. Authorization
بعض الإجراءات، خصوصاً Script Execution، محتاجة Roles بصلاحيات محددة.

أمثلة:

- Run High-Risk Scripts.
- Script Configuration.

يعني وجود صلاحية دخول للـ Cortex Console مش معناه إنك تقدر تنفذ كل Scripts.

## B. Additional Configuration
علشان تستخدم Remediation Suggestions لازم تفعّل:

**Enhanced Endpoint Data Collection**

السبب إن Cortex محتاج بيانات Endpoint إضافية علشان يقدر يحدد التغييرات اللي عملتها العمليات الخبيثة ويقترح طريقة عكسها.

## C. Operating System Support

Remediation Suggestions متاحة فقط على:

**Windows Endpoints**

مش متاحة على Linux أو macOS.

## 3. Where Can You Initiate Remediation Suggestions?
الدرس ذكر 3 أماكن تقدر تبدأ منها Remediation Suggestions:

![image](assets/case-management-040.jpg)

**1. Process Node – Right-click Menu**

تعمل Right-click على Process Node داخل Causality View وتختار Remediation Suggestions.

![image](assets/case-management-041.jpg)

**2. Causality View – Actions Menu**

تقدر تبدأ العملية من Actions Menu الموجودة داخل Causality View.

![image](assets/case-management-042.jpg)

**3. Case – Three-dot Menu**

تقدر تبدأ Remediation Suggestions من قائمة الـ Case.

## 4. Remediation Suggestions List
لما تبدأ Remediation Suggestions، Cortex بيفتح Dialog Box فيه Table بتعرض Malicious Process Events والإجراءات المقترحة لمعالجتها.

![image](assets/case-management-043.jpg)

[live.paloaltonetworks.com](https://live.paloaltonetworks.com/t5/cortex-xdr-discussions/cortex-xdr-is-unable-to-block-usb-viruses-the-reason-is-unknown/td-p/590161?utm_source=chatgpt.com)

فيه عمودين مهمين:

**Suggested Remediation**

بيوضح الإجراء اللي Cortex بيقترحه علشان يعكس التغيير الخبيث.

**Remediation Status**

بيوضح حالة تنفيذ الـ Remediation Action.

## 5. Types of Suggested Remediations
 4 أنواع أساسية:

## A. Delete, Restore, or Rename File
![image](assets/case-management-044.jpg)

**File Remediation**

- Delete File: حذف ملف خبيث.
- Restore File: استعادة ملف تم تغييره أو حذفه.
- Rename File: تغيير اسم الملف.

مثال:

Malware عدّل ملف مهم في Windows، وCortex اقترح Restore File لإرجاعه لحالته السابقة.

## B. Delete or Restore Registry Value
![image](assets/case-management-045.jpg)

**Registry Remediation**

- Delete Registry Value.
- Restore Registry Value.

مثال: Malware غيّر Registry Value علشان يعمل Persistence، وCortex يقترح حذف أو استعادة القيمة.

## C. Terminate Causality
![image](assets/case-management-046.jpg)

**Terminate Causality**

إنهاء الـ Causality المرتبطة بالعملية الخبيثة، بدلاً من التعامل مع كل Process بشكل منفصل.

## D. Manual Remediation
**Manual Remediation**

Cortex لا يستطيع تقديم Remediate Action تلقائي مناسب، وبالتالي يحتاج الـ Analyst ينفذ الإصلاح يدوياً.

## 6. How to Perform Remediation?
1. **Initiate Remediation Suggestions**
   

   من Process Node أو Causality View Actions أو Case Menu.
   

2. **Review the Remediation Suggestions List**
   

   راجع Malicious Process Events والإجراءات المقترحة.
   

3. **Select Suggested Remediation**
   

   اختار الإجراء المناسب من Suggested Remediation Column.
   

4. **Right-click → Remediate**
   

   اعمل Right-click على الإجراء المقترح واضغط Remediate.
   

5. **Check Remediation Status**
   

   راجع حالة تنفيذ الإجراء من Remediation Status Table.
   

SOC Best Practice

قبل تنفيذ أي Remediation، راجع الإجراء المقترح وتأثيره على الجهاز. مثلاً حذف Registry Value أو Restore File ممكن يؤثر على تطبيق أو خدمة مهمة.

## 7. Practical SOC Scenario
تخيل إن Cortex اكتشف Malware على جهاز `PC-FINANCE-01`.

الـ Malware عمل الآتي:

1. أنشأ ملف `malware.exe`.
2. غيّر Registry Value لتحقيق Persistence.
3. شغّل Processes إضافية.

Cortex قدم الاقتراحات التالية:

| Malicious Activity | Suggested Remediation |
| --- | --- |
| Malicious file | Delete File |
| Modified Registry | Restore Registry Value |
| Malicious process chain | Terminate Causality |

بعد التنفيذ تراجع Remediation Status علشان تعرف نتيجة الإجراءات.

مهم: تنفيذ Remediation لا يعني بالضرورة إن الجهاز أصبح Clean بالكامل؛ لازم تعمل Verification وتكمل Investigation.

**Scripts Library**

## Scripts Library
![image](assets/case-management-047.jpg)

[paloaltonetworks.com](https://www.paloaltonetworks.com/cortex/agentix?utm_source=chatgpt.com)

المسار:

`Investigation & Response > Response > Action Center > Agent Scripts Library`

دي مكتبة Scripts بتسمحلك بـ:

- تشغيل Scripts جاهزة من Palo Alto Networks.
- رفع Custom Python Scripts.
- تشغيل Script على Endpoint واحد أو مجموعة Endpoints.
- تعديل أو حذف Script.
- تحميل Source Code وScript Definition.

**معلومة مهمة للامتحان:**

- اللغة المدعومة في الدرس: **Python 3.7**.
- الـ Script Definition بيكون بصيغة **JSON**.
- لازم يكون عندك Role Permissions كافية لتشغيل Scripts على الأجهزة.

### Ready-to-use vs Custom Scripts
| النوع | المعنى |
| --- | --- |
| Ready-to-use | Scripts جاهزة من Palo Alto Networks |
| Custom | Scripts أنت بتكتبها وترفعها بنفسك |

عمود `Created By` بيوضح مين أنشأ الـ Script.

## 2. Input / Output Mapping
دي من أهم النقاط في الدرس.

Cortex بيقرأ الـ Python source code ويحدد:

1. **Entry Point:** اسم الـ Function اللي هيتم تشغيلها.
2. **Input Parameters:** البيانات اللي الـ Function محتاجاها.
3. **Output:** القيمة اللي الـ Function بترجعها باستخدام `return`.

مثال مبسط:

```txt
def ping(ip):    result = "Checking IP: " + ip    return result
```

Cortex هيحلل الكود ويستخرج:

| العنصر | القيمة |
| --- | --- |
| Entry Point | `ping` |
| Parameter | `ip` |
| Input Type | String |
| Example Input | `192.168.1.2` |
| Return Value | `Checking IP: 192.168.1.2` |

**خلي بالك من الفرق:**

- Input = البيانات اللي بتدخل للـ Script.
- Output = النتيجة اللي الـ Script بيرجعها.
- Entry Point = الـ Function اللي Cortex بيستدعيها.

## 3. Running Scripts – خطوات التشغيل
العملية بتتم في 6 خطوات:

1. **Step 1 – Run Script**
   

   من Scripts Library اعمل Right-click على الـ Script واختار `Run`.
   

![image](assets/case-management-048.jpg)

1. **Step 2 – Enter Input**
   

   أدخل الـ Parameters المطلوبة.
   

   

   مثال: `IP = 192.168.1.2`
   

![image](assets/case-management-049.jpg)

1. **Step 3 – Select Endpoints**
   

   اختار الأجهزة المستهدفة.
   

   

   Cortex هيسمح باختيار الأجهزة المتوافقة مع قيمة `Supported OS` المحددة للـ Script.
   

![image](assets/case-management-050.jpg)

1. **Step 4 – Review Selections**
   

   راجع الـ Script والـ Inputs والـ Target Endpoints، وبعدها اضغط `Run`.
   

![image](assets/case-management-051.jpg)

1. **Step 5 – Track Execution**
   

   افتح `Action Center > All Actions` وتابع عملية التنفيذ.
   

![image](assets/case-management-052.jpg)

1. **Step 6 – View Details**
   

   اعمل Right-click على عملية التنفيذ واختار `Additional data` علشان تشوف التفاصيل والنتائج.
   

![image](assets/case-management-053.jpg)

## 4. Tracking Script Execution
دي نقطة مهمة جداً في الـ SOC.

بعد تشغيل الـ Script، هتروح إلى:

`Action Center > All Actions`

دور على:

| Field | القيمة |
| --- | --- |
| Action Type | Endpoint Script Execution |
| Status | Completed Successfully |

لو عايز تفاصيل أكتر، اختار:

`Right-click > Additional data`

هتلاقي معلومات زي:

- Script Name
- Entry Point
- Action Parameters
- Return Value
- Execution results لكل Endpoint مستهدف

**مثال عملي:**

افترض إنك شغّلت Script على 3 أجهزة علشان تجمع معلومات عن IP معين.

**Execution Results – Example**

**PC-01**

Completed Successfully

IP checked

**PC-02**

Completed Successfully

IP checked

**PC-03**

Failed

Execution error

مثال توضيحي لنتائج التنفيذ، وليس بيانات حقيقية من Cortex.

**Enabling Cortex EDL Service**

الدرس ده بيتكلم عن واحدة من أهم وظائف الـ Threat Intelligence والـ Incident Response في Cortex، وهي **External Dynamic Lists (EDL)**.

الفكرة ببساطة: عندك IP أو Domain خبيث، تضيفه في Cortex EDL، وبعدها تقدر تخلي الـ Palo Alto Next-Generation Firewall يقرأ الـ List ويستخدمها في منع الاتصال بالعناوين دي.

## 1. What is an EDL?
**EDL = External Dynamic List**

هي Block List بتحتوي على Indicators خبيثة، وكل Entry بيكون في سطر منفصل.

Cortex بيوفر نوعين من الـ EDL:

**IP Address EDL**

IP addresses

```txt
185.220.101.1
45.155.205.233
103.75.201.10
```

**Domain EDL**

Domains / FQDNs

```txt
malicious-site.com
bad-domain.net
malware.example.com
```

**مين بيستهلك الـ EDL؟**

عادةً Palo Alto NGFW اللي بيشتغل بنظام PAN-OS.

![image](assets/case-management-054.jpg)

[linkedin.com](https://www.linkedin.com/pulse/palo-alto-external-dynamic-list-simplified-hemil-aquino-baulc?utm_source=chatgpt.com)

الـ Architecture ببساطة:

1. SOC Analyst يحدد Malicious IP أو Domain.
2. يضيف الـ Indicator إلى Cortex EDL.
3. Cortex يوفر القائمة من خلال HTTPS.
4. PAN-OS Firewall يسحب الـ EDL.
5. Firewall يستخدمها في Security Policy لمنع الاتصالات المطابقة.

مهم: إضافة IP إلى Cortex EDL لا تعني بالضرورة أنه اتعمله Block فوراً على الشبكة؛ لازم الـ Firewall يكون متصل بالقائمة ومُعدّ لاستخدامها في Blocking Policy.

## 2. Enabling EDL Service
![image](assets/case-management-055.jpg)

أول خطوة هي تفعيل الخدمة Global مرة واحدة.

المسار:

`Settings > Configurations > Integrations > External Dynamic List Integration`

هتلاقي الإعدادات التالية:

| Setting | الوظيفة |
| --- | --- |
| Authentication Settings | إعدادات Authentication للاتصال بالخدمة |
| Enable/Disable | تشغيل أو إيقاف EDL Service |
| EDL URLs | روابط قوائم IP وDomains |

### EDL URLs
Cortex بيقدم رابطين:

- IP Address EDL
- Domain Name EDL

مثال على شكل IP EDL URL:

```txt
https://edl<subdomain>.xdr<region>.paloaltonetworks.com/block_list?type=ip
```

لاحظ إن `type=ip` معناها إن الرابط خاص بقائمة عناوين IP.

**Exam Tip:** مكان التفعيل الأساسي هو:

`Settings > Configurations > Integrations > External Dynamic List Integration`

## 3. Adding IP Addresses and Domains to EDL
الدرس بيذكر أربع طرق لإضافة IP إلى الـ EDL.

Method 1

**Action Center > External Dynamic List**

![image](assets/case-management-056.jpg)

تقدر تضيف Indicators من صفحة External Dynamic List داخل Action Center.

Method 2

**Action Center > New Action > Add to EDL**

![image](assets/case-management-057.jpg)

تبدأ Action جديدة وتختار Add to EDL.

Method 3

**Cortex Copilot**

![image](assets/case-management-058.jpg)

تبحث عن IP Address باستخدام Copilot وبعدها تضيفه إلى EDL.

Method 4

**Actions Menu within IP View**

![image](assets/case-management-059.jpg)

تفتح IP View وتستخدم قائمة Actions لإضافة الـ IP.

### مثال عملي من منظور SOC
افترض إن عندك Incident فيه:

```txt
Source IP: 192.168.1.50
Destination IP: 185.220.101.1
```

بعد التحقيق تأكدت إن Destination IP خبيث.

تقدر تعمل:

1. افتح IP View للعنوان المشبوه.
2. افتح Actions Menu.
3. اختار Add to EDL.
4. أضفه إلى IP Address List.
5. تأكد من ظهوره داخل External Dynamic List.
6. تأكد إن الـ Firewall بيستخدم القائمة في Policy مناسبة.

![image](assets/case-management-060.jpg)

## 4. Managing EDL Lists
بعد إضافة Indicators من أي مكان في Cortex، كل الإدخالات بتظهر في مكان مركزي.

المسار:

`Investigation & Response > Response > Action Center > Currently Applied Actions > External Dynamic List`

![image](assets/case-management-061.jpg)

من الصفحة دي تقدر تعمل:

- **View:** عرض الـ IPs والـ Domains الموجودة.
- **Search:** البحث عن Indicator معين.
- **Delete:** حذف Indicator.
- **Bulk Delete:** حذف مجموعة Indicators مرة واحدة.

لحذف Indicator:

1. اعمل Right-click على IP أو Domain.
2. اختار `Delete`.

ولو عايز تحذف أكتر من Entry، اعمل Multi-select واستخدم Bulk Delete.

**نقطة مهمة:** حذف Indicator من Cortex EDL معناه إنه اتشال من القائمة، لكن لازم تتأكد من تحديث الـ Firewall للقائمة ومراجعة الـ Policies المرتبطة بيها.

## 5. EDL vs IOC vs Security Policy
دي مقارنة مهمة علشان تفهم مكان EDL في الـ SOC Workflow.

| المصطلح | الوظيفة |
| --- | --- |
| IOC | Indicator of Compromise، مثل IP أو Domain مشبوه |
| EDL | قائمة مركزية للـ Indicators |
| Security Policy | القاعدة اللي بتحدد السماح أو المنع |
| NGFW | الجهاز اللي يطبق الـ Security Policy |

مثال:

- IOC: `malicious-site.com`
- EDL: تحتوي على `malicious-site.com`
- Firewall Policy: تمنع الوصول إلى الـ Domain الموجود في EDL.

يعني الـ EDL بتوفر البيانات، والـ Security Policy هي اللي بتحدد الإجراء.

**Exclusions and Exceptions**

**Exceptions Configuration**

## Exceptions Configuration
المسار:

`Settings > Exceptions Configuration`

دي الصفحة المركزية اللي تقدر من خلالها تشوف وتدير أنواع مختلفة من الـ Exceptions:

- Issue Exclusions
- Rule Suppressions
- Disabled Rules

[Solved: LIVEcommunity - Cortex XDR-File hash Allow/Block on specific endpoint - LIVEcommunity - 460036](https://images.openai.com/static-rsc-4/0XKWnEIAubaE4A220wFwWLHPgqTGeeR5EE-S6NJOdcdUr_gH-Pf2x5xhQUVG9AcEXLg_LK94C2T_uyP2lDUgrbJRJLie_mDQi83pm_K5lfGqSxFh_8hNc2UsUO8mNfg86e0DyC7B2kK8QVp1qvzBMq8YLGLJCwMBBE6Aq2kQGhs?purpose=inline)

[live.paloaltonetworks.com](https://live.paloaltonetworks.com/t5/cortex-xdr-discussions/cortex-xdr-file-hash-allow-block-on-specific-endpoint/td-p/460036?utm_source=chatgpt.com)

الفرق بينهم:

| النوع | الوظيفة |
| --- | --- |
| Issue Exclusions | استبعاد Issues من التحقيق |
| Rule Suppressions | منع أو Suppress التنبيهات الناتجة عن Rules |
| Disabled Rules | تعطيل Detection Rules |

## 2. Issue Exclusion Rules
**Issue Exclusion Rule** هي Rule بتستخدمها لاستبعاد Issues من Cortex وفقاً لمعايير محددة.

مثلاً:

عندك Detection بيتكرر على جهاز معين، وبعد التحقيق اكتشفت إن النشاط طبيعي ومصرّح به.

بدل ما تفضل تتعامل مع نفس الـ Issue كل مرة، ممكن تعمل Exclusion Rule بحيث تستبعد الـ Issues المطابقة للمعايير المحددة.

## 3. Individual Issue Exclusion vs Exclusion Rule
دي أهم نقطة في الجزء اللي بعته.

فيه طريقتين لاستبعاد Issue:

**Method 1 – Individual Issue Exclusion**

Single Issue

المسار:

`Issues View > Right-click Issue > Manage Issue > Exclude Issue`

![image](assets/case-management-062.jpg)

- بيستبعد الـ Issue المحدد فقط.
- مش بيظهر كـ Exclusion Rule.
- مش بيأثر على Issues تانية حتى لو مشابهة.
  

  **Method 2 – Issue Exclusion Rule**
  

  

  Rule-based
  

- بتنشئ Rule للاستبعاد.
- بتطبق على Issues المطابقة لشروط الـ Rule.
- تقدر تشوفها وتديرها من Exceptions Configuration.

### مثال عملي SOC
افترض إن Cortex بيولد نفس Detection على جهاز:

`FINANCE-PC-01`

بعد التحقيق اكتشفت إن النشاط طبيعي.

| السيناريو | الاختيار |
| --- | --- |
| عايز تستبعد Issue واحد فقط | Exclude Issue |
| عايز تستبعد Issues مطابقة لشروط معينة | Issue Exclusion Rule |

**خلي بالك:** استبعاد Issue مش معناه إنك عملت Block للـ Malware أو إنك عطّلت الحماية. أنت بتتحكم في ظهور الـ Issue ومعالجته داخل Cortex.

**Issue Exclusions vs Exceptions**

## Issue Exclusions vs Exceptions
أهم فرق :

![image](assets/case-management-063.jpg)

### مثال عملي
عندك Application شرعي بيعمل Behavior معين، وCortex بيعتبره Malware.

**الحل الأول: Exclusion**

تخلي الحماية شغالة، لكن تمنع ظهور Issues الناتجة عن Detection معين.

**الحل الثاني: Exception**

تعطّل Protection Module معين علشان التطبيق يشتغل بدون تعارض.

لكن هنا أنت قللت الحماية فعلياً.

**احفظ الجملة دي للامتحان:**

- Exclusion = Stop generating issues, keep protection.
- Exception = Disable protection itself.

## 2. What are Exceptions Profiles?
هي Profiles بتسمح لك بتخصيص إعدادات الحماية على Endpoints عن طريق إنشاء Exceptions.

بتستخدمها في حالات زي:

- Application Compatibility Issues.
- Application Crashes.
- False Positives الناتجة عن Protection Modules.
- تعارض تطبيق معين مع الحماية.

مثال من :

لو عندك Application بيعمل Crash بسبب `Child Process Protection`، ممكن تعمل Exception لتعطيل الحماية المحددة للعملية دي.

### Supported Operating Systems
Exceptions Profiles يمكن إنشاؤها للأجهزة التي تعمل بأنظمة:

- Windows
- macOS
- Linux

بعد إنشاء Exception، تقدر تربطها بـ **Policy Rule** علشان تتطبق على الأجهزة المستهدفة.

## 3. Types of Exceptions
الدرس بيذكر أنواع متعددة، ومهم تعرف كل نوع بيعطل إيه بالضبط.

| Exception Type | الوظيفة |
| --- | --- |
| Process Exception | تعطيل Exploit وMalware Protection Modules لعملية محددة |
| Support Exception | تغييرات مؤقتة يقدمها Palo Alto Support لعميل معين |
| BTP Rule Exception | تعطيل BTP Rule محددة |
| Local Analysis Rules Exception | تعطيل Local Analysis Rules المرتبطة بـ Issue محددة |
| Advanced Analysis Exception | تعطيل EPM بعد تحليل Memory Dump وإصدار Verdict مناسب |
| Digital Signer Exception | إزالة Signer غير موثوق من Block List للسماح بتشغيل الملفات الموقعة به |
| Network Packet Inspection Engine Exception | تعطيل Network Packet Inspection Rule محددة |
| Credential Gathering Protection Rule Exception | تعطيل Rule خاصة بحماية Credential Gathering عبر كل العمليات |
| Anti-Webshell Protection Rule Exception | تعطيل Anti-Webshell Rule عبر كل العمليات |
| Financial Malware Threat Protection Rule Exception | تعطيل Rule الخاصة بحماية Financial Malware |
| In-Process Shellcode Protection Rule Exception | تعطيل Rule الخاصة بـ In-Process Shellcode |
| Malicious Device Prevention | استثناء متعلق بحماية الجهاز من توصيل أجهزة يحتمل أن تكون خبيثة |

**ملاحظة مهمة:** الدرس يذكر أن Exceptions يمكنها تعطيل Protections فقط، وليس تفعيلها.

## 4. Process Exceptions
ده نوع مهم جداً لأنه بيتعامل مع Process محددة.

المسار:

`Settings > Exceptions Configuration > Legacy Agent Exceptions`

خطوات الإنشاء:

1. اضغط `Add Rule`.
2. اكتب اسم الـ Rule.
3. اختار Platform.
4. افتح `Exceptions`.
5. اختار `Process Exceptions`.
6. حدد الـ Protection Modules المطلوب تعطيلها.
7. احفظ الـ Rule.

![image](assets/case-management-064.jpg)

### EPM vs MPM
| الاختصار | المعنى |
| --- | --- |
| EPM | Exploit Protection Modules |
| MPM | Malware Protection Modules |

في Process Exception عندك اختيارات مهمة:

- **Select All:** تعطيل كل EPMs وMPMs المحددة في القائمة.
- **Disable Injection:** تعطيل كل EPMs.

Exam Tip

لو السؤال بيقول: How can you disable all EPMs only?

الإجابة: **Check the Disable Injection box.**

## 5. Support Exceptions
الـ Support Exceptions مختلفة عن Process Exceptions.

دي بيعملها فريق Palo Alto Networks Support لعميل محدد، علشان يتعامل مع مشكلة مؤقتة أو يعدل إعدادات Protection Module معينة.

### طريقة إنشائها
مش بتتعمل مباشرة من Cortex Console.

الـ Workflow:

1. العميل يواجه مشكلة في Protection Module.
2. يتواصل مع Palo Alto Networks Support.
3. فريق Support ينشئ Support Exception.
4. الفريق يوفر ملف JSON يحتوي على Configuration Changes.
5. العميل يعمل Import للملف يدوياً إلى Cortex.

### نقطة مهمة: Exception Precedence
الدرس بيقول إن Administrator-defined Exceptions عادةً بتكون لها أولوية على Support Exceptions.

يعني لو عندك Exception أنت أنشأتها وبتتعارض مع Support Exception، ممكن الـ Support Exception يتم حجب تأثيرها بسبب الـ Exception الموجودة.

الحل: راجع الـ Exceptions القديمة، واحذفها أو عطّلها لو بتتعارض مع Support Exception.

## 6. Other Exception Types
بعض أنواع Exceptions لا يتم إنشاؤها مباشرة من داخل الـ Profile باستخدام Add أو Create.

بدلاً من ذلك، يتم إنشاؤها من أماكن أخرى حسب نوع الـ Alert.

| Issue Type | كيفية إنشاء Exception |
| --- | --- |
| Malware Issue | من Right-click على الـ Issue |
| Exploit Issue | Advanced Analysis Exception يمكن إنشاؤها تلقائياً عند تفعيل Advanced Analysis وبعد نتيجة التحليل المناسبة |

خلي بالك: مش كل Exception لازم تنشئها بنفسك من Exceptions Profile.

## 7. Advanced Analysis
دي من أهم أجزاء الدرس.

**Advanced Analysis** هي عملية تحليل Memory Dumps في Cloud-based Dump Analysis Service.

الفكرة:

لما Exploit Protection تمنع Process بسبب نشاط مشبوه، Cortex ممكن يجمع Memory Dump ويرفعه للسحابة لتحليله.

بعد التحليل، الخدمة ترجع Verdict.

![image](assets/case-management-065.jpg)

### Dump Analysis Verdicts
عندنا 3 نتائج محتملة:

Malware

**Confirmed Threat**

الملف أو النشاط خبيث حسب نتيجة التحليل.

Benign

**Likely False Positive**

التحليل يشير إلى أن عملية المنع كانت غالباً False Positive.

في الحالة دي يتم إنشاء Advanced Analysis Exception لتعطيل الـ EPM الذي أنهى العملية.

Inconclusive

**Further Investigation**

النتيجة غير حاسمة وتحتاج مزيداً من التحقيق من Research Team.

**احفظ العلاقة دي:**

`Benign Verdict → Advanced Analysis Exception → Disable the EPM that terminated the process`

مش كل Verdict بيعمل Exception؛ النقطة المحددة في الدرس هي نتيجة Benign.

## 8. Configuring Advanced Analysis
علشان تستخدم Advanced Analysis لازم تفعل الإعدادات في مكانين مختلفين.

**1. Global Settings**

المسار:

`Settings > Configurations > General > Agent Configuration`

الوظيفة:

السماح لـ Cortex XDR Instances بالاتصال بخدمة Cloud-based Dump Analysis.

**2. Agent Settings Profile**

هنا بتحدد:

- Memory Dump File Size.
- Automatic Upload of Dump Files.
- إعدادات رفع Memory Dumps من Agents إلى Cortex.

![image](assets/case-management-066.jpg)

**Exam Tip:** لو السؤال بيسأل عن مكان إعداد الاتصال بخدمة Cloud Dump Analysis، الإجابة Global Agent Configuration. ولو بيسأل عن حجم Memory Dump وAutomatic Upload، الإجابة Agent Settings Profile.

**Issue Exceptions**

## Issue Table Information
لما تعمل Issue Exception، جدول الـ Issues بيعرض معلومات تساعدك تحدد نوع الـ Exception اللي هتعمله، ومنها:

- **Issue Name:** اسم الـ Issue.
- **Platform:** نظام التشغيل، زي Windows أو Linux أو macOS.
- **Issue ID:** رقم تعريف الـ Issue.
- **Rule Name:** اسم الـ Rule اللي تسببت في ظهور الـ Issue.
- **Signer Issue Data:** بيانات الـ Signer المرتبطة بالـ Issue.

## 2. Viewing Profile Exceptions
علشان تشوف أو تعدّل الـ Exceptions اللي أنشأتها داخل Profile:

`Inventory > Endpoints > Policy Management > Prevention > Profiles`

الخطوات:

1. افتح Profiles.
2. حدد الـ OS المرتبط بالـ Profile، مثل Windows.
3. اعمل Right-click على الـ Profile.
4. اختار View أو Edit لمراجعة خصائص الـ Exception.

## 3. الفرق بين Issue Exception و Exclude Issue
![image](assets/case-management-067.jpg)

### مثال عملي في SOC
افترض إن عندك برنامج داخلي بيعمل Activity متكرر، وCortex بيطلع Issue كل مرة بسبب Rule معينة.

- لو استخدمت **Issue Exception**: الـ Agent نفسه هيتوقف عن توليد الـ Issue دي.
- لو استخدمت **Exclude Issue**: الـ Agent هيستمر في إرسال الـ Issue، لكن الـ Console مش هيعرضها في جدول Issues.

**نقطة مهمة:** اختفاء الـ Issue من الـ Dashboard مش معناه إن النشاط نفسه اتوقف أو إن الـ Detection اتعطّل.

## 4. Query Builder
حتى لو عملت Exclude Issue، تقدر تبحث عن البيانات المرتبطة بالـ Issues المستبعدة باستخدام **Query Builder**.

يعني تقدر تراجع البيانات وتعمل Investigation حتى لو الـ Issue مش ظاهرة في Issues Table.

## Exam Cheat Sheet
| Comparison | Issue Exception | Exclude Issue |
| --- | --- | --- |
| التنفيذ | Cortex XDR Agent | Management Console |
| الـ Agent يولّد Issue؟ | لا | نعم |
| الـ Issue يتم إرسالها؟ | لا | نعم |
| تظهر في Issues Table؟ | لا | لا |
| Query Builder | حسب البيانات المتاحة | يمكن البحث عن بياناتها المستبعدة |

**Global Exceptions**

## What are Global Exceptions?
الـ **Global Exception** هو Exception بيتطبق بشكل تلقائي على **جميع الـ Endpoints**، بدون الحاجة إنك تربطه بـ Policy Rule معينة أو تعمل تخصيص لكل Endpoint.

يعني لو عندك 100 Endpoint، وعملت Global Exception، فالـ Exception ده هيأثر على الـ 100 جهاز.

**Global Exception**

![image](assets/case-management-068.jpg)

## 2. Global Exception Management
Cortex بيوفر مكان مركزي لإدارة Global Endpoint Policy Exceptions.

المسار:

`Settings > Exception Configurations > Disable Prevention Rules`

من هنا تقدر تدير الـ Global Exceptions وتتحكم في Prevention Rules اللي عايز تعملها Disable.

**مهم:** تعطيل Prevention Rule ممكن يقلل مستوى الحماية، فلازم تتأكد إن الاستثناء مطلوب فعلًا.

## 3. Applying Exceptions by Policy Rules
فيه طريقة تانية لتطبيق Exceptions، وهي من خلال Exception Profiles وربطها بالـ Policy Rules.

المسار:

`Inventory > Endpoints > Policy Management > Prevention > Profiles`

هنا تقدر تختار Exception Profile وتطبقه على Endpoints معينة بناءً على الـ Policy Rules المطبقة عليها.

مثال عملي:

عندك شركة فيها:

- 20 جهاز IT.
- 50 جهاز Finance.
- 30 جهاز HR.

لو فيه Software خاص بقسم Finance بيعمل False Positive، ممكن تستخدم Exception Profile وتربطه بالـ Policy Rule الخاصة بأجهزة Finance فقط، بدل ما تعمل Global Exception يؤثر على كل الشركة.

**Policy-based Exceptions**

![image](assets/case-management-069.jpg)

## 4. Aggregation of Exceptions
دي نقطة مهمة في الدرس.

Cortex بيجمع نوعين من Exceptions علشان يحدد إجمالي الاستثناءات المطبقة على كل Endpoint:

1. **Global Exceptions:** الاستثناءات المطبقة على جميع الأجهزة.
2. **Profile Exceptions:** الاستثناءات المطبقة من خلال Policy Rules.

يعني الـ Endpoint ممكن يكون عليه Global Exception وفي نفس الوقت Profile Exception.

الـ Effective Exceptions النهائية بتكون ناتجة عن تجميع الاتنين.

## 5. مقارنة مهمة للامتحان
| Feature | Global Exception | Profile Exception |
| --- | --- | --- |
| Scope | All Endpoints | Specific Endpoints |
| Application | Unconditional | Based on Policy Rules |
| Management | Central location | Prevention Profiles |
| Granularity | أقل | أعلى |
| Aggregation | Included | Included |

Exam Cheat Sheet

- Global Exception = Applies unconditionally to all endpoints.
- Global management = `Settings > Exception Configurations`.
- Global Disable Prevention Rules = من نفس صفحة الإعدادات.
- Profile Exceptions = `Inventory > Endpoints > Policy Management > Prevention > Profiles`.
- Global + Profile Exceptions = Aggregated into the total exceptions applied to endpoints.

**Integrated Analysis**

**Issues vs Logs**

## Issues vs Logs
Cortex بيستقبل نوعين أساسيين من البيانات:

## A. Issues
الـ Issue عبارة عن Detection أو Alert بيتم إنشاؤه لما Cortex يكتشف نشاط مشبوه.

خصائصها:

- بتتولد بسرعة (Instantly).
- بتترفع فورًا إلى Cortex Instance.
- بتحتوي على معلومات أساسية زي Timestamp وSeverity وIssue Name.
- مش بالضرورة تحتوي على كل تفاصيل نشاط الـ Process.

مثال:

```txt
Issue Name: Suspicious PowerShell Execution
Severity: High
Timestamp: 10:30:15
Host: WIN-01
```

الـ Issue بتقولك إن فيه نشاط مشبوه، لكن ممكن متعرفكش كل العمليات اللي حصلت قبله وبعده.

## B. Logs
الـ Logs بتحتوي على تفاصيل الأنشطة اللي بتحصل على الجهاز أو الشبكة.

خصائصها:

- ممكن تكون Security-related أو عادية.
- بتترفع بشكل دوري (Periodically).
- بتحتوي على تفاصيل أكتر عن سلوك الـ Endpoint.
- لوحدها ممكن متكونش كافية لتحديد الهجوم.

أمثلة:

- Enhanced Endpoint Data.
- Firewall Traffic Logs.
- Authentication Logs.

ممكن تبحث في البيانات باستخدام:

- XQL (XDR Query Language).
- Query Builder.
- Cortex Correlation Rules.

## 2. What is Log Stitching?
Core Concept

**Log Stitching = Correlating Issues with Logs.**

يعني Cortex بياخد الـ Issue ويربطها بالـ Logs المرتبطة بيها، وينتج حاجة اسمها **Stitched Issue**.

الهدف إن الـ Issue تتحول من مجرد Alert بمعلومات محدودة إلى Enhanced Issue فيها تفاصيل أكتر عن الهجوم.

**Before Log Stitching**

**Suspicious PowerShell Execution**

Timestamp: 10:30:15

Severity: High

Limited detection details

Endpoint Logs

- Process creation
- File operations
- Network connections
- Registry operations

Log Stitching

**After Log Stitching**

**Enhanced / Stitched Issue**

- Detection details
- Process execution chain
- File and registry activity
- Network activity
- Attack timeline

### What does Log Stitching provide?
**1. Causality Chains**

بتوضح العلاقة بين الـ Processes والـ Resources في شكل Hierarchical Causal Graph.

مثال:

```txt
WINWORD.EXE
    |
    └── powershell.exe
            |
            └── cmd.exe
                  |
                  └── malicious.exe
                         |
                         └── Network Connection
```

ده بيساعدك تعرف الـ Parent Process والـ Child Processes وتحدد بداية الهجوم.

**2. Timelines**

بتعرض ترتيب الأحداث زمنيًا، وبتساعدك تفهم الهجوم حصل إزاي ومتى.

## 3. Enhanced Endpoint Data Collection (EED)
دي من أهم النقاط في الدرس.

الـ Cortex XDR Pro Endpoint Agent بيجمع Enhanced Endpoint Data (EED) من الأجهزة.

الـ Agent بيعمل العمليات دي باستمرار:

1. OS Monitoring.
2. Data Sampling.
3. Data Collection and Local Saving.
4. Data Compression.
5. Data Uploading.

Important Exam Fact

الـ EED Logs بترتفع إلى Cortex Instance كل **5 minutes**.

### What Data Is Collected?
فيه نوعين أساسيين:

**A. Process Operations**

بتسجل التفاعلات مع موارد نظام التشغيل:

| Activity | Example |
| --- | --- |
| File | File Read / Write |
| Process | Child Process Creation |
| Registry | Registry Operations |
| Resources | Process-resource interactions |

**B. Network Operations**

بتسجل أنشطة الشبكة على الـ Endpoint:

| Event | Meaning |
| --- | --- |
| Accept | استقبال اتصال |
| Connect | محاولة إنشاء اتصال |
| Listen | Process بيستمع على Port |
| Failed Connection | اتصال فشل |

كمان بتسجل Source/Destination IPs والـ Ports.

### How to Enable EED Collection?
من خلال Agent Settings Profile:

`Settings > Profiles > Agent Settings`

داخل قسم **XDR Pro Endpoints** تقدر تتحكم في Enhanced Endpoint Data Collection حسب إعدادات الـ Profile.

## 4. Extended Threat Hunting Data (XTH)
فيه فرق بين EED العادي وExtended Threat Hunting Data.

بشكل افتراضي، الـ Cortex XDR Pro per Endpoint License بيطبق Limits على بعض أنواع Network وFile وRegistry Logs.

لو محتاج بيانات إضافية، فيه Add-on اسمه:

**Extended Threat Hunting (XTH)**

| Platform | Additional data collected |
| --- | --- |
| Windows | RPC Calls, System Calls, Event Logs |
| macOS | File Activity, Event Logs |
| Linux | File Activity, Event Logs |

**Exam Tip:** XTH مش هو نفسه EED؛ هو Add-on بيوسع قدرات جمع البيانات.

## 5. How to Identify Stitched Issues?
من خلال Issues Table تقدر تراجع Causality Attributes.

أهم الحقول:

- **CGO Name:** Causality Group Owner Name.
- **CGO Signer:** Signer الخاص بالـ Causality Group Owner.
- **CID:** Causality ID.

أي Causality-related attribute غير فارغ (Non-blank) يعتبر مؤشر إن الـ Issue اتعمل لها Stitching.

**Important distinction**

**Non-blank Causality Attribute**

Indicates the issue has been stitched.

**Green Dot**

Indicates eligibility for Causality View analysis, NOT stitching status.

خلي بالك من النقطة دي؛ ممكن تيجي في الامتحان كسؤال مباشر.

## 6. Stitched Issue Actions
لما يكون عندك Stitched Issue، هتلاقي Action مهمين:

![image](assets/case-management-070.jpg)

**Open Card**

- بيفتح Causality View.
- بيعرض Process Execution Chain بالكامل.
- بيساعدك تتبع الـ Parent وChild Processes.

![image](assets/case-management-071.jpg)

**Open Timeline**

- بيفتح Timeline View.
- بيعرض مراحل الهجوم زمنيًا.
- بيعرض كل الـ Issues، حتى Informational Severity.

### Open Card with Non-Stitched Issues
الـ Open Card ممكن يكون متاح حتى مع بعض Non-Stitched Issues اللي أنشأها XDR Agent، لكن التحليل بيكون محدود.

مثلاً مش هتقدر تشوف كل الـ Processes المشاركة في الهجوم.

وده ممكن يحصل لما Enhanced Endpoint Data Uploads تكون Disabled.

أما Issues اللي أنشأتها External Applications، فالـ Actions دي بتكون Disabled حسب الدرس.

## 7. Checking Stitching Status – Debug Issue
لو عايز تتأكد هل الـ Issue اتعمل لها Stitching ولا لأ، تقدر تراجع JSON Attributes الخاصة بيها.

الخطوات:

1. افتح Issues Table.
2. اضغط `Alt + Right-click` على الـ Issue في Windows.
3. اختار **Debug Issue**.
4. راجع الـ JSON Attributes.

على Mac استخدم `Option + Right-click`.

فيه حقلين مهمين جدًا:

**A. matching\_status**

بيوضح حالة Correlation بين الـ Issue والـ Enhanced Endpoint Data.

يعني هل Cortex قدر يربط الـ Issue بالـ EED Logs؟

**B. agent\_data\_collection\_status**

بيوضح هل Enhanced Endpoint Data Collection كانت Enabled وقت إنشاء الـ Issue على الـ Endpoint أم لا.

**Debug Issue – Key Attributes**

matching\_status

Correlation status between the issue and enhanced endpoint data.

agent\_data\_collection\_status

Indicates whether EED upload was enabled when the issue was created.

## 8. SOC Practical Scenario
تخيل إن Cortex XDR اكتشف:

```txt
Issue: Suspicious PowerShell Execution
Host: WIN-CLIENT-01
Severity: High
```

كـ SOC Analyst، هتبدأ التحقيق:

1. افتح الـ Issue.
2. تأكد من وجود Causality Attributes.
3. استخدم Open Card لمراجعة Process Chain.
4. استخدم Open Timeline لفهم ترتيب الأحداث.
5. راجع Network Operations لمعرفة هل PowerShell اتصل بـ External IP.
6. راجع File Operations لمعرفة هل أنشأ ملفات مشبوهة.

مثلاً تكتشف:

```txt
WINWORD.EXE
    |
    └── powershell.exe
            |
            └── Downloaded payload
                    |
                    └── Connected to 185.x.x.x
```

دلوقتي عندك Context أكبر بكتير من مجرد Alert، وتقدر تحدد Attack Path بشكل أفضل

**Analytics  **

Cortex يعتمد فقط على Rules ثابتة أو Signatures معروفة، بيتعلم السلوك الطبيعي للـ Users والـ Endpoints والـ Network، وبعد كده يكتشف أي نشاط خارج عن الطبيعي.

## 1. What is Cortex Analytics Engine?
**Cortex Analytics Engine (CAE)** هو محرك تحليل سلوكي بيكتشف التهديدات المخفية، خصوصًا الـ Post-Intrusion Threats.

يعني المهاجم ممكن يكون نجح بالفعل في دخول الشبكة، لكن CAE يقدر يكتشف أنشطة غير طبيعية بتحصل بعد الاختراق.

مثال:

- User بيدخل على 5 Servers يوميًا.
- فجأة بدأ يدخل على 50 Server.
- Cortex يلاحظ التغيير غير الطبيعي ويرفع Analytics Issue.

الـ CAE مش بيكتشف الهجوم لمجرد إن النشاط جديد، لكنه بيقارن النشاط بالـ Baseline الطبيعي للبيئة.

## 2. Behavioral Analytics – How It Works
العملية بتتم في مرحلتين أساسيتين:

Phase 1

**Learning Normal Behavior (Profiling)**

Cortex يستخدم Machine Learning علشان يتعلم السلوك الطبيعي للـ Users والـ Endpoints والـ Network.

**Build Behavioral Baselines**

Phase 2

**Comparing Activities to Normal Behavior**

Cortex يقارن الأنشطة الحالية بالـ Baseline ويبحث عن Anomalies.

**Detect Behavioral Anomalies**

**Raise Analytics Issue**

## Phase 1: Learning Normal Behavior
الـ Analytics Engine بيستخدم Machine Learning علشان يتعلم الـ Normal Behavior للكيانات المختلفة:

- Users
- Endpoints
- Networks

السلوك الطبيعي ده اسمه **Baseline**.

عملية بناء الـ Baseline اسمها **Profiling**.

### What is Unsupervised Machine Learning?
الدرس بيذكر إن CAE بيستخدم Unsupervised Machine Learning.

معناها إن النظام بيتعلم الأنماط من البيانات بدون ما نحتاج نعمل Label مسبق لكل Activity ونقول له دي Normal ودي Malicious.

مثال:

بدل ما نقول للنظام يدويًا إن User معين المفروض يتصل بـ 3 Servers، هو بيحلل النشاط التاريخي ويتعلم النمط المعتاد.

Exam Focus

- Baseline = Normal Behavior.
- Profiling = Learning and establishing baselines.
- Machine Learning Type = Unsupervised Machine Learning.

## Phase 2: Comparing Activities
بعد ما النظام يتعلم السلوك الطبيعي، بيبدأ يقارن الأنشطة الجديدة بالـ Baseline.

لو اكتشف Anomaly أو نشاط مشبوه، ممكن يرفع Analytics Issue.

أمثلة:

- Increased Connection Rates.
- Increased Failed Connections.
- Port Scanning.
- Unexpected Connectivity Patterns.

**مهم:** Anomaly مش معناها بالضرورة Attack؛ لكنها مؤشر محتاج Investigation.

## 3. MITRE ATT&CK Tactics
الـ Analytics Engine بيكتشف أنشطة مرتبطة بتكتيكات MITRE ATT&CK.

خلينا نفهم أهم الـ Tactics المذكورة في الدرس:

![image](assets/case-management-072.jpg)

**1. Execution**

المهاجم بيشغّل Malicious Code على جهاز محلي أو Remote Endpoint بعد الوصول للنظام.

مثال: PowerShell أو CMD لتشغيل Payload.

![image](assets/case-management-073.jpg)

**2. Persistence**

المهاجم بيحاول يحافظ على الوصول للنظام حتى بعد Restart أو Logout.

مثال: Scheduled Tasks أو Registry Run Keys.

![image](assets/case-management-074.jpg)

**3. Discovery**

المهاجم بيجمع معلومات عن البيئة الداخلية بعد Initial Access.

مثال: Network Scanning أو اكتشاف الأجهزة والـ Users.

![image](assets/case-management-075.jpg)

**4. Lateral Movement**

المهاجم بيتحرك من جهاز لجهاز داخل الشبكة للوصول إلى أنظمة وبيانات إضافية.

مثال: RDP أو SMB أو SSH باستخدام Credentials مسروقة.

![image](assets/case-management-076.jpg)

**5. Command and Control (C2)**

المهاجم بيتواصل مع الجهاز المخترق عن بُعد علشان يرسل أوامر ويستقبل بيانات.

مثال: Malware بيتصل بشكل دوري بـ C2 Server.

**6. Exfiltration**

![image](assets/case-management-077.jpg)

المهاجم بيهرّب بيانات من الشبكة إلى خارج المؤسسة.

مثال: نقل كمية كبيرة من الملفات إلى External Server.

## 4. How Analytics Engine Detects These Tactics
دي من أهم أجزاء الدرس للامتحان والـ SOC عمليًا.

| MITRE Tactic | What CAE Monitors |
| --- | --- |
| Discovery | Increased connections, failed connections, port scans |
| Lateral Movement | SSH, RDP, HTTP, SMB, administrative activity, remote code execution |
| Command and Control | Unusual connection periodicity, failed/random DNS lookups |
| Exfiltration | Outbound connections and unusual data transfer volume |

### نفهمها كسيناريوهات SOC
**Discovery:** جهاز بدأ يعمل Connections على عدد كبير من الأجهزة والـ Ports بشكل غير معتاد. ده ممكن يشير إلى Network Scanning.

**Lateral Movement:** User عادةً مش بيستخدم RDP، وفجأة بدأ يعمل RDP Sessions على عدة Servers، مع زيادة SMB Activity. ده ممكن يشير إلى Lateral Movement.

**C2:** جهاز بدأ يعمل DNS Lookups لدومينات عشوائية واتصالات متكررة بفواصل زمنية غير معتادة. ده ممكن يشير إلى C2 Communication.

**Exfiltration:** جهاز بدأ يرفع كمية بيانات ضخمة إلى External IP. ده ممكن يشير إلى Data Exfiltration.

## 5. Analytics Detectors
الـ Analytics Engine بيقسم عملية التحليل إلى وحدات اسمها **Detectors**.

كل Detector متخصص في اكتشاف نوع معين من الهجمات أو السلوكيات.

يعني:

- كل Detector بيكون له Baseline خاص به.
- بيحلل البيانات المرتبطة بنوع الهجوم.
- بيكتشف Anomalies.
- بيقدر يرفع نوع محدد من Analytics Issues.

### Important Facts
حسب الدرس:

- كل Detector بيبني Baseline من خلال معالجة أكثر من **1,000 Data Dimensions**.
- الـ Detectors بتحدّث الـ Baselines باستمرار.
- الهدف هو مواكبة التغييرات الطبيعية في Network Topology وUsage Patterns.

### Data Sources Used by Detectors
الـ Analytics Engine ممكن يستقبل البيانات من مصادر مختلفة:

1. Cortex XDR Agents.
2. Palo Alto Networks Next-Generation Firewalls.
3. GlobalProtect.
4. Prisma Access.
5. External Syslog Sources مثل Check Point Firewalls.

**نقطة مهمة:** نوع الـ Analytics Issues اللي يقدر Cortex يكتشفها بيعتمد على الـ Data Sources المتاحة.

مثال: لو المصدر الوحيد هو Cortex XDR Agent، فالـ Analytics Engine هيكون محدود بالبيانات اللي يقدر يجمعها الـ Agent، زي Enhanced Endpoint Data.

## 6. Enabling Cortex Analytics
المسار:

`Settings > Configurations > Cortex – Analytics`

لكن قبل تفعيل Analytics Engine لازم تحقق Data Collection Requirements.

**Requirement 1 – Data Storage Minimum**

## 30+
Endpoints minimum

## 2 Weeks
Minimum available data history

**Requirement 2 – Cloud Audit Logs**

## 5 Days
Minimum cloud audit log collection period

Enable button remains disabled until requirements are met

احفظ الأرقام دي كويس:

| Requirement | Minimum |
| --- | --- |
| Endpoints | 30 |
| Data Storage | 2 Weeks |
| Cloud Audit Logs | 5 Days |

الـ Enable Button ممكن يفضل Grayed Out لو متطلبات جمع البيانات مش مكتملة.

## 7. Practical SOC Example – Putting It All Together
تخيل عندك Endpoint اسمه `FIN-PC-01`.

السلوك الطبيعي بتاعه:

- بيتصل بـ 5 Servers.
- بيستخدم RDP مرة أو مرتين في الأسبوع.
- بيبعت بيانات قليلة إلى الإنترنت.

فجأة حصل الآتي:

```txt
FIN-PC-01

1. 500 Network Connections
2. Multiple Failed Connections
3. RDP to 15 Servers
4. Unusual DNS Lookups
5. 8 GB Outbound Data Transfer
```

الـ Cortex Analytics Engine يقدر يلاحظ التغييرات دي مقارنة بالـ Baseline.

| Activity | Potential MITRE Tactic |
| --- | --- |
| Network Connections / Scanning | Discovery |
| RDP to multiple servers | Lateral Movement |
| Unusual DNS Lookups | Command and Control |
| 8 GB Outbound Transfer | Exfiltration |

كـ SOC Analyst، مش هتعتبر كل Anomaly هجوم مؤكد؛ هتربط الـ Analytics Issues بالـ Logs وتبدأ Investigation لتحديد هل النشاط Malicious ولا Legitimate.

**Building and Managing Queries**

**Query **

## Cortex XDR – Threat Hunting & Query Builder
الدرس ده مهم جدًا في شغل الـ SOC Analyst؛ لأنه بيشرح إزاي تبحث عن تهديدات مش ظاهرة كـ Alerts أو Issues، وتستخدم الـ Logs والـ Datasets عشان تكتشف نشاط مشبوه.

خلينا نقسمه إلى 6 أجزاء، مع أمثلة عملية.

## 1. الفرق بين Issue و Lead
![image](assets/case-management-078.jpg)

**مصادر الـ Leads:**

1. **Issue:** Issue من نظام خارجي غير Palo Alto، لكنه مرتبط بالـ Endpoint أو Firewall.
2. **Threat Information:** معلومة من Article أو Threat Intelligence عن IP أو Domain أو Hash مشبوه.
3. **Users and Endpoints:** User أو Device ظهر عليه سلوك غير طبيعي.

مثال عملي:

- وصل لك تقرير إن IP `185.x.x.x` مرتبط بهجمات C2.
- دي تعتبر Lead، لأنك لسه متأكدتش إن الـ IP اتصل فعلًا بأجهزة الشركة.
- تستخدم Query Builder للبحث عن الـ IP داخل Network Logs.
- لو لقيت اتصالًا مشبوهًا، تقدر تصعّد نتيجة التحقيق وتتعامل معها كـ Issue حسب الـ Workflow المتاح.

**احفظ الفرق:** Issue = Detection موجود بالفعل. Lead = Suspicion محتاج Investigation.

## 2. يعني إيه Threat Hunting؟
هو البحث الاستباقي عن تهديدات ممكن تكون موجودة داخل البيئة، لكن لم يتم اكتشافها تلقائيًا بواسطة Detection Rules.

بدل ما تستنى Alert، أنت بتبدأ من فرضية أو معلومة وتبحث عن Evidence.

مثال SOC:

- عندك معلومة إن المهاجمين بيستخدموا PowerShell لتنفيذ أوامر.
- تبحث عن عمليات `powershell.exe`.
- تراجع الـ Command Line.
- تبحث عن Parent Process.
- تربط النتائج بالـ User والـ Endpoint.
- تحدد هل النشاط طبيعي أو Malicious.

الـ Workflow الأساسي:

**Lead / Suspicious Information**

**Query Builder – Search Cortex Datasets**

**Analyze Results – Find Evidence**

**Validate / Escalate Potential Threat**

## 3. Query Builder – أداة البحث الأساسية
الـ Query Builder هو المكان اللي بتكتب منه Queries عشان تبحث داخل الـ Cortex Datasets.

المسار:

`Investigation & Response > Search > Query Builder`

نقطة مهمة جدًا: الـ Management Console مش بتوفر جدول مخصص تعرض منه كل الـ Logs مباشرة؛ لذلك بتستخدم Queries عشان تشوف البيانات الموجودة داخل الـ Datasets.

عندك طريقتين أساسيتين لإنشاء Query:

**Query Builder**

**1. Template-Based**

- جاهزة مسبقًا
- تختار Fields
- لا تحتاج كتابة XQL

**2. XQL Queries**

- تكتب Query بنفسك
- تحكم أكبر في البحث
- مناسبة للبحث المتقدم

### A. Template-Based Queries
دي طريقة سهلة لو لسه بتبدأ؛ Cortex مجهز لك Templates فيها Fields وFilters محددة مسبقًا.

الـ Templates الموجودة في الدرس:

| Template | الاستخدام |
| --- | --- |
| Basic | البحث باستخدام IP وHostname وUsername وDomain |
| Free Text | البحث باستخدام نص أو قيمة |
| Identity | البحث عن بيانات الهوية |
| Endpoint | البحث عن أجهزة وعمليات وملفات |
| Network IP | البحث باستخدام بيانات الشبكة وIP |
| Cloud | البحث عن أنشطة Cloud |

**مثال: Basic Query**

عايز تعرف هل IP معين ظهر في Logs الشركة:

- IP Address: `185.x.x.x`
- Host Name: `PC-01`
- User Name: `mostafa`
- Time Frame: Last 7 Days

![image](assets/case-management-079.jpg)

تقدر تضيف Fields أخرى باستخدام **Add Field**.

وتقدر تحدد لكل Field:

- `=` Match: القيمة لازم تطابق القيمة اللي كتبتها.
- `≠` Not Match: استبعاد القيمة دي.
- Include Empty Values: تضمين النتائج اللي الـ Field بتاعها فاضي.
- `+!=`: إضافة شروط وقيم إضافية حسب إعدادات الـ Field.

**Datasets في Basic Template**

الـ Default Dataset المستخدم في المثال الموجود بالدرس هو:

`xdr_data`

تقدر تختار Default datasets أو البحث في All datasets.

- Default datasets: البحث في الـ Datasets المرتبطة بالـ Template.
- All datasets: توسيع نطاق البحث لكل الـ Datasets المتاحة.

### B. Query Builder Helper و Continue in XQL
في الـ Template هتلاقي أدوات مساعدة:

- **Query Builder Helper:** يشرح معنى كل Search Field وطريقة استخدامه.
- **Continue in XQL:** يحول الـ Template إلى XQL قابل للتعديل، وتقدر تضيف شروط أكثر تعقيدًا.

مثال: تبدأ بـ Endpoint Template وتحدد اسم العملية، وبعدها تضغط Continue in XQL عشان تعدل الاستعلام بنفسك.

## 4. XQL Search و Graph Search
لما تحتاج تعمل Hunting متقدم، استخدم XQL.

من Query Builder اضغط أيقونة **XQL** الموجودة أعلى اليمين تحت Start free search.

**XQL Search**

**Cortex Query Language**

بتكتب Query وتحدد Dataset والـ Filters المطلوبة، وبعد التنفيذ بتشوف النتائج.

**Graph Search**

**Visual query building**

طريقة مرئية وأكثر سهولة لبناء Queries باستخدام Graph Search، وطبقًا للدرس هي Beta.

الفرق المهم للامتحان:

- Templates: Queries جاهزة ومحددة مسبقًا.
- XQL: كتابة استعلامات مخصصة ومتقدمة.
- Graph Search: واجهة مرئية للمساعدة في بناء الاستعلامات.

## 5. Legacy Query Builder
الـ Legacy Mode بيستخدم Forms لبناء Queries على Entities محددة مسبقًا، مثل:

| Entity | بتبحث عن إيه؟ |
| --- | --- |
| Process | تشغيل العمليات |
| File | أنشطة الملفات |
| Network | أنشطة الشبكة |
| Image Load | تحميل Images داخل العمليات |
| Registry | أنشطة Windows Registry |
| Event Log | Windows Event Logs |
| Network Connections | اتصالات الشبكة |
| Authentications | عمليات تسجيل الدخول |
| All Actions | كل أنواع أنشطة الـ Endpoint |

### مثال: Process Entity
لو عايز تبحث عن عملية معينة على جهاز محدد، تقدر تحدد:

**Process Attributes**

- Process Name
- Process Path
- Command Line (Cmd)
- User Name
- Process Hash
- PID

**Acting (Parent) Process**

تقدر تحدد الـ Parent Process عشان تعرف مين شغّل العملية المشبوهة.

**Host Attributes**

تقدر تضيف الجهاز باستخدام `+ HOST Add Host` وتحدد:

- Host Name
- Host IP Address
- Host MAC Address
- Host OS
- Host Installation Type

![image](assets/case-management-080.jpg)

### مثال عملي في SOC
افترض إنك بتبحث عن:

`powershell.exe`

وعايز تعرف هل اشتغل من خلال Microsoft Word أم لا.

تحدد:

- Process Name = `powershell.exe`
- Parent Process = `WINWORD.EXE`
- Host Name = الجهاز المستهدف
- Time Range = الفترة المطلوبة

لو ظهرت نتائج، تراجع الـ Command Line والـ User والـ Parent Process عشان تحدد هل ده نشاط طبيعي أو محتمل يكون Malicious.

### All Actions Entity
دي نقطة مهمة جدًا.

بدل ما تبحث في نوع واحد من الأحداث، تقدر تبحث في كل أنشطة الـ Endpoint، ومنها:

- File Events
- Network Events
- Registry Events
- Process Events
- Event Logs

تضيف Process وHost Attributes لتقليل نطاق البحث.

**مثال:** عايز تعرف كل الأنشطة المرتبطة بعملية معينة على جهاز معين، مش بس تشغيل العملية؛ هنا All Actions مفيد جدًا.

## 6. Query Execution Results
بعد ما تضغط Run، Cortex بيعرض النتائج في **Results Table**.

الجدول بيسمح لك تعمل:

1. **Filters:** فلترة النتائج حسب الأعمدة.
2. **Hide Columns:** إخفاء الأعمدة اللي مش محتاجها.
3. **Export:** تصدير البيانات.
4. **Actions:** تنفيذ Actions على صف أو أكثر.
5. **Sort:** ترتيب النتائج.

والأهم إن الأعمدة والـ Right-click Menu بتختلف حسب نوع الـ Entity.

مثلاً:

- File Query → بيانات الملفات والـ File Activities.
- Process Query → بيانات العمليات والـ Process Attributes.
- Network Query → بيانات الاتصالات والـ Network Activities.

### فتح Causality و Timeline من النتائج
لو لقيت Process مشبوه في Results Table، تقدر تستخدم:

**Open Card / Causality View**

يعرض العلاقات بين العمليات، والـ Parent والـ Child Processes والأنشطة المرتبطة بها.

**Open Timeline**

يعرض الأحداث بترتيبها الزمني عشان تفهم تسلسل الهجوم.

## مثال عملي شامل – Threat Hunting
افترض إن Threat Intelligence أبلغك عن IP مشبوه، وعايز تعرف هل أي جهاز داخل الشركة اتصل بيه.

Investigation Scenario

**Suspicious IP: 185.x.x.x**

1. **Start with a Lead**
   

   عندك IP من Threat Intelligence.
   

2. **Open Query Builder**
   

   `Investigation & Response > Search > Query Builder`
   

3. **Select Network IP Template**
   

   ابحث باستخدام الـ IP والـ Time Frame المناسب.
   

4. **Analyze Results**
   

   راجع Source IP وDestination IP وHost وTimestamp.
   

5. **Investigate Further**
   

   استخدم Open Card أو Open Timeline لو متاحين في النتائج.
   

6. **Validate the Threat**
   

   حدد هل الاتصال طبيعي أم دليل على نشاط مشبوه، ثم اتبع إجراءات الـ SOC المناسبة.
   

**Managing Queries**

ي Query Builder، وبيشرح إزاي تدير الـ Queries بعد ما تعملها: تراجع نتائجها، تعيد تشغيلها، تحفظها، تعمل لها Schedule، وتتابع الـ Scheduled Queries.

أهم نقطة في الدرس هي الفرق بين **Query ID** و **Execution ID**؛ لأن دي نقطة امتحانات مهمة جدًا.

## 1. Query Center – إدارة الاستعلامات المنفذة
**المسار داخل Cortex**

`Investigation & Response > Search > Query Center`

الـ Query Center عبارة عن Table بتعرض الـ Queries اللي تم تنفيذها، ومن خلالها تقدر تدير كل Query.

![image](assets/case-management-081.jpg)

لما تعمل Right-click على أي Query، هتظهر لك قائمة Actions، منها:

| Action | وظيفتها |
| --- | --- |
| Show Results | عرض الـ Query والنتائج بالتفصيل |
| Copy Query URL | نسخ رابط الـ Query |
| Rename | تغيير اسم الـ Query |
| Save as a New Query | حفظ نسخة جديدة من الـ Query |
| Schedule | تحديد موعد لتشغيل الـ Query |
| Remove | إزالة الـ Query |

### Show Results
لما تختار Show Results، هتفتح صفحة فيها تفاصيل الـ Query والـ Results Table.

من الصفحة دي تقدر:

- تعدل الـ Query.
- تحفظ الـ Query.
- تعمل Run مرة أخرى.

### Rerun Query
لما تعمل Rerun، Cortex بيعمل Query جديدة بنفس **Query Name**، لكن بيولد **Query ID جديد** بناءً على وقت إنشاء الـ Query الجديدة.

مثال:

| Attribute | Original Query | Rerun |
| --- | --- | --- |
| Query Name | Failed Logins | Failed Logins |
| Query ID | Q-100 | Q-200 |
| Execution ID | E-001 | E-002 |

لاحظ إن الاسم واحد، لكن الـ Query ID مختلف لأنك أنشأت Query جديدة.

## 2. Query Attributes – أهم الأعمدة
الـ Query Center بيعرض مجموعة Attributes في الـ Table، وأهمها:

![image](assets/case-management-082.jpg)

| Attribute | معناها |
| --- | --- |
| **Query Name** | الاسم المقروء أو Friendly Name |
| **Execution ID** | رقم مميز لكل مرة يتم فيها تشغيل الـ Query |
| **Query ID** | رقم مميز للـ Query نفسها عند إنشائها |
| **Query Status** | حالة تنفيذ الـ Query |
| **Num of Results** | عدد الصفوف الموجودة في النتائج |

### Query Status
ممكن تشوف الحالات دي:

- **Queued:** الاستعلام في قائمة الانتظار، ولسه ما بدأش التنفيذ.
- **Running:** الاستعلام قيد التنفيذ.
- **Failed:** الاستعلام فشل.
- **Completed:** الاستعلام اكتمل.

### الفرق بين Query ID و Execution ID
دي أهم جزئية في الدرس:

**Query ID = هوية الاستعلام**

**Execution ID = هوية عملية تشغيل الاستعلام**

**مثال: Scheduled Query اسمها Failed Logins**

**Query ID: Q-100**

![image](assets/case-management-083.jpg)

كل Execution له ID مختلف، لكن كلهم تابعين لنفس Query ID.

**خلي بالك من الفرق حسب طريقة التشغيل:**

- عند عمل **Rerun** من Query Center: Cortex ينشئ Query جديدة بنفس الاسم، لكن Query ID جديد.
- عند تشغيل **Scheduled Query** بشكل دوري: نفس Query Name ونفس Query ID، لكن Execution ID مختلف في كل تشغيل.

دي نقطة لازم تفرق فيها بين Rerun العادي وبين التشغيل المتكرر من Schedule.

## 3. Query Scheduling – جدولة الاستعلامات
تقدر تعمل Schedule للـ Query بحيث تشتغل:

- مرة واحدة **Once**.
- بشكل دوري **Recurring / Periodically**.

مثلاً: عايز تعمل Query تبحث عن Failed Logins كل يوم.

تعمل Schedule يومي، وCortex يشغل الاستعلام في الخلفية حسب الجدول المحدد.

![image](assets/case-management-084.jpg)

**ماذا يحدث عند كل تشغيل؟**

كل مرة Scheduled Query تشتغل:

- Query Name يفضل نفسه.
- Query ID يفضل نفسه.
- Execution ID يتغير.

يعني Execution ID هو اللي بيميز كل Run عن غيره في Query Center.

## 4. Scheduled Queries Page
فيه فرق بين Query Center و Scheduled Queries.

**Query Center**

بيعرض الـ Queries اللي تم تنفيذها، ونتائج التشغيل وحالة كل Execution.

**Scheduled Queries**

بيعرض الـ Queries المجدولة ومواعيد تشغيلها القادمة.

![image](assets/case-management-085.jpg)

### نقطة مهمة جدًا: قبل وبعد أول تشغيل
لو أنشأت Query وعملت لها Schedule لتشتغل في المستقبل، مش هتظهر فورًا في Query Center؛ لأنها لسه متنفذتش.

هتلاقيها في **Scheduled Queries**.

بعد أول تشغيل:

1. تظهر في Query Center.
2. لو Recurring، يظهر Icon بجانب Query Name يوضح إنها متكررة.
3. تقدر تعمل Right-click عليها وتختار **Show Scheduled Query**.
4. هتقدر تشوف تفاصيل الجدولة من Scheduled Queries.

**Lifecycle of a Scheduled Query**

**Create Query + Schedule**

**Scheduled Queries Page**

تظهر هنا قبل أول تشغيل

**First Execution**

**Query Center**

تظهر بعد أول تشغيل

### Scheduled Queries Attributes
تقدر تتحكم في الأعمدة المعروضة عن طريق Table Settings (الثلاث نقاط الرأسية).

من الأعمدة المهمة:

| Attribute | المعنى |
| --- | --- |
| Query Name | اسم الاستعلام |
| Schedule Time | موعد الجدولة |
| Next Execution | موعد التشغيل القادم |
| Query ID | معرف الاستعلام |

**احفظ:** Query ID هو المعرف الفريد في Scheduled Queries Table، أما Execution ID فهو المعرف الفريد لكل تشغيل في Query Center.

## 5. New XQL Query
من Query Center هتلاقي زر:

\+ New XQL Query

لما تضغط عليه، بيفتح صفحة **XQL Query Builder** عشان تنشئ XQL Query جديدة.

يعني مش لازم ترجع لـ Query Builder من البداية؛ تقدر تبدأ Query جديدة من Query Center مباشرة.

**Basic Rules**

**Overview of Rules**

## Rules Based on Custom Threat Indicators
الفكرة إنك تقدر تنشئ Rules خاصة بيك باستخدام خصائص الـ Threat Indicators.

يعني بدل ما تعتمد فقط على Detection Rules الجاهزة، تقدر تحدد بنفسك شروط اكتشاف التهديد.

**مصادر الـ Threat Indicators:**

- Threat Hunting: تكتشف Indicators من خلال البحث في Cortex Datasets.
- Threat Intelligence: تحصل على Indicators من مصادر خارجية موثوقة.

أمثلة على Indicators:

| Indicator | Example |
| --- | --- |
| File Hash | SHA256 |
| Filename | malware.exe |
| File Path | C:\\Temp\\malware.exe |
| IP Address | 185.x.x.x |
| Domain | malicious-example.com |

### إزاي Cortex بيشتغل؟
![image](assets/case-management-086.jpg)

الـ Issue الناتج بيرث خصائص من الـ Rule نفسها، زي:

- Name
- Category
- Severity

مثلاً لو الـ Rule متعرفة بـ Severity = Medium، فالـ Detection Issue الناتج هياخد Medium.

**ملحوظة:** الـ Case ID مش من الخصائص اللي بترثها الـ Issue من الـ Rule حسب الدرس.

## 2. What Is a Detection Issue?
الدرس بيعرّف Detection Issue بأنها حالة تم فيها اكتشاف هجوم، لكن الهجوم لم يتم منعه.

وهنا لازم نفرّق بين Detection وPrevention:

![image](assets/case-management-087.jpg)

مثال عملي:

لو جهاز حاول الاتصال بـ Malicious IP:

- Rule تكتشف الاتصال.
- Cortex ينشئ Detection Issue.
- الـ XDR Agent قد يمنع الاتصال إذا كانت الحماية والسياسات تسمح بذلك.

**امتحانيًا:** Cortex Server-side Rules detect and generate issues، لكنها لا تقوم وحدها بمنع الهجمات.

## 3. Cortex Rule Types
عندك 3 أنواع أساسية:

![image](assets/case-management-088.jpg)

### A. IOC Rules
IOC = Indicator of Compromise.

بتعتمد على خصائص ثابتة للتهديد، مثل:

- Filename
- File Path
- File Hash
- IP Address
- Domain Name

**الهدف:** اكتشاف Malware معروف أو Threat معروف باستخدام Indicators محددة.

مثال SOC:

عندك SHA256 Hash لملف Malware من Threat Intelligence.

تنشئ IOC Rule تبحث عن الـ Hash ده في البيانات، ولما تلاقي Match تنشئ Detection Issue.

![image](assets/case-management-089.jpg)

### B. BIOC Rules
BIOC = Behavioral Indicator of Compromise.

بدل ما تبحث عن قيمة ثابتة زي Hash أو IP، بتبحث عن سلوك أو نمط نشاط مشبوه.

مثال:

- PowerShell بيشغل أمر مشبوه.
- Process بيحاول يعمل Injection في Process آخر.
- نشاط غير طبيعي مرتبط بتنفيذ أوامر.

**الفرق الأساسي:**

- IOC = What is the known indicator?
- BIOC = What suspicious behavior is happening?

### C. Correlation Rules
النوع ده بيربط الأحداث والـ Logs من مصادر مختلفة عشان يكتشف سيناريو أكبر من مجرد حدث واحد.

مثال:

1. Authentication Logs: User عمل Login غير معتاد.
2. Endpoint Logs: PowerShell اشتغل بعد تسجيل الدخول.
3. Network Logs: الجهاز اتصل بـ External IP مشبوه.

لما تتجمع الأحداث دي مع بعض، ممكن تشير إلى Attack Scenario.

**الفكرة:** Correlation Rules تربط البيانات بدل الاعتماد على Indicator واحد فقط.

## 4. Datasets and Rule Matching
دي أهم جزئية في الدرس من ناحية الامتحان.

الـ Rule Engine بيعمل مقارنة بين عنصرين:

1. **Rule Condition:** الشروط اللي أنت حددتها في الـ Rule.
2. **Incoming Log Streams:** الـ Logs اللي بتوصل إلى Cortex.

![image](assets/case-management-090.jpg)

الـ Logs بتوصل للـ Cortex Rule Engine، وبيتم فحصها مقابل الـ Rule Conditions. بعد كده يتم تخزين البيانات في Datasets.

### أنواع الـ Datasets
فيه Datasets بتخزن Logs من Cortex Components، مثل XDR Agents، وفيه Datasets تانية بتخزن Third-party Logs.

أهم Dataset في الدرس:

`xdr_data`

بتحتوي على Endpoint Logs وAlerts، ويمكن ربطها بـ NGFW Traffic Logs من خلال Log Stitching عند توفر التكامل.

### Dataset Mapping – احفظ الجدول
## Rule Types vs Datasets
| **Rule Type** | **Datasets** |
| --- | --- |
| **BIOC Rules** | `xdr_data` `cloud_audit_log` |
| **Correlation Rules** | All datasets, including third-party log sources. |
| **IOC Rules** | تعتمد على الـ Rule Matching والـ Indicator والبيانات المتاحة؛ لم يحدد النص المرسل لها قائمة Datasets مستقلة. |

مهم للامتحان

- BIOC → `xdr_data` + `cloud_audit_log`.
- Correlation → All datasets, including third-party sources.

## 5. مثال عملي يربط الأنواع الثلاثة
افترض إن عندك شركة وعايز تكتشف هجوم على جهاز موظف.

| السيناريو | Rule Type |
| --- | --- |
| اكتشاف ملف بناءً على SHA256 معروف | IOC |
| اكتشاف PowerShell behavior مشبوه | BIOC |
| ربط Login غير معتاد + PowerShell + اتصال خارجي | Correlation |

الثلاثة ممكن ينتج عنهم Detection Issues لما تتحقق شروط الـ Rules.

**IOC Rules**

 ده بيدخل في التفاصيل العملية لإنشاء وإدارة **IOC Rules** داخل Cortex XDR، سواء هتضيف Indicator واحد يدويًا أو تستورد مجموعة كبيرة من Threat Intelligence.

هنركز على طريقة الإضافة، أنواع الـ Indicators، خصائص الـ IOC، وإزاي Cortex يتعامل معاها.

## 1. What are IOC Rules?
IOC = **Indicator of Compromise**

هي مؤشرات بتدل على وجود تهديد معروف أو نشاط مرتبط بتهديد.

Cortex IOC Rules مصممة لاكتشاف **Known, Simple Malware** باستخدام خصائص ثابتة للتهديد.

أمثلة:

**File Name**

`malware.exe`

![image](assets/case-management-091.jpg)

**File Hash**

`SHA256: abc123...`

![image](assets/case-management-092.jpg)

**IP Address**

`185.x.x.x`

![image](assets/case-management-093.jpg)

**Domain**

`malicious-example.com`

الفكرة: لو Cortex استقبل Logs تحتوي على Indicator مطابق للـ IOC Rule، ممكن ينتج Detection Issue.

![image](assets/case-management-094.jpg)

## 2. Where to Manage IOC Rules?
المسار داخل Cortex Management Console:

**Threat Management**

**Detection Rules**

**IOC**

IOC Rules Management Page

من الصفحة دي تقدر تعمل:

- Add IOC: إضافة Indicator واحد.
- Import IOCs: استيراد مجموعة Indicators.
- Edit: تعديل IOC Rule.
- Disable: تعطيل IOC Rule.
- Delete: حذف IOC Rule.

لإضافة أو استيراد Indicators اضغط:

\+ Add IOC

## 3. Adding a Single IOC vs Bulk Import
عندك طريقتين لإضافة IOC Rules:

**Method 1 – Add a Single IOC**

تضيف Indicator واحد يدويًا وتحدد خصائصه.

**Method 2 – Import IOCs in Bulk**

تستورد مجموعة Indicators من مصادر Threat Intelligence موثوقة.

**مثال عملي SOC:**

فريق Threat Intelligence بعت لك 100 IOC:

- 40 IP Addresses
- 25 Domains
- 20 File Hashes
- 15 File Names

بدل ما تضيف كل واحد يدويًا، تقدر تعمل Bulk Import لتوفير الوقت.

وده أسرع أسلوب لإنشاء عدد كبير من IOC Rules حسب الدرس.

## 4. IOC Rule Attributes
دي أهم نقطة في الدرس؛ لازم تفهم كل Attribute ووظيفته.

![image](assets/case-management-095.jpg)

| Attribute | الوظيفة |
| --- | --- |
| **Indicator** | قيمة الـ IOC نفسها |
| **Type** | نوع الـ Indicator |
| **Expiration Date** | تاريخ انتهاء صلاحية الـ IOC |
| **Reputation** | مستوى موثوقية الـ IOC |

### A. Indicator
هو القيمة الفعلية للمؤشر.

أمثلة:

- Filename: `malware.exe`
- IP: `185.100.20.10`
- Hash: `abc123...`
- Domain: `bad-domain.com`

يعني Indicator هو الشيء اللي Cortex هيبحث عن مطابقته.

### B. Type
بيحدد نوع الـ Indicator.

أمثلة مذكورة في الدرس:

| Type | Example |
| --- | --- |
| Full Path | `C:\Temp\malware.exe` |
| File Name | `malware.exe` |
| Domain | `bad-domain.com` |
| Hash | SHA256 value |

الفرق بين Full Path وFile Name مهم:

- File Name: يبحث عن اسم الملف.
- Full Path: يحدد المسار الكامل للملف.

مثلاً ممكن يكون عندك ملف اسمه `malware.exe` في أكثر من مكان، لكن الـ Full Path يحدد مكانًا معينًا.

### C. Expiration Date
ده التاريخ والوقت اللي عندهم الـ IOC هيتشال تلقائيًا من Cortex XDR Instance.

ليه ده مهم؟

لأن Threat Intelligence بتتغير باستمرار. ممكن IP كان Malicious وبعد فترة يتوقف عن استخدامه في الهجوم أو يتغير تقييمه.

بدل ما تسيب IOC قديم للأبد، بتحدد Expiration Date.

**Expiration Date = Automatic removal at the specified date and time.**

### D. Reputation
بتحدد مستوى موثوقية الـ IOC Rule.

الدرس ذكر إن مستويات الـ Reputation بتتدرج من:

- **Completely Reliable**
- إلى **Reliability Cannot Be Judged**

يعني بتقيّم مدى الثقة في مصدر أو صحة الـ Indicator.

مثال:

| Threat Intelligence Source | Reputation consideration |
| --- | --- |
| موثوق ومؤكد من مصادر متعددة | Completely Reliable |
| معلومات غير كافية لتقييمه | Reliability Cannot Be Judged |

خلي بالك: Reputation هنا خاص بموثوقية الـ IOC، مش Severity بتاعة الـ Detection Issue.

## 5. Important: IOC Rules Don't Have a Name Attribute!
Important Exam Point

دي من أهم المعلومات اللي ممكن تيجي في الامتحان.

الـ IOC Rule في Cortex **ليس لها Name Attribute**.

طيب إزاي Cortex بيميز كل IOC عن التاني؟

عن طريق قيمة الـ **Indicator** نفسها.

مثلاً:

| Indicator | Type |
| --- | --- |
| `185.100.20.10` | IP Address |
| `bad-domain.com` | Domain |
| `malware.exe` | File Name |

قيمة الـ Indicator بتضمن Uniqueness داخل IOC Table.

**معنى كده إيه؟**

مينفعش تضيف IOC Rules اتنين بنفس Indicator Value.

مثلاً لو أضفت:

`185.100.20.10`

مش هتقدر تضيف IOC تاني بنفس القيمة مرة أخرى، حتى لو حاولت تسميه باسم مختلف؛ لأن IOC Rule أصلًا ليس لها Name Attribute.

## 6. كيف تتحول IOC Rule إلى Detection Issue؟
نربط الدرس السابق بالدرس الحالي:

![image](assets/case-management-096.jpg)

الـ Detection Issue ممكن يرث Attributes من الـ IOC Rule Definition، زي Name وCategory وSeverity حسب تعريف الـ Rule والدرس السابق.

** BIOC Rules**

الـ **BIOC (Behavioral Indicators of Compromise)** من أهم أنواع Detection Rules في Cortex XDR؛ لأنها بتكتشف التهديدات بناءً على **سلوك العملية (Behavior)** مش مجرد قيمة ثابتة زي IP أو File Hash.

## 1. يعني إيه BIOC Rules؟
BIOC Rule بتبحث عن سلوك مشبوه داخل الـ Logs، ولو لقت تطابق مع شروط الـ Rule، بتنشئ Detection Issue.

مثال عملي:

مهاجم شغّل PowerShell ونفّذ أمر مشبوه لتحميل Malware من الإنترنت.

ممكن نعمل BIOC Rule تراقب:

- Process Name = `powershell.exe`
- Command Line contains `EncodedCommand`
- Parent Process = `winword.exe`

لو الـ behavior ده حصل، Cortex XDR ينشئ Issue.

**مثال على Detection Logic**

![image](assets/case-management-097.jpg)

الفرق الأساسي:

| IOC | BIOC |
| --- | --- |
| يبحث عن Indicator ثابت | يبحث عن سلوك |
| Hash, IP, Domain, Filename | Process behavior, command line, actions |
| مناسب لاكتشاف تهديد معروف | مناسب لاكتشاف سلوك هجومي |
| Static detection | Behavioral detection |

## 2. الحصول على BIOC Rules
المسار:

`Threat Management > Detection Rules > BIOC`

عندك 3 طرق للحصول على BIOC Rules:

1. **Create Custom BIOC:** تنشئ Rule بنفسك.
2. **Import Rules:** تستورد Rules من ملف تم تصديره من Cortex Instance آخر.
3. **Content Updates:** تحديث الـ Global BIOC Rules من Palo Alto Networks Research Team.

![image](assets/case-management-098.jpg)

**Import Rules**

مشاركة الـ BIOC Rules بين أكثر من Cortex deployment.

![image](assets/case-management-099.jpg)

**Content Updates**

الحصول على Global BIOC Rules المحدثة من Palo Alto Research.

## 3. Key BIOC Attributes
دي أهم الـ Attributes اللي لازم تفهمها:

| Attribute | وظيفته |
| --- | --- |
| Global Rule ID | رقم فريد عالميًا للـ Global BIOC فقط |
| Name | اسم الـ Rule، ويكون Unique |
| Type | نوع الهجوم أو مرحلته |
| Behavior | شروط البحث التي تستخرج الـ Issue من البيانات |
| Severity | مستوى خطورة الـ Issue الناتج |
| # of Issues | عدد الـ Matches التي نتجت عن الـ Rule |
| Source | منشئ الـ Rule أو مصدرها |
| MITRE ATT&CK Tactic | الـ Tactic المرتبطة بالسلوك المكتشف |

**أمثلة على Type:**

- Dropper
- Evasion
- Lateral Movement
- Tampering

**مثال على Source:**

لو أنت أنشأت الـ BIOC بنفسك، ممكن يظهر اسم المستخدم كمصدر. أما لو Global Rule، هيظهر:

`Palo Alto Networks`

نقطة امتحان: الـ Global Rule ID بيكون فاضي لو الـ Rule مش من نوع Global BIOC.

## 4. Actions on BIOC Rules
![image](assets/case-management-100.jpg)

تقدر تعمل Right-click على BIOC Rule وتستخدم Context Menu.

الـ Actions المتاحة بتختلف حسب مصدر الـ Rule.

| Action | الاستخدام |
| --- | --- |
| Edit | تعديل الـ Rule |
| Delete | حذف الـ Rule |
| Export | تصدير الـ Rule |
| Save as new | إنشاء نسخة جديدة قابلة للتعديل |
| Disable | تعطيل الـ Rule |

**مهم جدًا:** لو الـ Source هو Palo Alto Networks، مش هتقدر تعمل مباشرة:

- Edit
- Delete
- Export

لكن تقدر تستخدم:

`Save as new`

وده بيعمل Clone للـ Rule، وبعدها تقدر تعدل الـ Criteria الخاصة بالنسخة الجديدة.

**نقل Rules بين جهازين Cortex:**

1. في الـ Source Instance اختار Export.
2. احفظ ملف الـ BIOC Rules.
3. في الـ Target Instance اضغط Import Rules.
4. اختار الملف لاستيراد الـ Rules.

## 5. Adding a BIOC Rule
![image](assets/case-management-101.jpg)

إضافة BIOC Rule بتتم على مرحلتين أساسيتين.

### Step 1: Define Rule Condition and Name
المسار:

`Threat Management > Detection Rules > BIOC > + Add BIOC`

هتلاقي طريقتين لتحديد شروط الـ Rule:

**A. XQL Search**

بتكتب XQL Query لتحديد الـ Behavior اللي عايز تكتشفه.

لكن فيه Limitations مهمة:

- مش كل XQL Syntax مدعوم في BIOC XQL.
- ممكن تستخدم بعض الـ Stages فقط، زي `filter` و`alter`.
- متاح Datasetين فقط:
  - `xdr_data`
  - `cloud_audit_log`
- مش مسموح تستخدم User-defined أو Third-party datasets في BIOC XQL.

**BIOC XQL — Dataset Scope**

`xdr_data`

Supported

`cloud_audit_log`

Supported

`Custom / Third-party datasets`

Not Supported

**B. Form-Based BIOCs**

بدل ما تكتب XQL بنفسك، بتستخدم Form جاهز تحدد منه شروط الـ Detection.

في المثال الموجود بالدرس، عندك File Type BIOC Form، وبيتكون من 7 أجزاء:

| الجزء | وظيفته |
| --- | --- |
| 1. Rule Name | اسم الـ BIOC Rule |
| 2. Entity Type | نوع الـ Entity المستهدف |
| 3. Actions | نوع النشاط المطلوب اكتشافه |
| 4. File(s) Attributes | خصائص الملف |
| 5. Actor Process and Location (Host) | العملية التي قامت بالفعل والـ Endpoint |
| 6. Test | اختبار شروط الـ Rule |
| 7. Save | حفظ الـ Rule |

مثال SOC: عايز تكتشف عملية مشبوهة قامت بإنشاء ملف تنفيذي في مسار غير معتاد. هتحدد خصائص الملف والـ Process والـ Host، وبعدها تختبر الـ Rule قبل الحفظ.

### Step 2: Specify Other Rule Parameters
بعد تحديد الـ Behavior والاسم، بتحدد الـ Issue-related fields، وأهمها:

- Severity
- Type

لما يحصل Match، Cortex ينشئ Issue ويملأ بياناته من الـ Rule.

مثال:

| BIOC Rule | Generated Issue |
| --- | --- |
| Rule Name | Issue Name |
| Type | Category |
| Severity | Severity |

**توزيع الـ Severity وتأثيرها:**

| Severity | النتيجة |
| --- | --- |
| High | يظهر Issue ويمكن أن ينشئ Case |
| Medium | يظهر Issue ويمكن أن ينشئ Case |
| Low | يظهر في Issues Table |
| Informational | يظهر فقط في Insights |

نقطة امتحان مهمة

الـ Medium والـ High فقط هما اللذان ينشئان Cases حسب الدرس. الـ Low يظهر في Issues Table، والـ Informational يظهر في Insights فقط.

**Custom Prevention **

## Custom Prevention Rules Overview
خلينا نراجع نقطة أساسية:

الـ BIOC Rules العادية الموجودة على الـ Cortex Server بتعمل Detection فقط، يعني بتراقب الـ Logs وتكتشف السلوك المشبوه، لكنها مش بتمنع الـ Process على الـ Endpoint.

ليه؟

لأن الـ Cortex Agent مش بيكون عنده معرفة تلقائية بالـ Server-based BIOC Rules.

الحل هو **Custom Prevention Rules**.

دي عبارة عن BIOC Rules بيتم نقلها للـ Endpoints من خلال:

`Restrictions Profiles`

وبالتالي الـ Agent يقدر يطبق شروط الـ Rule ويمنع النشاط المطابق لها.

![image](assets/case-management-102.jpg)

## 2. How Custom Prevention Rules Work
الـ Custom Prevention Rules بتستخدم:

**Behavioral Threat Protection (BTP) Rules**

عن طريق Restrictions Profiles.

الـ Restrictions Profiles متاحة للأنظمة التالية:

- Windows
- macOS
- Linux

لكن خد بالك من أهم نقطة في الدرس:

Asynchronous Prevention

الـ Custom Prevention Rules مش Pre-execution rules.

يعني إيه؟

الـ Process بيبدأ التشغيل الأول، وبعدها الـ Agent يكتشف إن الـ Behavior مطابق للـ Rule ويقوم بإنهائه (Kill the Process).

مثال:

1. المستخدم يشغّل `powershell.exe`.
2. الـ Process يبدأ بالفعل.
3. الـ Agent يراقب الـ Behavior.
4. السلوك يطابق شروط الـ Custom Prevention Rule.
5. الـ Agent ينهي الـ Process.

إذًا:

- Pre-execution = المنع قبل بدء التنفيذ.
- Asynchronous = العملية تبدأ، وبعدها يتم اكتشافها وإنهاؤها.

دي نقطة امتحان مهمة جدًا.

## 3. Creating Custom Prevention Rules
إنشاء Custom Prevention Rules بيتم على خطوتين.

**Step 1: Enable Custom Prevention Rules**

أول حاجة لازم تفعّل إعداد Custom Prevention Rules داخل الـ Restrictions Profile.

يعني مجرد إنشاء BIOC Rule على السيرفر مش كفاية؛ لازم تسمح للـ Restrictions Profile بنقل وتطبيق الـ Custom Prevention Rules على الـ Endpoints.

**Step 2: Create and Associate the BIOC Rule**

بعد تفعيل الخاصية، بتجهز الـ BIOC Rule وتربطها بالـ Prevention Profile المناسب عشان توصل للـ Agent وتتحول إلى BTP Rule.

## ثانيًا: Managing Prevention Separately from Detections
دي من أهم نقاط ، لأن Cortex بيسمح لك تفصل بين الـ Detection والـ Prevention عند تعطيل BIOC Rule.

المسار:

`Threat Management > Detection Rules > BIOC`

أولًا حدد BIOC Rule المرتبطة بـ Prevention Profile.

بعدها:

1. Right-click على الـ BIOC Rule.
2. اختار Disable.
3. هتظهر نافذة فيها اختيارين: Agent أو Server.

## الفرق بين Agent و Server
**Option 1: Disable Agent**

Prevention OFF — Detection ON

- يتم إزالة الـ Prevention من الـ Associated Prevention Profiles.
- الـ Agent مش هيمنع النشاط من خلال الـ Rule دي.
- الـ Server يفضل يعمل Detection.

**Option 2: Disable Server**

Detection OFF — Prevention ON

- الـ Server يتوقف عن عمل Detection باستخدام الـ Rule.
- الـ Prevention تفضل موجودة على الـ Associated Prevention Profiles.
- الـ Agent يستمر في تطبيق الحماية.

احفظ الجدول ده كويس:

| Action | Agent Prevention | Server Detection |
| --- | --- | --- |
| Disable Agent | OFF | ON |
| Disable Server | ON | OFF |

**مثال عملي في SOC:**

عندك BIOC Rule بتكتشف PowerShell behavior مشبوه، وبتمنعه على الأجهزة.

- لو عايز توقف منع الـ Process مؤقتًا لكن تفضل تراقبه: Disable Agent.
- لو عايز توقف الـ Detection على السيرفر لكن تفضل تمنع الـ Process على الأجهزة: Disable Server.

Best Practice: اكتب Note توضح سبب تعطيل الـ Agent أو Server قبل الضغط على Yes.

## ثالثًا: IOC/BIOC Suppression Rules
## 1. What is Suppression?
الـ Suppression Rule بتحدد ظروف معينة يتم فيها استثناء IOC أو BIOC من المطابقة (Matching).

يعني بدل ما توقف Rule بالكامل، بتقول لـ Cortex:

"لو الـ Detection حصل في ظروف معينة، ما تعملش Match مع الحالة دي."

المسار:

`Settings > Exceptions Configuration > IOC/BIOC Suppression Rules`

الفرق بينها وبين Disable:

- Disable: تعطيل الـ IOC/BIOC Rule نفسها أو أحد مكوناتها.
- Suppression: استثناء Matches محددة بناءً على Conditions.

والميزة المهمة إن نفس Suppression Rule ممكن تتطبق على:

- IOC Rules
- BIOC Rules
- Both

## 2. Creating Suppression Rules
إنشاء Suppression Rule بيتم على مراحل:

1. **General**
   

   تحدد اسم الـ Suppression Rule.
   

2. **Rule Conditions**
   

   تحدد شروط الاستثناء باستخدام Process Attributes.
   

3. **Rule Scope**
   

   تحدد هل الـ Rule تنطبق على IOC أو BIOC أو الاثنين.
   

   

![image](assets/case-management-103.jpg)

### Rule Conditions
تقدر تستخدم مجموعة من الـ Process Attributes:

| Attribute | معناه |
| --- | --- |
| Hash | Hash الخاص بالملف |
| Name | اسم الـ Process |
| Path | مسار الملف |
| User Name | المستخدم الذي يعمل الـ Process تحت صلاحياته |

### أهم نقطة: Boolean AND
كل الـ Attribute-Value Pairs اللي بتحددها لازم تتطابق مع بعض عشان الـ Suppression Rule تتطبق.

مثال:

أنت عايز تعمل Suppression لـ Process معين:

```txt
Process Name = updater.exe
Path         = C:\Company\Updater\
Hash         = ABC123...
User Name    = SYSTEM
```

الـ Suppression هتتطبق فقط لما كل الشروط دي تتحقق مع بعض.

![image](assets/case-management-104.jpg)

لو شرط واحد بس مختلف، الـ Suppression Rule مش هتتطبق على الحالة دي.

### Rule Scope
تقدر تحدد:

- IOC
- BIOC
- Both IOC and BIOC

ولو اخترت BIOC، تقدر تحدد BIOC Rules معينة بدل تطبيق الاستثناء على كل BIOC Rules.

وده بيديك Granular Control أكبر.

## رابعًا: مقارنة مهمة للامتحان
| Feature | Custom Prevention | Suppression |
| --- | --- | --- |
| الهدف | منع سلوك على Endpoint | استثناء Detection Matches |
| مكان التنفيذ | Endpoint Agent | Cortex Detection/Matching |
| يعتمد على | Restrictions Profile | Suppression Conditions |
| يستخدم | BTP Rules | Process Attributes |
| النتيجة | Terminate matching process | Suppress matching IOC/BIOC |
| Pre-execution؟ | لا، Asynchronous | ليس آلية منع تنفيذ |

## خامسًا: أهم نقاط الحفظ
1. Custom Prevention Rules هي BIOC Rules يتم نقلها إلى Endpoints.
2. النقل يتم من خلال Restrictions Profiles.
3. يتم تطبيقها على Agent كـ BTP Rules.
4. الـ Agent يقدر يمنع النشاط المطابق للـ Rule.
5. Custom Prevention Rules هي Asynchronous وليست Pre-execution.
6. الـ Process يبدأ أولًا ثم يتم إنهاؤه إذا طابق الـ Rule.
7. Disable Agent = Prevention OFF وDetection ON.
8. Disable Server = Detection OFF وPrevention ON.
9. Suppression Rules مسارها `Settings > Exceptions Configuration > IOC/BIOC Suppression Rules`.
10. Suppression Conditions تشمل Hash وName وPath وUser Name.
11. كل الشروط لازم تتحقق — Boolean AND.
12. Suppression Scope ممكن يكون IOC أو BIOC أو Both.

**Correlation Rules**

الـ **Correlation Rules** من أقوى أنواع Detection Rules في Cortex؛ لأنها مش بتبحث عن Indicator واحد أو Behavior واحد فقط، لكنها بتربط مجموعة Events من مصادر مختلفة، وبتحلل العلاقة بينهم خلال فترة زمنية محددة.

خلينا نشرحها من منظور SOC Analyst، مع أمثلة عملية ونقاط الامتحان.

## 1. What are Correlation Rules?
الـ Correlation Rule بتستخدم **XQL** علشان تعمل Correlation بين Multi-events من أكثر من Data Source.

الهدف إننا نكتشف Attack Scenario مكوّن من عدة خطوات، بدل ما نكتشف كل Event بشكل منفصل.

### مثال عملي: Brute Force ثم Successful Login
تخيل إن عندك الأحداث دي:

1. **10:00 — Failed Login**
   

   المستخدم `admin` حاول يسجل الدخول وفشل.
   

2. **10:02 — Failed Login**
   

   نفس المستخدم فشل مرة تانية.
   

3. **10:04 — Failed Login**
   

   محاولات فاشلة متكررة من نفس الـ IP.
   

4. **10:05 — Successful Login**
   

   نفس الـ IP نجح في تسجيل الدخول.
   

5. **Correlation Rule Match**
   

   Cortex يربط الأحداث ببعض وينشئ Detection Issue.
   

كل Event لوحده ممكن يكون طبيعي، لكن ربط الأحداث مع بعض خلال 5 دقائق ممكن يكشف Brute Force Attack ناجح.

### الفرق بين IOC وBIOC وCorrelation
| Rule Type | طريقة الاكتشاف | مثال |
| --- | --- | --- |
| IOC | Static Indicator | Malicious Hash |
| BIOC | Behavioral Pattern | Suspicious PowerShell |
| Correlation | Multiple related Events | Failed Logins ثم Successful Login |

## 2. Requirements and Foundation
فيه 3 نقاط أساسية:

**Licensing Requirements**

الوصول إلى Correlation Rules بيعتمد على Cortex License المستخدم. لازم تراجع الترخيص المتاح عندك لأن المزايا ممكن تختلف.

**XQL Foundation**

الـ XQL هو الأساس في بناء Correlation Rules.

**Comprehensive Analysis**

تقدر تربط بيانات من مصادر مختلفة وتحللها خلال Time Frame وSchedule محددين.

## 3. Key Capabilities
الـ Correlation Rules عندها مجموعة مميزات مهمة:

| Capability | الاستخدام |
| --- | --- |
| Flexible Syntax | استخدام XQL لكتابة Correlation Logic معقدة |
| Actionable Alerts | إنشاء Alerts يمكن ربطها بـ Notifications وWorkflows |
| Additional Analysis | حفظ نتائج الـ Correlation في Dataset |
| Drill Down Query | التحقيق في الأحداث الأصلية بعد ظهور Alert |
| Alert Suppression | منع تكرار Alerts بناءً على Fields وTime Window |
| MITRE Mapping | ربط Rule بـ MITRE ATT&CK |
| Export and Import | نقل Rules بين Tenants باستخدام JSON |

**نقطة مهمة:**

Drill Down Query معناها إنك تقدر ترجع للأحداث التي أدت إلى الـ Alert وتفحصها بشكل أعمق.

## 4. Creating Correlation Rules
عندك طريقتين لبدء إنشاء Correlation Rule:

- `Threat Management > Detection Rules > Correlations`

![image](assets/case-management-105.jpg)

- من خلال XQL Search.

عملية الإنشاء بتتم على 3 مراحل:

1. **Rule Initiation — General Settings**
   

   بتحدد:
   

   - Rule Name
   - Description
2. **Query Definition**
   

   بتحدد:
   

   - XQL Query
   - Timing
   - Schedule
3. **Issue Configuration**
   

   لو عايز الـ Rule تنشئ Issues، بتحدد Issue Settings وبتعمل Mapping للحقول المطلوبة.
   

### مثال على XQL Logic
ده مثال توضيحي لفكرة الـ Correlation، مش XQL جاهز للتشغيل كـ Correlation Rule:

```txt
Failed Login Events
        +
Successful Login Event
        +
Same Source IP
        +
Same User
        +
Within 5 Minutes
        |
        v
Correlation Match
        |
        v
Generate Issue
```

## 5. Import and Export Correlation Rules
تقدر تعمل Export وImport للـ Correlation Rules باستخدام:

JSON Format

الميزة دي بتساعدك في:

- Backup للـ Rules.
- نقل Rules بين Tenants.
- مشاركة Detection Logic بين فرق SOC.
- Bulk Export وBulk Import لأكثر من Rule.

خد بالك: الـ Export/Import هنا خاص بالـ Correlation Rules وبيتم باستخدام JSON.

## 6. Key Components of Correlation Rules
دي أهم أجزاء لازم تكون فاهمها كويس.

### A. Time Schedule
![image](assets/case-management-106.jpg)

بتحدد الـ Rule هتشتغل إمتى وبأي تكرار.

الخيارات المذكورة في الدرس:

- Every X Minutes.
- Daily.
- Weekly.
- Custom Schedule.

مثال:

لو عندك Rule بتكتشف Lateral Movement، ممكن تخليها تعمل Run كل 5 دقائق بدل مرة واحدة يوميًا.

الاختيار بيعتمد على Detection Speed وUse Case.

### B. Issue Suppression Settings
![image](assets/case-management-107.jpg)

الهدف منها منع Issue Fatigue.

يعني لو نفس الـ Attack بيتكرر، مش لازم Cortex ينشئ نفس الـ Issue كل مرة.

تقدر تحدد:

- مدة الـ Suppression.
- Fields معينة يتم بناءً عليها منع التكرار.

مثال:

لو عندك Detection لنفس المستخدم ونفس الـ Source IP، ممكن تمنع إنشاء Alerts مكررة خلال مدة محددة.

**الفرق بين Issue Suppression وIOC/BIOC Suppression:**

- Correlation Issue Suppression: تمنع تكرار Issues الناتجة عن Correlation Rule.
- IOC/BIOC Suppression: تستثني Matches بناءً على Process Attributes وشروط محددة.

### C. Resulting Actions
![image](assets/case-management-108.jpg)

لما Correlation Rule تشتغل وتلاقي Match، عندك 3 أنواع من Resulting Actions:

**1. Generate Issues**

إنشاء Detection Issues عند وجود Match.

**2. Save Data to a Dataset**

حفظ النتائج في Dataset، وده مفيد لاختبار Rule جديدة وتحسينها قبل استخدامها.

**3. Update Lookup Datasets**

إضافة أو إزالة Entries من Lookup Dataset.

خلي بالك من النقطة الأخيرة؛ هنرجعلها في جزء Lookup Datasets.

### D. Issues Fields Mapping
لما تختار Generate Issues، تقدر تعمل Mapping للحقول اللي هتظهر في الـ Issue.

الهدف إنك تضيف Context للـ Case وتسهّل التحقيق.

![image](assets/case-management-109.jpg)

مثال:

| Field | Example |
| --- | --- |
| Username | admin |
| Source IP | 192.168.1.50 |
| Destination IP | 10.0.0.10 |
| Event Count | 25 |

بالتالي الـ Analyst يقدر يفهم تفاصيل الهجوم بشكل أسرع.

### E. MITRE ATT&CK Association
![image](assets/case-management-110.jpg)

تقدر تربط الـ Correlation Rule بـ:

- MITRE ATT&CK Tactics.
- MITRE ATT&CK Techniques.

مثال: Rule بتكتشف محاولات Credential Dumping ممكن تربطها بـ Credential Access Tactic.

وده بيساعد في تصنيف التهديدات وفهم الـ Attack Lifecycle.

## 7. Performance and Monitoring
ده جزء مهم جدًا في الامتحان وفي إدارة SOC Environment.

### A. Automatic Disabling of High-Volume Rules
Important Limit: 5,000 Hits

لو Correlation Rule وصلت إلى **5,000 Hits أو أكثر خلال 24 ساعة**، Cortex بيعملها Automatic Disable لمنع Issue Overload.

مثال:

| Rule | Hits in 24 Hours | Result |
| --- | --- | --- |
| Rule A | 1,200 | تعمل بشكل طبيعي |
| Rule B | 4,999 | لم تصل للحد |
| Rule C | 5,000 | Automatic Disable |
| Rule D | 8,000 | Automatic Disable |

الهدف هو حماية الـ Environment من العدد الكبير جدًا من الـ Issues.

### B. Correlations Auditing Dataset
لو عايز تراقب تنفيذ الـ Correlation Rules، عندك Dataset اسمه:

`correlations_auditing`

بيوفر معلومات عن:

- Query Initiation Time.
- Query End Time.
- Retry Attempts.
- Failure Reasons.
- Rule Execution Results.

**SOC Monitoring Example**

```txt
Correlation Rule: Brute Force Detection

Initiation Time: 10:00
End Time:        10:00:15
Retry Attempts:  1
Status:          Failed
Failure Reason:  Query Timeout
```

مثال توضيحي لشكل بيانات المراقبة، وليس سجلًا حقيقيًا.

### C. Query Limitations and Error Handling
من صفحة Correlation Rules تقدر تعرف الـ Rules اللي فيها Errors، وتفلتر عشان تظهر الأخطاء فقط.

الأخطاء المذكورة في الدرس:

| Error | المعنى |
| --- | --- |
| Invalid query | خطأ في الـ XQL Query |
| Query timeout | الـ Query تجاوز الوقت المسموح |
| Dependency correlation did not complete | Correlation تعتمد على نتيجة أخرى لم تكتمل |
| Unknown error | خطأ غير محدد |
| Delayed rule | الـ Rule متأخرة عن موعد تنفيذها |
| Dataset does not exist | الـ Dataset غير موجود |

**نصيحة SOC:** لو Rule مش بتشتغل، متبدأش بتعديل الـ Logic مباشرة. راجع Error Message و`correlations_auditing` الأول عشان تحدد سبب المشكلة.

## 8. Rule Management and Maintenance
من صفحة:

`Threat Management > Detection Rules > Correlations`

تقدر تعمل Right-click على Rule وتستخدم Pivot Menu.

| Action | وظيفته |
| --- | --- |
| View Related Issues | عرض الـ Issues المرتبطة |
| Open in XQL | فتح الـ Query في XQL |
| Execute Manually | تشغيل الـ Rule يدويًا |
| Preview | معاينة النتائج |
| Save as new | إنشاء نسخة جديدة |
| Export | تصدير Rule |
| Enable / Disable | تفعيل أو تعطيل Rule |
| Edit | تعديل Rule |
| Delete | حذف Rule |

### Filtering and Searching
تقدر تبحث عن Rules وتفلتر النتائج، خصوصًا الـ Rules اللي فيها Errors.

### Monitoring Rule Performance
تقدر تتابع أداء الـ Rules من خلال بيانات التنفيذ والأخطاء، وبالأخص `correlations_auditing`.

### Updating MITRE ATT&CK Associations
تقدر تعدل MITRE ATT&CK Associations للـ Rules لتكون متوافقة مع تصنيف التهديدات الحالي.

## 9. Lookup Datasets in Correlation Rules
ده من أهم أجزاء الدرس، وخصوصًا لو بتشتغل على Threat Intelligence وSOC Automation.

## What is a Lookup Dataset?
Lookup Dataset عبارة عن Dataset بتحتفظ ببيانات معينة تقدر تستخدمها في Correlation مع الأحداث.

مثال:

عندك قائمة IPs مشبوهة جاية من Threat Intelligence Feed.

بدل ما تكتب كل IP داخل الـ Query، تقدر تخزنها في Lookup Dataset وتستخدمها أثناء تحليل الأحداث.

**Threat Intelligence Feed**

185.XX.XX.10

192.XX.XX.25

203.XX.XX.50

**Lookup Dataset**

Stored Suspicious IPs

**Correlation Rule**

Compare incoming network events against lookup data

Matching Event Detected

## A. Update Lookup Datasets Using Correlation Rules
حسب الـ License، تقدر تستخدم Correlation Rules لإضافة أو إزالة Entries من Lookup Datasets.

العمليات المتاحة:

- Add entries.
- Remove entries.

مثال:

لو اكتشفت Correlation Rule إن IP معين مصدره Malicious، تقدر تضيفه إلى Lookup Dataset، وتستخدمه في Correlation Rules أخرى.

بالتالي الـ Lookup Dataset ممكن يتحدث بشكل Dynamic بدل ما تحدثه يدويًا كل مرة.

## B. Update Lookup Datasets Using APIs
Cortex بيوفر مجموعة APIs لإدارة Lookup Datasets.

احفظ الستة دول:

| API | الوظيفة |
| --- | --- |
| `add_data` | إضافة أو تحديث Entries |
| `remove_data` | حذف Entries |
| `get_data` | استرجاع Entries |
| `add_dataset` | إنشاء Lookup Dataset جديد |
| `delete_dataset` | حذف Lookup Dataset |
| `get_datasets` | عرض كل Lookup Datasets المتاحة |

**احفظ الفرق:**

- `add_data` = Add or Update.
- `remove_data` = Remove Entries.
- `get_data` = Retrieve Entries.
- `add_dataset` = Create Dataset.
- `delete_dataset` = Delete Dataset.
- `get_datasets` = List All Datasets.

**Alerting and Detection**

**Threat Detection Strategy**

ال  Cortex بيكوّن **استراتيجية متكاملة لاكتشاف التهديدات والاستجابة ليها**، مش مجرد SIEM بيجمع Logs أو EDR بيمنع Malware.

خلينا نقسمه بطريقة مناسبة للمذاكرة والـ SOC.

## 1. Cortex Threat Protections
Cortex بيعتمد على مجموعة من القدرات عشان يوفر رؤية شاملة واكتشاف واستجابة للتهديدات.

**1. Threat Visibility**

![image](assets/case-management-111.jpg)

رؤية شاملة للـ Network وEndpoints وCloud وSaaS والتأكد من متابعة الأنشطة الأمنية من مكان واحد.

**2. Behavioral Analytics**

![image](assets/case-management-112.jpg)

استخدام Machine Learning لتحليل سلوك المستخدمين والأجهزة واكتشاف الأنشطة غير الطبيعية.

مثال: User بيعمل Login الساعة 3 صباحاً من Location غير معتاد.

**3. Endpoint Protection**

![image](assets/case-management-113.jpg)

مراقبة الأجهزة واكتشاف Malicious Processes وSuspicious Behavior، مع إمكانية احتواء التهديد.

**4. Network Security Integration**

![image](assets/case-management-114.jpg)

دمج بيانات Network Devices وFirewalls مع Endpoint Data لاكتشاف هجمات مثل Lateral Movement وC2.

**5. Incident Investigation**

![image](assets/case-management-115.jpg)

تحليل التهديدات باستخدام Forensics وThreat Hunting، وفهم مصدر الهجوم وتأثيره على البيئة.

**6. Threat Intelligence**

![image](assets/case-management-116.jpg)

استقبال Threat Intelligence من Palo Alto ومصادر خارجية موثوقة، مثل Malicious IPs وDomains وFile Hashes.

**7. Scalability**

القدرة على التوسع مع زيادة عدد الأجهزة والبيانات وحجم المؤسسة.

**8. Attack Surface Management (ASM)**

![image](assets/case-management-117.jpg)

اكتشاف الأصول الخارجية والداخلية وتقييم Vulnerabilities والمخاطر من منظور المهاجم.

قدرات ASM المذكورة في الدرس متاحة كـ Add-on.

## 2. Coverage of MITRE ATT&CK Tactics
الدرس بيركز على 6 مراحل من الهجوم، وبيشرح إزاي Cortex يكتشف الأنشطة المرتبطة بيها.

## MITRE ATT&CK coverage
1. **Execution**
   

   المهاجم بيشغّل Malicious Code على الجهاز.
   

   

   مثال: تشغيل PowerShell لتنفيذ Payload.
   

   

   Cortex: Network Activity + Agent Data + WildFire.
   

2. **Persistence**
   

   المهاجم بيحاول يحافظ على وجوده داخل النظام.
   

   

   مثال: إنشاء Scheduled Task أو Registry Run Key.
   

3. **Discovery**
   

   المهاجم بيجمع معلومات عن البيئة.
   

   

   مثال: استخدام `ipconfig` و`net view` واكتشاف الأجهزة والخدمات.
   

4. **Lateral Movement**
   

   الانتقال من جهاز لجهاز آخر داخل الشبكة.
   

   

   مثال: استخدام Admin Credentials للوصول إلى جهاز آخر عن طريق SMB أو RDP.
   

5. **Command and Control (C2)**
   

   المهاجم بيتواصل مع جهاز مصاب لإرسال أوامر واستقبال بيانات.
   

   

   Cortex: تحليل Outbound Connections وDNS Lookups والـ Process Network Activity.
   

6. **Exfiltration**
   

   سرقة البيانات وإخراجها خارج المؤسسة.
   

   

   Cortex: مراقبة Outbound Traffic وحجم البيانات المنقولة.
   

**مهم:** الدرس بيقول إن التغطية دي لا تشمل كل MITRE ATT&CK Framework، وإنما مجموعة من الـ Tactics فقط.

## 3. Detection Rules and Analytics Use Cases
Detection Rules بتحدد Conditions معينة، ولما تتحقق القاعدة بيتم إنشاء Issue.

مثال عملي:

```txt
User Login
    |
    v
Access to Sensitive Resource
    |
    v
Outside Business Hours?
    |
    +---- Yes ----> Generate Issue
    |
    +---- No -----> No Alert
```

أهم استخدامات Detection Rules:

| Use Case | الهدف |
| --- | --- |
| Threat Detection | اكتشاف Malware وAttack Patterns |
| Insider Threat Detection | اكتشاف إساءة استخدام الموظفين للصلاحيات |
| Compliance Monitoring | متابعة الالتزام بالسياسات |
| Case Response | اكتشاف التهديدات وتسهيل بدء التحقيق والاستجابة |

## 4. Issues vs Cases
دي من أهم النقاط في الدرس، وخصوصاً إنك درست قبل كده Cases وIssues في Cortex.

Issue

**Individual Security Event**

إشعار ناتج عن اكتشاف نشاط مشبوه أو Security Condition معينة.

مثال:

- Suspicious PowerShell Execution.
- Malware Detection.
- Failed Authentication Pattern.

Related issues grouped together

Case

**Collection of Related Issues**

مجموعة من الـ Issues المرتبطة ببعضها، وبتحتاج تحقيق واستجابة بشكل أشمل.

مثال:

- Malware Execution.
- Persistence Creation.
- Lateral Movement.
- C2 Communication.

كل ده ممكن يتجمع في Case واحدة لو Cortex ربط الأحداث ببعضها.

**Use Case**

## What Is a Use Case?
الـ **Use Case** هي وصف للهدف الأمني اللي عايزين نحققه باستخدام أدوات الحماية والمراقبة.

بمعنى أبسط: إحنا عايزين نحمي إيه؟ وإيه النشاط اللي محتاجين نكتشفه؟

الدرس بيفرق بين نوعين:

**High-Level Use Case**

General Objective

Protecting against Insider Threat.

يعني حماية المؤسسة من الموظفين اللي ممكن يسيئوا استخدام صلاحياتهم.

**Specific Use Case**

Specific Scenario

Alerting when a user moves large amounts of data outside of the company.

يعني إصدار تنبيه لما موظف ينقل كمية كبيرة من بيانات الشركة إلى خارجها.

**الفرق المهم:**

- High-Level: الهدف الأمني العام.
- Specific: سيناريو محدد نقدر نعمل له Detection Rule.

وممكن High-Level Use Case واحدة يكون تحتها عدة Specific Use Cases، وكل واحدة مرتبطة بواحدة أو أكثر من Detection Rules.

## 2. Why Is a Use Case Important for Traditional SIEM?
الدرس ذكر 3 أسباب أساسية:

| السبب | الشرح |
| --- | --- |
| Defining | تحديد إيه اللي الـ SIEM مطلوب يحميه ويعمل Alert عليه |
| Customization | تخصيص الحماية حسب أكبر المخاطر اللي بتواجه المؤسسة |
| Simplicity | شرح الأفكار الأمنية المعقدة بطريقة سهلة لكل الأطراف |

مثال SOC:

الشركة عندها مشكلة في Insider Threat، فبدل ما نقول للـ SOC اعملوا Monitoring بشكل عام، بنحدد Use Cases زي:

- Large Data Transfer.
- Access to Sensitive Files.
- Unauthorized Access to Finance Systems.
- Suspicious USB Activity.

كده بقى عندنا أهداف واضحة نقدر نبني عليها Detection Rules.

## 3. Things to Consider When Working with Use Cases
الدرس حدد 5 اعتبارات:

**1. Make Sure They Are Well-Defined**

لازم الـ Use Case تكون واضحة ومحددة.

لو الهدف مش واضح، ممكن نعمل Detection Rule مش بتحقق النتيجة المطلوبة.

**2. Multiple Rules**

مش شرط نستخدم Rule واحدة معقدة لتحقيق Use Case.

أحياناً الأفضل استخدام Multiple Rules عشان تكون أسهل في التعديل والصيانة.

**3. Use Case Library Is Essential**

وجود مكتبة للـ Use Cases بيساعد الفريق يعيد استخدام السيناريوهات والقواعد الموجودة بدل ما يبدأ من الصفر.

**4. Check That You Have the Correct Sources and Logs**

لازم تتأكد إن عندك Log Sources المناسبة وإنها بتسجل البيانات المطلوبة.

مثلاً لو عايز تكتشف نقل ملفات من جهاز إلى USB، لازم تتأكد إن عندك Telemetry أو Logs بتوضح عمليات نقل الملفات والأجهزة المتصلة.

**5. Make Sure It Is Easily Understood**

لازم كل الأطراف تفهم السيناريو، سواء Security Analysts أو Developers أو Management.

وهنا بنستخدم Pseudocode.

## 4. What Is Pseudocode?
الـ **Pseudocode** هي طريقة لكتابة منطق البرنامج أو الـ Detection Rule بلغة بسيطة قريبة من اللغة الطبيعية.

**Example – Suspicious Data Transfer**

Pseudocode

```txt
IF user transfers large amounts of data
   AND destination is external
THEN
   Generate Security Alert
```

الفكرة

لو المستخدم نقل كمية كبيرة من البيانات إلى جهة خارجية، اعمل Alert.

خلي بالك من نقطة مهمة:

**Pseudocode is NOT executable code.**

يعني الكمبيوتر مش بيقدر ينفذها مباشرة. هي مجرد طريقة لتوضيح Logic قبل تحويله إلى لغة أو Query فعلية زي XQL.

## 5. Coding a Rule Using Pseudocode
الدرس حدد 7 خطوات لتصميم Pseudocode:

1. **Define the Purpose**
   

   حدد الهدف من الـ Rule.
   

   

   مثال: Detect unauthorized access to finance systems.
   

2. **Identify Inputs and Outputs**
   

   حدد البيانات المطلوبة والنتيجة المتوقعة.
   

   

   Inputs: Username, Destination System, Timestamp.
   

   

   Output: Security Alert.
   

3. **Outline the Control Flow**
   

   حدد ترتيب تنفيذ الخطوات واستخدام Loops وConditionals وFunction Calls.
   

4. **Specify Conditions**
   

   حدد الشروط اللي لو اتحققت يحصل Detection.
   

   

   مثال: User Department ≠ Finance AND Access to Finance System.
   

5. **Use Plain Language**
   

   اكتب المنطق بلغة بسيطة ومفهومة، بعيداً عن تعقيدات Syntax.
   

6. **Add Comments**
   

   أضف تعليقات توضح الهدف من كل خطوة.
   

7. **Test and Validate**
   

   راجع المنطق وتأكد إنه بيحقق النتيجة المطلوبة.
   

احفظ ترتيب الخطوات السبعة؛ وارد جداً ييجي سؤال مباشر عن ترتيبها أو وظيفة خطوة معينة.

## 6. What Is XQL?
Important

**XQL = Cortex Query Language**

دي لغة الاستعلام الخاصة بـ Cortex، بنستخدمها للبحث وتحليل البيانات الموجودة داخل المنصة.

بتساعدنا في:

- Threat Hunting.
- Case Response.
- Forensic Analysis.
- Investigating Network Events.
- Investigating Endpoint Events.

### أهم فرق بين XQL وSQL
XQL مش SQL، رغم وجود تشابه في بعض الوظائف.

أهم اختلاف إن XQL بتستخدم Stages، وكل Stage بتنفذ عملية معينة، وبتفصل بينهم باستخدام Pipe `|`.

مثال مبسط:

```txt
dataset = xdr_data
| filter event_type = ENUM.PROCESS
| fields event_type, actor_process_image_name
| sort desc _time
```

الفكرة:

1. `dataset`: اختار مصدر البيانات.
2. `filter`: فلتر النتائج.
3. `fields`: حدد الأعمدة اللي عايز تعرضها.
4. `sort`: رتب النتائج.

## 7. Components of XQL
الدرس بيقسم مكونات XQL إلى 3 أنواع:

| Component | الوظيفة |
| --- | --- |
| Stages | تنفيذ عمليات الاستعلام |
| Functions | تنفيذ عمليات أو حسابات على البيانات |
| Operators | تطبيق المقارنات والعمليات المنطقية |

الـ Stages المذكورة في الدرس:

- `dataset`
- `fields`
- `filter`
- `join`
- `sort`

## 8. XQL Language Features
XQL بتدعم:

1. Simple Queries.
2. Joins and Unions.
3. Aggregations.
4. Filters.
5. Standard Datasets.
6. Custom-Imported Datasets.
7. Presets.

**Presets:** مجموعات جاهزة من البيانات مرتبطة بنوع معين من النشاط، مثل Authentication أو File Transfers.

### Useful XQL Command: alter
الـ `alter` بتسمح لك بإنشاء Fields جديدة داخل Query.

مثال الدرس:

```txt
| alter X="example one", B="example two"
```

هنا أنشأنا Field اسمه `X` وField اسمه `B` في نفس الـ Stage باستخدام Comma.

## 9. Accessing XQL Development Environment
الدرس ذكر 4 طرق للوصول إلى XQL Development Environment:

**Method 1 – Query Builder**

`Investigation & Response > Query Builder`

**Method 2 – Query Center**

افتح Query Center واضغط `+ New XQL Query`.

**Method 3 – Browser**

أضف `/xql` بعد Base URL الخاص بالمنصة.

**Method 4 – Quick Launcher**

افتح Quick Launcher واكتب `/XQL` واضغط Enter واختار المسار الظاهر.

## 10. XQL Search Page Basics
الجزء الظاهر من الملف بيشرح أول عنصرين:

**XQL Editor**

- المكان اللي بتكتب فيه XQL Queries.
- Color Coding.
- Autocomplete.
- إظهار Syntax Errors أثناء الكتابة.

**Search Period Specification**

بتحدد الفترة الزمنية اللي عايز تعمل Search خلالها.

مثلاً: آخر ساعة، آخر 24 ساعة، أو فترة زمنية محددة.

ده مهم جداً لأنك في التحقيق الأمني محتاج تحدد Time Frame مناسب للأحداث اللي بتدور عليها.

**ThreatDetection Tools**

## IOC – Indicator of Compromise
الـ IOC هو Artifact أو قيمة محددة بتشير إلى وجود Malware أو نشاط خبيث.

بمعنى أبسط: عندك معلومة عن Threat معروف، وعاوز تدور عليها في الـ Environment بتاعك.

**File Hash**

![image](assets/case-management-118.jpg)

Malware معروف بالـ SHA256 Hash.

![image](assets/case-management-119.jpg)

**IP Address**

IP معروف إنه مرتبط بـ C2 Server.

![image](assets/case-management-120.jpg)

**Domain Name**

Domain معروف إنه بيستضيف Phishing أو Malware.

![image](assets/case-management-121.jpg)

**Registry Key / File Path**

Registry Key أو File Path معروف إنه مرتبط بتهديد.

### IOC Purpose
الـ IOC بيشتغل زي الـ Fingerprint للتهديد.

مثلاً Threat Intelligence Feed بعتلك:

```txt
Malicious IP: 185.XX.XX.10
SHA256: abc123...
Domain: evil-example.com
```

تضيف الـ Indicators دي في Cortex XDR، والنظام يقدر يكتشف وجودها في البيئة.

### IOC Rules في Cortex XDR
من:

`Detection Rules → IOC`

تقدر تعمل:

- Add IOC
- Edit
- Disable
- Delete
- Import IOCs

**مهم جداً للامتحان:**

الـ IOC Rule Attributes:

| Attribute | المعنى |
| --- | --- |
| Indicator | قيمة الـ IOC نفسها |
| Type | نوع الـ Indicator |
| Expiration Date | تاريخ انتهاء صلاحية الـ IOC |
| Reputation | مستوى موثوقية الـ IOC |

أنواع الـ Type المذكورة:

- Full Path
- File Name
- Domain
- Hash

Exam Tip

الـ IOC في Cortex XDR ليس لديه `Name` Attribute؛ لأن قيمة الـ Indicator نفسها هي اللي بتحدد هويته وبتضمن uniqueness داخل جدول IOC.

يعني مينفعش تضيف نفس Indicator مرتين.

## 2. BIOC – Behavioral Indicator of Compromise
هنا الاختلاف الأساسي.

الـ BIOC مش بيدور بس على قيمة معروفة زي Hash أو IP، لكنه بيدور على **سلوك معين ممكن يدل على هجوم**.

مثلاً:

مهاجم شغّل PowerShell بالأمر ده:

```txt
powershell.exe -EncodedCommand <Base64>
```

الـ IOC ممكن مايعرفش يكتشفه لو مفيش Hash أو Indicator معروف.

لكن BIOC ممكن يكتشف السلوك ده بناءً على شروط الـ Rule.

### أمثلة على BIOC Detection
**Processes**

![image](assets/case-management-122.jpg)

اكتشاف Process مشبوه، زي Word بيعمل Spawn لـ PowerShell.

**Registry**

![image](assets/case-management-123.jpg)

اكتشاف تعديل Registry لإضافة Persistence.

**Files**

![image](assets/case-management-124.jpg)

اكتشاف إنشاء أو تعديل ملفات بطريقة مشبوهة.

![image](assets/case-management-125.jpg)

**Network Activity**

اكتشاف اتصالات Network مشبوهة.

### BIOC Attributes
دي مهمة جداً تحفظها:

| Attribute | Description |
| --- | --- |
| Global Rule ID | رقم عالمي مميز للـ Global BIOC |
| Name | اسم الـ Rule |
| Type | نوع الهجوم أو Attack Stage |
| Behavior | شروط البحث عن السلوك |
| Severity | خطورة الـ Issues الناتجة |
| # of Issues | عدد الـ Matches |
| Source | مصدر الـ Rule |
| MITRE ATT&CK Tactic | الـ Tactic المرتبطة بالـ Rule |

### مثال عملي من SOC
تخيل عندك الـ Detection دي:

```txt
IF:
  WINWORD.EXE
  creates
  powershell.exe

AND:
  powershell.exe
  contains suspicious arguments

THEN:
  Generate Security Issue
```

ده BIOC؛ لأنه بيعتمد على علاقة وسلوك الـ Processes، مش مجرد Hash معروف.

## 3. IOC vs BIOC
دي أهم مقارنة في الدرس.

| IOC | BIOC |
| --- | --- |
| Detects known indicators | Detects suspicious behavior |
| Hashes | Process behavior |
| IP addresses | Registry modifications |
| Domains | File activities |
| File paths | Network behavior |
| Indicator-based | Behavior-based |

**احفظها بالطريقة دي:**

- IOC = What is malicious?
- BIOC = What is the suspicious behavior?

مثال: لو معاك Hash لملف Malware معروف، استخدم IOC.

لو عاوز تكتشف Word بيشغل PowerShell بطريقة مشبوهة، استخدم BIOC.

## 4. Correlation Rules
دي بقى مرحلة أكثر تقدماً في Detection Engineering.

الـ Correlation Rule بتربط أكتر من Event من مصادر مختلفة علشان تكتشف Attack Pattern كامل.

يعني بدل ما تشوف كل Event لوحده، بتربطهم ببعض وبتفهم السياق.

![image](assets/case-management-126.jpg)

### مثال عملي: Account Compromise
تخيل حصلت الأحداث دي:

1. **Failed Login Attempts**
   

   User عمل 20 محاولة Login فاشلة.
   

2. **Successful Login**
   

   بعد المحاولات الفاشلة حصل Login ناجح.
   

3. **Privilege Escalation**
   

   الحساب حصل على صلاحيات Admin.
   

4. **Data Exfiltration**
   

   الحساب بدأ ينقل كمية كبيرة من البيانات لخارج الشركة.
   

كل Event لوحده ممكن يكون له تفسير طبيعي، لكن لما تربطهم مع بعض في فترة زمنية محددة، ده ممكن يشير إلى Account Compromise.

وده دور الـ Correlation Rule.

### Correlation Rules في Cortex XDR
بتعتمد على:

- XQL-based Engine.
- Multi-event analysis.
- Multiple data sources.
- Scheduled execution.
- Issue generation.
- Issue suppression.
- MITRE ATT&CK mapping.

يعني تقدر تكتب XQL Query تربط Events ببعض، وتحولها إلى Correlation Rule تعمل بشكل دوري أو Real-Time.

## 5. Real-Time vs Scheduled Rules
الـ Correlation Rules عندها نوعين من الـ Execution Schedule:

**Real-Time**

Immediate

![image](assets/case-management-127.jpg)

بتعالج البيانات عند Ingestion، وده بيساعد في اكتشاف الأنشطة وقت حدوثها.

**Scheduled**

Periodic

[RSA NetWitness SIEM v1.2.1 \| FortiSOAR 1.2.1 \| Fortinet Document Library](https://images.openai.com/static-rsc-4/VlRdpfwIlP1GqdBBr5nKBcp5hLvyBaUK7g32eJUY4EuZg_MFVS3q33Omms86J8cEVdAdoCe3fi9KmWP7DqjgyuBHtPGmshCt7W-mpNFxygx4QoA_KRKYiltVLdoQXflFvLqUKi-eI1KmkAUbpeChb53O_tuwUjcEl3d1zUFUCro?purpose=inline)

[docs.fortinet.com](https://docs.fortinet.com/document/fortisoar/1.2.1/rsa-netwitness-siem/942/rsa-netwitness-siem-v1-2-1?utm_source=chatgpt.com)

بتنفذ الـ Rule حسب Schedule محدد، وده مفيد في Retrospective Analysis وReporting واكتشاف الأنماط على مدى فترة.

**مثال:**

- Real-Time: اكتشاف نشاط مشبوه بمجرد وصول الـ Events.
- Scheduled: كل ساعة راجع آخر ساعة من الـ Logs وابحث عن محاولات Brute Force.

## 6. Contextualized Issues
الميزة هنا إن الـ Correlation Rule مش بس بتقولك إن فيه Alert حصل.

هي بتوفر Context عن الأحداث اللي ساهمت في تكوين الـ Detection.

يعني Analyst يقدر يشوف:

- الأحداث المرتبطة بالـ Detection.
- العوامل اللي أدت إلى ظهور الـ Issue.
- العلاقة بين الأحداث المختلفة.

وده بيساعد في Investigation أسرع.

## 7. Issue Suppression
أحياناً الـ Rule بتطلع عدد كبير من الـ Issues بسبب نشاط متكرر أو معروف إنه طبيعي.

هنا تستخدم Issue Suppression.

مثلاً عندك Service Account بيعمل Login بشكل متكرر، والنشاط ده طبيعي.

تقدر تحدد Suppression Criteria علشان تقلل الـ Noise وتخلي الـ Analyst يركز على الـ Actionable Issues.

## 8. MITRE ATT&CK Mapping
تقدر تربط Correlation Rules بـ MITRE ATT&CK Tactics وTechniques.

مثلاً:

| Attack Behavior | MITRE Tactic |
| --- | --- |
| Credential Dumping | Credential Access |
| Lateral Movement | Lateral Movement |
| Data Exfiltration | Exfiltration |
| Privilege Escalation | Privilege Escalation |

الفائدة: تعرف الـ Rule بتغطي أنهي مرحلة من مراحل الهجوم، وتقدر تقيس Detection Coverage.

## Case Management
Overview of Cases

## What Are Cases?
الـ Case هي مجموعة من:

- Issues
- Artifacts
- Assets
- Hosts
- Users

كلهم مرتبطين بنفس Threat Event أو Attack.

### مثال عملي من SOC
تخيل إن Attacker قدر يخترق جهاز موظف، وبعدها بدأ ينفذ هجمات مختلفة:

![image](assets/case-management-128.jpg)

بدل ما الـ Analyst يفتح 4 Issues منفصلين، يقدر يفتح Case واحدة ويشوف العلاقة بينهم.

## 2. How Cortex Creates a Case
Cortex بيستخدم Predefined Rules علشان يحدد هل الـ Issues مرتبطة ببعض ولا لأ.

بيأخذ في الاعتبار Attributes مختلفة، منها:

1. **Source of Issue:** مصدر الـ Issue.
2. **Issue Type:** نوع الـ Detection.
3. **Time Period:** الوقت اللي حصلت فيه الأحداث.
4. **Causality Chain:** العلاقة السببية بين الأحداث.

### Case Creation Logic
![image](assets/case-management-129.jpg)

**مهم:** مش أي Issues بتحصل في نفس الوقت بتتحط في نفس Case؛ لازم Cortex يحدد إنها مرتبطة وفق قواعد التجميع والـ Causality.

## 3. Why Cases Are Important?
الـ Cases بتساعد الـ SOC Team في:

| Function | Explanation |
| --- | --- |
| Prioritize | تحديد الحالات الأكثر خطورة |
| Track | متابعة حالة التحقيق |
| Triage | تقييم الـ Case مبدئياً |
| Investigate | تحليل الهجوم والأحداث |
| Remediate | اتخاذ إجراءات المعالجة |

كمان الـ Case ممكن تعرض معلومات زي:

- Case Description
- Status
- Severity
- Involved Hosts
- Involved Users
- MITRE ATT&CK Tactics & Techniques
- Key Artifacts

### MTTD and MTTR
دي نقطة مهمة جداً في الدرس.

- **MTTD – Mean Time To Detect:** متوسط الوقت اللازم لاكتشاف التهديد.
- **MTTR – Mean Time To Resolve:** متوسط الوقت اللازم لحل المشكلة أو الاستجابة لها.

الـ Cases بتساعد في تقليل الوقت ده عن طريق تجميع المعلومات وتوفير Context للـ Analyst، بالإضافة لإمكانية إثرائها بـ Threat Intelligence.

## 4. Case Thresholds
دي من أهم النقاط اللي ممكن تيجي في الامتحان.

Cortex عنده 4 Thresholds بتحدد إمتى الـ Case تتوقف عن استقبال Issues جديدة، والـ Issues المرتبطة بعد كده ممكن تتجمع في Case جديدة.

## 30
Days

**1. Case Age**

بعد مرور 30 يوم من تاريخ إنشاء الـ Case.

## 14
Days

**2. Last Issue Detection**

بعد مرور 14 يوم من آخر Issue تم اكتشافها داخل الـ Case، مع استثناء Backward-Scan Issues.

## 1,000
Issues

**3. Issue Limit**

لما الـ Case توصل إلى 1,000 Issue.

**4. Case Resolved**

بمجرد ما الـ Case تتحدد كـ Resolved، أي Issues جديدة مرتبطة بيها تروح إلى Case جديدة.

**مثال مهم:**

عندك Case فيها 200 Issues، والـ Case وصلت إلى 1,000 Issue.

لو ظهرت Issue جديدة مرتبطة بنفس الهجوم، Cortex مش هيضيفها للـ Case القديمة، لكن هتتجمع في Case جديدة.

## 5. External Integrations – WildFire
Cortex بيستفيد من التكامل مع WildFire علشان يضيف Threat Intelligence للـ Investigation.

من أهم الحاجات اللي الدرس ذكرها:

**WildFire Verdicts for Key Artifacts**

يعني لو عندك Malware File داخل الـ Case، ممكن تشوف WildFire Verdict المرتبط بالـ Artifact.

مثلاً:

- Malicious
- Benign
- Unknown

وده بيساعد الـ Analyst يفهم طبيعة الملف وسلوكه، خصوصاً لو الملف غير معروف مسبقاً.

[Announcing Cortex XDR Managed Threat Hunting – Community Edition and New XDR Features](https://images.openai.com/static-rsc-4/LCtxeKCc5l_jmJ0ty9niXTUNrEB_Yjsjo36Ljg7Iajp3cuwYYq7JDbZ61Ig-gOlmJ9EL4nEx3db7Eb7YdYz4bFDMlNi1nkCNEEzfQo_NYlCS4ZC3iYNDwIiW1D8dcgWwIU6wTBD1M81cOHbx5vwljmxpsXBp87Yakea5UMsMY5s?purpose=inline)

[paloaltonetworks.com](https://www.paloaltonetworks.com/blog/2020/02/cortex-managed-threat-hunting/?utm_source=chatgpt.com)

## 6. Case Management
إدارة الـ Cases مش مجرد إنك تشوف الـ Alerts؛ دي عملية كاملة لإدارة التحقيق والاستجابة.

الدرس ذكر 3 أسباب رئيسية لأهمية Case Management:

**1. Security Breach Mitigation**

تقليل تأثير الاختراق ومنع انتشار الهجوم أو تقليل خسائره.

**2. Identifying Security Threats**

فهم التهديدات والثغرات وتحليل أسبابها لتحسين الحماية مستقبلاً.

**3. Data Protection**

حماية البيانات الحساسة زي:

- Customer Information
- Intellectual Property
- Financial Records

**Case Management View**

علشان تفتح الـ Cases في Cortex XDR:

`Cases & Issues → Cases`

هتلاقي عندك طريقتين أساسيتين لعرض الـ Case:

- **Case List View:** عرض كل الـ Cases في جدول.
- **Details Pane View:** فتح Case معينة وعرض تفاصيلها.

![image](assets/case-management-130.jpg)

### Case List View
ده الجدول الرئيسي اللي بتشوف منه كل الـ Cases الموجودة عندك.

تقدر تعمل Filter وSort باستخدام:

| Field | الاستخدام |
| --- | --- |
| Status | حالة الـ Case |
| Score | درجة تقييم الخطورة |
| Severity | مستوى الخطورة |
| Timestamp | وقت إنشاء أو تحديث الـ Case |

**مثال SOC:**

لو عندك 100 Case وعاوز تبدأ بالـ Cases الأكثر خطورة:

1. افتح Cases.
2. اعمل Sort حسب Score أو Severity.
3. ابدأ بالـ Cases ذات الأولوية الأعلى.

### Details Pane View
لما تختار Case معينة، هتفتح الـ Details Pane.

وده المكان اللي هتعمل منه Investigation وتراجع الـ Issues والـ Artifacts وتنفذ Remediation Actions.

الـ Details Pane فيها 6 Tabs أساسية.

## 2. The Six Case Tabs
دي أهم نقطة في الدرس. لازم تعرف كل Tab مسؤولة عن إيه.

![image](assets/case-management-131.jpg)

## 1. Overview
Case Summary

ده الـ Dashboard الخاص بالـ Case، وبيعرض لك ملخص شامل عن الهجوم.

بيحتوي على:

- Case Header: المعلومات الأساسية عن الـ Case.
- MITRE ATT&CK Tactics & Techniques.
- Summarized Timeline.
- Number of Issues.
- Issue Sources.
- Associated Hosts.
- Associated Users.

**مثال:**

عندك Case مرتبطة بهجوم على جهاز موظف.

من الـ Overview تقدر تعرف بسرعة:

- كام Issue حصلت؟
- كام Host متأثر؟
- أنهي Users مرتبطين بالهجوم؟
- إيه الـ MITRE Tactics اللي ظهرت؟
- إيه مصادر الـ Issues؟

![image](assets/case-management-132.jpg)

**ليه مهم؟**

بيساعدك تفهم الـ Big Picture قبل ما تبدأ التحقيق بالتفصيل.

كمان تقدر تشوف Breakdown لمصادر الـ Cases، وده مفيد لو محتاج تعمل Tuning للـ Detection Rules.

## 2. Key Assets & Artifacts
Investigation Evidence

الـ Tab دي بتعرض الـ Assets والـ Artifacts المرتبطة بالـ Case.

الفرق بينهم:

- **Assets:** الموارد المتأثرة، زي Hosts وUsers.
- **Artifacts:** الأدلة والعناصر المرتبطة بالهجوم، زي Files وIP Addresses وDomains.

[selecthub.com](https://www.selecthub.com/p/xdr-software/cortex-xdr/?utm_source=chatgpt.com)

**مثال عملي:**

عندك Case فيها Suspicious PowerShell Execution.

تدخل Key Assets & Artifacts وتراجع:

| Artifact | Example |
| --- | --- |
| Host | WIN-CLIENT-01 |
| User | Ahmed |
| File | suspicious.exe |
| IP Address | 185.x.x.x |
| Domain | malicious-domain.com |

تقدر تفتح تفاصيل الـ Artifacts وتحقق فيها بشكل أعمق.

**SOC Tip:** لو عاوز تعرف الجهاز والمستخدم والملف والـ IP المرتبطين بالهجوم، ابدأ من هنا.

## 3. Issues & Insights
Detection Details

الـ Tab دي بتعرض جدول بكل الـ Issues والـ Insights المرتبطة بالـ Case.

تقدر منها:

- تختار Issue معينة.
- تفتح تفاصيل الـ Detection.
- تعمل Investigation.
- تنفذ Actions متاحة على الـ Issue.

![image](assets/case-management-133.jpg)

**مثال:**

Case واحدة تحتوي على:

| Issue | Description |
| --- | --- |
| Issue 1 | Suspicious PowerShell |
| Issue 2 | Credential Dumping |
| Issue 3 | Lateral Movement |
| Issue 4 | Malicious File |

بدل ما تتعامل مع كل Issue بمعزل عن الباقي، تقدر تشوفهم كلهم في نفس الـ Case.

**فرق مهم:**

- Overview: ملخص الـ Case.
- Issues & Insights: تفاصيل الـ Issues والـ Insights نفسها.

## 4. Timeline
Chronological View

الـ Timeline بتعرض الأحداث والتغييرات المرتبطة بالـ Case بترتيب زمني.

زي:

- Case Created.
- Case Assigned.
- Case Updated.
- Case Resolved.
- Automated Case Updates.
- Automation Actions.

![image](assets/case-management-134.jpg)

**مثال عملي:**

تخيل Case حصل فيها الآتي:

1. **09:00 AM – Case Created**
   

   Cortex أنشأ Case جديدة.
   

2. **09:05 AM – Assigned**
   

   تم إسناد الـ Case إلى SOC Analyst.
   

3. **09:15 AM – Investigation**
   

   Analyst بدأ التحقيق.
   

4. **09:30 AM – Automation Action**
   

   تم تنفيذ Security Action.
   

5. **10:00 AM – Resolved**
   

   تم إغلاق الـ Case.
   

**امتى تستخدمها؟**

لو عاوز تعرف مين عمل إيه؟ وإمتى؟ وإيه الإجراءات اللي اتنفذت على الـ Case؟

استخدم Timeline.

## 5. Case War Room
ChatOps

دي من أهم الـ Features في الدرس.

الـ Case War Room بتوفر بيئة Investigation تفاعلية باستخدام ChatOps.

تقدر تستخدم CLI Commands علشان تنفذ مهام متعلقة بالـ Case، زي:

- Investigation Commands.
- Security Actions.
- Scripts.
- Commands.
- Automation Tasks.

الميزة الأساسية إنك تقدر تنفذ المهام دي من غير ما تضطر تنتقل بين Consoles مختلفة.

![image](assets/case-management-135.jpg)

**مثال SOC:**

بدل ما تفتح Console مختلفة علشان تنفذ Script أو Security Action، تقدر تستخدم War Room كواجهة موحدة للتعامل مع الـ Case.

خلي بالك: الـ War Room مش مجرد مكان لعرض الـ Logs؛ دي بيئة لتنفيذ أوامر وإجراءات التحقيق.

## 6. Executions
Causality View

الـ Executions Tab بتعرض الـ Causality View الخاصة بالـ Issues الموجودة داخل الـ Case.

يعني بتشوف الـ Process Execution Chain اللي أدى إلى ظهور الـ Issue.

![image](assets/case-management-136.jpg)

**مثال عملي:**

تخيل الـ Process Chain دي:

**WINWORD.EXE**

Microsoft Word

**CMD.EXE**

Command Prompt

**POWERSHELL.EXE**

Suspicious

**SUSPICIOUS.EXE**

Created / Executed

من خلال Causality View تقدر تفهم:

- مين الـ Parent Process؟
- مين الـ Child Process؟
- إيه الـ Process اللي بدأ النشاط؟
- إزاي وصلنا للـ Suspicious Activity؟

**Exam Tip:** Executions = Causality View + Process Execution Chain.

## 3. Managing Cases
بعد ما تعمل Investigation، محتاج تدير الـ Case نفسها.

Cortex بيسمح لك بتعديل:

| Attribute | وظيفته |
| --- | --- |
| Severity | مستوى الخطورة |
| Name | اسم الـ Case |
| Description | وصف الـ Case |
| Score | تقييم الـ Case |
| Assignee | الشخص المسؤول |
| Status | حالة التحقيق |

كمان تقدر تعمل **Merge Cases** لو عندك Cases مرتبطة ببعض ومحتاج تجمعها لإدارة أسهل.

## Case Scoring
الـ Case Score بيستخدم في تحديد أولوية الاستجابة.

Cortex بيدعم:

- Rule-based scoring.
- Manual score adjustments.

يعني الـ Score ممكن يتحسب بناءً على Rules، وممكن يتعدل يدوياً حسب احتياج التحقيق.

**مثال:**

Case فيها Credential Dumping وLateral Movement ممكن تحتاج أولوية أعلى من Case فيها Detection منخفض الخطورة.

مهم: Severity وScore مش نفس الحاجة؛ Severity بتوضح مستوى الخطورة، أما Score فهو تقييم رقمي أو قيمة لتحديد الأولوية.

## 4. Assigned and Status
## Assigning Cases
تقدر تحدد مين الـ Analyst المسؤول عن الـ Case.

مثلاً:

- SOC Analyst 1
- SOC Analyst 2
- Incident Responder

وممكن تسيبها:

`Unassigned`

وده مفيد في تنظيم توزيع الـ Cases على فريق الـ SOC.

## Case Status Updates
الـ Status بتوضح حالة الـ Investigation.

أمثلة من الدرس:

| Status | المعنى |
| --- | --- |
| New | Case جديدة |
| Under Investigation | جاري التحقيق |
| Resolved | تم حل الـ Case |

وتقدر تعمل Custom Case Statuses، لكن لازم تستخدمها بحذر لأنها ممكن ما تكونش مدعومة في كل الوظائف أو تؤثر على طريقة تعامل Cortex مع الـ Cases.

## 5. Resolution & Issue Handling
لما تيجي تعمل Resolve للـ Case، Cortex بيطلب منك تحدد Resolution Reason.

ممكن تضيف Comments، وكمان تختار هل عاوز تعمل Resolve لكل الـ Issues المرتبطة بالـ Case ولا لأ.

## Resolution Reasons
دي لازم تحفظها كويس:

**True Positive**

الـ Case كانت تهديد حقيقي وتم التعامل معاه بنجاح.

مثال: Malware حقيقي وتم عزله ومعالجته.

**False Positive**

الـ Case لم تكن تهديداً حقيقياً.

مثال: برنامج شرعي تم اكتشافه بالخطأ كـ Malware.

**Security Testing**

الـ Case ناتجة عن اختبار أمني أو Simulation.

مثال: Red Team أو Penetration Testing.

**Known Issue**

المشكلة مرتبطة بمشكلة معروفة أو مستمرة بالفعل.

**Duplicate Case**

الـ Case مكررة من Case أخرى.

**مثال مهم:**

لو عندك Case بسبب Red Team Exercise، متختارش False Positive؛ لأن النشاط حصل فعلاً لكنه كان جزءاً من اختبار أمني.

الاختيار المناسب هو `Security Testing`.

## 6. Custom Case Fields, Layouts & Layout Rules
الجزء ده متقدم شوية، وبيتكلم عن إزاي تخصص شكل ومحتوى الـ Cases حسب احتياجات المؤسسة.

تخيل إن الشركة عندها SOC Team بيتعامل مع:

- Endpoint Security Cases.
- Cloud Security Cases.
- Email Security Cases.

كل نوع محتاج معلومات مختلفة.

بدل ما تستخدم نفس شكل الـ Case لكل الأنواع، تقدر تعمل Custom Fields وCustom Layouts وLayout Rules.

## A. Custom Case Fields
الـ Custom Fields هي حقول إضافية أنت بتنشئها بنفسك علشان تعرض معلومات مش موجودة في الـ Default Case Fields.

المسار:

`Settings → Configurations → Object Setup → Cases → Fields`

وبعدين:

`+ New Field`

![image](assets/case-management-137.jpg)

عند إنشاء Field جديد هتحتاج تحدد:

1. Field Type.
2. Field Name.
3. Save.

### أمثلة عملية
تخيل إنك عاوز تضيف:

| Custom Field | Example |
| --- | --- |
| Department | IT |
| Business Unit | Finance |
| Asset Owner | Ahmed |
| Ticket Number | INC-1025 |
| Data Classification | Confidential |

### استخدامات Custom Fields
الدرس ذكر 3 استخدامات مهمة:

1. Mapping raw JSON fields من الـ Incoming Issues.
2. عرض Custom Fields في Case Table.
3. استخدام Custom Fields في Correlation Rules، بحيث الـ Issues الناتجة من XQL يتم ربط نتائجها بالـ Custom Case Fields.

النقطة الثالثة مهمة جداً لو بتعمل Detection Engineering.

## B. Custom Case Layouts
الـ Layout هو شكل وتنظيم صفحة الـ Case نفسها.

تقدر تحدد:

- الحقول اللي تظهر.
- الـ Tabs.
- الـ Sections.
- الـ Buttons.

المسار:

`Settings → Configurations → Object Setup → Cases → Layouts`

وبعدين:

`+ New Layout`

![image](assets/case-management-138.jpg)

### خطوات إنشاء Layout
**Step 1 – Create New Layout**

افتح Layouts واضغط + New Layout.

**Step 2 – Add Tabs**

تقدر تضيف Tab جديدة عن طريق:

`New Tab`

**Step 3 – Add Sections**

تقدر تضيف Section من:

`+ New`

أو تسحب Section من Sections Library.

**Step 4 – Edit Section Settings**

اختار:

`New Section → Edit Section Settings`

وعدل الإعدادات حسب احتياجك.

**Step 5 – Add Fields and Buttons**

من Fields and Buttons Library، اسحب الـ Fields إلى الـ Sections.

وتقدر تضيف Button عن طريق:

`+ New Button`

### Custom Buttons
دي نقطة مهمة.

لما تعمل Button جديد، تقدر تحدد:

- Button Name.
- Button Color.
- Script to Run.

يعني ممكن تعمل Button اسمه:

`Collect Endpoint Evidence`

وعند الضغط عليه يشغل Script معين.

طبعاً الـ Script لازم يكون موجود ومعدّ بشكل صحيح، والـ Permissions تسمح بتنفيذه.

## C. Creating Layout Rules
الـ Layout Rule بتحدد أنهي Layout يظهر لأي Case بناءً على شروط معينة.

مثال:

لو الـ Case Severity = High، اعرض High Severity Layout.

ولو الـ Case Source = Cloud، اعرض Cloud Security Layout.

![image](assets/case-management-139.jpg)

المسار:

`Settings → Configurations → Object Setup → Cases → Layout Rules`

### خطوات إنشاء Layout Rule
1. افتح Layout Rules.
2. اضغط + New Rule.
3. اكتب Rule Name.
4. اختار الـ Custom أو Out-of-the-box Layout.
5. اكتب Description اختياري.
6. حدد Search Criteria للـ Cases.
7. اضغط Create.

**War Room**

## What is a War Room?
كل Case وكل Issue ليها War Room منفصلة.

الـ War Room بتوفر 3 وظائف أساسية:

1.عرض Timeline لكل الأحداث والـ Entries اللي حصلت أثناء التحقيق.

2 .التواصل ومشاركة المعلومات بين أعضاء فريق الـ SOC داخل بيئة Audited.

3.تشغيل Security Playbooks وScripts وCLI Commands.

## 2. الفرق بين Case War Room و Issue War Room
دي نقطة مهمة جدًا في الامتحان والـ SOC workflow.

**Case War Room**

Full Investigation & Response

![image](assets/case-management-140.jpg)

بتستخدم لإدارة وتنسيق الاستجابة لـ Security Case كاملة.

تقدر من خلالها:

- تتعاون مع باقي الـ Analysts.
- تشارك المعلومات والـ Findings.
- توزع المهام وتتابع التقدم.
- تشغل Playbooks وCommands.

**Issue War Room**

Initial Triage

![image](assets/case-management-141.jpg)

بتستخدم في الـ Initial Triage والتحقيق الأولي في Issue معينة.

تقدر من خلالها:

- تفحص الـ Issue.
- تحدد Severity و Relevance.
- تجمع معلومات إضافية.
- تحقق في الـ IOCs المرتبطة.
- تقرر هل تحتاج تصعيد أو إجراءات إضافية.

**مثال عملي:**

تخيل إن Cortex اكتشفت Suspicious PowerShell Execution.

1. اتعمل Issue بسبب السلوك المشبوه.
2. فتحت Issue War Room وبدأت تفحص الـ Process والـ Hash والـ IP.
3. اكتشفت إن فيه Malware Activity.
4. الـ Issue اتربطت بـ Case فيها Issues أخرى مرتبطة بنفس الهجوم.
5. فتحت Case War Room وبدأت تنسق الـ Incident Response مع الفريق.

![image](assets/case-management-142.jpg)

## 3. Filtering War Room Entries
الـ War Room ممكن تحتوي على Entries كتير جدًا، فـ Cortex بتوفر Filters علشان توصل للمعلومة المطلوبة بسرعة.

| Filter | وظيفته |
| --- | --- |
| Chats | رسائل ومحادثات الفريق |
| Notes | الملاحظات |
| Files | الملفات المرفقة |
| Case History | التغييرات والتحديثات على الـ Case |
| Command Results | نتائج أوامر CLI |
| Task Results | نتائج تنفيذ Tasks |
| Tags | تصفية حسب الـ Tags المرتبطة بالـ Case |

**مثال SOC:** عايز تشوف كل الـ CLI Commands اللي اتنفذت أثناء التحقيق؟ استخدم Command Results بدل ما تراجع كل الـ Timeline.

## 4. Actions on War Room Entries
الدرس بيشرح 5 Actions مهمة:

**1. Mark as Note**

![image](assets/case-management-143.jpg)

تحويل Entry إلى Note علشان تحتفظ بمعلومة مهمة في التحقيق.

**2. View Artifact in New Tab**

![image](assets/case-management-144.jpg)

فتح الـ Artifact في Tab جديدة لفحص تفاصيله.

**3. Attach to Task**

![image](assets/case-management-145.jpg)

ربط الـ Artifact بمهمة معينة أثناء التحقيق.

**4. Download Artifact**

![image](assets/case-management-146.jpg)

تنزيل الـ Artifact لفحصه باستخدام أدوات أخرى.

**5. Add Tags**

![image](assets/case-management-147.jpg)

إضافة Tags لتنظيم وتصنيف الـ Entries أو الـ Case.
