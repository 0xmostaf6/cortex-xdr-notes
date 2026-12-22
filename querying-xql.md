# Querying (XQL)

## Introduction to XQL

## What is XQL

## 1. What is XQL?
**XQL = Cortex Query Language**

هي لغة استعلامات (Query Language) بتستخدم للبحث وتحليل البيانات الأمنية المخزنة داخل Cortex XSIAM.

من خلالها تقدر تبحث في Security Events وEndpoint Activity وتربط الأحداث ببعضها لاكتشاف سلوك مشبوه.

> **ملاحظة مهمة:** النص في الكورس بيذكر XML، لكن ده يبدو خطأ في المحتوى. XQL في Cortex مخصصة للاستعلام عن بيانات الأمن داخل منصة Cortex، وليست لغة مخصصة لبيانات XML.

## 2. XQL vs SQL
XQL عندها تشابه مع SQL، لكن مش نفس اللغة.

| SQL | XQL |
| --- | --- |
| Query databases | Query security datasets |
| SELECT | dataset + filter |
| WHERE | filter |
| JOIN | join |
| UNION | union |
| GROUP BY / Aggregation | comp / aggregation |

أهم نقطة: XQL بتشتغل مع Datasets داخل Cortex، وبتسمح بعمل Queries بسيطة أو معقدة.

## 3. Key XQL Capabilities
- **Simple Queries:** البحث عن أحداث محددة.
- **Joins:** ربط بيانات من أكثر من Dataset.
- **Unions:** دمج نتائج أكثر من Query.
- **Aggregations:** تجميع البيانات وحساب الإحصائيات.
- **Presets:** مجموعات أو طرق جاهزة لتسهيل عمليات البحث الشائعة.

## 4. Where do we write XQL?
**Query Builder**

المكان الأساسي لكتابة وتشغيل XQL Queries داخل Cortex Management Console.

تقدر تكتب Query، تنفذها، وتشوف النتائج وتستخدمها في التحقيقات.

فيه مرجعين مهمين جدًا:

- **XQL Language Reference:** لمعرفة Syntax والـFunctions والـOperators.
- **XQL Schema Reference:** لمعرفة Datasets والحقول المتاحة داخل كل Dataset.

![image](assets/querying-xql-001.jpg)

## 5. Why Use XQL?
XQL مهمة في نوعين من مهام الـSOC:

Reactive

**Incident Investigation**

التحقيق في Incident موجود بالفعل، وتحليل الأحداث المرتبطة به لمعرفة ماذا حدث.

Proactive

**Threat Hunting**

البحث الاستباقي عن Threats غير معروفة أو نشاط مشبوه لم ينتج عنه Alert بالضرورة.

وتقدر تستخدم XQL كمان في:

- Creating Detection Rules.
- Building Dashboards.
- Creating Widgets.
- Investigating and responding to security incidents.

## 6. Threat Hunting with XQL
**Threat Hunting** أو Lead Investigation هو البحث عن تهديدات غير معروفة ومخفية داخل الـDatasets.

مثال عملي:

تخيل إنك SOC Analyst ولاحظت PowerShell activity غير معتادة على Endpoint.

ممكن تستخدم XQL للبحث عن:

- PowerShell execution.
- Suspicious command-line arguments.
- Parent-child process relationships.
- Network connections المرتبطة بالعملية.
- User وHost المرتبطين بالنشاط.

الهدف هو الانتقال من مجرد Lead إلى تحقيق مؤكد، وبعدها إنشاء Detection Rule لو اكتشفت نمطًا يستحق المراقبة المستمرة.

### 7. Threat Hunting Workflow
![image](assets/querying-xql-002.jpg)

الفكرة الأساسية في الـworkflow:

1. **Identify a Lead**
   

   تلاحظ نشاطًا غير معتاد أو Indicator يستحق التحقيق.
   

2. **Investigate with XQL**
   

   تبحث داخل الـDatasets وتجمع الأحداث المرتبطة بالنشاط.
   

3. **Analyze the Results**
   

   تحدد هل النشاط طبيعي أم Malicious، وتفحص علاقته بباقي الأحداث.
   

4. **Create a Detection Rule**
   

   لو اكتشفت نمطًا ضارًا، تحوله إلى Detection Rule لاكتشافه مستقبلًا.
   

## 8. SOC Practical Example
لنفترض إنك عايز تحقق في نشاط PowerShell مشبوه:

| Investigation question | What you investigate |
| --- | --- |
| Which user executed it? | User |
| On which machine? | Host |
| What command was executed? | Command Line |
| Which process launched it? | Parent Process |
| Did it communicate externally? | Network Activity |

![image](assets/querying-xql-003.jpg)

XQL تساعدك تجمع المعلومات دي وتربطها ببعض بدل ما تفحص كل Event بشكل منفصل.

## Creating XQL Queries

## What is Query Builder?
** ال Query Builder** هو المكان اللي بتستخدمه في Cortex XSIAM للبحث داخل Security Datasets عن:

- **IOCs (Indicators of Compromise):** زي Malicious IPs وFile Hashes.
- **Suspicious Patterns:** زي PowerShell execution غير المعتاد.
- **Related Events:** أحداث مرتبطة بنفس المستخدم أو الجهاز.
- **Lateral Movement:** نشاط انتقال المهاجم بين الأجهزة.
- **Entities:** زي Users, Hosts, Processes, Files.

![image](assets/querying-xql-004.jpg)

### Main uses of Query Builder
| Usage | الهدف |
| --- | --- |
| Investigate any lead quickly | التحقيق السريع في مؤشر مشبوه |
| Expose the root cause | تحديد السبب الأساسي للمشكلة |
| Perform damage assessment | معرفة نطاق التأثير والأجهزة المتضررة |
| Hunt for threats | البحث الاستباقي عن التهديدات |
| Query data sources | البحث داخل مصادر البيانات |
| Build complex queries | تحليل وربط Entities وAttributes |

**مثال SOC:** عندك Alert بسبب PowerShell على جهاز معين. باستخدام Query Builder تقدر تعرف المستخدم، والـParent Process، والـChild Processes، والأنشطة المرتبطة بالجهاز.

## 2. Query Builder Search Options
عندك 3 طرق أساسية لإنشاء Search:

**1. XQL Editor**

![image](assets/querying-xql-005.jpg)

![image](assets/querying-xql-006.jpg)

تكتب XQL Code بنفسك، ودي أفضل طريقة لما تحتاج Queries معقدة وتحليل متقدم.

[Cribl and Palo Alto Networks Launch Partnership with Cortex XSIAM Integration \| Cribl](https://images.openai.com/static-rsc-4/8ABivJ_YxX2Svqod10yhyV6lCoR8-Lhc6SAPINFK8sXdezRUTxnatNvP8cpQsx_o5Ud3N4NbXNbihBKvyelhRSlkw8DceUz84LLnuMiYofBVaQl9956N0JoAiikT36Dnc050Pkys0SRi9epS3RmEqIRppJ7liP_RPQys2GPsPWo?purpose=inline)

**2. Search Fields**

تستخدم حقول البحث المتاحة بدل كتابة كل الـQuery يدويًا.

![image](assets/querying-xql-007.jpg)

![image](assets/querying-xql-008.jpg)

**3. Search Templates**

تستخدم Templates جاهزة لتسهيل عمليات البحث الشائعة.

![image](assets/querying-xql-009.jpg)

### XQL Editor – How it works
1. افتح Query Language box.
2. افتح XQL Editor.
3. ابدأ كتابة XQL Code.
4. هتظهر لك Attribute suggestions أثناء الكتابة.
5. استخدم **XQL Helper** لمعرفة معلومات عن الـCommand.
6. اضغط **Run** لتنفيذ البحث.
7. تقدر كمان تعمل Save للـSearch.

![image](assets/querying-xql-010.jpg)

### Time Range Selection
تقدر تحدد الفترة الزمنية للبحث:

- 
Last 24 Hours.

- 
Last 7 Days.

- 
Last Month.

- 
Custom Date Range.

- 

![image](assets/querying-xql-011.jpg)

**SOC Tip:** لو بتعمل Incident Investigation، اختار Time Range مناسب لوقت ظهور الـAlert، ومتنساش توسع الفترة لو محتاج تشوف الأحداث السابقة واللاحقة.

## 3. A Typical XQL Query – Stages
دي من أهم نقاط الدرس.

كل XQL Query بتتكون من مجموعة **Stages**.

الـStage هي خطوة لمعالجة البيانات، وكل مرحلة بتاخد نتائج المرحلة السابقة وتعمل عليها Filtering أو Processing.

![image](assets/querying-xql-012.jpg)

![image](assets/querying-xql-013.jpg)

مثال توضيحي مبسط لشكل Query:

```txt
dataset = xdr_data
| filter event_type = ENUM.PROCESS
| fields agent_hostname, actor_effective_username, action_process_image_name
| limit 100
```

شرح كل Stage:

| Stage | وظيفتها |
| --- | --- |
| `dataset` | تحديد مصدر البيانات |
| `filter` | تحديد الأحداث المطلوبة |
| `fields` | اختيار الحقول التي تريد عرضها |
| `limit` | تحديد عدد النتائج |

لاحظ إن كل Stage بتبدأ بعد علامة `|`، وده اسمه **Pipeline**.

مثال عملي:

لو عايز تبحث عن Process Events على Endpoint معين، بتحدد Dataset، ثم تعمل Filter، وبعدها تعرض الحقول المهمة.

## 4. XQL Query Running Options
عندك طريقتين لتشغيل الـQuery:

**Run**

Immediate execution

- ينفذ الـQuery فورًا كـForeground Task.
- أثناء التنفيذ، بيمنعك من الانتقال لصفحات أخرى في Management Console.
- بعد اكتمال البحث، بيفتح Results Table.
- مناسب للتحقيقات والبحث اللي محتاج تنفذه الآن.

**Scheduled Query**

Automated execution

بتحدد موعد أو تكرار تشغيل الـQuery بدل ما تشغله يدويًا كل مرة.

وله نوعان:

- **Non-periodic:** يتنفذ مرة واحدة في وقت محدد.
- **Periodic:** يتنفذ بشكل متكرر حسب Frequency محددة.

### الفرق بمثال SOC
| Scenario | الخيار المناسب |
| --- | --- |
| Investigate suspicious activity now | Run |
| Search once tomorrow at 9 AM | Non-periodic |
| Search every day for suspicious activity | Periodic |

**احفظ الفرق:** Run = الآن، Scheduled = في وقت محدد أو بشكل متكرر.

## 5. Query Execution Results
بعد تشغيل البحث، Cortex يعرض النتائج في **Results Table**.

![image](assets/querying-xql-014.jpg)

كل نتيجة بتظهر في Row، وكل معلومة بتظهر في Column.

مثلاً:

| Host | Username | Process | Event |
| --- | --- | --- | --- |
| PC-01 | Ahmed | powershell.exe | Process |
| PC-02 | Admin | cmd.exe | Process |
| PC-03 | User1 | chrome.exe | Process |

تقاطع الـRow مع الـColumn بيديك قيمة محددة.

## 6. Query Result View Options
بعد ظهور النتائج، تقدر تعرضها بأكثر من شكل:

![image](assets/querying-xql-015.jpg)

**Table View**

لعرض البيانات بشكل منظم في Rows وColumns.

مفيدة في:

- Filtering.
- Sorting.
- Detailed event investigation.

![image](assets/querying-xql-016.jpg)

**Graph View**

لتحويل النتائج إلى Charts مثل:

- Bar Chart.
- Line Graph.
- Pie Chart.

مفيدة في اكتشاف Trends وPatterns.

**Export Results**

تقدر تصدر النتائج بصيغ مختلفة مثل CSV، لمشاركتها أو تحليلها في أدوات أخرى.

### Table View – Additional Options
غير العرض الأساسي، فيه إمكانيات إضافية:

- **Filters:** تعمل Filter على Columns معينة.
- **Sorting:** ترتب النتائج حسب قيمة أي Column.
- **Hide Columns:** تخفي الأعمدة اللي مش محتاجها.
- **Export:** تصدر محتوى الجدول.
- **Row Actions:** تنفذ Actions على Row واحدة أو أكثر.

### Columns and Shortcut Menus
الأعمدة والـShortcut Menu بتختلف حسب نوع الـEntity اللي بتبحث عنه.

مثلاً:

| File Query | Process Query |
| --- | --- |
| File Name | Process Name |
| File Hash | Parent Process |
| File Path | Command Line |
| File Type | Username |

ممكن تلاقي بعض الأعمدة المشتركة، لكن كل Entity ليه معلومات خاصة بيه.

## 7. Other Investigation Views
الدرس ذكر نوعين مهمين من الـViews الإضافية:

**Causality View**

بتساعدك تفهم العلاقة بين العمليات والأحداث، ومين بدأ النشاط وإيه العمليات المرتبطة بيه.

![image](assets/querying-xql-017.jpg)

**Timeline View**

بتعرض الأحداث بترتيب زمني، عشان تفهم تسلسل النشاط أثناء التحقيق.

**مثال:** لو اكتشفت `powershell.exe` مشبوه:

- Causality View: تعرف العملية اللي شغلت PowerShell والعمليات الناتجة عنها.
- Timeline View: تعرف تسلسل الأحداث المرتبطة بالنشاط..

## Dataset

## What is a Dataset?
**ال Dataset** هو مصدر البيانات اللي الـXQL Query بتشتغل عليه.

كل Dataset بيكون له:

- Unique Name.
- مجموعة Fields.
- نوع معين من البيانات حسب مصدرها.

أي XQL Query لازم تبدأ بتحديد الـDataset، وبعد كده تستخدم Stages للبحث والفلترة وتحليل البيانات.

![image](assets/querying-xql-018.jpg)

مثال:

```txt
dataset = xdr_data
| filter event_type = ENUM.PROCESS
| limit 100
```

هنا:

- `dataset = xdr_data`: اخترنا مصدر البيانات.
- `filter`: حددنا نوع الأحداث.
- `limit`: حددنا عدد النتائج.

## 2. Primary Dataset – xdr\_data
Important for SOC

**xdr\_data** هو الـPrimary Dataset في Cortex XSIAM.

بيحتوي على:

- Raw EDR Events من XDR Agent.
- Stitched Events.
- Endpoint Telemetry.
- معلومات عن الأنشطة والعمليات على الأجهزة.

يعني لو عايز تحقق في Process Execution أو Endpoint Activity، غالبًا هتبدأ بالبحث في `xdr_data`.

![image](assets/querying-xql-019.jpg)

## 3. Other Available Datasets
فيه Datasets تانية حسب الـIntegrations ومصادر البيانات المتصلة بالمنصة.

| Dataset | Data Source / Purpose |
| --- | --- |
| `xdr_data` | Raw EDR and stitched events |
| `panw_xdrc_raw` | XDR Collectors logs |
| `vpn_logs` | VPN activity مثل GlobalProtect |
| `aws_s3_raw` | AWS CloudTrail / CloudWatch logs |
| `google_cloud_logging_raw` | GCP logs |
| `microsoft_windows_raw` | Windows Event Logs |

### Practical SOC Examples
**Scenario 1: Investigate GlobalProtect VPN login**

تستخدم:

```txt
dataset = vpn_logs
```

تبحث عن VPN authentication activity.

**Scenario 2: Investigate Windows Event Logs**

تستخدم:

```txt
dataset = microsoft_windows_raw
```

تبحث عن Windows Events مثل:

- 4624 – Successful Logon.
- 4625 – Failed Logon.
- 4688 – Process Creation.

**Scenario 3: Investigate AWS Activity**

تستخدم:

```txt
dataset = aws_s3_raw
```

تبحث في CloudTrail أو CloudWatch logs.

**ملاحظة:** توفر الـDataset والـFields الفعلية يعتمد على إعدادات الـTenant والـIntegrations والبيانات المتاحة.

## 4. What are Preset Datasets?
الـ**Preset** عبارة عن مجموعة مختارة ومنظمة من الـFields داخل Cortex، مصممة لتسهيل تحليل نوع معين من النشاط الأمني.

بدل ما تبحث في Dataset كبير يحتوي على Fields كثيرة، تستخدم Preset فيه أهم الحقول المتعلقة بالتحقيق المطلوب.

مثلاً لو بتحقق في Network Activity، ممكن تحتاج:

- Source IP.
- Destination IP.
- Source Port.
- Destination Port.
- Protocol.

الـPreset يجمع الحقول المهمة دي في تنظيم جاهز.

![image](assets/querying-xql-020.jpg)

### Benefits of Presets
**Field Groupings**

الحقول بتكون مجمعة بشكل منطقي حسب نوع النشاط، مثل Network أو Endpoint أو Authentication.

**Efficiency**

بتوفر وقت المحلل بدل ما يدور على كل Field بشكل منفصل.

**Focused Analysis**

بتساعدك تركز على المعلومات المهمة للتحقيق بدل كمية كبيرة من البيانات غير الضرورية.

**Common Use Cases**

مصممة لتناسب سيناريوهات SOC الشائعة مثل Network Traffic وEndpoint Activity وAuthentication Events.

## 5. Types of Presets
في Cortex عندنا نوعين أساسيين:

Type 1

**Regular Presets**

بتنظم الـFields حسب نوع البيانات أو النشاط الأمني، وبتساعدك تعمل Investigation بشكل سريع.

أمثلة للحقول:

- Source / Destination IP.
- Username.
- Timestamp.
- Event Type.
- Severity.

Type 2

**Story Presets**

بتنظم البيانات في شكل قصصي (Narrative)، وبتربط الأحداث ببعض عشان توضح تسلسل الهجوم والعلاقات بين الـEntities.

بتساعدك تفهم:

- Sequence of Events.
- Relationships between Entities.
- Attack Progression.
- Potential Cause and Effect.

## 6. Regular Presets vs Story Presets
دي أهم مقارنة في الدرس، ومهمة جدًا للامتحان.

| Regular Presets | Story Presets |
| --- | --- |
| Organize fields by activity category | Organize fields into stories |
| Focus on relevant attributes | Focus on event relationships |
| Provide common security fields | Correlate related security events |
| Help analyze specific activities | Help understand attack progression |
| Field-oriented | Narrative-oriented |

### Practical Example – SOC Investigation
تخيل إن عندك Incident فيه Suspicious PowerShell Execution.

![image](assets/querying-xql-021.jpg)

**Regular Preset:**

يعرض لك الحقول المهمة لتحليل Endpoint Activity، مثل:

- Hostname.
- Username.
- Process Name.
- Timestamp.
- Event Type.

**Story Preset:**

يساعدك تشوف الأحداث المرتبطة ببعض في سياق واحد، مثل:

1. Suspicious Process Execution
2. Related Child Process
3. Suspicious Network Connection
4. Potential Lateral Movement

الفرق الأساسي: Regular Preset ينظم الحقول، بينما Story Preset يركز على ربط الأحداث وعرضها كسياق متكامل.

## 7. Important Exam Notes
| Question clue | Answer |
| --- | --- |
| Primary XQL Dataset | `xdr_data` |
| Raw EDR and stitched events | `xdr_data` |
| XDR Collector logs | `panw_xdrc_raw` |
| VPN activity | `vpn_logs` |
| AWS CloudTrail / CloudWatch | `aws_s3_raw` |
| GCP logs | `google_cloud_logging_raw` |
| Windows Event Logs | `microsoft_windows_raw` |
| Curated fields | Presets |
| Grouping relevant attributes | Regular Presets |
| Narrative and event correlation | Story Presets |
| Understanding attack progression | Story Presets |
| Efficient targeted analysis | Presets |

**احفظ الجملة دي:**

- Dataset = Where the data comes from.
- Regular Preset = Which fields are useful.
- Story Preset = How related events tell a story.

## Use Cases

## 1.Threat Hunting – Proactive
![image](assets/querying-xql-022.jpg)

**الهدف:** اكتشاف تهديدات محتملة قبل ما تتحول إلى Security Incident.

بتعمل Queries على Historical Data وتبحث عن مؤشرات أو سلوكيات مشبوهة، ومنها تحدد Leads وتبني عليها Threat Hunting Use Case.

**مثال SOC:**

عايز تكتشف هل فيه أجهزة بتنفذ PowerShell بشكل غير معتاد:

- تبحث في Process Events.
- تراجع Command Line.
- تفحص Parent Process.
- تربط النشاط بالـ User والـ Host.
- تحدد هل السلوك طبيعي أو Suspicious.

**Proactive = أنت بتدور على التهديد بنفسك قبل ما Alert ينبهك.**

## 2. Case Response – Reactive
**الهدف:** التحقيق في Security Incident موجود بالفعل.

![image](assets/querying-xql-023.jpg)

بتستخدم Query Builder للبحث عن Events مختلفة وربطها ببعض لفهم Scope and Impact of Attack.

**مثال SOC T1:**

ظهر Alert عن Suspicious PowerShell Execution على جهاز موظف.

تستخدم XQL علشان تعرف:

1. مين الـ User اللي نفذ الأمر؟
2. إيه الـ Process والـ Command Line؟
3. إيه الـ Parent Process؟
4. هل حصل Network Connection مشبوه؟
5. هل فيه نشاط مشابه على أجهزة تانية؟

هنا أنت بتحاول تفهم الحادثة وتحدد نطاقها وتأثيرها.

**Reactive = فيه Alert أو Incident بالفعل، وأنت بتبدأ التحقيق.**

## 3. Build Custom Widgets
![image](assets/querying-xql-024.jpg)

**الهدف:** تحويل نتائج XQL Queries إلى Visualizations داخل Dashboards وReports.

![image](assets/querying-xql-025.jpg)

بدل ما تشوف آلاف الـ Logs في جدول، تقدر تعرض النتائج في شكل:

- Bar Chart.
- Line Chart.
- Pie Chart.
- Statistics and Trends.

**مثال:**

تعمل Widget تعرض عدد Failed Login Attempts لكل يوم، أو أكثر الأجهزة التي أطلقت Security Alerts.

الـ Workflow:

![image](assets/querying-xql-026.jpg)

## 4. Detection and Correlation Rules
![image](assets/querying-xql-027.jpg)

**الهدف:** اكتشاف Anomalous Behavior أو Patterns ممكن تشير إلى Security Breach أو Insider Threat.

![image](assets/querying-xql-028.jpg)

بتحلل الـ Logs باستخدام XQL، وبعدها ممكن تستخدم النتائج لبناء Detection Rules.

**مثال:**

عايز تكتشف سلوك محتمل لـ Brute Force:

- عدد كبير من Failed Logins.
- من نفس Source IP.
- يستهدف User Accounts متعددة.
- خلال فترة زمنية قصيرة.

تقدر تبني Detection Logic على النمط ده.

بعد اكتشاف التهديد، ممكن يتم ربط الـ Rule بإجراءات مثل:

- Block.
- Kill Process.
- Automated Response.

**مهم:** XQL يساعدك في تحليل وتحديد الـ Detection Logic، لكن الـ Blocking أو Killing بيحتاج Rule Configuration أو Response Action مناسبة، مش مجرد تشغيل Query.

## 5. Parsing Rules
![image](assets/querying-xql-029.jpg)

**الهدف:** استخدام XQL لإنشاء Parsing Rules أثناء Data Ingestion.

![image](assets/querying-xql-030.jpg)

يعني عند وصول Raw Logs إلى النظام، ممكن تحتاج تستخرج منها Fields منظمة علشان تقدر تعمل عليها Search وAnalysis.

**مثال:**

Raw Log:

```txt
2026-12-06 10:15:30
src=192.168.1.10
dst=8.8.8.8
action=blocked
```

بعد Parsing ممكن تتعامل مع البيانات كـ Fields:

| Field | Value |
| --- | --- |
| src\_ip | 192.168.1.10 |
| dst\_ip | 8.8.8.8 |
| action | blocked |
| timestamp | 2026-12-06 10:15:30 |

وبالتالي تقدر تعمل Queries على `src_ip` أو `action` بدل ما تتعامل مع النص كله كـ Raw Log.

## Syntax Basics

## Fundamentals of XQL

## Fundamentals of XQL – شرح أساسيات XQL
هنقسمه إلى:

1. Components of XQL Queries.
2. XQL Syntax vs XQL Schema.
3. Typical XQL Query.
4. Datasets.
5. Line Breaks.
6. Comments.
7. Case Sensitivity.

## 1. Components of XQL Queries
أي XQL Query بتتكون من Language Elements، وأهمها:

- **Stages:** المراحل اللي بتحدد عمليات تنفيذ الـ Query.
- **Functions:** دوال بتنفذ عمليات على البيانات.
- **Operators:** رموز أو كلمات بتحدد المقارنات والعمليات المنطقية والحسابية.

### A. Stages
الـ Stage هي خطوة في تنفيذ الـ Query.

| Stage | الوظيفة |
| --- | --- |
| `dataset` | تحديد مصدر البيانات |
| `filter` | تصفية البيانات بشروط |
| `fields` | اختيار الحقول المطلوبة |
| `join` | ربط بيانات من مصادر مختلفة |
| `sort` | ترتيب النتائج |
| `dedup` | إزالة السجلات المكررة |
| `limit` | تحديد أقصى عدد للنتائج |

**مثال SOC:**

عايز تبحث عن PowerShell execution:

```txt
dataset = xdr_data
| filter actor_process_image_name = "powershell.exe"
| fields actor_process_image_name, event_type
| limit 10
```

شرح التنفيذ:

1. `dataset` يحدد مصدر البيانات.
2. `filter` يجيب أحداث PowerShell فقط.
3. `fields` يعرض الحقول اللي محتاجها.
4. `limit` يرجع بحد أقصى 10 نتائج.

### B. Functions
الـ Functions بتنفذ عمليات على البيانات أو بتحولها أو تحسب قيم منها.

أمثلة عامة على استخداماتها:

- تحويل النصوص.
- التعامل مع التواريخ.
- إجراء عمليات حسابية.
- تجميع البيانات.

**الفرق المهم:** Stage بتحدد خطوة في الـ Query pipeline، أما Function فهي عملية بتستخدمها داخل الـ Query.

### C. Operators
الـ Operators بتحدد العلاقة أو العملية بين القيم.

أمثلة:

| Operator | المعنى |
| --- | --- |
| `=` | يساوي |
| `!=` | لا يساوي |
| `>` | أكبر من |
| `<` | أصغر من |
| `>=` | أكبر من أو يساوي |
| `<=` | أصغر من أو يساوي |
| `and` | الشرطان لازم يتحققوا |
| `or` | واحد على الأقل يتحقق |

مثال:

```txt
filter event_type = ENUM.PROCESS
and actor_process_image_name = "powershell.exe"
```

معناه: هات Process Events اللي اسم الـ Process فيها PowerShell.

## 2. XQL Syntax vs XQL Schema
دي نقطة مهمة جداً في الامتحان.

**XQL Syntax**

How to write queries

قواعد اللغة وتركيب الـ Query، مثل Stages وFunctions وOperators.

**XQL Schema**

What data is available

معلومات عن Dataset معين، مثل أسماء الحقول، وصفها، وأنواع البيانات.

**مثال عملي:**

لو عايز تبحث عن Process Execution:

- Syntax يخبرك إزاي تكتب `filter` و`fields`.
- Schema يخبرك إن Dataset يحتوي على Field اسمه `actor_process_image_name`، وما نوع البيانات اللي بيخزنها.

**Exam clue:**

- Grammar / Language Elements → XQL Syntax.
- Dataset Fields / Field Descriptions → XQL Schema.

## 3. A Typical XQL Query
الـ Query الموجودة في الدرس:

```txt
dataset = xdr_data
| filter actor_process_image_name = "powershell.exe"
| fields event_type, event_sub_type as SUBTYPE
| dedup event_type, SUBTYPE by asc _time
| limit 4
```

خلينا نفهمها كأننا بنحقق في Incident داخل SOC.

### شرح كل Stage
| الجزء | وظيفته |
| --- | --- |
| `dataset = xdr_data` | يحدد الـ Dataset المستخدم |
| `filter ...` | يختار أحداث PowerShell فقط |
| `fields ...` | يعرض `event_type` و`event_sub_type` |
| `as SUBTYPE` | يعمل Alias لاسم الحقل |
| `dedup ...` | يزيل التكرار بناءً على الحقول المحددة |
| `by asc _time` | يحدد ترتيب اختيار السجل حسب الوقت تصاعدياً |
| `limit 4` | يعرض بحد أقصى 4 سجلات |

**ركز على **`dedup`**:**

لو عندك Events متكررة بنفس `event_type` و`SUBTYPE`، الـ dedup يساعدك تحتفظ بسجل واحد لكل مجموعة متطابقة وفق ترتيب الوقت المحدد.

### **معنى Pipe **`|`

الـ Pipe بيفصل بين الـ Stages، وبيمرر ناتج كل Stage للمرحلة اللي بعدها.

![image](assets/querying-xql-031.jpg)

## 4. Datasets – Explicit vs Implicit
الـ Dataset هو مصدر البيانات اللي الـ Query بتبحث جواه.

### A. Explicit Dataset
يعني بتحدد الـ Dataset بنفسك باستخدام `dataset` stage.

```txt
dataset = xdr_data
| filter actor_process_image_name = "powershell.exe"
```

هنا أنت حددت صراحةً إن البحث يكون في `xdr_data`.

### B. Implicit Dataset
يعني مش بتكتب Dataset في الـ Query، والنظام يستخدم الـ Default Dataset المحدد عندك.

```txt
fields actor_process_image_name as actProcess
```

لو الـ Default Dataset هو `xdr_data`، فالـ Query دي هتشتغل على نفس المصدر.

**معلومة مهمة:** لو حذفت `dataset`، ده مش معناه إن الـ Query هتعمل Error تلقائياً؛ الـ Query Compiler هيستخدم الـ Default Dataset.

### تغيير Default Dataset
من داخل Cortex XSIAM:

`Configurations > Dataset Management`

الـ Built-in default dataset هو:

`xdr_data`

وموجود في كل أنواع تراخيص Cortex XSIAM حسب الدرس.

### XSIAM Data Model
في XSIAM فيه كمان Data Model Syntax، وده بيساعد على توحيد شكل البيانات القادمة من مصادر مختلفة وفق Cortex Data Model Schema.

مثلاً، Logs جاية من مصادر مختلفة ممكن تتعمل لها Mapping إلى Unified Data Model.

الـ Marketplace بيوفر Packs مناسبة لتثبيت Data Model Rules الخاصة بمصادر البيانات.

## 5. Line Breaks in XQL
ممكن تكتب الـ Query كلها في سطر واحد أو تقسمها على عدة أسطر.

الـ XQL Compiler بيتجاهل Line Breaks، وبالتالي التنسيق مش بيغير نتيجة الـ Query.

مثال:

**One line:**

```txt
dataset = xdr_data | filter actor_process_image_name = "powershell.exe" | fields event_type
```

**Multiple lines:**

```txt
dataset = xdr_data
| filter actor_process_image_name = "powershell.exe"
| fields event_type
```

الاتنين نفس المعنى.

### CRLF vs LF
| Type | Description |
| --- | --- |
| CRLF | Carriage Return + Line Feed، شائع في Windows |
| LF | Line Feed فقط، شائع في Linux/Unix |

دي معلومة عن تنسيق نهاية الأسطر، مش اختلاف في منطق XQL.

## 6. Comments in XQL
الـ Comments بتسمحلك تضيف ملاحظات داخل الـ Query، والـ Compiler بيتجاهلها أثناء التنفيذ.

فيه نوعين:

### A. Line Comments
تعليق على سطر واحد باستخدام `//`.

```txt
// Search for PowerShell processes
dataset = xdr_data
| filter actor_process_image_name = "powershell.exe"
```

### B. Block Comments
تعليق على عدة أسطر باستخدام `/*` و`*/`.

```txt
/*
This query investigates
PowerShell execution events
*/
dataset = xdr_data
| filter actor_process_image_name = "powershell.exe"
```

**Exam clue:**

- Single-line comment → `//`
- Multi-line comment → `/* ... */`

## 7. Case Insensitivity in XQL
دي من أهم نقاط الدرس، ولازم تفرق بين حاجتين.

### A. XQL Language Elements
الـ XQL Language Elements غير حساسة لحالة الحروف (Case Insensitive).

يعني:

```txt
filter actor_process_image_name = "powershell.exe"
```

و:

```txt
FILTER ACTOR_PROCESS_IMAGE_NAME = "powershell.exe"
```

الاتنين متساويين من ناحية الـ Syntax.

### B. String Comparisons
لكن مقارنة النصوص (String Values) حساسة لحالة الحروف افتراضياً.

مثلاً:

```txt
filter actor_process_image_name = "powershell.exe"
```

مش بالضرورة يطابق:

```txt
PowerShell.exe
POWERSHELL.EXE
```

لأن قيمة النص مختلفة في حالة الحروف.

### C. Make String Comparisons Case Insensitive
تقدر تتحكم في ده باستخدام `config` stage:

```txt
config case_sensitive = false
| filter actor_process_image_name = "POWERshell.EXE"
```

## XQL Development Environment

 

## XQL Search Page
دي الصفحة الأساسية اللي بتستخدمها لكتابة وتشغيل استعلامات XQL داخل Cortex XSIAM.

من خلالها تقدر تعمل:

- **Create:** إنشاء Query جديدة.
- **Edit:** تعديل Query موجودة.
- **Compile:** التأكد إن الـ Syntax صحيح.
- **Run:** تشغيل الـ Query.
- **View Results:** عرض وتحليل النتائج.

### Schema Tab
![image](assets/querying-xql-032.jpg)

الـ Schema Tab بتعرض لك كل الـ Fields الموجودة داخل الـ Dataset والـ Data Type الخاص بكل Field.

مثلاً لو بتعمل Query على Dataset خاص بالـ Endpoint Events، ممكن تلاقي:

| Field | Data Type |
| --- | --- |
| event\_type | String |
| event\_timestamp | Timestamp |
| actor\_process\_image\_name | String |
| actor\_process\_os\_pid | Integer |
| agent\_hostname | String |

**أهميتها في SOC:**

قبل ما تكتب Query، لازم تعرف:

1. اسم الـ Dataset.
2. أسماء الـ Fields المتاحة.
3. نوع البيانات Data Type.

مثلاً مينفعش تتعامل مع Timestamp بنفس طريقة التعامل مع String.

## 2. Accessing XQL Development Environment
عندك 4 طرق للوصول إلى XQL Development Environment:

![image](assets/querying-xql-033.jpg)

**1. From Query Builder**

Incident Response → Query Builder → XQL

للوصول من خلال Query Builder.

![image](assets/querying-xql-034.jpg)

**2. From Query Center**

افتح Query Center واضغط على + New XQL Query.

![image](assets/querying-xql-035.jpg)

**3. Using Browser**

أضف `/xql` إلى رابط الـ Management Console.

![image](assets/querying-xql-036.jpg)

**4. Using Quick Launcher**

افتح Quick Launcher واكتب `/XQL` ثم Enter.

## 3. Query Editor
ده المكان اللي بتكتب فيه الـ XQL Query.

فيه أربع خصائص مهمة:

### A. Query Name
كل Query ليها اسم.

مثلاً:

`XQL-QUERY-576`

الاسم بيتولد تلقائياً بعد نجاح الـ Compile وتشغيل الـ Query.

وتقدر تغير الاسم من Query Center.

![image](assets/querying-xql-037.jpg)

### B. Syntax Errors
الـ Editor بيحدد أخطاء الـ Syntax باللون الأحمر تحت الجزء اللي فيه الخطأ.

مثلاً لو كتبت Query بطريقة غير صحيحة، هيظهر لك مكان الخطأ والسطر المسؤول عنه.

Important

![image](assets/querying-xql-038.jpg)

لو فيه Syntax Errors، أزرار تشغيل الـ Query بتكون Disabled.

### C. Color Coding
الـ Editor بيستخدم ألوان مختلفة لتسهيل قراءة الـ Query:

| اللون | بيمثل |
| --- | --- |
| Light Green | Stage Names |
| Light Blue | Operators |
| Light Purple | Functions |

![image](assets/querying-xql-039.jpg)

### D. Auto Completion
وأنت بتكتب Query، الـ Editor بيقترح عليك العناصر المتاحة تلقائياً.

مثلاً لما تبدأ تكتب:

```txt
dataset =
```

هيعرض لك الـ Available Datasets.

وده بيساعدك تقلل أخطاء الكتابة وتعرف الـ Fields والـ Functions المتاحة.

![image](assets/querying-xql-040.jpg)

## 4. Options for Running Queries
عندك أربع طرق للتعامل مع الـ Queries حسب الدرس:

**1. Run**

Foreground

- بيشغل الـ Query فوراً.
- بيستنى لحد ما البحث يخلص.
- بينقلك إلى Results Table.
- بيمنعك من الانتقال لصفحات أخرى في Management Console أثناء التنفيذ.

![image](assets/querying-xql-041.jpg)

**2. Run in Background**

بيشغل الـ Query في الخلفية، وتقدر تتابع شغلك في صفحات تانية.

**3. Save**

بيحفظ الـ Query لاستخدامها أو تعديلها لاحقاً.

**4. Schedule**

بيخليك تحدد موعد أو جدول زمني لتشغيل الـ Query تلقائياً.

![image](assets/querying-xql-042.jpg)

## 5. Query Results
بعد تشغيل الـ Query، النتائج بتظهر في صورة Results Table بشكل افتراضي.

![image](assets/querying-xql-043.jpg)

تقدر تعمل مجموعة من العمليات على النتائج:

- Download: تحميل النتائج.
- Refresh: تحديث النتائج.
- Search: البحث داخل الجدول.
- Filter: تصفية النتائج.
- Change Layout: تغيير شكل الجدول.
- Right Click: تنفيذ إجراءات على Row معينة.

### Pivot Investigation
دي من أهم الخصائص بالنسبة للـ SOC Analyst.

تقدر تعمل Right Click على Event معين وتنتقل إلى:

- **Causality View:** لفهم العلاقة بين العمليات والـ Parent/Child Processes.
- **Timeline View:** لفهم الأحداث وترتيبها زمنياً.

مثلاً اكتشفت إن PowerShell شغّل Process مشبوه.

تقدر تعمل Pivot وتفهم:

- مين الـ Parent Process؟
- إيه الـ Child Processes؟
- إيه الأحداث اللي حصلت قبل وبعد التنفيذ؟

### Fields Stage وتأثيرها على Results
دي نقطة مهمة جداً في الدرس.

الـ `fields` Stage هي اللي بتحدد الأعمدة اللي هتظهر في Results Table.

مثلاً:

```txt
dataset = xdr_data
| fields action_upload as up, action_download as down
```

هنا:

- `action_upload` هيظهر باسم `up`.
- `action_download` هيظهر باسم `down`.

يعني أسماء الأعمدة في Results Table بتعتمد على الـ Fields Stage، مش بالضرورة أسماء الـ Fields الأصلية.

## 6. SOC Analyst Practical Example
تخيل إنك عايز تبحث عن Upload و Download Activities.

```txt
dataset = xdr_data
| fields event_timestamp,
         agent_hostname,
         action_upload as up,
         action_download as down
| limit 100
```

الـ Query دي بتعرض:

- وقت الحدث.
- اسم الجهاز.
- قيمة Upload.
- قيمة Download.

**ملحوظة:** المثال للتوضيح، وتوافر الـ Fields وأسماؤها لازم تتأكد منه من Schema الخاصة بالـ Dataset عندك.

## Building Blocks

## Stages

## XQL Stages
الـ XQL عبارة عن مجموعة مراحل (Stages)، وكل مرحلة مسؤولة عن عملية معينة على البيانات.

العلامة اللي بتفصل بين كل Stage والتانية هي:

```txt
|
```

اسمها **Pipe Operator**.

تخيل إن عندك آلاف الـ Logs وعايز تطلع منها الأحداث اللي فيها PowerShell فقط، وتعرض آخر 10 أحداث.

الـ Query هتكون:

```txt
dataset = xdr_data
| filter actor_process_image_name = "powershell.exe"
| fields event_type, event_sub_type
| sort desc _time
| limit 10
```

خلينا نفهم الـ Flow:

**1. Dataset**

اختيار مصدر البيانات

`xdr_data`

**2. Filter**

اختيار الأحداث المطلوبة

`powershell.exe`

**3. Fields**

اختيار الأعمدة

`event_type, event_sub_type`

**4. Sort + Limit**

ترتيب النتائج وعرض 10 فقط

`desc _time | limit 10`

**قاعدة مهمة جداً:** الـ Output الناتج من Stage بيكون الـ Input للـ Stage اللي بعدها. علشان كده ترتيب الـ Stages مهم.

## 2. أنواع الـ Stages
المادة بتقسم الـ Stages إلى مجموعتين:

| النوع | الوظيفة |
| --- | --- |
| Generating Declarations | تعريف إعدادات ومصادر البيانات للـ Query Engine |
| Performing Operations | تنفيذ عمليات على البيانات مثل Filtering وAggregation |

أمثلة:

- `dataset`: تحديد مصدر البيانات.
- `config`: تحديد إعدادات البحث.
- `filter`: تصفية الأحداث.
- `fields`: اختيار الأعمدة.
- `alter`: إنشاء أو تعديل Fields مؤقتة.
- `comp`: حساب الإحصائيات.

هنشرح كل واحدة بالتفصيل.

## 3. Config Stage – إعدادات الـ Query
دي Stage اختيارية (Optional)، لكن لو استخدمتها لازم تكون أول Stage في الـ Query.

وظيفتها التحكم في إعدادات البحث، والمادة بتحدد إعدادين أساسيين:

### A. Case Sensitive
بتحدد هل المقارنة بين النصوص تفرق بين الحروف Capital وSmall أم لا.

```txt
config case_sensitive = true
```

مثال:

| القيمة | القيمة المطلوبة | النتيجة عند المقارنة الحساسة |
| --- | --- | --- |
| PowerShell.exe | powershell.exe | لا تتطابق |
| powershell.exe | powershell.exe | تتطابق |
| POWERSHELL.EXE | powershell.exe | لا تتطابق |

- `true`: المقارنة حساسة لحالة الأحرف.
- `false`: المقارنة غير حساسة لحالة الأحرف.

### B. Timeframe
بتحدد الفترة الزمنية اللي هتبحث فيها.

مثال:

```txt
config timeframe = 24h
| filter actor_process_image_name = "powershell.exe"
```

المعنى:

ابحث عن أحداث PowerShell في آخر 24 ساعة.

وممكن تحدد فترة زمنية ثابتة:

```txt
config timeframe between "2021-04-01 00:00:00" and "2021-12-31 00:00:00"
| filter actor_process_image_name = "powershell.exe"
```

![image](assets/querying-xql-044.jpg)

**معلومة مهمة:** المادة بتوضح إن فيه إعداد System-wide للتحكم في Case Sensitivity، ومكانه:

`CONFIGURATIONS > General > Server Settings`

يعني فيه إعداد عام على مستوى النظام، بالإضافة لإمكانية ضبطه داخل الـ Query.

Pasted text(20261210-003924).txt

## 4. Dataset Stage – تحديد مصدر البيانات
دي من أهم الـ Stages؛ لأنها بتحدد هتبحث فين.

في Cortex XSIAM عندك Datasets، وكل Dataset عبارة عن مصدر أو مجموعة بيانات تحتوي على Logs.

مثلاً ممكن تلاقي بيانات خاصة بـ:

- Endpoint Activity.
- Process Events.
- Network Events.
- Authentication.
- Firewall Logs.

### Syntax
```txt
dataset = <dataset_name>
```

مثال:

```txt
dataset = xdr_data
```

هنا أنت بتقول للـ Query Engine:

ابحث في Dataset اسمها `xdr_data`.

### البحث في أكثر من Dataset
ممكن تستخدم:

```txt
dataset in (xdr_data, onelookup)
```

يعني البحث في Dataset اسمها `xdr_data` وDataset اسمها `onelookup`.

![image](assets/querying-xql-045.jpg)

### طيب لو مش كتبت Dataset؟
المادة بتوضح إن الـ Default Dataset هو:

```txt
xdr_data
```

يعني لو مش محدد Dataset، الـ Query Engine بيربط البحث تلقائياً بالـ `xdr_data` كـ Default.

وتقدر تغير الـ Default Dataset من:

`CONFIGURATIONS > Data Management > Dataset Management`

### Presets – نقطة مهمة جداً
الـ Presets شبه الـ Datasets، لكن الفرق إنها مجموعات بيانات جاهزة مبنية على حقول مرتبطة ببعضها.

المادة بتذكر نوعين:

1. `authentication_story`
2. `network_story`

**authentication\_story**

بيانات مرتبطة بقصص وأحداث Authentication.

**network\_story**

بيانات مرتبطة بأحداث Network Stories.

**ليه أستخدم Presets؟**

لأنها بتوفر طريقة جاهزة للبحث في البيانات المرتبطة ببعضها، والمادة بتوضح إن تشغيل الاستعلامات عليها أسرع.

## 5. Target Stage – حفظ نتائج البحث
دي Stage مهمة لما تكون عايز تحفظ نتيجة Query في Dataset جديدة أو تضيف البيانات إلى Dataset موجودة.

يعني بدل ما تعمل Query وتطلع النتائج فقط، تقدر تحفظ النتائج لاستخدامها بعد كده.

### Syntax
```txt
target type=dataset|lookup append=true|false <dataset_name>
```

عندك نوعين:

- `dataset`: حفظ النتائج في Dataset.
- `lookup`: حفظ النتائج في Lookup.

وكمان عندك:

- `append=true`: إضافة النتائج إلى البيانات الموجودة.
- `append=false`: عدم إضافة النتائج بهذه الطريقة.

### مثال عملي من المادة
عندنا Dataset اسمها `DL3`، وفيها Field اسمه `CNT` نوعه String.

عايزين نحوله إلى Integer ونحفظ النتيجة في Dataset جديدة اسمها `DL4`.

```txt
dataset = DL3
| alter CNT = to_integer(CNT)
| target type=dataset DL4
```

![image](assets/querying-xql-046.jpg)

الـ Flow:

1. قراءة البيانات من DL3.
2. تحويل CNT من String إلى Integer.
3. حفظ النتيجة في DL4.

**معلومة امتحانية مهمة:** الـ Target Stage لازم تكون آخر Stage في الـ Query، لأنها مسؤولة عن حفظ النتيجة النهائية.

Pasted text(20261210-003924).txt

## 6. Fields Stage – تحديد الأعمدة المطلوبة
دي من أكثر الـ Stages اللي هتستخدمها في شغل SOC.

وظيفتها تحديد الأعمدة (Columns) اللي تظهر في Result Table.

تخيل إن عندك Log يحتوي على 50 Field، لكن أنت محتاج 3 Fields فقط.

بدل ما تعرض كل البيانات، تستخدم `fields`.

### Syntax
```txt
fields <field1>, <field2>, <field3>
```

### مثال
```txt
dataset = xdr_data
| fields event_type, event_sub_type
```

النتيجة هتحتوي على عمودين:

**Example Result**

| **event\_type** | **event\_sub\_type** |
| --- | --- |
| PROCESS | PROCESS\_START |
| NETWORK | NETWORK\_CONNECTION |
| PROCESS | PROCESS\_TERMINATE |

### A. استخدام Alias
ممكن تغير اسم الـ Field باستخدام `as`.

```txt
dataset = xdr_data
| fields actor_process_image_name as ProcessName
```

هنا اسم العمود في النتيجة هيكون `ProcessName` بدل الاسم الأصلي.

وده مفيد جداً في تنظيم النتائج.

### B. Wildcard \*
المادة بتشرح استخدام النجمة `*` لاختيار مجموعة Fields تبدأ بنفس الاسم.

```txt
dataset = xdr_data
| fields action_process_image_*
```

ده بيختار الـ Fields اللي أسماءها تبدأ بـ:

`action_process_image_`

مثلاً لو موجودة:

- action\_process\_image\_name
- action\_process\_image\_md5
- action\_process\_image\_sha256

هيتم اختيارها.

### C. استبعاد Fields
ممكن تختار كل الحقول اللي بتبدأ باسم معين، وبعد كده تستبعد بعض الأعمدة.

```txt
dataset = xdr_data
| fields action_process_image_*
| fields - action_process_image_md5, action_process_image_sha256
```

علامة `-` معناها استبعاد الحقول المحددة.

![image](assets/querying-xql-047.jpg)

### نقطة مهمة جداً في الامتحان
المادة بتوضح إن تكرار `fields` له سلوك مهم:

```txt
| fields action_process_image_*
| fields action_process_image_md5, action_process_image_sha256
```

الـ `fields` الثانية بتستبدل الأولى، وبالتالي النتيجة هتعرض الحقلين المذكورين فقط.

أما:

```txt
| fields action_process_image_*
| fields - action_process_image_md5, action_process_image_sha256
```

فهنا بنستبعد الحقلين من المجموعة الأصلية.

**احفظ الفرق:**

- `fields A` ثم `fields B` = الثانية تستبدل الأولى.
- `fields A` ثم `fields - B` = استبعاد B من المجموعة المحددة.

## 7. Filter Stage – تصفية الأحداث
دي أهم Stage تقريباً في الـ Threat Hunting.

وظيفتها تحديد الـ Rows اللي تحقق شرط معين.

يعني لو عندك مليون Log، وعايز بس الأحداث الخاصة بـ PowerShell، تستخدم Filter.

### Syntax
```txt
filter <Boolean Expression>
```

الـ Boolean Expression ممكن تكون:

- True
- False

لو الشرط True، الحدث يدخل في النتائج.

لو False، الحدث يتم استبعاده.

### مثال 1: البحث عن PowerShell
```txt
dataset = xdr_data
| filter actor_process_image_name = "powershell.exe"
```

هنا بنطلب من XQL يرجع الأحداث اللي فيها:

`actor_process_image_name = powershell.exe`

### مثال 2: استخدام IN
لو عايز تبحث عن أكتر من Process:

```txt
dataset = xdr_data
| filter actor_process_image_name in ("powershell.exe", "wscript.exe")
```

هنا بنبحث عن:

- powershell.exe
- wscript.exe

بدل ما نكتب شرط لكل Process.

### إيه الفرق بين IN و OR؟
الاستعلام ده:

```txt
filter actor_process_image_name in ("powershell.exe", "wscript.exe")
```

ممكن التعبير عنه باستخدام OR:

```txt
filter actor_process_image_name = "powershell.exe"
or actor_process_image_name = "wscript.exe"
```

النتيجة المقصودة واحدة.

### استخدام أكثر من Filter
المادة بتوضح إنك تقدر تستخدم أكثر من Filter Stage.

```txt
dataset = xdr_data

| filter actor_process_image_name in ("powershell.exe", "wscript.exe")

| filter action_upload < 10

| filter event_type = PROCESS
and event_sub_type = PROCESS_START
```

خلينا نفهم:

| الشرط | الوظيفة |
| --- | --- |
| الأول | PowerShell أو WScript |
| الثاني | قيمة Upload أقل من 10 |
| الثالث | PROCESS وPROCESS\_START |

**مهم:** استخدام أكثر من Filter Stage بيؤدي إلى تطبيق AND بين شروط الـ Filter المختلفة.

يعني لازم الحدث يحقق كل الشروط علشان يظهر.

### Filter vs Fields
دي من أهم نقاط الدرس.

**Filter**

Rows

بيحدد الصفوف اللي تظهر.

**Fields**

Columns

بيحدد الأعمدة اللي تظهر.

مثال:

```txt
dataset = xdr_data
| filter event_type = NETWORK
| fields event_type, action_upload
```

المعنى:

1. اختار أحداث NETWORK فقط.
2. اعرض عمود event\_type وaction\_upload فقط.

تخيل عندك جدول فيه 100 صف و20 عمود:

- Filter يقلل عدد الصفوف.
- Fields يقلل عدد الأعمدة.

دي نقطة لازم تكون فاهمها كويس جداً.

## 8. Alter Stage – إنشاء وتعديل Fields
الـ Alter Stage بتسمح لك بإنشاء Field جديد أو تعديل قيمة Field موجود.

لكن خد بالك: التعديل ده مش بيغير البيانات الأصلية في الـ Backend.

هو بيشتغل على نسخة من البيانات داخل الذاكرة أثناء تنفيذ الـ Query.

### Syntax
```txt
alter <variable_name> = <value>
```

### مثال 1: إنشاء Field جديد
```txt
dataset = xdr_data
| alter timeDay = extract_time(_time, "DAY")
| fields *, timeDay
| filter timeDay in (1,5,6)
```

نفهم المثال خطوة خطوة.

**أولاً:**

```txt
alter timeDay = extract_time(_time, "DAY")
```

هنا بننشئ Field اسمه `timeDay`.

وبنستخرج منه رقم اليوم من الـ Timestamp الموجود في `_time`.

مثلاً:

| \_time | timeDay |
| --- | --- |
| 2026-12-01 | 1 |
| 2026-12-05 | 5 |
| 2026-12-06 | 6 |
| 2026-12-10 | 10 |

**ثانياً:**

```txt
fields *, timeDay
```

بنطلب عرض كل الحقول الموجودة، بالإضافة إلى الـ Field الجديد.

**ثالثاً:**

```txt
filter timeDay in (1,5,6)
```

بنرجع الأحداث اللي حصلت في الأيام 1 و5 و6 من أي شهر.

### مثال 2: إنشاء أكثر من Field
```txt
alter x=1, y=2
| fields x, y
```

هنا أنشأنا متغيرين:

- x = 1
- y = 2

وبعدها طلبنا عرضهم في النتائج.

### مثال من شغل SOC
افترض إنك عايز تنشئ تصنيف مؤقت لعملية معينة.

```txt
dataset = xdr_data
| alter Investigation = "Suspicious Process"
| fields actor_process_image_name, Investigation
```

ده مثال توضيحي لإنشاء Field إضافي يساعدك في تنظيم نتائج التحليل.

### هل Alter بيغير الـ Backend Data؟
لا.

المادة بتوضح إن:

- XQL بيشتغل على نسخة من البيانات في الذاكرة.
- الـ Fields الجديدة بتتعمل أثناء تنفيذ الاستعلام.
- البيانات المؤقتة بتختفي بعد إنشاء Result Set.

يعني Alter مش وسيلة لتعديل الـ Original Logs.

## 9. Comp Stage – Aggregation & Statistics
دي من أهم الـ Stages في الـ SOC، لأنها بتساعدك تحول آلاف الـ Events إلى إحصائيات مفهومة.

مثلاً:

- عدد الاتصالات لكل Process.
- إجمالي Upload لكل Process.
- متوسط استهلاك البيانات.
- أعلى وأقل قيمة.

### Syntax
```txt
comp <function> [as <alias>] by <field>
```

ركز على كلمة:

`by`

دي اللي بتحدد هنجمع البيانات بناءً على إيه.

### أشهر Aggregation Functions
| Function | الوظيفة |
| --- | --- |
| `count()` | حساب عدد السجلات |
| `sum()` | حساب المجموع |
| `avg()` | حساب المتوسط |
| `min()` | أقل قيمة |
| `max()` | أعلى قيمة |
| `earliest()` | أقدم قيمة |

### مثال عملي: حساب Upload وDownload لكل Process
المثال الموجود في المادة:

```txt
dataset = xdr_data
| filter event_type = NETWORK
| fields action_upload as up,
         action_download as down,
         actor_process_image_name as process
| comp sum(up) as up,
       sum(down) as down
       by process
```

تعالى نفهمه.

**Stage 1:**

```txt
filter event_type = NETWORK
```

هنجيب Network Events فقط.

**Stage 2:**

```txt
fields action_upload as up,
       action_download as down,
       actor_process_image_name as process
```

هنختار 3 Fields ونغير أسماءها.

| Original Field | Alias |
| --- | --- |
| action\_upload | up |
| action\_download | down |
| actor\_process\_image\_name | process |

**Stage 3:**

```txt
comp sum(up) as up,
     sum(down) as down
     by process
```

هنا بنقول:

اجمع Upload وDownload لكل Process على حدة.

### مثال بالبيانات
افترض عندنا البيانات دي:

| Process | Upload | Download |
| --- | --- | --- |
| chrome.exe | 100 | 500 |
| chrome.exe | 200 | 300 |
| powershell.exe | 50 | 100 |
| powershell.exe | 150 | 200 |

بعد استخدام:

```txt
comp sum(up) as up, sum(down) as down by process
```

النتيجة:

| Process | Total Upload | Total Download |
| --- | --- | --- |
| chrome.exe | 300 | 800 |
| powershell.exe | 200 | 300 |

بدل 4 Events، أصبح عندك صف لكل Process.

### يعني إيه Grouping؟
الـ `by process` معناها إن كل السجلات اللي عندها نفس قيمة Process تتجمع مع بعضها.

### Group By أكثر من Field
المادة بتشرح إنك ممكن تستخدم Composite Key.

مثال:

```txt
comp sum(CNT) as TOTAL by ID, PROD
```

هنا التجميع مش على ID فقط، لكن على:

`ID + PROD`

يعني كل مجموعة لازم يكون عندها نفس قيمة ID ونفس قيمة PROD.

مثال:

| ID | PROD | CNT |
| --- | --- | --- |
| 1 | A | 10 |
| 1 | A | 20 |
| 1 | B | 30 |
| 2 | A | 40 |

النتيجة:

| ID | PROD | TOTAL |
| --- | --- | --- |
| 1 | A | 30 |
| 1 | B | 30 |
| 2 | A | 40 |

### نقطة مهمة في Comp
المادة بتوضح إن Comp بيخفي بعض الأعمدة اللي بتظهر تلقائياً، زي:

- `_time`
- `_vendor`
- `_product`

لأن النتيجة أصبحت Aggregated Result، مش Events فردية.

**متى تستخدم Comp في SOC؟**

- اكتشاف أكثر Process بيعمل Upload.
- معرفة عدد الأحداث لكل User.
- حساب عدد الاتصالات لكل Destination IP.
- تحديد الأجهزة اللي عندها أكبر عدد من Failed Logins.

## 10. Limit Stage – تحديد عدد النتائج
وظيفتها تحديد أقصى عدد من Records تظهر في نتيجة البحث.

### Syntax
```txt
limit <number>
```

مثال:

```txt
dataset = xdr_data
| filter actor_process_image_name = "powershell.exe"
| limit 10
```

معناها: اعرض 10 نتائج كحد أقصى.

**مهم:** Limit لا تعني بالضرورة أحدث 10 نتائج. لو عايز أحدث النتائج، لازم تستخدم Sort معها.

## 11. Sort Stage – ترتيب النتائج
وظيفتها ترتيب الـ Records حسب Field معين.

### Syntax
```txt
sort asc <field>
```

أو:

```txt
sort desc <field>
```

الفرق:

| الأمر | الوظيفة |
| --- | --- |
| `asc` | تصاعدي |
| `desc` | تنازلي |

مثال:

```txt
dataset = xdr_data
| sort desc _time
```

هنا بنرتب حسب الوقت من الأحدث للأقدم.

مثال آخر:

```txt
dataset = xdr_data
| sort asc _time
```

من الأقدم للأحدث.

### استخدام أكثر من Field في Sort
ممكن ترتب باستخدام أكثر من عمود:

```txt
sort desc _time, asc event_type
```

هنا الترتيب الأساسي حسب الوقت تنازلياً، ثم حسب نوع الحدث تصاعدياً.

### مثال عملي
```txt
dataset = xdr_data
| filter event_type = NETWORK
| sort desc _time
| limit 20
```

ده مفيد جداً لما تكون بتحقق في Incident وعايز تشوف آخر 20 Network Events.

## 12. Dedup Stage – إزالة التكرار
دي Stage مهمة جداً لما يكون عندك عدد كبير من الأحداث المتشابهة.

وظيفتها إزالة السجلات المكررة بناءً على Field أو أكثر.

### Syntax
```txt
dedup <field1>, <field2> by asc|desc <sort_field>
```

خلينا نفهمها.

افترض عندك الأحداث التالية:

| Event Type | Subtype | Time |
| --- | --- | --- |
| PROCESS | START | 10:00 |
| NETWORK | CONNECTION | 10:05 |
| PROCESS | START | 10:10 |
| NETWORK | CONNECTION | 10:15 |
| PROCESS | TERMINATE | 10:20 |

هنا عندنا تكرار في Event Type وSubtype.

لو استخدمنا:

```txt
dedup event_type, event_sub_type by desc _time
```

الـ XQL هيعمل عمليتين:

1. يرتب السجلات حسب `_time` تنازلياً.
2. يحتفظ بأول Record لكل مجموعة لها نفس `event_type` و`event_sub_type` ويحذف باقي التكرارات.

النتيجة:

| Event Type | Subtype | Time |
| --- | --- | --- |
| PROCESS | TERMINATE | 10:20 |
| NETWORK | CONNECTION | 10:15 |
| PROCESS | START | 10:10 |

### الفرق بين Dedup وComp
دي نقطة مهمة جداً:

| Dedup | Comp |
| --- | --- |
| إزالة السجلات المكررة | تجميع السجلات |
| يحتفظ بسجل واحد لكل مجموعة | ينتج مجموعة وإحصائيات |
| لا يحسب مجموع القيم | يدعم SUM وCOUNT وAVG |
| مناسب لتقليل التكرار | مناسب للتحليل الإحصائي |

مثال:

```txt
| dedup actor_process_image_name by desc _time
```

معناه الاحتفاظ بأحدث Record لكل Process Name.

أما:

```txt
| comp count() as total by actor_process_image_name
```

معناه حساب عدد السجلات لكل Process Name.

## 13. فهم مثال الـ Query الكامل الموجود في المادة
المادة جمعت أكثر من Stage في Query واحدة:

```txt
dataset = xdr_data
| filter actor_process_image_name = "powershell.exe"
| fields event_type, event_sub_type
| dedup event_type, event_sub_type by asc _time
| limit 4
```

خلينا نفكها:

Stage 1

**Dataset**

```txt
dataset = xdr_data
```

اختيار مصدر البيانات.

Stage 2

**Filter**

```txt
filter actor_process_image_name = "powershell.exe"
```

اختيار أحداث PowerShell فقط.

Stage 3

**Fields**

```txt
fields event_type, event_sub_type
```

إظهار نوع الحدث والـ Subtype.

Stage 4

**Dedup**

```txt
dedup event_type, event_sub_type by asc _time
```

الاحتفاظ بأقدم سجل لكل مجموعة من Event Type وSubtype.

Stage 5

**Limit**

```txt
limit 4
```

الاحتفاظ بأربعة Records كحد أقصى.

**ملاحظة:** المثال في المادة يوضح أيضاً إمكانية استخدام Sort بعد Limit، لكن لو عايز تضمن اختيار أحدث أو أقدم عدد من الأحداث، الأفضل تحديد ترتيب النتائج قبل تطبيق Limit.

## 14. View Stage – ترتيب الأعمدة حسب أهميتها
المادة بتذكر Feature إضافية اسمها:

`view`

ومن خلالها تقدر تستخدم Column Ordering Function.

الفكرة هي التحكم في ترتيب الأعمدة في Query Builder، بما فيها التعامل مع الأعمدة الفارغة التي تحتوي على NULL بحيث تظهر في النهاية.

**مهم:** حسب المادة، الميزة دي خاصة بالـ Query Builder، ومش مدعومة في كل وظائف XQL الأخرى داخل النظام.

## 15. Getrole Stage – Enriching Events
دي من أهم الـ Features الإضافية المذكورة في نهاية الدرس.

وظيفتها Enrichment للأحداث عن طريق إضافة معلومات عن الـ Roles المرتبطة بالـ Usernames أو Endpoints.

يعني بدل ما تشوف الحدث فقط، تقدر تحصل على معلومات إضافية عن الأدوار المرتبطة بالـ User أو الجهاز.

النتيجة بتظهر في Field جديد اسمه:

```txt
asset_roles
```

### مثال توضيحي
تخيل إن عندك Event مرتبط بمستخدم:

```txt
username = admin01
endpoint = WIN-SERVER01
```

بعد الـ Enrichment، ممكن يظهر Field إضافي:

```txt
asset_roles
```

ويحتوي على الـ Roles المرتبطة بالـ Asset أو المستخدم، حسب المعلومات المتاحة في البيئة.

### أين لا يمكن استخدام Getrole؟
المادة بتحدد إنه غير مدعوم في:

- BIOCs.
- Real-time Correlation Rules.

يعني الميزة متاحة في سياقات XQL معينة، لكن مش في كل أنواع الـ Queries.

## 16. مقارنة شاملة لكل الـ Stages
ده الجدول اللي أنصحك تحتفظ بيه في ملاحظات دراسة Cortex XSIAM.

| Stage | الوظيفة الأساسية | سؤال تساعدك تجاوب عليه |
| --- | --- | --- |
| Config | ضبط إعدادات البحث | أبحث في أي فترة وبأي Case Sensitivity؟ |
| Dataset | اختيار مصدر البيانات | أبحث فين؟ |
| Target | حفظ النتائج | أحفظ النتيجة فين؟ |
| Fields | تحديد الأعمدة | عايز أشوف إيه؟ |
| Filter | تحديد الصفوف | عايز أنهي Events؟ |
| Alter | إنشاء أو تعديل Field مؤقت | عايز أضيف معلومة محسوبة؟ |
| Comp | Aggregation | عايز أحسب إيه لكل مجموعة؟ |
| Sort | ترتيب النتائج | أرتب حسب إيه؟ |
| Dedup | إزالة التكرارات | عايز سجل واحد لكل مجموعة؟ |
| Limit | تحديد العدد | عايز كام نتيجة؟ |
| View | التحكم في عرض الأعمدة | عايز الأعمدة تظهر إزاي؟ |
| Getrole | Enrichment | إيه الـ Roles المرتبطة بالـ Assets؟ |

## 17. تطبيق عملي من شغل SOC Analyst
خلينا نعمل سيناريو قريب من شغلك في Cortex XSIAM.

**Scenario: Investigate Suspicious PowerShell Network Activity**

أنت SOC Analyst وعايز تعرف:

- هل PowerShell نفّذ Network Activity؟
- كام اتصال حصل؟
- إيه الـ Processes المسؤولة؟
- إيه إجمالي Upload وDownload لكل Process؟

### Query
```txt
dataset = xdr_data
| filter event_type = NETWORK
| filter actor_process_image_name = "powershell.exe"
| fields _time,
         actor_process_image_name,
         action_upload,
         action_download
| sort desc _time
| limit 100
```

### شرح التحقيق
1. `dataset`: حددنا مصدر البيانات.
2. `filter`: اخترنا Network Events.
3. `filter`: حددنا PowerShell فقط.
4. `fields`: اخترنا المعلومات المهمة للتحقيق.
5. `sort`: رتبنا الأحداث من الأحدث للأقدم.
6. `limit`: حددنا أقصى عدد للنتائج.

بعد كده لو عايز تعمل Aggregation:

```txt
dataset = xdr_data
| filter event_type = NETWORK
| filter actor_process_image_name = "powershell.exe"
| comp count() as total_connections,
       sum(action_upload) as total_upload,
       sum(action_download) as total_download
       by actor_process_image_name
```

هنا بدل ما تعرض كل Network Events، هتحصل على إحصائيات مجمعة.

**Stage Order**

في XQL، كل Stage بتنفذ عملية معينة، والـ Output الناتج من Stage بيكون هو الـ Input للـ Stage اللي بعدها.

يعني الـ Query بتشتغل بشكل متسلسل:

![image](assets/querying-xql-048.jpg)

الـ XQL Compiler بيقدر يكتشف ترتيب الـ Stages غير الصحيح ويعرض Syntax Errors.

## 2. Incorrect Stage Order
خلينا نفهم المثال الموجود في الدرس.

المشكلة هنا إننا أنشأنا Variable اسمه `timeDay` باستخدام `alter`، وبعد كده استخدمنا `fields` بطريقة أدت إلى اختفاء الـ Variable.

**Incorrect Query:**

```txt
dataset = xdr_data
| alter timeDay = extract_time(_time, "DAY")
| fields event_timestamp, actor_process_image_name
| filter timeDay in (1,5,6)
```

إيه المشكلة؟

1. `dataset`: بيحدد مصدر البيانات.
2. `alter`: أنشأ Field جديد اسمه `timeDay`.
3. `fields`: اختار Fields محددة، وبالتالي استبعد `timeDay`.
4. `filter`: حاول يستخدم `timeDay` رغم إنه لم يعد متاحاً.

Error

```txt
timeDay is not a valid value
```

## 3. Correct Stage Order
الحل هو إننا ننقل `filter` قبل `fields`.

```txt
dataset = xdr_data
| alter timeDay = extract_time(_time, "DAY")
| filter timeDay in (1,5,6)
| fields event_timestamp, actor_process_image_name, timeDay
```

كده الترتيب أصبح:

1. **Dataset**
   

   تحديد مصدر البيانات.
   

2. **Alter**
   

   إنشاء Variable اسمه `timeDay`.
   

3. **Filter**
   

   استخدام `timeDay` لتحديد الأيام المطلوبة.
   

4. **Fields**
   

   تحديد الأعمدة التي ستظهر في النتائج.
   

**النتيجة:** الـ Filter يقدر يستخدم `timeDay` قبل ما يتم استبعاده من الـ Fields المختارة.

## 4. Config Stage Order
دي نقطة مهمة جداً في الامتحان.

الـ `config` Stage اختيارية (Optional)، لكن لو استخدمتها لازم تكون أول Stage في الـ Query.

Incorrect

```txt
dataset = xdr_data
| alter timeDay = extract_time(_time, "DAY")
| config timeframe = 24h
| fields *
```

المشكلة: وضعنا `config` بعد Stages أخرى.

الـ Error:

```txt
config is invalid - try adding a value
```

Correct

```txt
config timeframe = 24h
| dataset = xdr_data
| alter timeDay = extract_time(_time, "DAY")
| fields *
```

الترتيب الصحيح:

1. Config
2. Dataset
3. Alter
4. Filter / Fields وباقي الـ Stages حسب احتياج الـ Query.

## 5. SOC Analyst Practical Example
تخيل إنك بتعمل Threat Hunting وعايز تبحث عن PowerShell executions خلال آخر 24 ساعة، وتعرض الأيام اللي حصلت فيها الأحداث.

```txt
config timeframe = 24h
| dataset = xdr_data
| filter actor_process_image_name = "powershell.exe"
| alter event_day = extract_time(_time, "DAY")
| filter event_day in (1,5,6)
| fields _time, agent_hostname,
         actor_process_image_name, event_day
```

لاحظ إننا:

- حددنا Timeframe.
- اخترنا Dataset.
- عملنا Filter على PowerShell.
- أنشأنا Field جديد.
- استخدمناه في Filter.
- حددنا الأعمدة النهائية.

**Functions**

**XQL Functions**

## What are XQL Functions?
الـ **Function** عبارة عن عملية بتستقبل Inputs اسمها `Arguments` أو `Parameters`، وتنفذ عملية معينة، وبعد كده ترجع نتيجة اسمها `Return Value`.

الـ General Syntax:

```txt
<return_value> = function_name(argument1, argument2)
```

مثلاً:

```txt
| alter timeDay = extract_time(current_time(), "DAY")
```

هنا عندنا:

| الجزء | وظيفته |
| --- | --- |
| `extract_time()` | Function |
| `current_time()` | Function بترجع الوقت الحالي |
| `"DAY"` | Argument |
| `timeDay` | Field هيتم تخزين النتيجة فيه |

**النتيجة:** استخراج رقم اليوم من التاريخ الحالي وتخزينه في `timeDay`.

## 2. Common XQL Functions
الدرس بيعرض مجموعة Functions مهمة:

### A. extract\_time() and current\_time()
- `current_time()` بترجع الوقت الحالي.
- `extract_time()` بتستخرج جزء معين من التاريخ أو الوقت.

```txt
| alter timeDay = extract_time(current_time(), "DAY")
```

مثلاً لو التاريخ الحالي هو 10 December، فالنتيجة هتكون `10`.

### B. round() and divide()
- `divide()` بتقسم قيمة على قيمة تانية.
- `round()` بتقرب الناتج لرقم معين.

مثال توضيحي:

```txt
| alter result = round(divide(105, 10))
```

الناتج التقريبي: `11`.

### C. len()
بتحسب طول قيمة الـ Field.

مثلاً:

```txt
| alter process_length = len(actor_process_image_name)
| filter process_length > 20
```

**SOC Use Case:** البحث عن Process names طويلة بشكل غير معتاد، كجزء من Investigation. طول الاسم وحده مش دليل على Malicious Activity.

## 3. Advanced XQL Functions
### A. Data Manipulation and Filtering Functions
دي Functions بتستخدم مع:

- `alter`
- `filter`

مثال:

```txt
| alter process_id = to_integer(actor_process_id)
```

هنا `to_integer()` بتحول قيمة إلى Integer.

**مهم جداً:** مش كل Function ينفع تستخدمها في كل Stage.

الـ `comp` مخصصة للـ Aggregation، وبالتالي بتستخدم Aggregation Functions زي:

- `avg()`
- `count()`
- `first()`
- `last()`

مثال صحيح:

```txt
| comp count() by actor_process_image_name
```

مثال غير صحيح حسب الدرس:

```txt
| comp to_integer(actor_process_id)
```

السبب: `to_integer()` مش Aggregation Function.

Exam Point

لازم تفرق بين Data Manipulation Functions وAggregation Functions.

### B. Any and All Array Functions
دول مهمين جداً لما تتعامل مع Arrays.

**array\_all()**

All elements

بترجع `true` لو كل عناصر الـ Array بتحقق الشرط.

**array\_any()**

At least one

بترجع `true` لو عنصر واحد على الأقل بيحقق الشرط.

مثال للتوضيح:

عندنا Array:

```txt
[10, 20, 30]
```

لو الشرط إن الرقم أكبر من 5:

- `array_all()` → True لأن كل العناصر أكبر من 5.
- `array_any()` → True لأن فيه عنصر واحد على الأقل أكبر من 5.

لكن لو الشرط إن الرقم أكبر من 25:

- `array_all()` → False.
- `array_any()` → True.

### C. Windowcomp Functions
الـ `windowcomp` بتعمل Statistical Calculations على مجموعة Rows، وبتطلع نتيجة لكل Row بدل ما تختصر كل المجموعة في Row واحدة.

بمعنى:

- `comp`: بتعمل Aggregation وغالباً بتجمع النتائج في Groups.
- `windowcomp`: بتحسب إحصائيات على مجموعة Rows مع الاحتفاظ بالـ Rows الأصلية.

أمثلة Functions:

| Function | الاستخدام |
| --- | --- |
| `rank()` | ترتيب النتائج |
| `first_value()` | أول قيمة |
| `stddev_sample()` | حساب Sample Standard Deviation |
| `avg()` | المتوسط |
| `median()` | الوسيط |

![image](assets/querying-xql-049.jpg)

**SOC Use Case:**

تقدر تستخدم Window Functions في تحليل سلوك الأجهزة والمستخدمين، زي مقارنة عدد الأحداث لكل جهاز بمتوسط الأحداث داخل مجموعة معينة.

## 4. XQL Function Arguments
الـ Arguments هي القيم اللي بتبعتها للـ Function عشان تنفذ العملية.

مثلاً:

```txt
| alter result = divide(100, 10)
```

هنا:

- `100` = First Argument.
- `10` = Second Argument.

الـ Arguments بتكون مفصولة بـ Commas ومحاطة بأقواس `()`.

### Required vs Optional Arguments
في XQL فيه نوعين:

**Required Argument:** لازم توفره وإلا ممكن تحصل Runtime Error.

**Optional Argument:** ممكن توفره أو تسيبه.

مثال الدرس:

```txt
| alter ret = arraycreate(<arg1> [, <arg2> [, ...]])
```

- `<arg1>` Required.
- `[<arg2>]` Optional.
- `...` معناها إن الـ Function ممكن تستقبل Arguments إضافية.

### Function Syntax Symbols
| Symbol | المعنى |
| --- | --- |
| `< >` | Placeholder، مكان تحط فيه القيمة |
| `[ ]` | Optional Argument |
| `...` | عدد متغير من Arguments |

## 5. arraycreate() Examples
الدرس بيستخدم `arraycreate()` عشان يوضح Required وOptional Arguments.

**Example 1 – Runtime Error**

```txt
| alter array0 = arraycreate()
```

Runtime Error

السبب: مفيش أي Argument، مع إن أول Argument مطلوب.

**Example 2 – Correct**

```txt
| alter array1 = arraycreate(10)
```

No Error

السبب: وفرنا الـ Required Argument.

**Example 3 – Correct**

```txt
| alter array2 = arraycreate(10, 20)
| alter array3 = arraycreate(10, 20, 30, 40, 50)
```

No Error

السبب: الـ Function بتدعم Variable Number of Arguments بعد أول Argument.

## 6. Data Type Checking
لازم تراجع حاجتين:

1. **Expected Data Types:** نوع البيانات اللي الـ Function متوقع تستقبلها.
2. **One Value Return:** الـ Function لازم ترجع قيمة واحدة من نوع بيانات محدد، سواء String أو Number أو Array.

### Example 1 – String and Number Mismatch
```txt
| alter array1 = arraycreate("10", "20", 30)
```

Runtime Error

السبب:

- أول Argument نوعه String.
- بالتالي باقي الـ Arguments لازم تكون Strings.
- لكن `30` نوعه Number.

الرسالة:

```txt
Expected string but received number.
```

### Example 2 – Number and String Mismatch
```txt
| alter array1 = arraycreate(10, "20", "30")
```

Runtime Error

السبب:

- أول Argument نوعه Number.
- الـ Function متوقعة باقي العناصر تكون Numbers.
- لكن `"20"` و`"30"` نوعهم String.

الرسالة:

```txt
Expected number but received string.
```

لاحظ الفرق:

```txt
10
```

دي Number.

```txt
"10"
```

دي String بسبب علامات الاقتباس.

### Example 3 – arrayconcat()
الـ `arrayconcat()` بتجمع Arrays في Array واحدة.

لكن لازم أنواع الـ Arrays تكون متوافقة.

```txt
| alter arr1 = arraycreate("10", "20", "30")
| alter arr2 = arraycreate(40, 50)
| alter arr12 = arrayconcat(arr1, arr2)
```

Runtime Error

ليه؟

- `arr1` عبارة عن Array of Strings.
- `arr2` عبارة عن Array of Integers.
- `arrayconcat()` هنا بتحتاج Arrays من نفس النوع.

الرسالة:

```txt
Expected number but received string.
```

**XQL Functions**

تخيل إن عندك Log بالشكل ده:

```txt
Source IP: 192.168.1.20
Uploaded Bytes: 204800
Username: MOSTAFA
```

وعاوز تعمل الآتي:

- تحول حجم البيانات من Bytes إلى KB.
- تفصل الـ IP إلى أجزاء.
- تستخرج أول جزء من الـ IP.
- تحول الجزء ده إلى رقم.
- تقارن الرقم بقيمة معينة.

كل العمليات دي بنستخدم فيها XQL Functions.

## 1. Mathematical Functions – العمليات الحسابية
دي Functions بتتعامل مع الأرقام.

| Function | معناها |
| --- | --- |
| `add()` | جمع |
| `subtract()` | طرح |
| `multiply()` | ضرب |
| `divide()` | قسمة |
| `floor()` | تقريب لأسفل |
| `round()` | تقريب لأقرب عدد صحيح |
| `pow()` | رفع للقوة |

**مثال:**

```txt
| alter result = add(10, 5)
```

النتيجة = 15.

**الفرق بين floor و round:**

`floor(3.6)`

## 3
تقريب لأسفل

`round(3.6)`

## 4
تقريب لأقرب عدد صحيح

**مثال SOC: تحويل Bytes إلى KB**

```txt
| alter upKB = round(divide(upByte, 1024))
```

لو `upByte = 204800`، يبقى `upKB = 200`.

## 2. String Functions – التعامل مع النصوص
String معناها Text، زي:

- Username
- Process Name
- Domain
- IP Address

أهم Functions:

| Function | وظيفتها |
| --- | --- |
| `uppercase()` | تحويل الحروف إلى Capital |
| `lowercase()` | تحويل الحروف إلى Small |
| `concat()` | دمج نصوص |
| `len()` | حساب طول النص |
| `split()` | تقسيم النص |
| `string_count()` | عد مرات ظهور نص |

**مثال: دمج نصين**

```txt
| alter name = concat("Mostafa", " Ahmed")
```

النتيجة:

```txt
Mostafa Ahmed
```

**مثال مهم: split()**

عندنا IP:

```txt
192.168.1.20
```

وعاوزين نفصله لأربعة أجزاء.

```txt
| alter ip_octets = split("192.168.1.20", ".")
```

**Before**

## 192.168.1.20
**After split()**

**192**

**168**

**1**

**20**

النتيجة Array فيها 4 عناصر.

الـ `split()` بتستخدم Separator أو Delimiter، وفي المثال استخدمنا النقطة `.`.

ولو مش حددت Delimiter، الافتراضي هو المسافة.

## 3. Data Type Conversion – تحويل نوع البيانات
دي من أهم أجزاء الدرس.

لازم تعرف إن الرقم المكتوب بين علامات التنصيص يعتبر String، مش Number.

مثلاً:

| القيمة | نوعها |
| --- | --- |
| `50` | Integer |
| `"50"` | String |
| `50.5` | Float |
| `true` | Boolean |
| `"true"` | String |

عندك Functions لتحويل الأنواع:

- `to_integer()`
- `to_float()`
- `to_string()`
- `to_boolean()`

### مثال
لو عندك:

```txt
| alter var1 = "50"
| filter 100 > to_integer(var1)
```

إيه اللي حصل؟

1. أنشأنا Field اسمه `var1`.
2. قيمته `"50"` وهي String.
3. استخدمنا `to_integer()` لتحويلها إلى 50.
4. عملنا مقارنة رقمية مع 100.

Comparison is type-compatible

### مثال مهم: true و "true"
```txt
true
```

Boolean.

```txt
"true"
```

String.

الاتنين مش نفس النوع، وبالتالي مينفعش تتعامل معاهم على إنهم نفس القيمة في Boolean operations.

**احفظ:** قبل ما تعمل مقارنة، اتأكد إن نوع البيانات مناسب.

## 4. Regex Functions – استخراج Patterns
تخيل عندك Log:

```txt
Connection from 192.168.1.20 was detected
```

وعاوز تستخرج الـ IP فقط.

هنا تستخدم:

`regextract()`

```txt
| alter extracted_ip = regextract(
    "Connection from 192.168.1.20 was detected",
    "[0-9]+\\.[0-9]+\\.[0-9]+\\.[0-9]+"
)
```

النتيجة:

```txt
192.168.1.20
```

الـ Regex عبارة عن Pattern بتوصف شكل البيانات اللي بتدور عليها.

في المثال:

- `[0-9]+` معناها رقم أو أكثر.
- `\\.` معناها نقطة حرفية داخل الـ Regex Pattern.

**استخدامها في SOC:**

- استخراج IPs.
- استخراج Domains.
- استخراج Hashes.
- استخراج معلومات من Command Lines.

معلومة امتحان: XQL بتستخدم Regex Engine اسمه **RE2**.

## 5. Time Functions – التعامل مع الوقت
عندك وظيفتين أساسيتين:

| Function | معناها |
| --- | --- |
| `current_time()` | ترجع الوقت الحالي |
| `extract_time()` | تستخرج جزء من التاريخ أو الوقت |

مثال:

```txt
| alter day = extract_time(current_time(), "DAY")
```

نفهمها:

- `current_time()` تجيب Timestamp الحالي.
- `extract_time()` تستخرج اليوم من الـ Timestamp.
- `day` يخزن النتيجة.

مثلاً لو اليوم 10:

```txt
day = 10
```

**استخدامها في SOC:** تحليل الأحداث حسب الوقت أو استخراج أجزاء التاريخ.

## 6. Logic Functions – الشروط
في لغات البرمجة عندك `if statement`، لكن في XQL الدرس بيوضح إنك تستخدم `if()` Function لتنفيذ نفس الفكرة.

مثال:

```txt
| alter status = if(event_count > 100, "High", "Normal")
```

معناها:

- لو عدد الأحداث أكبر من 100 → High.
- غير كده → Normal.

**Example**

`event_count = 150`

`event_count > 100`

TRUE

**Result: High**

**احفظ:** Logic = شروط وقرارات.

## 7. JSON Processing – التعامل مع JSON
الـ JSON طريقة لتخزين البيانات في صورة Key وValue.

مثلاً:

```txt
{
  "user": "Mostafa",
  "department": "SOC"
}
```

عندك:

- Key اسمه `user` وقيمته Mostafa.
- Key اسمه `department` وقيمته SOC.

في XQL الدرس بيستخدم `object_create()` لإنشاء Object.

```txt
| alter ax1 = object_create("user", "Mostafa", "department", "SOC")
| alter ax3 = ax1->user{}
```

النتيجة:

```txt
ax3 = Mostafa
```

يعني أنشأنا JSON Object وبعد كده استخرجنا قيمة الـ user.

الطريقة دي:

```txt
ax1->user{}
```

اسمها **Syntactic Sugar**، وهي طريقة مختصرة لتسهيل الوصول للبيانات.

**استخدامها في SOC:** استخراج معلومات من Structured Logs وJSON Events.

## 8. Array Functions – التعامل مع مجموعة قيم
Array معناها مجموعة من القيم داخل متغير واحد.

مثلاً:

```txt
ips = ["192.168.1.20", "192.168.1.30"]
```

عندك IPين في Array واحدة.

أهم Functions:

| Function | وظيفتها |
| --- | --- |
| `arraycreate()` | إنشاء Array |
| `array_length()` | حساب عدد العناصر |
| `arrayindex()` | استخراج عنصر |
| `arrayconcat()` | دمج Arrays |

### مثال 1: إنشاء Array
```txt
| alter ips = arraycreate("192.168.1.20", "192.168.1.30")
```

### مثال 2: حساب عدد العناصر
```txt
| alter ips_len = array_length(ips)
```

النتيجة:

```txt
ips_len = 2
```

### مثال 3: استخراج عنصر معين
```txt
| alter ip_octets = split("192.168.1.20", ".")
| alter first_octet = arrayindex(ip_octets, 0)
```

النتيجة:

```txt
first_octet = "192"
```

خلي بالك من أهم قاعدة:

**Array Index starts from 0**

**192**

#### Index 0
**168**

#### Index 1
**1**

#### Index 2
**20**

#### Index 3
`arrayindex(ip_octets, 0)` → `"192"`

`arrayindex(ip_octets, 3)` → `"20"`

## أهم مثال في الدرس: دمج أكثر من Function
ده أهم جزء عاوزك تفهمه كويس.

عندنا IP:

```txt
192.168.1.20
```

وعاوزين نجيب أول Octet ونعرف هل أكبر من 192.

```txt
| alter ip_parts = split("192.168.1.20", ".")
| alter first_octet = arrayindex(ip_parts, 0)
| alter first_octet_number = to_integer(first_octet)
| filter first_octet_number > 192
```

الـ Query بتعمل إيه؟

1. **split()**
   

   تقسم الـ IP إلى Array.
   

   

```txt
   ["192", "168", "1", "20"]
   ```

2. **arrayindex()**
   

   تجيب أول عنصر.
   

   

```txt
   "192"
   ```

3. **to\_integer()**
   

   تحول `"192"` إلى Number.
   

   

```txt
   192
   ```

4. **filter**
   

   تقارن الرقم بـ 192.
   

   

```txt
   192 > 192
   ```

   

   النتيجة False، وبالتالي الـ Event مش هيظهر.
   

لاحظ إننا استخدمنا 3 Categories في Query واحدة: String + Array + Data Type Conversion.

**JSON Object Manipulation**

**JSON Fieldsand Variables**

## يعني إيه JSON؟
ال JSON اختصار لـ JavaScript Object Notation، ودي طريقة لتنظيم البيانات في شكل **Key : Value**.

مثال:

```txt
{
  "username": "mostafa",
  "ip": "192.168.1.10",
  "port": 443,
  "active": true
}
```

كل عنصر بيتكون من:

- **Key:** اسم الخاصية، زي `username`.
- **Value:** القيمة، زي `mostafa`.

لاحظ إن:

- `username` نوعه String.
- `port` نوعه Number.
- `active` نوعه Boolean.

## 2. Sources of JSON Fields and Variables
في XQL عندك مصدرين للـ JSON:

### المصدر الأول: JSON Fields الموجودة في الـ Dataset
يعني الـ Logs اللي Cortex XSIAM بيجمعها ممكن يكون جواها Fields من نوع JSON.

مثلاً Dataset اسمه `xdr_data` يحتوي على Fields زي:

- `action_file_device_info`
- `agent_interface_map`
- `http_data`
- `login_data`

تقدر تبحث عن Field اسمه `agent_interface_map` بالشكل ده:

```txt
dataset = xdr_data
| filter agent_interface_map != null
| fields agent_interface_map
```

**شرح Query:**

1. `dataset = xdr_data`: اختار الـ Dataset.
2. `filter agent_interface_map != null`: هات الأحداث اللي فيها قيمة للـ Field.
3. `fields agent_interface_map`: اعرض الـ JSON Field.

يعني إحنا بنبحث عن Logs فيها بيانات Network Interface مثلًا.

### المصدر الثاني: JSON Variables أنت بتنشئها
ممكن تنشئ JSON Object بنفسك باستخدام `object_create()`.

```txt
alter jsonObj1 = object_create("user", "SAR", "pass", "MER")
```

النتيجة المنطقية:

```txt
{
  "user": "SAR",
  "pass": "MER"
}
```

هنا أنت أنشأت JSON Object وخزنته في Variable اسمه `jsonObj1`.

### نقطة مهمة جدًا: to\_json\_string()
الدرس بيشرح إن JSON Fields الموجودة في Dataset لازم تتحول باستخدام `to_json_string()` قبل استخدامها كـ JSON Variables في عمليات الاستخراج الموضحة.

مثال:

```txt
| alter map = to_json_string(agent_interface_map)
| alter ip2 = json_extract_scalar(map, "$[0].ipv4[1]")
```

هنا حصل إيه؟

1. أخذنا `agent_interface_map`.
2. حولناه باستخدام `to_json_string()`.
3. استخدمنا `json_extract_scalar()` لاستخراج قيمة محددة من داخله.

## 3. JSON Data Types
لازم تكون عارف أنواع البيانات الستة في JSON:

| النوع | مثال | المعنى |
| --- | --- | --- |
| String | `"Mostafa"` | نص |
| Number | `443` | رقم |
| Boolean | `true` | صح أو خطأ |
| Null | `null` | لا توجد قيمة |
| Object | `{"ip":"1.1.1.1"}` | كائن يحتوي على بيانات |
| Array | `["A","B"]` | مجموعة عناصر |

### الفرق بين Object و Array
**Object**

بيانات على شكل Key : Value

```txt
{
  "ip": "1.1.1.1",
  "port": 443
}
```

**Array**

## \[ \]
مجموعة عناصر بترتيب معين

```txt
[
  "1.1.1.1",
  "8.8.8.8"
]
```

### Nested JSON
ممكن يكون عندك Object جواه Object، أو Array جوا Object.

مثال:

```txt
{
  "username": "mostafa",
  "network": {
    "ip": "192.168.1.10",
    "port": 443
  },
  "domains": [
    "google.com",
    "microsoft.com"
  ]
}
```

هنا:

- `username` قيمة String.
- `network` عبارة عن Object.
- `domains` عبارة عن Array.

**ملاحظة من الدرس:** فيه فرق بين `"null"` و `null`. الأول String والثاني JSON Null. الدرس بيذكر إن استيراد JSON يحتوي على Null type قد يسبب خطأ في إصدار XSIAM المستخدم في المادة، ولذلك يقترح `"null"` كنص بدلًا منه في الحالة دي.

## 4. Methods to Access JSON in XQL
عندك طريقتين للوصول للبيانات الموجودة داخل JSON:

1. JSON Processing Functions.
2. Syntactic Sugar Format.

### الطريقة الأولى: JSON Processing Functions
دي مجموعة Functions مخصصة لاستخراج البيانات من JSON.

| Function | وظيفتها |
| --- | --- |
| `json_extract_scalar()` | استخراج قيمة مفردة مثل String أو Number |
| `json_extract_array()` | استخراج Array |
| `json_extract()` | استخراج JSON Object أو جزء JSON |
| `object_create()` | إنشاء JSON Object |
| `to_json_string()` | تحويل القيمة إلى JSON String لاستخدامها في الاستخراج |

مثال:

```txt
| alter user = json_extract_scalar(jsonObj1, "$.user")
```

المفروض يرجع:

```txt
SAR
```

لأننا طلبنا قيمة `user` من الـ Object.

### الطريقة الثانية: Syntactic Sugar
دي طريقة مختصرة للوصول إلى قيمة داخل JSON.

مثال:

```txt
dataset = xdr_data
| alter ax1 = object_create("user", "SAR", "pass", "MER")
| alter ax3 = ax1->user{}
| fields ax1, ax3
| limit 1
```

هنا:

`ax1->user{}`

معناها: ادخل إلى الـ JSON Object المسمى `ax1` واستخرج قيمة `user`.

النتيجة:

```txt
SAR
```

ببساطة، بدل ما تستخدم Function للاستخراج، بتستخدم طريقة كتابة مختصرة.

## 5. JSONPath – أهم جزء في الدرس
تخيل عندك JSON كبير ومتداخل، وعاوز تستخرج منه قيمة معينة.

إزاي تقول لـ XQL مكان القيمة دي؟

هنا بيظهر مفهوم اسمه **JSONPath**.

JSONPath هو Path بيحدد مكان البيانات داخل JSON.

زي ما بنستخدم File Path للوصول لملف داخل فولدر، بنستخدم JSONPath للوصول لقيمة داخل JSON.

مثال:

```txt
{
  "user": {
    "name": "Mostafa",
    "ip": "192.168.1.10"
  }
}
```

لو عاوز تجيب الـ IP، لازم تحدد المسار بتاعه.

عندك نوعين من الـ Notation:

### A. Dot Notation
بنستخدم النقطة `.` للفصل بين أسماء الـ Elements.

الشكل:

```txt
$.parent.child
```

مثال:

```txt
$.user.name
```

النتيجة:

```txt
Mostafa
```

ومثال تاني:

```txt
$.user.ip
```

النتيجة:

```txt
192.168.1.10
```

### B. Bracket Notation
بنستخدم الأقواس المربعة `[ ]`، وبنكتب أسماء الـ Keys بين Quotes.

مثال:

```txt
$['user']['name']
```

النتيجة:

```txt
Mostafa
```

لاحظ إن الاتنين بيعملوا نفس الوظيفة:

**مقارنة بين Dot و Bracket**

Dot Notation

```txt
$.user.name
```

Bracket Notation

```txt
$['user']['name']
```

**نفس النتيجة**

## Mostafa
### طيب إيه معنى **`$`**؟
علامة `$` معناها Root Element، أي بداية الـ JSON Object.

كل JSONPath بيبدأ منها.

## 6. الوصول إلى Array داخل JSON
دي نقطة مهمة جدًا لأن Array بتستخدم Index.

خلينا نستخدم المثال ده:

```txt
{
  "username": "mostafa",
  "phones": [
    {
      "type": "mobile",
      "number": "01012345678"
    },
    {
      "type": "work",
      "number": "0223456789"
    }
  ]
}
```

لو عاوز رقم الموبايل الأول:

```txt
$.phones[0].number
```

لو عاوز رقم العمل:

```txt
$.phones[1].number
```

ليه؟

لأن الـ Array بتبدأ من Index رقم `0`.

**Array Index**

## 0
Mobile

01012345678

## 1
Work

0223456789

Index يبدأ من صفر، وليس واحد.

## 7. تطبيق JSON Extraction في XQL
خلينا نطبق Dot و Bracket Notation داخل Query.

```txt
| alter a1 = json_extract_scalar(root, "$.A")
| alter a2 = json_extract_scalar(root, "$['A']")
```

هنا:

- `root`: الـ JSON Object.
- `json_extract_scalar()`: بتستخرج قيمة مفردة.
- `$.A`: Dot Notation.
- `$['A']`: Bracket Notation.

**المفروض a1 و a2 يكونوا نفس القيمة** لأن المسارين بيوصلوا لنفس الـ Element.

### نقطة مهمة: JSONPath Case Sensitive
يعني الحروف الكبيرة والصغيرة بتفرق.

```txt
$.A
```

مختلف عن:

```txt
$.a
```

لو الـ Key اسمه `A`، وطلبت `a`، مش هتوصل لنفس القيمة.

## 8. مثال عملي SOC Analyst
افترض إن عندك HTTP Log بالشكل ده:

```txt
{
  "event": {
    "user": "mostafa",
    "source": {
      "ip": "192.168.1.20",
      "port": 443
    }
  }
}
```

عاوز تستخرج اسم الـ User والـ Source IP.

ممكن تستخدم:

```txt
| alter username = json_extract_scalar(http_data, "$.event.user")
| alter source_ip = json_extract_scalar(http_data, "$.event.source.ip")
| fields username, source_ip
```

النتيجة المتوقعة:

| username | source\_ip |
| --- | --- |
| mostafa | 192.168.1.20 |

**Accessing JSONUsing ExtractFunctions**

## أولًا: يعني إيه JSON أصلًا؟

![image](assets/querying-xql-050.jpg)

JSON هو طريقة لتنظيم البيانات على شكل مفاتيح وقيم، والقيمة ممكن تكون:

- **Scalar**: قيمة مفردة، زي نص أو رقم أو true/false
- **Array**: قائمة قيم بين قوسين مربعين `[ ]`
- **Object**: مجموعة مفاتيح وقيم بين قوسين معقوفين `{ }`، وممكن يكون جوه Object أكبر، وده اللي بنسميه Nested أو متداخل

تخيل البيانات اللي جايالك في الدرس شكلها كده، وهنسميها `root`:

json

```txt
{"B":{"C":"hello","D":[{"E":"first"},{"E":"second"}],"F":[10,20,30]}}
```

لاحظ التركيب: `root` جواه Object اسمه `B`، و`B` جواه قيمة مفردة `C`، وقائمة `D` عناصرها Objects، وقائمة أرقام `F`.

## ثانيًا: يعني إيه JSON Path؟

الـ Path هو العنوان اللي بيوصف مكان العنصر جوه الـ JSON، زي عنوان بيت بالظبط:

- `$` معناها الجذر، بداية الـ JSON كله
- النقطة `.` معناها "ادخل جوه"
- الرقم بين قوسين مربعين `[1]` معناها العنصر رقم كذا في الـ Array، والعد بيبدأ من **صفر**

فمثلًا:

- `$.B.C` = من الجذر، ادخل `B`، هات `C` ← النتيجة `"hello"`
- `$.B.D[1].E` = ادخل `B`، بعدين قائمة `D`، خد العنصر رقم 1 يعني التاني، وهات `E` اللي جواه ← النتيجة `"second"`
- `$.B.F[2]` = ادخل `B`، قائمة `F`، العنصر رقم 2 يعني التالت ← النتيجة `30`

## ثالثًا: الدوال الثلاثة بالتفصيل

### 1. `json_extract_scalar` — لقيمة مفردة

txt

```txt
| alter c1 = json_extract_scalar(root, "$.B.C")
```

دي بتروح للعنوان وتجيب القيمة اللي هناك. أهم حاجة تعرفها: **الناتج دايمًا String**، حتى لو القيمة الأصلية رقم. يعني `$.B.F[2]` هترجع `"30"` كنص مش رقم 30.

ليه ده مهم؟ لأنك لو عاوز تعمل عملية حسابية أو مقارنة رقمية، النص مش هينفع. الحل دوال التحويل:

txt

```txt
| alter f1 = to_integer(json_extract_scalar(root, "$.B.F[2]"))
```

كده `f1` بقى رقم تقدر تجمعه وتقارنه. وفيه تحويلات تانية للـ Float والـ Boolean حسب الحاجة.

### 2. `json_extract_array` — لقائمة كاملة

txt

```txt
| alter f1arr = json_extract_array(root, "$.B.F")| alter f1 = arrayindex(f1arr, 2)
```

الخطوة الأولى بتجيب القائمة كلها `[10, 20, 30]` لكن كنصوص. والخطوة التانية `arrayindex` بتختار عنصر واحد منها برقمه. إمتى تحتاج القائمة كلها؟ لو عاوز تعدّ عناصرها، أو تدور فيها على قيمة معينة، أو تعالجها كلها مرة واحدة.

ولو عناصر القائمة نفسها Objects، زي `D` عندنا، الموضوع بيحتاج 3 خطوات:

txt

```txt
| alter arr1 = json_extract_array(root, "$.B.D")| alter json1 = arrayindex(arr1, 1)| alter scalar1 = json_extract_scalar(json1, "$.E")
```

نفكها: جبنا قائمة `D`، خدنا العنصر التاني منها وهو `{ "E": "second" }`، وبعدين استخرجنا `E` من جواه فطلعت `"second"`. لاحظ إن الـ Path في الخطوة الأخيرة بدأ من `$.E` لأننا خلاص بقينا جوه العنصر نفسه، فالجذر الجديد هو العنصر ده.

### 3. `json_extract` — لجزء كامل من الـ JSON

txt

```txt
| alter b1Obj = json_extract(root, "$.B")| alter e2 = json_extract_scalar(b1Obj, "$.D[1].E")
```

دي بتقص حتة كاملة من الـ JSON وتخليها متغير لوحده تكمل شغل عليه. مفيدة لو هتستخرج كذا قيمة من نفس الجزء، فبدل ما تكتب الـ Path الطويل كل مرة، تقص الجزء مرة واحدة وتشتغل عليه بPaths قصيرة.

بس الدرس بيقول نقطة عملية مهمة: لو هدفك في الآخر قيمة واحدة بس، متعملش الخطوتين، اكتب الـ Path الكامل مرة واحدة:

txt

```txt
| alter e1 = json_extract_scalar(root, "$.B.D[1].E")
```

النتيجة واحدة، والكود أبسط.

## رابعًا: الغلطة اللي الدرس بيحذر منها

متستخدمش `json_extract` مع Path بيشاور على Array:

txt

```txt
| alter d1 = json_extract(root, "$.B.D")   ← غلط| alter f1 = json_extract(root, "$.B.F")   ← غلط
```

الـ Query مش هتطلع Error وهتشتغل عادي، وده الخطر، لأن النتائج اللي هتطلع مش هتكون مفيدة وممكن تلخبطك. القاعدة: Array يبقى `json_extract_array`، Object يبقى `json_extract`، قيمة مفردة يبقى `json_extract_scalar`.

## خامسًا: ده بيحصل في شغل SOC إزاي؟

تخيل Log جاي من Firewall أو مصدر خارجي، والبيانات المهمة مدفونة في JSON: اسم العملية، الـ IP، الـ Hash، اسم المستخدم. الـ Fields الجاهزة في Cortex مش شايفة اللي جوه الـ JSON ده. فإنت تعمل `alter` لكل قيمة وتطلعها في Field لوحدها، وبعدين تقدر تعمل `filter` على IP مشبوه، أو `comp count()` تعد مرات ظهور Hash معين، أو تربط النتائج بأحداث تانية. من غير الاستخراج، البيانات موجودة بس مش قابلة للبحث والتحليل.

**Accessing JSON Using Syntactic Sugar Format**

الدرس ده بيكمل الدرس السابق الخاص بـ JSON Extraction Functions، لكن بدل ما تكتب Functions طويلة زي `json_extract_scalar()` و`json_extract_array()`، هتتعلم طريقة مختصرة اسمها **Syntactic Sugar**.

ودي مهمة جدًا في كتابة XQL Queries داخل Cortex XDR / XSIAM؛ لأنها بتخلي الـ Queries أسهل في القراءة والكتابة، خصوصًا لما تتعامل مع Nested JSON Fields أثناء الـ SOC Investigation.

هنقسم الدرس إلى:

1. يعني إيه Syntactic Sugar؟
2. فهم الـ Arrow Operator `->`.
3. استخراج Scalar Values.
4. استخراج Arrays.
5. استخراج JSON Objects.
6. مقارنة Syntactic Sugar بالـ Extraction Functions.
7. تطبيق عملي SOC Investigation.
8. اختبار عملي.

## 1. What is Syntactic Sugar?
**Syntactic Sugar** معناها طريقة كتابة مختصرة لنفس العملية، من غير ما تغير النتيجة أو الوظيفة الأساسية.

مثلاً عندك JSON:

```txt
{
  "A": "Hello"
}
```

الطريقة التقليدية:

```txt
| alter a1 = json_extract_scalar(root, "$.A")
```

طريقة Syntactic Sugar:

```txt
| alter a2 = root->A
```

الاتنين بيعملوا نفس الحاجة بالضبط.

**Traditional vs. Syntactic Sugar**

Traditional

```txt
json_extract_scalar(root, "$.A")
```

**Equivalent**

Syntactic Sugar

```txt
root->A
```

Both return

## Hello
## ما هو Arrow Operator **`->`**؟
الرمز `->` اسمه Arrow Operator.

وظيفته إنه يسمح لك تدخل إلى Child Elements الموجودة داخل JSON Object.

تخيل إن عندك Folder رئيسي جواه Folders وFiles.

- `root` = الـ Folder الرئيسي.
- `->` = الدخول إلى Folder داخلي.
- `A` = اسم العنصر اللي عايز توصله.

مثلاً:

```txt
root-> A
```

معناها: ادخل إلى الـ JSON Object المسمى `root` واستخرج الـ Child Element المسمى `A`.

**معلومة مهمة:** في Syntactic Sugar، مش بتكتب `$` في بداية الـ JSON Path؛ لأن `root` نفسه هو نقطة البداية.

وكمان الدرس بيحدد إن الـ Sugar Path يستخدم Dot Notation، وليس Bracket Notation لكتابة أسماء الـ Fields.

## 2. Understanding the JSON Structure
هنستخدم نفس الـ JSON الموجود في الدرس السابق علشان نربط المعلومات ببعض.

**Original JSON**

```txt
{
  "A": "Test",
  "B": {
    "C": 100,
    "D": [
      {"E": "First"},
      {"E": "Second"}
    ],
    "F": [10, 20, 30]
  }
}
```

من الـ JSON ده هنفهم الأنواع الثلاثة للـ Syntactic Sugar.

| Type | Syntax | الهدف |
| --- | --- | --- |
| Scalar | `root->A` | قيمة واحدة |
| Array | `root->B.F[]` | Array كاملة |
| JSON Object | `root->B{}` | Object كامل |

## 3. Syntactic Sugar Format for Scalars
النوع الأول هو استخراج Scalar Value، يعني قيمة واحدة من داخل JSON.

الـ Syntax:

```txt
jsonObj->jsonScalarPath
```

مثلاً:

```txt
| alter a1 = root->A
```

النتيجة:

```txt
a1 = Test
```

لاحظ إننا استخدمنا:

- `root`: الـ JSON Variable.
- `->`: Arrow Operator.
- `A`: اسم الـ Child Field.

## أمثلة الدرس
هنطبق على الـ JSON السابق:

**Example 1 – استخراج A**

```txt
| alter a1 = root->A
```

النتيجة: `Test`

**Example 2 – استخراج C من داخل B**

```txt
| alter c1 = root->B.C
```

النتيجة: `100`

**Example 3 – استخراج E من العنصر الثاني داخل D**

```txt
| alter e1 = root->B.D[1].E
```

النتيجة: `Second`

**Example 4 – استخراج العنصر الثالث من F**

```txt
| alter f1 = root->B.F[2]
```

النتيجة: `30`

**Visual Path Navigation**

Example: root->B.D\[1\].E

**root**

**B**

**D**

D\[0\]

E = First

Selected

**D\[1\]**

E = Second

**E**

## Second
## مقارنة بين الطريقتين
| Traditional Function | Syntactic Sugar |
| --- | --- |
| `json_extract_scalar(root,"$.A")` | `root->A` |
| `json_extract_scalar(root,"$.B.C")` | `root->B.C` |
| `json_extract_scalar(root,"$.B.D[1].E")` | `root->B.D[1].E` |
| `json_extract_scalar(root,"$.B.F[2]")` | `root->B.F[2]` |

**ملاحظة مهمة عن Brackets:**

في الـ Sugar Format:

- الـ Dot Notation بتوصل إلى Child Fields.
- `[1]` بتحدد Index داخل Array.
- لا تحتاج إلى `$` في بداية المسار.
- الـ Bracket Notation المستخدمة لكتابة أسماء JSON Keys ليست هي صيغة الـ Sugar المعتمدة في هذا الدرس.

يعني وجود `[1]` للوصول إلى Array Index لا يتعارض مع قاعدة استخدام Dot Notation لأسماء الحقول.

## 4. Syntactic Sugar Format for Arrays
النوع الثاني هو استخراج Array كاملة.

الـ Syntax:

```txt
jsonObj->jsonArrayPath[]
```

ركز في آخر الـ Syntax: `[]`

دي مهمة جدًا لأنها بتوضح للـ XQL إنك عايز تستخرج Array، مش Scalar Value واحدة.

خلينا نستخدم:

```txt
{
  "B": {
    "F": [10, 20, 30]
  }
}
```

## Step 1 – Extract the Array
```txt
| alter f1Arr = root->B.F[]
```

النتيجة:

```txt
f1Arr = ["10", "20", "30"]
```

## Step 2 – Access a Specific Element
بعد ما استخرجنا الـ Array، نقدر نستخدم `arrayindex()`.

```txt
| alter f1 = arrayindex(f1Arr, 1)
```

النتيجة:

```txt
f1 = "20"
```

## Step 3 – Direct Array Element Access
الدرس كمان بيعرض طريقة مختصرة:

```txt
| alter f2 = root->B.F[1]
```

النتيجة:

```txt
f2 = "20"
```

**Array Extraction – Visual Example**

**Original JSON**

```txt
"F": [10, 20, 30]
```

**root->B.F\[\]**

Extract Array

## 10
Index 0

## 20
Index 1

## 30
Index 2

**arrayindex(f1Arr, 1)**

اختيار العنصر الثاني

## 20
## الفرق بين \[\] و \[1\]
| Syntax | النتيجة |
| --- | --- |
| `root->B.F[]` | الـ Array بالكامل |
| `root->B.F[0]` | أول عنصر |
| `root->B.F[1]` | ثاني عنصر |
| `root->B.F[2]` | ثالث عنصر |

**خلي بالك:** الـ Empty Brackets `[]` في نهاية المسار معناها استخراج الـ Array بالكامل، أما `[1]` فمعناها الوصول لعنصر معين.

## مقارنة Array Sugar مع Function
```txt
-- Traditional
| alter f1Arr = json_extract_array(root, "$.B.F")

-- Syntactic Sugar
| alter f1Arr = root->B.F[]
```

الاتنين متكافئين.

## 5. Syntactic Sugar Format for JSON Objects
النوع الثالث هو استخراج Child JSON Object بالكامل.

الـ Syntax:

```txt
jsonObj->jsonObjPath{}
```

هنا بنستخدم Curly Brackets:

`{}`

وده مختلف عن الـ Array اللي استخدمنا فيها `[]`.

ليه؟

لأننا عايزين نوضح إن العنصر المطلوب هو JSON Object.

هنستخدم المثال:

```txt
{
  "B": {
    "C": 100,
    "D": [
      {"E": "First"},
      {"E": "Second"}
    ]
  }
}
```

## Step 1 – Extract Child Object
```txt
| alter b1Obj = root->B{}
```

هنا استخرجنا الـ Object B بالكامل.

النتيجة:

```txt
{
  "C": 100,
  "D": [
    {"E": "First"},
    {"E": "Second"}
  ]
}
```

لاحظ إن `b1Obj` أصبح JSON Variable يحتوي على Child Object B.

## Step 2 – Access a Child Element
بعد كده نستخدم `b1Obj` للوصول إلى E:

```txt
| alter e1 = b1Obj->D[0].E
```

النتيجة:

```txt
e1 = First
```

ليه استخدمنا `[0]`؟

لأن D عبارة عن Array، وأول عنصر فيها موجود في Index 0.

**Visual JSON Object Extraction**

**root**

root->B\{\}

**Child Object B**

```txt
{
  "C": 100,
  "D": [
    {"E": "First"},
    {"E": "Second"}
  ]
}
```

**b1Obj->D\[0\].E**

Extract the scalar from the child object

## First
## هل أقدر أعمل نفس العملية في سطر واحد؟
نعم، وده المثال الثاني الموجود في الدرس:

```txt
| alter e2 = root->B.D[0].E
```

النتيجة:

```txt
e2 = First
```

إذن الطريقتان متكافئتان:

**Method 1 – Two Steps**

```txt
| alter b1Obj = root->B{}
| alter e1 = b1Obj->D[0].E
```

**Method 2 – One Step**

```txt
| alter e2 = root->B.D[0].E
```

استخدم الطريقة الثانية لو محتاج Scalar واحدة فقط، والأولى لو محتاج تحتفظ بالـ JSON Object وتستخدمه في أكثر من عملية.

## مقارنة JSON Object Sugar مع Function
```txt
-- Traditional
| alter b1Obj = json_extract(root, "$.B")

-- Syntactic Sugar
| alter b1Obj = root->B{}
```

الاتنين بيستخرجوا نفس الـ JSON Object.

## 6. The Three Syntactic Sugar Formats – مقارنة شاملة
دي أهم نقطة في الدرس كله. لازم تفرق بين الثلاثة كويس.

**1. Scalar**

Value

```txt
root->B.C
```

استخراج قيمة واحدة.

**2. Array**

\[\]

```txt
root->B.F[]
```

استخراج Array كاملة.

**3. JSON Object**

\{\}

```txt
root->B{}
```

استخراج Child JSON Object كامل.

## مقارنة مع Extraction Functions
| Data Type | Traditional Function | Syntactic Sugar |
| --- | --- | --- |
| Scalar | `json_extract_scalar()` | `root->A` |
| Array | `json_extract_array()` | `root->B.F[]` |
| JSON Object | `json_extract()` | `root->B{}` |

احفظ الجدول ده؛ لأنه يلخص الدرس بالكامل.

## 7. Practical SOC Investigation Using Syntactic Sugar
دلوقتي هنطبق على سيناريو قريب من شغلك في SOC وCortex XDR.

تخيل إن عندك Endpoint Security Event يحتوي على JSON:

```txt
{
  "event": {
    "user": {
      "name": "mostafa"
    },
    "process": {
      "name": "powershell.exe",
      "pid": 4520
    },
    "network": {
      "connections": [
        {
          "dst_ip": "8.8.8.8",
          "dst_port": 443
        },
        {
          "dst_ip": "185.10.20.30",
          "dst_port": 4444
        }
      ]
    }
  }
}
```

عايز تستخرج:

- Username.
- Process Name.
- Process ID.
- Destination IP.
- Destination Port.

## XQL Query
```txt
| alter username = root->event.user.name
| alter process_name = root->event.process.name
| alter process_id = to_integer(root->event.process.pid)
| alter connections = root->event.network.connections[]
| alter second_connection = arrayindex(connections, 1)
| alter destination_ip = second_connection->dst_ip
| alter destination_port = to_integer(second_connection->dst_port)
```

**Expected Investigation Results**

Username

**mostafa**

Process

**powershell.exe**

Process ID

**4520**

Destination IP

**185.10.20.30**

Destination Port

**4444**

*المثال توضيحي، ويفترض أن **`root`** يحتوي على JSON Object متاح في الـ Query.*

Data Type 

## Data Types
## أولاً: ما هي Multivalued Fields (MVFs)؟
هي Fields بتقدر تخزن أكتر من قيمة في نفس الـ Field.

مثلاً، جهاز واحد ممكن يكون عنده أكثر من IP Address بسبب وجود أكثر من Network Interface Card (NIC).

مثال:

**Endpoint Information**

| Hostname | IP Addresses |
| --- | --- |
| PC-01 | 192.168.1.10 |
| PC-02 | 192.168.1.20, 10.0.0.5 |
| PC-03 | 192.168.1.30, 172.16.1.10, 10.0.0.8 |

لاحظ إن PC-02 عنده IP Addressين، وPC-03 عنده 3 عناوين.

إزاي نصمم Database تخزن البيانات دي؟

## Three Field-Design Options
### 1. Separate Fields
نعمل Field منفصل لكل IP:

| Host | IP1 | IP2 | IP3 |
| --- | --- | --- | --- |
| PC-01 | 192.168.1.10 | NULL | NULL |
| PC-02 | 192.168.1.20 | 10.0.0.5 | NULL |
| PC-03 | 192.168.1.30 | 172.16.1.10 | 10.0.0.8 |

**المشكلة:** مش عارفين مسبقاً الجهاز ممكن يكون عنده كام IP، وبالتالي ممكن نحتاج نضيف Columns باستمرار.

### 2. Strings
نخزن كل الـ IPs في String واحدة ونفصل بينهم باستخدام Delimiter.

مثلاً:

```txt
192.168.1.20,10.0.0.5,172.16.1.10
```

**المشكلة:** لو عايز تبحث عن IP معين، هتحتاج تتعامل مع النص وتفصله الأول.

### 3. Multivalued Fields
نخزن كل IP داخل Array:

```txt
{
  "hostname": "PC-02",
  "ip_addresses": [
    "192.168.1.20",
    "10.0.0.5"
  ]
}
```

الأكثر مرونة

كل قيمة موجودة في Array يمكن الوصول إليها بشكل مستقل.

## Relational vs Non-Relational Databases
| Comparison | Relational DB | Non-Relational DB |
| --- | --- | --- |
| Structure | Tables | Flexible structures |
| Data | Rows and Columns | Documents, JSON, Arrays |
| Multivalued Fields | Not directly supported in a single atomic cell | Supported |
| Examples | MySQL, PostgreSQL | MongoDB, Elasticsearch |

**Relational Database:**

كل Cell المفروض تحتوي قيمة Atomic واحدة، يعني قيمة واحدة غير مقسمة إلى مجموعة قيم مستقلة.

**Non-Relational Database:**

تقدر تخزن Array أو JSON Object داخل Field واحدة.

## ثانياً: XSIAM Datasets
XSIAM بيجمع Security Data من مصادر مختلفة، مثل:

- Endpoint Logs
- Firewall Logs
- Network Events
- Authentication Logs
- Security Alerts

المشكلة إن كل مصدر ممكن يستخدم أسماء Fields وتنسيقات مختلفة.

علشان كده XSIAM بيعمل Normalization لتوحيد أسماء وقيم الحقول قبل تخزين البيانات.

الـ Datasets في XSIAM بتدعم Multivalued Fields، وبتستخدم JSON وArrays للوصول للقيم المتعددة.

**معلومة مهمة للامتحان:**

في XSIAM، الـ Fields ممكن تحتوي أكثر من قيمة، وبيتم التعامل معاها باستخدام JSON Data Type وArrays.

## 2. JSON Arrays in XQL
خلينا نطبق المثال الموجود في الدرس.

```txt
dataset = xdr_data
| alter type1 = dns_resolutions->[1].type
| filter array_length(dns_resolutions) > 1 and type1 = "A"
| fields dns_resolutions, type1
```

## نفهم الـ Query خطوة بخطوة
نفترض إن عندنا البيانات دي:

```txt
{
  "dns_resolutions": [
    {
      "type": "AAAA",
      "address": "2001:db8::1"
    },
    {
      "type": "A",
      "address": "192.168.1.10"
    }
  ]
}
```

**Array Structure**

**dns\_resolutions**

Index 0

**type:** AAAA

**address:** 2001\:db8\::1

Index 1

**type:** A

**address:** 192.168.1.10

dns\_resolutions->\[1\].type = A

### شرح كل Stage
**Stage 1: dataset**

```txt
dataset = xdr_data
```

بنحدد الـ Dataset اللي هنبحث جواه.

**Stage 2: alter**

```txt
alter type1 = dns_resolutions->[1].type
```

بننشئ Variable جديدة اسمها `type1` ونخزن فيها قيمة `type` من العنصر الثاني في Array.

النتيجة:

```txt
type1 = "A"
```

**Stage 3: filter**

```txt
filter array_length(dns_resolutions) > 1 and type1 = "A"
```

عندنا شرطين:

- `array_length(dns_resolutions) > 1`: لازم الـ Array تحتوي أكثر من عنصر.
- `type1 = "A"`: لازم نوع الـ DNS Resolution يكون A.

الشرطين لازم يتحققوا بسبب استخدام `and`.

**Stage 4: fields**

```txt
fields dns_resolutions, type1
```

بنحدد الـ Fields اللي تظهر في النتيجة.

### استخدامات SOC
ممكن تستخدم نفس الفكرة في:

- تحليل DNS Resolutions.
- استخراج IPs من Network Events.
- تحليل Process Arguments المخزنة في Arrays.
- التعامل مع أكثر من Hash أو Indicator داخل نفس Event.

## 3. Dataset Schemas
## يعني إيه Schema؟
الـ Schema عبارة عن Metadata بتوصف Dataset معين.

يعني بتوضح:

- أسماء الـ Fields.
- Data Type لكل Field.
- هل الـ Field عبارة عن Array؟
- Description الخاص بالـ Field.

مثلاً:

| Dataset | Field Name | Type | Array |
| --- | --- | --- | --- |
| xdr\_data | event\_type | enum | false |
| xdr\_data | dns\_resolutions | json | true |
| xdr\_data | action\_process\_image\_name | string | false |

**Schema Table**

خمسة أعمدة أساسية:

1. dataset
2. field name
3. type
4. array
5. description

تقدر تفتح Schema من تبويب Schema داخل XQL Search.

**مهم:** الـ Schema Dataset نفسها لا تحتوي على Multivalued Fields، والـ Schema Table لها Structure ثابت.

## 4. Data Types in Alter Stage Assignments
هنا بندخل في نقطة مهمة جداً في XQL: الفرق بين Assignment وComparison.

## Equal Sign (=)
علامة `=` ليها استخدامين حسب الـ Stage.

Assignment

**alter**

```txt
alter x = 50
```

بنسند قيمة إلى Variable.

Comparison

**filter**

```txt
filter x = 50
```

بنقارن قيمة بقيمة.

## Variables vs Expressions
**Variable:** اسم بيشير إلى قيمة مخزنة.

مثلاً:

```txt
alter username = "mostafa"
```

هنا `username` Variable وقيمتها `"mostafa"`.

**Expression:** مجموعة قيم أو Variables أو Functions بيتم تقييمها لإنتاج نتيجة.

مثلاً:

```txt
alter full_name = concat("Mostafa", " ", "Ahmed")
```

الـ Expression هنا هو:

```txt
concat("Mostafa", " ", "Ahmed")
```

والنتيجة:

```txt
Mostafa Ahmed
```

## Assignment in Alter Stage
الـ `alter` بتستخدم لإنشاء Fields جديدة أو تعديل Fields موجودة.

مثال:

```txt
alter f1 = 25, f2 = 30
```

بدل ما نكتب Alter مرتين، نقدر نعمل Assignment لأكثر من Variable في نفس Stage.

### Supported Data Types
الـ Data Types المدعومة في Assignment:

| Data Type | Example |
| --- | --- |
| Boolean | `true` |
| Int | `25` |
| Float | `30.5` |
| String | `"hello"` |
| JSON | `object_create()` |
| Datetime | `current_time()` |

**ملاحظة مهمة:** Enum مش مسموح استخدامها كنوع Assignment داخل `alter`، لكنها مدعومة في المقارنات داخل `filter`.

## Fields and Variables
في XQL، المصطلحين Fields وVariables قابلين للتبادل.

مثلاً:

```txt
alter hostname = "PC-01"
```

لو `hostname` مش موجودة، هينشئ Field جديدة.

ولو موجودة بالفعل، هيحدث قيمتها داخل نتيجة الـ Query.

### هل alter بيغير البيانات الأصلية؟
لا

مثلاً:

```txt
dataset = xdr_data
| alter event_type = "TEST"
```

ده مش بيغير الـ Backend Dataset الأصلي.

XQL بيشتغل على Intermediate Result Set، يعني نسخة مؤقتة من البيانات أثناء تنفيذ الـ Query.

**استثناء:** الـ `target` stage ممكن تستخدم لإضافة أو استبدال بيانات في Dataset، حسب طريقة استخدامها وصلاحياتها.

## 5. Creating New Variables
عندك طريقتين لإنشاء Variables:

## A. Direct Literal Assignment
يعني تسند قيمة مباشرة.

```txt
dataset = xdr_data
| alter n1 = 20,
        n2 = 30.5,
        s1 = "hello",
        b1 = false
```

XQL بيستنتج الـ Data Type من شكل القيمة نفسها.

| Value | Data Type |
| --- | --- |
| `20` | Integer |
| `30.5` | Float |
| `"hello"` | String |
| `false` | Boolean |
| `null` | Untyped NULL |

## B. Using XQL Functions
بعض الأنواع الأكثر تعقيداً لازم تنشئها باستخدام Functions.

**JSON:**

```txt
alter obj1 = object_create()
```

**Datetime:**

```txt
alter dt1 = current_time()
```

أمثلة أخرى:

| Function | Output Type |
| --- | --- |
| `object_create()` | JSON |
| `json_extract()` | JSON |
| `current_time()` | Datetime |
| `parse_timestamp()` | Datetime |
| `to_timestamp()` | Datetime |

## Null vs False
دي نقطة مهمة:

- `false` قيمة Boolean.
- `null` قيمة غير محددة النوع (Untyped).

يعني تقدر تقارن أي Field مع `null` في Filter Stage بغض النظر عن نوعه.

مثال:

```txt
filter actor_process_image_name = null
```

## 6. Arrays in XQL
الـ Arrays بتستخدم لتخزين أكثر من قيمة داخل Field واحدة.

تقدر تنشئ Arrays باستخدام Functions زي:

- `arraycreate()`
- `split()`
- `json_extract_array()`

### Example 1: split()
```txt
alter octets = split("192.168.1.20", ".")
```

النتيجة:

```txt
["192", "168", "1", "20"]
```

لاحظ إن `split()` هنا رجعت Array من Strings.

### Example 2: arraycreate()
```txt
alter nums = arraycreate("1", "2", "3", "4")
```

النتيجة:

```txt
["1", "2", "3", "4"]
```

الفرق:

| Function | Purpose |
| --- | --- |
| `split()` | تقسم String باستخدام Delimiter وتحولها إلى Array |
| `arraycreate()` | تنشئ Array من القيم اللي بتديها لها |
| `json_extract_array()` | تستخرج Array من JSON |

## 7. Data Types in Filter Stage
دلوقتي ننتقل للجزء الثالث.

الـ `filter` بتستخدم للمقارنة وتحديد الـ Records اللي هتكمل في الـ Query.

مثال:

```txt
dataset = xdr_data
| filter event_type = ENUM.FILE
```

الـ Filter بتقيم كل Record.

- لو الشرط True → الـ Record يكمل.
- لو الشرط False → الـ Record يتم استبعاده.

## Evaluating Expressions
مش لازم تقارن Field بقيمة ثابتة؛ تقدر تقارن Expression بـ Expression.

مثال:

```txt
filter add(2,3) = 5
```

الـ XQL Engine بيحسب:

```txt
add(2,3) = 5
5 = 5
TRUE
```

مثال آخر:

```txt
filter "2"+"3" = concat("2","3")
```

الاتنين نتيجتهم String `"23"`.

إذن الشرط True.

### Boolean Expressions
ممكن تستخدم `if()`:

```txt
alter ret = if(
    (add(2,3) = 5),
    true,
    false
)
```

النتيجة:

```txt
ret = true
```

## 8. Enum Data Type
دي من أهم النقاط في الدرس، وخصوصاً في تحليل الـ Security Events.

## What is ENUM?
Enum اختصار Enumeration.

يعني Data Type يحتوي على مجموعة قيم محددة مسبقاً.

مثلاً `event_type` في Dataset `xdr_data` ممكن يحتوي على قيم مثل:

- `AGENT_STATUS`
- `DEVICE`
- `FILE`
- `NETWORK`
- `PROCESS`

مش أي قيمة عشوائية ينفع تكون Event Type.

## Using ENUM in Filter
مثلاً:

```txt
dataset = xdr_data
| filter event_type = ENUM.FILE
```

أو:

```txt
dataset = xdr_data
| filter event_type = FILE
```

الاتنين مدعومين حسب صيغة الدرس.

**ENUM Autocomplete**

لما تكتب:

```txt
filter event_type =
```

الـ XQL Editor ممكن يعرض لك القيم المسموح بها تلقائياً.

FILE

NETWORK

PROCESS

DEVICE

القيم توضيحية؛ القيم المتاحة فعلياً تعتمد على Schema الحقل.

## Using IN with ENUM
بدل ما تكتب OR أكثر من مرة:

```txt
filter event_type = FILE
    or event_type = NETWORK
    or event_type = PROCESS
```

تقدر تستخدم:

```txt
filter event_type in (FILE, NETWORK, PROCESS)
```

أو:

```txt
filter event_type in (
    ENUM.FILE,
    ENUM.NETWORK,
    ENUM.PROCESS
)
```

الاتنين بيعملوا نفس النتيجة.

### مثال SOC عملي
لو عايز تعرض File وNetwork وProcess Events:

```txt
dataset = xdr_data
| filter event_type in (FILE, NETWORK, PROCESS)
| fields event_type, event_sub_type
| sort desc event_type, desc event_sub_type
| limit 10
```

هنا:

- `filter`: يختار أنواع الأحداث المطلوبة.
- `fields`: يعرض نوع الحدث والـ Subtype.
- `sort`: يرتب النتائج تنازلياً.
- `limit`: يعرض أول 10 Records.

**Operators **

## 1. XQL Operators Overview
الـ Operator هو رمز أو كلمة بتنفذ عملية على قيمتين أو أكثر (Operands)، وترجع نتيجة.

مثلاً:

```txt
filter action_total_upload >= 1048576
```

هنا:

- `action_total_upload` = Operand.
- `>=` = Operator.
- `1048576` = Operand.
- النتيجة = Boolean (`true` أو `false`).

## أنواع Operators في XQL
1

**Comparison Operators**

مقارنة قيمتين: `=`, `!=`, `>`, `<`, `>=`, `<=`.

2

**Boolean Operators**

دمج الشروط: `and`, `or`.

3

**Range Operators**

البحث داخل مجموعة أو نطاق: `in`, `not in`, `incidr`, `incidr6`.

4

**String Operators**

البحث والمطابقة داخل النصوص: `contains`, `not contains`, `~=`.

## 2. Comparison Operators
دي Operators بتقارن بين قيمتين، والنتيجة دائماً Boolean.

| Operator | Meaning | Example |
| --- | --- | --- |
| `=` | Equal | `x = 10` |
| `!=` | Not equal | `x != 10` |
| `>` | Greater than | `x > 10` |
| `<` | Less than | `x < 10` |
| `>=` | Greater than or equal | `x >= 10` |
| `<=` | Less than or equal | `x <= 10` |

## مثال عملي: Network Traffic
عايز تجيب الأحداث اللي فيها Upload أكبر من أو يساوي 1 MB.

```txt
dataset = xdr_data
| filter action_total_upload >= pow(1024, 2)
| fields action_total_upload
| limit 5
```

ليه استخدمنا `pow(1024,2)`؟

لأن:

\\\[
1024 \\times 1024 = 1,048,576 \\text\{ bytes\}
\\\]

يعني 1 MiB، والدرس بيستخدم MB بهذا الحساب.

## Equality Operator
افتكر إن `=` بتختلف حسب الـ Stage:

```txt
alter status = "Blocked"
```

هنا Assignment.

أما:

```txt
filter status = "Blocked"
```

هنا Comparison.

## 3. Boolean Operators
عندنا في XQL:

- `and`
- `or`

الاتنين بيشتغلوا على Boolean Expressions.

## AND Operator
لازم كل الشروط تكون True.

مثلاً:

```txt
dataset = xdr_data
| filter action_total_upload >= 1048576
    and action_total_upload <= 10485760
```

الهدف: إظهار Upload من 1 MiB إلى 10 MiB.

**AND Truth Table**

| Condition A | Condition B | Result |
| --- | --- | --- |
| True | True | True |
| True | False | False |
| False | True | False |
| False | False | False |

## OR Operator
يكفي شرط واحد يكون True.

```txt
dataset = xdr_data
| filter event_type = FILE
    or event_type = NETWORK
```

يعني هات الأحداث اللي نوعها FILE أو NETWORK.

**OR Truth Table**

| Condition A | Condition B | Result |
| --- | --- | --- |
| True | True | True |
| True | False | True |
| False | True | True |
| False | False | False |

**الفرق المهم:**

- AND = كل الشروط لازم تتحقق.
- OR = شرط واحد على الأقل يكفي.

## 4. Range Operators
الـ Range Operators بتساعدك تبحث عن قيمة داخل مجموعة أو IP Range.

أهم Operators:

| Operator | الاستخدام |
| --- | --- |
| `in` | القيمة موجودة داخل List |
| `not in` | القيمة غير موجودة داخل List |
| `incidr` | التحقق من IPv4 داخل CIDR |
| `incidr6` | التحقق من IPv6 داخل CIDR |

## A. IN Operator
مثلاً عايز تبحث عن PowerShell وWScript:

```txt
dataset = xdr_data
| filter actor_process_image_name in (
    "powershell.exe",
    "wscript.exe"
)
```

هنا الـ Query بيرجع الأحداث اللي اسم الـ Process فيها واحد من الاثنين.

**How IN works**

powershell.exe

Match

wscript.exe

Match

notepad.exe

No Match

## B. NOT IN Operator
عكس IN تماماً.

```txt
dataset = xdr_data
| filter event_type not in (
    ENUM.FILE,
    ENUM.NETWORK,
    ENUM.PROCESS
)
```

هنا بنستبعد الأحداث اللي نوعها FILE أو NETWORK أو PROCESS.

## C. IN مع Variables
تقدر تستخدم Variables في القائمة، مش لازم تكتب Values ثابتة.

```txt
alter s1 = 10, s2 = 20, s3 = 30
| alter bool1 = if(
    10 in (s1, s2, s3),
    true,
    false
)
```

النتيجة:

```txt
bool1 = true
```

لأن 10 موجودة داخل المجموعة.

## D. INCIDR Operator
دي مهمة جداً في شغل الـ SOC.

بتستخدم للتحقق هل IPv4 Address موجود داخل CIDR Range معين.

مثلاً:

```txt
dataset = xdr_data
| filter action_remote_ip incidr "192.168.10.0/24"
```

الـ CIDR:

```txt
192.168.10.0/24
```

بيمثل شبكة IPv4 من:

```txt
192.168.10.0
        ↓
192.168.10.255
```

أي IP داخل النطاق ده هيحقق الشرط.

**SOC Example**

| Remote IP | Match? |
| --- | --- |
| 192.168.10.15 | Yes |
| 192.168.10.200 | Yes |
| 192.168.11.15 | No |
| 8.8.8.8 | No |

ونفس الفكرة مع IPv6 باستخدام `incidr6`.

### ملاحظة مهمة
في الدرس، `not` مش Operator مستقل؛ بيستخدم مع `in` و`incidr` لتكوين صيغ النفي مثل `not in`.

## 5. String Operators
دي مهمة جداً في تحليل Process Names وCommand Lines وURLs وUser Agents.

عندنا 3 Operators أساسية:

1. `contains`
2. `not contains`
3. `~=`

## A. CONTAINS
بتتحقق هل النص الموجود على الشمال يحتوي على النص الموجود على اليمين.

```txt
filter actor_process_image_name contains "powershell"
```

مثلاً:

| Process Name | Result |
| --- | --- |
| powershell.exe | True |
| powershell\_ise.exe | True |
| notepad.exe | False |

### استخدام LOWERCASE
```txt
dataset = xdr_data
| filter lowercase(actor_process_image_name) contains "psexec"
```

ليه استخدمنا `lowercase()`؟

علشان نوحد حالة الأحرف قبل المقارنة، ونتجنب اختلافات زي:

```txt
PsExec.exe
PSEXEC.exe
psexec.exe
```

## B. NOT CONTAINS
عكس CONTAINS.

```txt
filter actor_process_image_name not contains "powershell"
```

يعني هات الـ Processes اللي لا تحتوي على كلمة powershell.

## C. CONTAINS مع Arrays
ميزة مهمة: `contains` ممكن تشتغل مع String Array.

```txt
alter arr1 = arraycreate("abc", "def", "fg")
| alter bool1 = if(
    arr1 contains "ef",
    true,
    false
)
```

النتيجة:

```txt
bool1 = true
```

لأن العنصر `def` يحتوي على `ef`.

## D. REGEX MATCHING (\~=)
ده من أهم Operators في تحليل الـ Logs.

الرمز:

```txt
~=
```

بيستخدم لمطابقة String مع Regular Expression Pattern.

مثلاً:

```txt
dataset = xdr_data
| filter action_process_image_name ~= ".*Test(Dog|Cat).*\\.exe"
| fields action_process_image_name
| dedup action_process_image_name
| limit 5
```

خلينا نفك الـ Regex:

```txt
.*Test(Dog|Cat).*\.exe
```

| Part | Meaning |
| --- | --- |
| `.*` | أي حروف بأي عدد |
| `Test` | لازم يحتوي على Test |
| `(Dog\|Cat)` | Dog أو Cat |
| `.*` | ممكن يكون فيه حروف أخرى |
| `\.exe` | ينتهي بـ .exe |

أمثلة:

**Regex Matching Results**

| Filename | Match |
| --- | --- |
| TestDog.exe | Yes |
| MyTestCat.exe | Yes |
| ABC\_TestDog\_01.exe | Yes |
| TestBird.exe | No |
| TestDog.docx | No |

**الفرق بين CONTAINS و \~=**

| CONTAINS | \~= |
| --- | --- |
| يبحث عن Substring | يبحث باستخدام Regex |
| أبسط في الاستخدام | أكثر مرونة |
| `"powershell"` | `".*powershell.*\.exe"` |

## 6. String Concatenation Operator (+)
في XQL تقدر تستخدم `+` لدمج Strings.

```txt
alter str1 = "XSIAM" + " is " + "fun."
```

النتيجة:

```txt
XSIAM is fun.
```

مهم جداً

XQL لا يستخدم `+` كعملية حسابية للأرقام.

مثال غير صحيح:

```txt
alter num1 = 4 + 5
```

ده بيؤدي إلى Runtime Error لأن `+` هنا معرف لدمج Strings وليس جمع الأرقام.

**Query Result Visualization**

##  Query Results in Tables
بعد تنفيذ أي XQL Query، Cortex XSIAM بيعرض النتائج في Result Set داخل تبويب Query Results.

عندك 3 طرق أساسية لعرض النتائج:

**1. Table Mode**

Default

![image](assets/querying-xql-051.jpg)

عرض البيانات في Rows وColumns، وكل Field بيكون في عمود مستقل.

**2. Graph Mode**

عرض البيانات في شكل Charts مثل Column وPie وMap.

**3. Advanced Mode**

![image](assets/querying-xql-052.jpg)

عرض النتائج في عمودين أساسيين: `_TIME` و`EVENT`، والـ EVENT بيجمع أسماء الحقول وقيمها.

## 1. Table Mode
ده الوضع الافتراضي (Default Display Mode).

لما تعمل Query وتستخدم `fields`، النتيجة بتظهر في صورة جدول.

مثال:

```txt
dataset = xdr_data
| fields _time, actor_process_image_name, action_remote_ip
| limit 5
```

النتيجة هتكون تقريبًا:

| \_time | actor\_process\_image\_name | action\_remote\_ip |
| --- | --- | --- |
| 10:00 | powershell.exe | 192.168.1.10 |
| 10:01 | chrome.exe | 8.8.8.8 |
| 10:02 | cmd.exe | 10.0.0.5 |

**معلومة مهمة:** في Table Mode، ممكن تلاقي XSIAM بيضيف تلقائيًا 4 Fields حتى لو مش محددهم في `fields`:

| Field | معناه |
| --- | --- |
| `_time` | وقت حدوث الحدث نفسه، مصدره الـ Alert/Log Source |
| `_insert_time` | وقت استقبال XSIAM للحدث |
| `_product` | المنتج الذي أنشأ الـ Log |
| `_vendor` | الشركة المصنعة للمنتج |

مثال SOC:

لو الحدث حصل الساعة 10:00 ووصل إلى XSIAM الساعة 10:05:

- `_time` = 10:00
- `_insert_time` = 10:05

الفرق بينهم ممكن يساعدك في تحليل تأخر وصول الـ Logs (Log Ingestion Delay).

**استثناء:** لو الـ Query فيها `comp` stage، الأعمدة الأربعة دي مش بتُضاف تلقائيًا حسب الدرس.

## 2. Advanced Mode
الفرق الأساسي بين Table وAdvanced هو طريقة عرض الـ Fields.

خلينا نفترض إن عندنا Event بالشكل ده:

```txt
{
  "process": "powershell.exe",
  "remote_ip": "192.168.1.10",
  "action": "blocked"
}
```

في Table Mode:

| process | remote\_ip | action |
| --- | --- | --- |
| powershell.exe | 192.168.1.10 | blocked |

في Advanced Mode:

| \_TIME | EVENT |
| --- | --- |
| 10:00 | process:powershell.exe, remote\_ip:192.168.1.10, action:blocked |

لاحظ إن كل أسماء الـ Fields والقيم بتتحط مع بعض في عمود واحد اسمه `EVENT`.

**ليه Advanced Mode مفيد؟**

لأنه بيسهل نقل النتائج بين منصات تحليل الـ Logs المختلفة، وبيخلي كل Record قريب من شكل Log Entry.

## مقارنة Table وAdvanced
| Feature | Table | Advanced |
| --- | --- | --- |
| عرض البيانات | Rows وColumns | `_TIME` و`EVENT` |
| كل Field في عمود | نعم | لا |
| سهولة قراءة Fields منفصلة | أفضل | أقل |
| نقل Log كـ Name-Value Pairs | أقل ملاءمة | أفضل |

## 3. Copy Entire Row
تقدر تعمل Right-click على أي Row في Table أو Advanced وتختار:

`Copy entire row`

الفرق لما تعمل Paste:

- **Table Mode:** هتنسخ القيم في صورة أعمدة وبيانات منفصلة.
- **Advanced Mode:** هتنسخ البيانات كـ Name-Value Pairs، مثل:
  

  `process:powershell.exe, remote_ip:192.168.1.10`
  

وده مفيد لو عايز تنقل Log لمنصة تانية أو تحطه في تقرير Incident.

## 4. Log Formats: RAW وJSON وTREE
في Table وAdvanced Mode تقدر تغير طريقة عرض الـ Log من قائمة الثلاث نقاط (⋮)، ثم Layout.

عندك 3 Formats:

**RAW**

عرض السجل في صورته الخام أو النصية.

```txt
process=powershell.exe, remote_ip=192.168.1.10
```

**JSON**

عرض السجل في صيغة JSON المنظمة.

```txt
{
  "process": "powershell.exe",
  "remote_ip": "192.168.1.10"
}
```

**TREE**

عرض كل Field في سطر منفصل مع إمكانية التوسيع والطي.

```txt
process
  powershell.exe
remote_ip
  192.168.1.10
```

### لماذا نستخدم TREE Format؟
تخيل إن عندك Log يحتوي على 50 Field.

في Table Mode هتحتاج تتحرك يمين وشمال علشان تشوف كل الأعمدة.

لكن في Tree Mode تقدر تشوف كل Field في سطر مستقل، وتفتح أو تقفل التفاصيل حسب احتياجك.

**SOC Tip**

لو بتحلل Event كبير فيه معلومات Network وProcess وUser وFile، استخدم TREE لتسهيل استكشاف الحقول.

## 5. JSON View vs TREE View
فيه نقطة مهمة: دول غير الـ Log Format اللي فوق.

لما تفتح Row في Dialog، تقدر تختار بين:

- **JSON VIEW:** يعرض الـ Record في صيغة JSON.
- **TREE VIEW:** يعرض نفس الـ Record كهيكل شجري، تقدر توسع وتغلق عناصره.

مثال لنفس البيانات:

**JSON VIEW**

```txt
{
  "process": "powershell.exe",
  "network": {
    "remote_ip": "192.168.1.10",
    "port": 443
  }
}
```

**TREE VIEW**

```txt
process
  powershell.exe
network
  remote_ip
    192.168.1.10
  port
    443
```

الفرق الأساسي: البيانات واحدة، لكن طريقة العرض مختلفة.

## 6. Fields Pane وHistogram
دي من أهم النقاط في الدرس.

الـ **Fields Pane** عبارة عن قائمة بتعرض الـ Fields الموجودة في نتائج الـ Query.

تقدر تضغط على Field معين وتشوف Histogram للقيم الموجودة فيه.

![image](assets/querying-xql-053.jpg)

### يعني إيه Histogram؟
هو جدول بيجمع القيم المتشابهة داخل Field، ويحسب عدد مرات ظهور كل قيمة.

مثال: عندك 100 Network Events، وعايز تعرف أكثر Process ظهر في النتائج.

Histogram للـ `actor_process_image_name` ممكن يكون:

| Value | Count | Percentage |
| --- | --- | --- |
| chrome.exe | 50 | 50% |
| powershell.exe | 30 | 30% |
| explorer.exe | 15 | 15% |
| cmd.exe | 5 | 5% |
| **Total** | **100** | **100%** |

الأعمدة الثلاثة:

1. **Value:** القيمة الموجودة في الـ Field.
2. **Count:** عدد مرات ظهور القيمة.
3. **Percentage:** النسبة المئوية من إجمالي النتائج الخاصة بالـ Field.

المعادلة:

\\\[
Percentage = \\frac\{Count\}\{Total\} \\times 100
\\\]

### مثال عملي من SOC
لو بتعمل Investigation وعايز تعرف أكثر Process بيعمل Network Connections، ممكن تستخدم Query مثل:

```txt
config timeframe between "-12mo" and "-11mo"
| dataset = xdr_data
| filter event_type = ENUM.NETWORK and action_upload > 0
| fields action_upload, actor_process_image_name as process
```

هنا:

- `actor_process_image_name` هو اسم الـ Field الأصلي.
- `as process` بيعمل Alias باسم `process`.
- تقدر تلاقي `process` في Fields Pane وتضغط عليه علشان تشوف Histogram.

**مهم:** الـ Histogram بيعرض أول 10 Values فقط، مرتبة حسب Count من الأعلى للأقل.

ولو ضغطت على قيمة من عمود Value، الـ Histogram بيقفل وXSIAM بيعمل Filter على النتائج باستخدام القيمة اللي اخترتها.

مثلاً لو ضغطت على `powershell.exe`، هتتحول النتائج لعرض الـ Records اللي فيها القيمة دي.

### ملاحظات مهمة
- Fields Pane متاح في Table وAdvanced Modes.
- لو اخترت Field نوعه JSON أو يحتوي على Composite Data مثل Array، ممكن يظهر الخطأ:
  

  `The requested field is not supported`
  

- تقدر تستخدم Search داخل Fields Pane للبحث عن اسم Field معين.

## ثانيًا: Query Results in Graphs
دلوقتي ننتقل للجزء الثاني: تحويل نتائج XQL إلى Charts.

بدل ما تشوف آلاف الـ Records في جدول، ممكن تحولها إلى رسم بياني يساعدك تلاحظ Trends وPatterns.

## 1. Graph Mode
XSIAM بيوفر عدة أنواع من الرسوم البيانية، أهمها:

![image](assets/querying-xql-054.jpg)

**Column**

مقارنة عدد الأحداث بين فئات مختلفة.

![image](assets/querying-xql-055.jpg)

**Pie**

عرض النسب المئوية لكل فئة.

![image](assets/querying-xql-056.jpg)

**Line**

متابعة التغيرات بمرور الوقت.

![image](assets/querying-xql-057.jpg)

**Map**

عرض البيانات الجغرافية حسب الدولة أو الموقع.

في Graph Mode هتستخدم أداة اسمها **Chart Editor** لتحديد إعدادات الرسم البياني.

| Setting | وظيفته |
| --- | --- |
| Graph Type | نوع الرسم البياني |
| Header | عنوان الرسم |
| Data | تحديد حقول البيانات |
| Color | ألوان الرسم |
| Font | إعدادات الخط |
| Legend | إظهار وتنسيق مفتاح الرسم |

## 2. Chart Editor: X-axis وY-axis
دي نقطة مهمة جدًا.

- **X-axis:** الفئات أو القيم اللي هتقارن بينها.
- **Y-axis:** الأرقام أو القيم اللي هتعرضها.

مثلاً لو عندك عدد الأحداث لكل دولة:

| country | cnt |
| --- | --- |
| EG | 500 |
| US | 300 |
| DE | 150 |

في Chart Editor:

- X-axis = `country`
- Y-axis = `cnt`

النتيجة: رسم بياني يوضح عدد الأحداث لكل دولة.

## 3. تطبيق عملي: عدد الأحداث حسب الدولة
الـ Query الموجودة في الدرس:

```txt
config timeframe = 12mo
| dataset = xdr_data
| filter action_remote_ip != null
| iploc action_remote_ip loc_country as country
| fields country
| comp count() as cnt by country
| sort desc cnt
| limit 15
```

تعالى نفهمها بالترتيب:

| Stage | الوظيفة |
| --- | --- |
| `config` | تحديد الفترة الزمنية: 12 شهر |
| `dataset` | اختيار Dataset |
| `filter` | استبعاد الأحداث التي لا تحتوي على Remote IP |
| `iploc` | استخراج الدولة من عنوان IP |
| `fields` | الاحتفاظ بحقل الدولة |
| `comp` | حساب عدد الأحداث لكل دولة |
| `sort` | ترتيب الدول تنازليًا حسب العدد |
| `limit` | عرض أعلى 15 دولة |

النقطة المهمة:

```txt
| comp count() as cnt by country
```

معناها Group By Country وحساب عدد الأحداث لكل دولة.

### لماذا نستخدم Map؟
لأن عندنا Country Codes، فممكن نعرض النتائج جغرافيًا ونلاحظ توزيع الأحداث حسب الدولة.

وممكن نستخدم Column Chart لنفس البيانات لو هدفنا مقارنة أعداد الأحداث بين الدول.

## 4. Embedding Chart Settings into XQL باستخدام View Stage
دي من أهم نقاط الدرس.

بدل ما تفتح Graph Mode وتضبط Chart Editor يدويًا في كل مرة، تقدر تكتب إعدادات الرسم داخل الـ Query باستخدام `view` stage.

الدرس بيشرح نوعين:

1. `view graph`
2. `view highlight`

### A. View Graph
مثال:

```txt
config timeframe between "2022-04-04 09:00:00" and "2022-04-04 10:00:00"
| dataset = xdr_data
| fields actor_process_image_name as process
| filter process != null
| comp count() as cnt by process
| sort desc cnt
| limit 5
| view graph type = pie subtype = full
    header = "Actor Process Counts"
    show_callouts = true
    xaxis = process
    yaxis = cnt
```

شرح الجزء الأخير:

| Parameter | معناه |
| --- | --- |
| `graph` | تحديد أن العرض Graph |
| `type = pie` | نوع الرسم Pie |
| `subtype = full` | نوع العرض الفرعي |
| `header` | عنوان الرسم |
| `show_callouts` | إظهار البيانات التوضيحية على الرسم |
| `xaxis` | الحقل المستخدم للفئات |
| `yaxis` | الحقل المستخدم للقيم |

**النتيجة:** بمجرد تنفيذ الـ Query، Graph Mode بيتفتح تلقائيًا ويعرض Pie Chart بعنوان Actor Process Counts.

### B. View Highlight
النوع الثاني مش هدفه إنشاء Chart، لكن تمييز قيم معينة داخل النتائج.

مثال:

```txt
| view highlight fields = process values = "chrome", "explorer"
```

معناه:

- استهدف Field اسمه `process`.
- اعمل Highlight للقيمتين `chrome` و`explorer`.
- لما القيم دي تظهر في النتائج، هتكون مميزة بصريًا.

![image](assets/querying-xql-058.jpg)

**استخدام SOC:** ممكن تميز أسماء Processes معينة أثناء التحقيق، مثل `powershell.exe` أو `cmd.exe`، علشان تلاحظها بسرعة وسط عدد كبير من النتائج.

### ملاحظة مهمة عن View
لو الـ Query فيها `view graph`، Graph Mode بيتفعل تلقائيًا.

والدرس بيذكر إن وجود `view graph` و`view highlight` معًا يؤدي أيضًا إلى تفعيل Graph Mode تلقائيًا.

## 5. Add to Query Button
داخل Chart Editor هتلاقي زر اسمه:

**Add to query**

وظيفته إنه يحول إعدادات الرسم اللي عملتها يدويًا إلى `view graph` stage ويضيفها إلى XQL Query.

يعني بدل ما تكتب كل إعدادات الرسم بنفسك، تقدر تضبطها في Chart Editor وتضغط Add to query.

Join Stage

## 1. يعني إيه JOIN؟
ببساطة، `join` بتجمع بيانات من مصدرين مختلفين بناءً على شرط معين (Matching Condition).

مثال من الدرس:

عندنا Dataset اسمها `xdr_data` فيها الأحداث الأمنية، وDataset تانية اسمها `my_event_desc` فيها وصف كل نوع Event.

**Dataset 1: xdr\_data**

event\_type

---

NETWORK

---

PROCESS

---

FILE

---

**Dataset 2: my\_event\_desc**

| type | desc |
| --- | --- |
| NETWORK | Network activity |
| PROCESS | Process execution |
| FILE | File activity |

عايزين نربط `event_type` في Dataset الأولى مع `type` في Dataset الثانية، ونضيف الوصف `desc` لكل Event.

الـ Query:

```txt
dataset = xdr_data
| join (dataset = my_event_desc) as e e.type = event_type
```

شرحها:

- `dataset = xdr_data`: الـ Main Dataset.
- `join`: ابدأ عملية الربط.
- `(dataset = my_event_desc)`: الـ Dataset الثانية.
- `as e`: اسم مستعار للـ Join Result.
- `e.type = event_type`: شرط الربط.

النتيجة إن كل Event في `xdr_data` ممكن يرتبط بالوصف المقابل ليه في `my_event_desc`.

**الفكرة الأساسية:** بدل ما يكون عندك Event من غير وصف، بتضيف له معلومات من مصدر آخر.

## 2. Left Set وRight Set
دي من أهم المصطلحات اللي لازم تفهمها كويس.

في XQL:

- ** ال Left Set:** النتائج الناتجة من الـ Main Query قبل الوصول إلى Join Stage.
- **ال Right Set:** النتائج الناتجة من الـ Embedded Query داخل Join.

مثال:

```txt
dataset = xdr_data
| filter event_type = ENUM.NETWORK
| join (dataset = my_event_desc) as e e.type = event_type
```

هنا:

| المصطلح | معناه |
| --- | --- |
| Left Set | نتائج `xdr_data` بعد الـ Filter |
| Right Set | نتائج `my_event_desc` |
| Main Query | الاستعلام الأساسي |
| Join Query | الاستعلام الموجود داخل الأقواس |

**مهم:** Left وRight مش معناهم إن Dataset الأولى موجودة ناحية اليسار في الشاشة والثانية ناحية اليمين فقط؛ هما بيوصفوا مجموعتي النتائج الوسيطتين أثناء تنفيذ الـ Query.

## 3. Join Stage Clauses
الـ Join Stage عنده 5 Clauses:

```txt
| join type=inner conflict_strategy=both
    (dataset = my_event_desc)
    as e
    e.type = event_type
```

| Clause | وظيفته | Required? |
| --- | --- | --- |
| `type` | تحديد نوع الـ Join | Optional |
| `conflict_strategy` | حل تعارض أسماء الحقول | Optional |
| Join Query | الاستعلام الثاني | Required |
| `as` | تسمية نتيجة الاستعلام الثاني | Required |
| Join Condition | شرط الربط | Required |

### A. Join Type
عندك 3 أنواع:

- `inner`
- `left`
- `right`

هشرحهم بالتفصيل تحت.

### B. Conflict Strategy
ممكن يحصل تعارض لو الـ Dataset الأولى والثانية عندهم Field بنفس الاسم.

مثلاً:

**Left Dataset**

| user | status |
| --- | --- |
| Ahmed | Active |

**Right Dataset**

| user | status |
| --- | --- |
| Ahmed | Verified |

عندك هنا Field اسمه `status` موجود في الاثنين، فـ XQL محتاج يعرف يتعامل مع التعارض إزاي.

الاختيارات:

| Option | الفكرة |
| --- | --- |
| `both` | الاحتفاظ بنسختي الحقل |
| `left` | إعطاء الأولوية لقيمة Left |
| `right` | إعطاء الأولوية لقيمة Right |

### C. Join Query
ده الاستعلام الداخلي اللي بيحدد البيانات اللي هتدخل في عملية الربط.

مثال:

```txt
| join (
    dataset = my_event_desc
    | filter type > 4
    | fields *
) as e e.type = event_type
```

تقدر تحط داخله Stages مثل `dataset`, `filter`, و`fields`.

### D. Join Result Alias
باستخدام `as` بتحدد اسم للنتائج القادمة من Join Query.

```txt
as e
```

وبعدها تقدر تستخدم الاسم ده للوصول إلى Fields:

```txt
e.type
e.desc
```

### E. Join Match Condition
ده الشرط اللي بيحدد هل فيه تطابق بين البيانات ولا لأ.

```txt
e.type = event_type
```

الـ Condition لازم تكون Boolean Expression، يعني نتيجتها `true` أو `false`.

**معلومة امتحان:** أقل Join Stage صحيحة لازم تحتوي على Join Query و`as` وJoin Condition.

## 4. Flow of XQL Query Execution
خلينا نفهم الـ Execution Flow.

مثلاً:

```txt
dataset = xdr_data
| filter event_type = ENUM.NETWORK
| fields event_type
| join (dataset = my_event_desc) as e e.type = event_type
| fields event_type, e.desc
| limit 100
```

التنفيذ بشكل مبسط:

1. **Stage 1 – Dataset**
   

   قراءة البيانات من `xdr_data`.
   

2. **Stage 2 – Filter**
   

   الاحتفاظ بأحداث NETWORK فقط.
   

3. **Stage 3 – Fields**
   

   تحديد الحقول المطلوبة.
   

4. **Stage 4 – Join**
   

   تنفيذ الـ Embedded Query على `my_event_desc` وإنشاء Right Set، ثم دمجه مع Left Set.
   

5. **Stage 5 – Fields**
   

   عرض بيانات الحدث والوصف المرتبط به.
   

6. **Stage 6 – Limit**
   

   تحديد عدد النتائج إلى 100.
   

الـ Join بيستخدم النتائج الوسيطة الموجودة قبل مرحلته، ونتيجة الدمج بتصبح الـ Intermediate Result Set الجديدة للمراحل التالية.

## 5. Cartesian Product
قبل ما نفهم أنواع الـ Join، لازم نفهم Cartesian Product.

تخيل عندك جدولين:

**Left Table (LT)**

| L1 | L2 |
| --- | --- |
| 2 | A |
| 3 | B |
| 4 | C |
| 5 | D |

**Right Table (RT)**

| R1 | R2 |
| --- | --- |
| 1 | X |
| 2 | Y |
| 3 | Z |

الـ Cartesian Product بيعمل Pair بين كل Row في الجدول الأول وكل Row في الجدول الثاني.

**عدد الصفوف الناتجة**

## 4 × 3 = 12
4 Rows في Left × 3 Rows في Right

مثال لبعض النتائج:

| L1 | R1 |
| --- | --- |
| 2 | 1 |
| 2 | 2 |
| 2 | 3 |
| 3 | 1 |
| 3 | 2 |
| 3 | 3 |
| 4 | 1 |
| 4 | 2 |
| 4 | 3 |
| 5 | 1 |
| 5 | 2 |
| 5 | 3 |

يعني كل Row في Left اتكرر مع كل Row في Right.

في الدرس، Cartesian Join بيتحقق لما يكون شرط الربط دائمًا True:

```txt
dataset = LT
| join (dataset = RT) as RT2 (true = true)
```

وبالتالي مفيش أي Rows بتترفض بسبب شرط الربط.

## 6. أنواع JOIN في XQL
**Inner Join**

![image](assets/querying-xql-059.jpg)

Matching records only

بيرجع الصفوف اللي لها تطابق في Left وRight.

**Left Join**

![image](assets/querying-xql-060.jpg)

All Left records

بيرجع كل صفوف Left، بالإضافة إلى الصفوف المطابقة من Right.

**Right Join**

![image](assets/querying-xql-061.jpg)

All Right records

بيرجع كل صفوف Right، بالإضافة إلى الصفوف المطابقة من Left.

خلينا نستخدم نفس الجدولين لفهم الفرق.

**Left Table:**

L1

---

2

---

3

---

4

---

5

---

**Right Table:**

R1

---

1

---

2

---

3

---

شرط الربط:

```txt
RT2.R1 = L1
```

### A. INNER JOIN
```txt
dataset = LT
| join type=inner (dataset = RT) as RT2 (RT2.R1 = L1)
```

بيرجع فقط القيم المشتركة.

| L1 | R1 |
| --- | --- |
| 2 | 2 |
| 3 | 3 |

2 rows

- 4 و5 مش موجودين في Right.
- 1 مش موجود في Left.
- بالتالي لا يتم إرجاعهم.

### B. LEFT JOIN
```txt
dataset = LT
| join type=left (dataset = RT) as RT2 (RT2.R1 = L1)
```

بيرجع كل الصفوف الموجودة في Left حتى لو مفيش Match في Right.

| L1 | R1 |
| --- | --- |
| 2 | 2 |
| 3 | 3 |
| 4 | NULL |
| 5 | NULL |

4 rows

القيم 4 و5 موجودة في Left، لكن مفيش مقابل ليها في Right، لذلك بيانات Right المقابلة بتكون NULL.

### C. RIGHT JOIN
```txt
dataset = LT
| join type=right (dataset = RT) as RT2 (RT2.R1 = L1)
```

بيرجع كل الصفوف الموجودة في Right.

| L1 | R1 |
| --- | --- |
| 2 | 2 |
| 3 | 3 |
| NULL | 1 |

3 rows

القيمة 1 موجودة في Right، لكن مش موجودة في Left، لذلك قيمة Left المقابلة بتكون NULL.

## 7. مقارنة الأنواع الثلاثة
| Join Type | كل Left؟ | كل Right؟ | Matching؟ |
| --- | --- | --- | --- |
| INNER | لا | لا | نعم |
| LEFT | نعم | لا | نعم |
| RIGHT | لا | نعم | نعم |

**احفظها بالشكل ده:**

- INNER = المشتركة فقط.
- LEFT = كل Left.
- RIGHT = كل Right.

### نقطة مهمة في الدرس: Hardcoded False
لو شرط الربط:

```txt
(true = false)
```

فالشرط دائمًا False، وبالتالي مفيش أي Matching Records.

لكن النتيجة بتختلف حسب نوع الـ Join:

| Join Type | النتيجة |
| --- | --- |
| INNER | 0 Rows |
| LEFT | كل Left Rows |
| RIGHT | كل Right Rows |

وده من الأسئلة المهمة في الامتحان.

## 8. مثال عملي من SOC
تخيل عندك مصدرين:

- Dataset أولى فيها Network Events.
- Dataset ثانية فيها معلومات عن الـ Assets.

عايز تعرف اسم الجهاز المرتبط بكل Network Event.

مثال توضيحي:

```txt
dataset = network_events
| join (
    dataset = asset_inventory
) as asset
asset.ip_address = action_remote_ip
```

الهدف:

- قراءة Network Events.
- البحث عن IP مطابق في Asset Inventory.
- ربط الـ Event باسم الجهاز ومعلوماته.

ده بيساعدك في Incident Investigation؛ لأنك مش بتشوف الـ IP فقط، لكن بتربطه بالـ Asset المرتبط بيه.

*ملاحظة:* أسماء الـ Datasets والحقول هنا توضيحية وليست أسماء مضمونة في كل بيئة XSIAM.

**Parsing Rule Basics**

## يعني إيه Parsing Rule؟
الـ Parsing Rule هي مجموعة تعليمات بتتعامل مع الـ Raw Log أول ما يوصل إلى بيئة XSIAM.

وظيفتها الأساسية:

1. تستقبل الـ Raw Log.
2. تستخرج منه المعلومات المهمة.
3. تنظف البيانات من الأجزاء غير الضرورية أو غير الصحيحة.
4. تنشئ Fields منظمة.
5. ممكن تقسّم Log واحد إلى أكثر من Row.
6. توجّه النتيجة إلى Dataset معين.

**مثال عملي:**

تخيل إن عندك Raw Log بالشكل ده:

```txt
<134>date=2026-12-13 time=18:30:00
src=192.168.1.10/24
dst=10.0.0.5/24
proto=TCP
action=allow
```

بدل ما تخزن اللوج كله كنص طويل، الـ Parsing Rule ممكن تستخرج منه:

| Field | Value |
| --- | --- |
| src | 192.168.1.10 |
| dst | 10.0.0.5 |
| protocol | TCP |
| action | allow |

وبالتالي تقدر تعمل XQL queries بسهولة على كل Field.

**ا**

![image](assets/querying-xql-062.jpg)

## 2. الفرق بين XQL و Parsing Rules
دي من أهم النقاط في الدرس.

| XQL | Parsing Rules |
| --- | --- |
| بتبحث في البيانات الموجودة | بتجهز البيانات الواردة |
| بتعمل Query على Dataset | بتعالج Raw Logs |
| بتستخدم في Investigation وHunting | بتستخدم في Data Ingestion |
| بتقرأ البيانات وتحللها | بتستخرج وتنظم البيانات قبل تخزينها |

مثال XQL:

```txt
dataset = xdr_data
| filter event_type = ENUM.NETWORK
| fields action_remote_ip
```

ده بيبحث في بيانات موجودة بالفعل.

أما Parsing Rule فبتشتغل على اللوج قبل ما يدخل الـ Dataset المستهدف.

**احفظ الفرق ده للامتحان:**

- XQL = Query existing data.
- Parsing Rule = Process incoming raw logs.

## 3. Parsing Rule Requirements
عشان تقدر تعمل Manage للـ Parsing Rules، محتاج صلاحيات إدارية عالية.

الـ Roles المطلوبة حسب الدرس:

- Cortex XSIAM Account Administrator.
- Instance Administrator.

لو المستخدم معندوش الصلاحيات دي، صفحة Parsing Rules نفسها ممكن متظهرش في الـ Management Console.

المسار:

`Configurations > Data Management > Parsing Rules`

## 4. Purpose of Parsing Rules
إيه الفائدة من استخدام Parsing Rules؟

### A. Remove irrelevant data
إزالة أجزاء غير مهمة من اللوج.

مثلاً لو عندك Log فيه بيانات إضافية مش هتستخدمها في التحقيق، ممكن تتخلص منها لتقليل حجم البيانات.

### B. Reduce storage consumption
كل ما حجم اللوج يقل، مساحة التخزين المطلوبة ممكن تقل.

### C. Improve XQL performance
لما البيانات تكون منظمة وفيها Fields واضحة، التعامل معها والبحث فيها بيكون أسهل وأكثر كفاءة.

### D. Create required fields
استخراج Fields مهمة من Raw Log، زي:

- Source IP
- Destination IP
- Username
- Process Name
- Event Type
- Action

### E. Split one log into multiple rows
ممكن Parsing Rule تحوّل Log واحد إلى أكثر من Row، حسب منطق المعالجة.

### F. Tagging
إضافة Labels أو Tags لتصنيف البيانات.

### نقطة مهمة جدًا من Palo Alto Networks
الشركة بتوصي باستخدام Parsing Rules بشكل أساسي في حالتين:

1. إضافة أو توحيد Timestamps لو مصدر اللوج مش بيبعتها.
2. إزالة Invalid Characters من اللوجات.

أما إزالة Fields لتقليل حجم اللوج، فالأفضل عدم اللجوء إليها إلا لو مفيش بديل مناسب.

**ليه؟**

لأن Field لو اتمسح أثناء Parsing، مش هيكون متاح بعد كده في الـ Dataset، ومش هتقدر تسترجعه عن طريق XQL.

مثال: لو حذفت `src_ip` أثناء Parsing، مش هتقدر تعمل Hunting عليه لاحقًا.

## 5. Syntax of Parsing Rules – XQLp
الـ Parsing Rules بتستخدم Subset من لغة XQL اسمه:

XQLp

**XQLp = XQL for Parsing**

يعني جزء من XQL مخصص لمعالجة اللوجات.

الـ Stages المسموح باستخدامها في Parsing Rules حسب الدرس:

| Stage | الاستخدام |
| --- | --- |
| `alter` | إنشاء أو تعديل Fields |
| `fields` | تحديد Fields |
| `filter` | فلترة اللوجات |
| `join` | ربط بيانات |
| `call` | استدعاء Parsing Logic أو Function |

خد بالك: مش كل XQL stages متاحة في XQLp.

## 6. Parsing Rule Sections
الـ Parsing Rule بتتكون من 5 Sections رئيسية:

**INGEST**

Required

القسم الوحيد الإلزامي، وبيحدد مصدر اللوج والـ Target Dataset.

**COLLECT**

قسم اختياري لتنظيم منطق جمع أو معالجة البيانات.

**CONST**

قسم اختياري لتعريف Constants.

**EXTEND**

قسم اختياري لتوسيع منطق المعالجة.

**RULE**

قسم اختياري لتعريف منطق القاعدة ومعالجة البيانات.

**للامتحان:**

- عدد الـ Sections = 5.
- Required Section = INGEST.
- Optional Sections = COLLECT, CONST, EXTEND, RULE.

ملحوظة: أسماء الـ Sections ممكن تكتب Uppercase أو lowercase، والاتنين مقبولين.

## 7. شرح INGEST Section
خلينا نفك المثال الموجود في الدرس:

```txt
[INGEST:
    vendor = "pa",
    product = "ed",
    target_dataset = "pa_ed_raw",
    no_hit = drop
]

alter protocol = arrayindex(
    regextract(_raw_log, "(UDP|TCP|ICMP|IGMP)"),
    0
),
src = arrayindex(
    regextract(_raw_log, "src\s+(\d+\.\d+\.\d+\.\d+)\/(\d+)"),
    0
),
dst = arrayindex(
    regextract(_raw_log, "dst\s+(\d+\.\d+\.\d+\.\d+)\/(\d+)"),
    0
)
```

خلينا نشرح كل Parameter.

| Parameter | معناه |
| --- | --- |
| `vendor` | الشركة أو Vendor مصدر اللوج |
| `product` | المنتج الذي أرسل اللوج |
| `target_dataset` | الـ Dataset الذي سيتم تخزين البيانات فيه |
| `no_hit` | ماذا يحدث إذا لم يتحقق شرط المطابقة في القاعدة |

### vendor = "pa"
بيحدد إن مصدر اللوج هو Vendor اسمه `pa`، وهنا المقصود Palo Alto.

### product = "ed"
بيحدد المنتج باسم `ed`.

### target\_dataset = "pa\_ed\_raw"
ده المكان اللي Parsing Rule هتوجه البيانات إليه.

### no\_hit = drop
دي مهمة جدًا.

معناها إن اللوج لو لم يحقق شرط الـ Rule، يتم إسقاطه بدلًا من تمريره.

بمعنى:

- Hit: اللوج يحقق شروط القاعدة.
- No Hit: اللوج لا يحقق الشروط.
- `no_hit=drop`: إسقاط اللوج عند عدم تحقق الشروط.

## 8. فهم دوال استخراج البيانات في المثال
هنا هنربط الدرس بالـ XQL Functions اللي درستها.

### **A. **`_raw_log`

ده الـ Field اللي يحتوي على الـ Raw Log نفسه.

### **B. **`regextract()`

بتستخدم Regular Expression لاستخراج معلومات من النص.

مثال:

```txt
regextract(_raw_log, "(UDP|TCP|ICMP|IGMP)")
```

بتبحث عن واحد من البروتوكولات التالية:

- UDP
- TCP
- ICMP
- IGMP

### **C. **`arrayindex()`

بتختار عنصر من Array حسب الـ Index.

```txt
arrayindex(result, 0)
```

بتجيب أول عنصر لأن الـ Index بيبدأ من صفر.

### D. استخراج Source IP
```txt
regextract(
    _raw_log,
    "src\s+(\d+\.\d+\.\d+\.\d+)\/(\d+)"
)
```

الـ Regex هنا بيدور على:

- `src`
- مسافة أو أكثر.
- IPv4 Address.
- `/`
- رقم الـ Prefix.

مثال:

```txt
src 192.168.1.10/24
```

النتيجة المستخرجة باستخدام `arrayindex(...,0)` هي أول عنصر مطابق حسب سلوك دالة الاستخراج.

ونفس الفكرة بتتطبق على Destination IP.

## 9. Working with Parsing Rules
من داخل Cortex XSIAM:

`Configurations > Data Management > Parsing Rules`

هتلاقي أدوات لإدارة القواعد، والدرس بيقسمها إلى:

- User Defined: القواعد التي ينشئها المستخدم.
- Default Rules: القواعد الافتراضية.
- Both Tab: عرض النوعين معًا.

**هل ممكن أشغّل Parsing Rule زي XQL Query؟**

لا.

الـ Parsing Rule مش Query بتشغلها يدويًا على Dataset.

بدلًا من كده، XSIAM بتوفر **Simulate Tab** لاختبار Parsing Rules على Logs فعلية قبل الاعتماد عليها.

## 10. Ingestion Flow Components
الجزء ده مهم جدًا لفهم Architecture بتاعة XSIAM.

فيه 3 Components رئيسية بتشارك في تشغيل Parsing Rules:

1. Broker VM
2. XDR Collector
3. Cortex XSIAM

![image](assets/querying-xql-063.jpg)

### إزاي الـ Flow بيشتغل؟
1. **Log Source**
   

   جهاز أو Application بيبعت Logs، زي Firewall أو Windows Server.
   

2. **Broker VM / XDR Collector**
   

   بيستقبل اللوجات وبيطبق Parsing Rules المناسبة.
   

3. **Cortex XSIAM**
   

   بيتم إنشاء وتجميع Parsing Rules عليه، ثم توزيعها على الـ Connected Broker VMs وXDR Collectors.
   

4. **Preprocessing**
   

   يتم تحليل اللوجات واستخراج البيانات وتنظيمها.
   

5. **Target Dataset**
   

   يتم توجيه النتائج إلى الـ Dataset المحدد في `target_dataset`.
   

### نقطة مهمة
الـ Parsing Rules يتم:

- Compile على Cortex XSIAM.
- توزيعها على Broker VM وXDR Collector المتصلين.
- تشغيلها عندما تصل Logs إلى هذه المكونات.

وجود أكثر من Broker VM أو XDR Collector ممكن يساعد في Load Balancing وتجنب Single Point of Failure.

**Call Command**

## 1. What is the Call Command?
الـ `call` Stage بتسمح لك تستدعي Query محفوظة مسبقًا داخل **Query Library** وتستخدمها كجزء من Query تانية.

يعني بتعمل Reuse للـ XQL Code.

مثال:

عندك Query محفوظة اسمها:

`30-Day Agent`

تقدر تستدعيها كالتالي:

```txt
call "30-Day Agent"
```

كده أنت بتستخدم محتوى الـ Query المحفوظة داخل الـ Query الحالية.

**الفكرة ببساطة**

**Saved Query – Query Library**

`30-Day Agent`

تحسب متوسط الأحداث خلال 30 يومًا.

call "30-Day Agent"

**Active Query**

تستدعي الـ Saved Query وتستخدم نتائجها في عمليات Join أو تحليل إضافي.

## 2. Call Stage Syntax
الـ Syntax الأساسي:

```txt
call "<name of predefined query>"
```

ولو الـ Query المحفوظة فيها Parameters:

```txt
call "<query name>" param1=value1 param2=value2
```

مثال توضيحي:

عندك Query محفوظة بتستخدم Parameter اسمه `timeframe`، ممكن تستدعيها مع قيمة مختلفة:

```txt
call "Agent Events" timeframe = 30D
```

الفكرة إنك تقدر تستخدم نفس الـ Query مع قيم Parameters مختلفة بدل ما تعمل نسخة جديدة منها.

**مهم:** لازم الـ Parameters تكون معرفة بالفعل في الـ Saved Query. مينفعش تبعت Parameter مش موجود فيها.

## 3. Where Can You Find the Query Library?
تقدر تعمل Query جديدة من:

`Incident Response > Investigation > Query Center`

ثم:

1. اضغط `+ New XQL Query`.
2. اكتب الـ XQL Query.
3. اضغط `Save as`.
4. اختار `Query to Library`.
5. اكتب اسم الـ Query.
6. فعّل `Share with others` لو عايز باقي المستخدمين يقدروا يستدعوها.
7. اضغط Save.

![image](assets/querying-xql-064.jpg)

**ملحوظة:** لو مش عامل Share with others، المستخدمين الآخرين مش هيكون عندهم نفس إمكانية الوصول للـ Query الخاصة بيك.

## 4. Practical Example – 30-Day Rolling Average
ده أهم مثال في الدرس.

السيناريو:

أنت SOC Analyst وعايز تعرف عدد الأحداث اللي كل XDR Agent بيبعتها يوميًا، وتقارن عدد أحداث النهارده بمتوسط آخر 30 يومًا.

مثلاً:

| Agent | Today's Events | 30-Day Average |
| --- | --- | --- |
| Agent-01 | 12,000 | 10,000 |
| Agent-02 | 8,000 | 9,000 |
| Agent-03 | 15,000 | 11,000 |

من خلال المقارنة تقدر تلاحظ إن Agent-03 بعت Events أكتر من المعتاد، وده ممكن يستحق Investigation.

### Step 1 – إنشاء Query لحساب المتوسط
الـ Query الأولى:

```txt
config timeframe = 30D
| dataset = xdr_data
| fields _time, agent_hostname, _product,
         recordType, agent_id, event_id
| alter agent_hostname = uppercase(agent_hostname)
| filter _product = "XDR agent"
| bin _time span = 1D
| comp count(event_id) as daily_event_count
    by agent_id, agent_hostname, _time
| comp avg(daily_event_count) as average_daily_events
    by agent_id, agent_hostname
| alter average_daily_events = round(average_daily_events)
| fields agent_hostname, average_daily_events, agent_id
```

خلينا نفهم الـ Stages المهمة:

| Stage / Function | وظيفتها |
| --- | --- |
| `config timeframe = 30D` | تحديد آخر 30 يومًا |
| `dataset = xdr_data` | اختيار Dataset |
| `uppercase()` | توحيد أسماء الأجهزة |
| `filter` | الاحتفاظ بأحداث XDR Agent |
| `bin _time span = 1D` | تقسيم الوقت إلى أيام |
| `comp count()` | حساب عدد الأحداث يوميًا |
| `comp avg()` | حساب متوسط الأحداث اليومية |
| `round()` | تقريب المتوسط |
| `fields` | اختيار الحقول المطلوبة |

الناتج النهائي من الـ Query دي هيكون جدول فيه متوسط الأحداث اليومية لكل Agent.

بعد كده تحفظها باسم:

`30-Day Agent`

### Step 2 – استدعاء الـ Saved Query
دلوقتي نكتب Query جديدة لحساب عدد الأحداث اليومية ومقارنتها بالمتوسط.

أول جزء:

```txt
dataset = xdr_data
| fields _time, agent_hostname, _product,
         agent_id, event_id
| alter agent_hostname = uppercase(agent_hostname)
| filter _product = "XDR agent"
| bin _time span = 1D
| alter date = format_timestamp("%b %d %Y", _time)
| comp count(event_id) as daily_event_count
    by agent_id, agent_hostname, date
| fields agent_hostname, agent_id,
         daily_event_count, date
```

ده بيحسب عدد الأحداث لكل Agent في كل يوم.

### Step 3 – استخدام CALL داخل JOIN
هنا أهم سطر في الدرس:

```txt
| join (call "30-Day Agent") as averager
    agent_id = averager.agent_id
```

نفك السطر ده:

| الجزء | معناه |
| --- | --- |
| `join` | دمج نتائج Query الحالية مع نتائج Query أخرى |
| `call "30-Day Agent"` | استدعاء الـ Saved Query |
| `as averager` | إعطاء Alias للنتائج |
| `agent_id = averager.agent_id` | شرط الربط بين الجدولين |

يعني بدل ما تكتب الـ 12 سطر الخاصة بحساب المتوسط مرة تانية، بتستدعيها باسمها.

**Before JOIN**

**Daily Events**

| Agent | Events |
| --- | --- |
| A | 12,000 |
| B | 8,000 |

**30-Day Average**

| Agent | Average |
| --- | --- |
| A | 10,000 |
| B | 9,000 |

**JOIN ON agent\_id**

**After JOIN**

| Agent | Events | Average |
| --- | --- | --- |
| A | 12,000 | 10,000 |
| B | 8,000 | 9,000 |

### Step 4 – حساب الفرق عن المتوسط
```txt
| alter delta_from_average =
    subtract(daily_event_count, average_daily_events)
```

هنا بنحسب:

\\\[
Delta = Daily\\ Events - Average
\\\]

مثلاً:

| Agent | Daily Events | Average | Delta |
| --- | --- | --- | --- |
| A | 12,000 | 10,000 | +2,000 |
| B | 8,000 | 9,000 | -1,000 |

- Positive Delta: الأحداث أعلى من المتوسط.
- Negative Delta: الأحداث أقل من المتوسط.
- Zero: الأحداث مساوية للمتوسط.

**SOC Use Case:** ممكن تستخدم المقارنة دي لاكتشاف الزيادة غير المعتادة في حجم الأحداث من Endpoint معين، وتبدأ تعمل Investigation لمعرفة السبب.

## 5. Using CALL with JOIN and UNION
الدرس بيذكر إن `call` ممكن تستخدمها مع:

- `join`
- `union`

### CALL + JOIN
بتستخدمها لما تحتاج تربط نتائج Query محفوظة مع نتائج Query تانية.

مثال:

```txt
dataset = xdr_data
| join (call "30-Day Agent") as avg
    agent_id = avg.agent_id
```

### CALL + UNION
تقدر تستخدم Query محفوظة كمصدر إضافي للبيانات داخل Union، بهدف دمج نتائج أكثر من Query.

الفكرة إن `join` بيربط البيانات بناءً على Matching Condition، بينما `union` بيجمع نتائج Queries في نتيجة واحدة.

## 6. Important Restrictions
فيه شوية قيود لازم تحفظها:

| Restriction | Explanation |
| --- | --- |
| JOIN in COLLECT | غير مدعوم |
| JOIN in CONST | مدعوم |
| JOIN in INGEST | مدعوم |
| JOIN in RULE | مدعوم |
| CALL with BIOCs | غير مدعوم |
| CALL with Correlation Rules | غير مدعوم |
| CALL with XQL Widgets | مدعوم |
| Default RULE reference from User Defined RULE | غير مسموح حسب الدرس |

خلي بالك من نقطة مهمة: `join` مش مدعوم في `COLLECT` Section، لكنه مدعوم في `CONST`, `INGEST`, و`RULE`.

## 7. Advantages of CALL
### A. Flexibility
تقدر تستخدم نفس Query مع Timeframes أو Parameters مختلفة.

مثلاً:

- آخر 7 أيام.
- آخر 30 يومًا.
- آخر 90 يومًا.

بدل ما تكتب 3 Queries مختلفة، ممكن تستخدم Query واحدة قابلة لإعادة الاستخدام.

### B. Code Reusability
بدل تكرار نفس الكود في Queries متعددة، تحفظه مرة واحدة وتستدعيه.

### C. Object-Oriented Coding Concept
الدرس بيقارن `call` بفكرة Object-Oriented Programming.

مش معناها إن XQL بقت Object-Oriented Language، لكن المقصود إنك تقدر تقسّم الكود إلى أجزاء مستقلة وتعيد استخدامها لبناء Queries أكبر.

**Graph Search**

## What is Graph Search?
**Graph Search** هي أداة بتوفر رؤية موحدة (Unified View) للـ Security Posture في بيئة الـ Cloud.

المشكلة إن بيانات الأمن بتكون موزعة على أنظمة مختلفة، مثل:

- Unified Inventory
- Case Management
- Issue Trackers

Graph Search بتربط البيانات دي ببعض وتساعد الـ Security Team على فهم الصورة الكاملة.

![image](assets/querying-xql-065.jpg)

### أهم 4 استخدامات
| Capability | الشرح |
| --- | --- |
| Trace Attack Paths | تتبع مسار الهجوم بين الأنظمة والـ Assets |
| Identify Hidden Risks | اكتشاف مخاطر ناتجة عن علاقات غير واضحة |
| Threat Hunting | البحث الاستباقي عن Vulnerabilities وMisconfigurations وMalicious Activities |
| Operational Efficiency | تسريع التحقيق واتخاذ قرارات الإصلاح |

**مثال SOC / Cloud Security:**

عندك EC2 Instance:

- Internet Exposed = True
- عليها Critical Vulnerability
- تقدر تعمل Impersonate لـ Service Account
- الـ Service Account عنده Access على S3 Bucket

كل معلومة منفردة ممكن تكون معروفة، لكن خطورة اجتماع العلاقات دي مع بعض هي اللي Graph Search بيوضحها.

## 2. Key Components of the Graph
فيه 3 مكونات أساسية:

![image](assets/querying-xql-066.jpg)

**1. Nodes**

هي العناصر الموجودة في الـ Graph، وكل Node بتمثل Asset أو Security Finding.

أمثلة: VM, Container Image, S3 Bucket, Vulnerability.

![image](assets/querying-xql-067.jpg)

**2. Relationships (Edges)**

هي الروابط بين الـ Nodes، وبتوضح العلاقة بينهم.

مثال: VM تستضيف Container Image، أو Identity تستطيع عمل Impersonation لـ Service Account.

![image](assets/querying-xql-068.jpg)

**3. Query Builder**

الواجهة اللي بتبني من خلالها Graph Queries، وبتحدد الـ Nodes والـ Filters والـ Relationships اللي عايز تستكشفها.

## 3. Single Normalized Data Model
دي من أهم مميزات Graph Search.

بدل ما كل Cloud Provider يكون عنده شكل مختلف للبيانات، Cortex Cloud بيستخدم **Single Normalized Data Model**.

يعني:

- **Cloud Agnostic:** مش فارق البيانات جاية من AWS أو Azure أو GCP.
- **Data Source Agnostic:** مش فارق مصدر البيانات؛ النظام بيحولها لصيغة موحدة.
- **Unified Visualization:** بتشوف الـ Assets والـ Findings بنفس الشكل الموحد.

مثال: سواء عندك EC2 في AWS أو Virtual Machine في Azure، تقدر تستكشفهم من خلال نفس فكرة الـ Graph.

## 4. How to Access Graph Search
المسار المذكور في الدرس:

**Cortex Cloud**

**Investigation & Response**

**Query Builder**

Graph Search

### RBAC Requirements
لازم يكون عندك View and Edit permissions على:

- Query Center
- Personal Query Library

وده نفس الـ Permissions المطلوبة لاستخدام XQL حسب الدرس.

الـ RBAC مسؤول عن:

- Consistent Permissions
- Data Segmentation
- Action Control

يعني المستخدم يشوف ويتعامل مع الـ Assets والـ Findings المسموح له بيها فقط حسب الـ Role والـ Scope.

## 5. Advanced Use Cases
خلينا نفهم أهم 3 سيناريوهات في الدرس من منظور Cloud Security Analyst.

## Scenario 1: Log4Shell Impact and AI Model Data
Critical Risk Scenario

**الهدف:** تحديد الـ EC2 Instances اللي عندها Log4Shell وفي نفس الوقت مرتبطة ببيانات AI Model.

الـ Query Logic:

```txt
FIND > Virtual Machines

WHERE > Internet Exposed = True

THAT > Can Impersonate > Service Account

THAT > Has > Policy

THAT > Can Access > Bucket

THAT > Trains > AI Model

THAT > Has > Vulnerability Finding

WHERE > Vulnerability CVE ID = CVE-2021-44228
```

نفهم التسلسل:

1. نبدأ بالـ Virtual Machines.
2. نفلتر على الـ VMs المعرضة للإنترنت.
3. نبحث عن Service Accounts يمكن عمل Impersonation لها.
4. نتحقق من وجود Policy.
5. نتابع الوصول إلى S3 Bucket.
6. نتحقق إن الـ Bucket مرتبطة بتدريب AI Model.
7. نبحث عن Vulnerability Finding.
8. نحدد CVE-2021-44228 (Log4Shell).

**النتيجة:** الـ EC2 Instances اللي تجمع بين Internet Exposure وLog4Shell وعلاقات الوصول إلى AI Training Data.

## Scenario 2: High-Risk EC2 Instances
High Priority

**الهدف:** تحديد أخطر EC2 Instances في البيئة.

```txt
FIND > Virtual Machines

WHERE > Internet Exposed = True

THAT > Can Impersonate > Service Account

THAT > Has > Identity Finding

THAT > Has > Vulnerability Finding

WHERE > Vulnerability Severity = Critical, High
```

هنا بنجمع 3 عوامل مهمة:

| Risk Factor | سبب الخطورة |
| --- | --- |
| Internet Exposed | الجهاز قابل للوصول من الإنترنت |
| Can Impersonate Service Account | احتمال إساءة استخدام صلاحيات الهوية |
| Critical / High Vulnerability | وجود ثغرات شديدة الخطورة |

الـ Query بيساعدك تحدد الأجهزة اللي تحتاج أولوية في الـ Remediation.

## Scenario 3: Vulnerable Container Images
**الهدف:** تحديد Container Images الضعيفة الموجودة على VMs لديها Malware Findings.

```txt
FIND > Container Image

THAT > Hosted On > Virtual Machine

THAT > Has > Malware Finding

THAT > Has > Vulnerability Finding

WHERE > Vulnerability Severity = Critical, High
```

التسلسل:

1. نبدأ بـ Container Image.
2. نحدد الـ VM اللي مستضيفة الـ Image.
3. نتحقق إن الـ VM عليها Malware Finding.
4. نتحقق من وجود Vulnerability Finding.
5. نفلتر على Critical وHigh.

**النتيجة:** Container Images معرضة للخطر بسبب وجود Vulnerabilities مع Malware Finding على الـ Host VM.

## 6. أهم مقارنة: FIND vs WHERE vs THAT
دي أهم نقطة لازم تفهمها قبل الـ Quiz.

| Operator | الوظيفة | مثال |
| --- | --- | --- |
| FIND | تحديد نقطة البداية | `FIND Virtual Machines` |
| WHERE | فلترة العنصر حسب خصائصه | `WHERE Internet Exposed = True` |
| THAT | الانتقال لعناصر مرتبطة من خلال Relationship | `THAT Hosted On Virtual Machine` |

احفظها بالطريقة دي:

- **FIND = What am I looking for?**
- **WHERE = What conditions must it meet?**
- **THAT = What is it connected to?**

مثال بسيط:

```txt
FIND Virtual Machines
WHERE Internet Exposed = True
THAT Has Vulnerability Finding
```

يعني: هات الـ VMs المعرضة للإنترنت والمرتبطة بـ Vulnerability Findings.
