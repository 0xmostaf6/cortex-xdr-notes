# Data

## Data Sources

## Overview ofData Sources

## 1. Data Collection – High-Level View
 ال Cortex بيجمع البيانات من مصادر مختلفة داخل الـ Environment، سواء On-premises أو Cloud أو Endpoints.

![image](assets/data-001.jpg)

### Cortex Data Source Components
![image](assets/data-002.jpg)

| Component | الوظيفة |
| --- | --- |
| Cortex Console | واجهة الإدارة والتحليل والتحقيق. |
| Broker VM | وسيط لجمع البيانات والاتصال بمصادر داخلية وخارجية. |
| XDR Agent | يجمع بيانات الـ Endpoint ويرسل Telemetry. |
| XDR Collectors | تجمع البيانات من مصادر مختلفة. |
| Engines | تعالج وتحلل البيانات حسب وظائف المنصة. |
| CLCS | Cloud-based collection services. |
| ASM/TI | Attack Surface Management وThreat Intelligence لإضافة معلومات عن الأصول والتهديدات. |

**مهم:** ASM وTI عبارة عن Add-on Packs وليست بالضرورة متاحة في كل License.

## 2. Importance of Data Sources
ليه بنربط Cortex بأكثر من Data Source؟

لأن Cortex بيجمع ويربط البيانات من:

**Endpoint Data**

Process execution, files, network connections.

![image](assets/data-003.jpg)

**Network Data**

Firewall, DNS, network traffic.

![image](assets/data-004.jpg)

**Cloud Data**

Cloud activity and events.

![image](assets/data-005.jpg)

**Identity Data**

User authentication and account activity.

### Data Correlation
الميزة الأساسية إن Cortex بيعمل Correlation بين البيانات.

مثال:

1. Identity logs: User account حصل عليه suspicious login.
2. Endpoint logs: نفس المستخدم شغّل PowerShell بشكل مشبوه.
3. Network logs: الجهاز اتصل بـ Suspicious IP.

Cortex يقدر يربط الأحداث دي ببعض ويساعدك تحدد Root Cause بدل ما تحقق في كل Log بشكل منفصل.

### Third-Party Issues
Cortex يقدر يدمج Third-party issues مع Endpoint data.

مثلاً لو عندك Alert من Vulnerability Management أو Security Solution خارجية، ممكن تربطه ببيانات الجهاز لتسهيل معرفة السبب الجذري والتحقيق.

## 3. Supported Log Formats
دي من أهم النقاط في الدرس، خصوصاً لو بتتعامل مع SIEM وXQL.

**1. JSON – JavaScript Object Notation**

Structured Data

بيخزن البيانات على هيئة Key-Value Pairs وArrays.

مثال:

```txt
{
  "user": "mostafa",
  "src_ip": "192.168.1.10",
  "action": "login",
  "status": "failed"
}
```

**Cortex behavior:**

Cortex بيقدر يتعامل مع JSON ويفك أول Layer من البيانات إلى Fields داخل Raw Table (Dataset)، وده بيوفر وقت الـ Parsing.

**Common sources:**

- APIs
- Kafka
- Cloud Providers
- Files
- Syslog

**2. CEF / LEEF**

Standardized Log Formats

- CEF = Common Event Format.
- LEEF = Log Event Extended Format.

بيستخدموا لتوحيد شكل Security Events بين أنظمة مختلفة، مثل Firewalls وSecurity Appliances.

**3. Delimited Logs**

Structured Text

بيانات مفصولة بعلامات زي:

- Comma `,`
- Tab
- Pipe `|`

مثال:

```txt
mostafa,192.168.1.10,failed_login
```

**4. Unstructured Logs**

Unstructured Data

بيانات نصية مش ماشية على Format ثابت.

مثال:

```txt
Failed login attempt for user mostafa
from 192.168.1.10
```

بتحتاج Parsing أو Extraction عشان تحولها إلى Fields قابلة للبحث والتحليل.

## 4. JSON Functions in XQL
النقطة المهمة هنا إن Cortex بيدعم XQL Functions لاستخراج المعلومات من JSON Strings.

مثلاً لو عندك JSON:

```txt
{
  "event": {
    "user": "mostafa",
    "ip": "10.0.0.5"
  }
}
```

تقدر تستخرج الـ user والـ IP باستخدام JSON extraction functions في XQL بدل ما تتعامل مع النص كله كـ String

## Types of Data Sources

## 1. Broker VM and On-Premises Data
** **

**ال Broker VM** هو جهاز افتراضي بتوفره Palo Alto Networks، وظيفته الأساسية إنه يعمل Data Collection من مصادر مختلفة داخل الشبكة ويرسل البيانات إلى Cortex.

![image](assets/data-006.jpg)

### إيه البيانات اللي يقدر يجمعها؟
- Syslog
- CEF
- JSON
- CSV
- Flat Files
- Kafka
- Windows Event Logs
- NetFlow
- API Integration
- Custom Data Formats
- Database queries

**معلومة امتحان مهمة:** Broker VM لا يدعم SNMP (Simple Network Management Protocol).

### مثال عملي من SOC
افترض إن عندك البيئة دي:

| Source | Data |
| --- | --- |
| FortiGate | Firewall logs |
| Palo Alto | Traffic / Threat logs |
| Windows Server | Windows Event Logs |
| Linux Server | Syslog |
| Database | Database records |

بدل ما كل مصدر يحتاج طريقة اتصال منفصلة بالـ Cortex Cloud، ممكن تستخدم Broker VM كوسيط لجمع البيانات ودعم طرق ingestion المختلفة.

## 2. Broker VM Setup
علشان تعمل Setup:

1. Deploy الـ Broker VM image من Palo Alto Networks.
2. تثبته على Infrastructure مدعومة.
3. تعمل Activation للـ Applications المطلوبة.
4. تضبط Data Sources وطرق الاتصال.
5. تبدأ Data Collection.

الـ Broker VM ممكن يتثبت على:

- AWS
- Microsoft Azure
- Google Cloud Platform (GCP)
- On-premises Infrastructure

وممكن تعمل أكثر من Broker VM لنفس الـ Tenant علشان تدعم بيئات كبيرة.

## 3. High Availability vs Load Balancing
دي نقطة مهمة جداً للامتحان والمقابلات.

**High Availability (HA)**

![image](assets/data-007.jpg)

الهدف: استمرار جمع البيانات لو Broker VM حصل له Failure.

- Broker A: Active.
- Broker B: Standby.
- لو A وقع، B يكمل عملية الجمع.

مثال: Database Collection، جهاز بيجمع البيانات والتاني Standby.

**Load Balancing (LB)**

الهدف: توزيع الـ Incoming Traffic على أكثر من Broker VM.

- Broker A يستقبل جزءاً من الـ Logs.
- Broker B يستقبل جزءاً آخر.
- Load Balancer يوزع الحمل بينهم.

مثال: Syslog ingestion بحجم كبير.

**الفرق الأساسي:**

| HA | Load Balancing |
| --- | --- |
| Focus on availability | Focus on workload distribution |
| Active + Standby ممكن | Multiple active Brokers |
| Failover | Traffic distribution |
| استمرار الخدمة | تحسين توزيع الحمل |

**معلومة من الدرس:** في حالة Clustering، تقدر تعمل Configuration مرة واحدة وتنتقل الإعدادات لباقي أعضاء الـ Cluster. والـ Load Balancer مسؤولية العميل، وليس Palo Alto.

## 4. Broker VM Ingestion Methods
دي من أهم أجزاء الدرس؛ لازم تعرف كل Method بيستخدم في إيه.

![image](assets/data-008.jpg)

**1. Syslog**

Standard protocol لتجميع Logs من Network Devices وServers.

مثال: Firewall يرسل Traffic Logs إلى Broker VM.

**2. CEF – Common Event Format**

Standardized format لمشاركة Security Logs بين مختلف Security Products.

Recommended when available

![image](assets/data-009.jpg)

الدرس بيوصي باستخدام CEF لو متاح.

**3. JSON**

Lightweight data interchange format.

بيستخدم Key-Value Pairs، وبيكون شائع في APIs وCloud Logs.

![image](assets/data-010.jpg)

**4. CSV**

بيستخدم لتخزين وتبادل البيانات الجدولية.

مثال: Export من Database أو Excel.

![image](assets/data-011.jpg)

**5. Flat Files**

ملفات نصية أو XML أو Custom Formats.

ممكن تجمع Logs من ملفات موجودة على النظام.

![image](assets/data-012.jpg)

**6. Kafka**

Distributed Streaming Platform.

Broker VM يقدر يجمع البيانات من Kafka Topics.

![image](assets/data-013.jpg)

**7. Windows Event Logs**

تجميع ومعالجة Windows Events من Windows-based Systems.

مثال: Event ID 4624 و4625 و4688.

[What is NetFlow Data?](https://images.openai.com/static-rsc-4/g4ywwMOjRBvLUKZQBKqa1XBj5B0_VNYdrmIicmzLNSPKJ9ABWi4xU_WnUz9cWmoeo-BGcDXrQVX8w_fITq7kloOJzFWt203m565tjHagG9jiUbq6_qYllGs3RV33xJjmnUvaMbsAIUVWhS8MPS3FDWgdkFwTEdi6waHelLrxHBQ?purpose=inline)

**8. NetFlow**

Network Traffic Monitoring.

![image](assets/data-014.jpg)

بيوفر معلومات عن Network Flows مثل Source IP وDestination IP وTraffic Volume.

**9. API Integration**

![image](assets/data-015.jpg)

جمع البيانات من Cloud Services وThird-party Applications عن طريق APIs.

**10. Custom Data Formats**

التعامل مع Proprietary أو Custom Log Formats حسب احتياج المؤسسة.

![image](assets/data-016.jpg)

### نقطة مهمة: CEF vs Syslog
متخلطش بينهم:

- **ال Syslog:** طريقة أو Protocol لإرسال الرسائل وتسجيلها.
- **ال CEF:** Format موحد لشكل الـ Security Event.

ممكن تستخدم CEF over Syslog، يعني CEF هو شكل البيانات وSyslog هو وسيلة نقلها.

## 5. Broker VM vs Engines
![image](assets/data-017.jpg)

الاتنين Components مختلفين:

| Broker VM | Engines |
| --- | --- |
| Data Collection | On-premises Automation |
| Collects logs and files | Executes automation tasks |
| Supports ingestion methods | Supports API collection |
| Originally from Cortex XDR | Originally from Cortex XSOAR |

مثال:

- عايز تجمع Firewall Logs من داخل الشبكة → Broker VM.
- عايز تنفذ Automation أو Integration داخل بيئة On-premises → Engine.

**احفظها:**

Broker VM = Data Collection.

Engine = Automation.

## 6. Endpoints – XDR Collectors
هنا بنتكلم عن Component مختلف عن Broker VM.

**ال XDR Collector** مخصص لجمع البيانات من On-premises Windows وLinux machines.

![image](assets/data-018.jpg)

### مكان إدارة XDR Collectors
`Settings > Configurations > XDR Collectors > Administration`

من الصفحة دي تقدر:

- تشوف قائمة الـ Collectors.
- تغير Collector Alias.
- تعمل Upgrade للـ Collector.
- تضبط Proxy Address وPort.

### XDR Collector Policies
المسار:

`Settings > Configurations > XDR Collectors > Policies`

هنا بتقدر تعمل Collector Profiles تحدد نوع البيانات اللي هتتجمع من Windows أو Linux.

مثال:

ممكن تعمل Profile لجمع DHCP-related data من Windows.

### Filebeat and Winlogbeat
 تكامل مع أدوات Elastic لجمع البيانات.

**Filebeat**

بيجمع ويرسل Log Files.

Configuration: `filebeat.yml`

## Winlogbeat
![image](assets/data-019.jpg)

بيجمع Windows Event Logs.

Configuration: `winlogbeat.yml`

الاتنين بيستخدموا YAML Configuration Files لتحديد مصادر البيانات وطريقة جمعها وإرسالها.

## 7. Marketplace
![image](assets/data-020.jpg)

الـ Marketplace هو المكان اللي بتقدر منه تثبت وتدير Content جاهز للمنصة.

### إيه الموجود فيه؟
- Integrations
- Playbooks
- Automations
- Fields
- Dependencies

### Content Packs
دي Bundles جاهزة بتجمع مجموعة من المكونات المطلوبة لتنفيذ Use Case معين.

مثال:

لو عايز تعمل Phishing Investigation Automation، ممكن تلاقي Content Pack فيه:

- Email Security Integration.
- Threat Intelligence Integration.
- Playbook للتحقيق.
- Automation لتحليل الـ URLs والـ Hashes.

**معلومة امتحان:** حسب الدرس، Content Packs مجانية ومتاحة لكل العملاء.

## Working with Domains

## Part 1: Key Components
## 1. Playbook Triggers
دي ميزة بتخلي Cortex يشغّل Playbooks تلقائياً لما تتحقق شروط معينة داخل Cases أو Issues.

يعني بدل ما الـ SOC Analyst يعمل كل خطوة Manual، ممكن تعمل Automation.

![image](assets/data-021.jpg)

### Marketplace Packs
الـ Marketplace بيوفر Playbooks جاهزة اسمها:

**OOTB – Out Of The Box Playbooks**

بدل ما تكتب Playbook من الصفر، تقدر تستخدم الموجود وتعدّل عليه.

مثال على Packs:

- Core – Investigation and Response Pack.
- Attack Surface Management Pack.
- Generic Export Indicators Service.

### Primary Playbook vs Sub-Playbook
- **Primary Playbook:** الـ Workflow الأساسي المسؤول عن تنفيذ عملية التحقيق.
- **Sub-Playbook:** Workflow فرعي بيتم استدعاؤه لتنفيذ مهمة محددة داخل الـ Primary Playbook.

مثال:

**Primary Playbook**

Alert Investigation

**Sub-Playbook 1**

Enrichment

**Sub-Playbook 2**

Containment

### Tuning OOTB Playbooks
مهم جداً تراجع Inputs قبل تفعيل الـ Playbook.

مثال من الدرس:

**Local Analysis Alert Investigation**

فيه Action اسمه AutoContainment، ومفعّل افتراضياً.

لو عايز تمنع الـ Automatic Containment، تقدر تغيّر قيمة الـ Input إلى:

`False`

وبالتالي تمنع تنفيذ الـ AutoContainment من خلال هذا الـ Input.

SOC Best Practice

متفعّليش Automatic Isolation أو Containment في Production قبل ما تفهم الـ Playbook والـ Scope والـ Inputs.

## 2. Case Scoring and Prioritization
دي من أهم النقاط في إدارة الـ SOC.

تخيل عندك 100 Case مفتوح، مش كلهم بنفس الخطورة.

Cortex بيساعدك تحدد أي Case محتاج اهتمام الأول.

### Case Prioritization
بتحدد Policy فيها شروط لتحديد الحالات ذات الأولوية العالية.

مثلاً:

- Critical Asset.
- Suspicious User Activity.
- High Severity Threat.
- Important Security Events.

لما Issue يطابق شروط الـ Prioritization Policy، بيظهر Star بجانب اسم الـ Case في Case Details.

![image](assets/data-022.jpg)

### Case Scoring
هنا بنحسب Score رقمي للـ Case باستخدام مجموعة Scoring Rules.

الـ Rules ممكن تعتمد على:

- Threat Type.
- Assets Involved.
- Potential Business Impact.
- Reliability of the Data.

### SmartScore
Cortex يستخدم SmartScore لتقييم الـ Cases اعتماداً على البيانات المتاحة والبيانات التاريخية.

ومن المميزات إنك تقدر تعمل Hover على الـ Score وتشوف العوامل اللي ساهمت في تحديد الدرجة.

مثال توضيحي:

**Example – Case Scoring**

**Suspicious PowerShell Execution**

## 92
High Priority – Illustrative

| Factor | Contribution |
| --- | --- |
| Critical Asset | 30 |
| Suspicious Execution | 25 |
| Threat Intelligence | 20 |
| User Risk | 17 |
| **Total** | **92** |

الأرقام توضيحية لفهم الفكرة وليست معادلة SmartScore الفعلية.

**الفرق المهم:**

- Case Prioritization = هل الـ Case يطابق شروط الأولوية؟
- Case Scoring = ما الدرجة الرقمية للـ Case؟

## 3. Starred Issues
الميزة دي بتسمح لك تعمل Star لIssues معينة بناءً على Rules.

المسار:

`Cases and Issues > Case Configuration > Starred Issues`

![image](assets/data-023.jpg)

### إزاي بتشتغل؟
بتعمل Issue Starring Rule وتحدد Criteria باستخدام Filters.

مثلاً:

لو Issue Source = Endpoint Security، والـ Severity = High، تقدر تعمل Rule تميّز الـ Issue.

**مهم جداً للامتحان:**

Starred Issues بتعمل Highlight للـ Issues وبتدي Priority للـ Hosting Cases.

### Issue Exclusions vs Issue Starring
فيه قاعدة لازم تحفظها:

Issue Exclusions takes precedence

لو نفس الـ Issue طابق Exclusion Rule وStarring Rule في نفس الوقت، الـ Issue Exclusion لها الأولوية.

## 4. Layout Rules
الـ Layout هو شكل وتنظيم عرض الـ Issue داخل Cortex.

تقدر تعمل Layouts مختلفة حسب نوع الـ Issue.

مثلاً:

- Malware Issue → Malware Investigation Layout.
- Network Issue → Network Investigation Layout.
- Identity Issue → Identity Investigation Layout.

![image](assets/data-024.jpg)

### How Layout Rules Work
Cortex بيفحص الـ Rules بالترتيب.

أول Rule تتحقق شروطها، يتم تطبيق الـ Layout المرتبط بها.

مثال:

| Rule | Condition | Layout |
| --- | --- | --- |
| Rule 1 | Malware Issue | Malware Layout |
| Rule 2 | Network Issue | Network Layout |
| Rule 3 | Identity Issue | Identity Layout |
| Default | No matching rule | Default Layout |

**نقطة امتحان:** ترتيب الـ Rules مهم؛ لأن Cortex بيقيّمها واحدة وراء الثانية حتى يجد Match.

### Default Layout
لو مفيش Rule مناسبة، بيستخدم Default Layout.

وده بيضمن إن كل Issues يكون ليها Layout حتى لو مفيش Rule مخصصة ليها.

### Creating Layout Rules
المسار:

`Settings > Configurations > Object Setup > Issues > Layout Rules > New Rule`

الخطوات:

1. Rule Name.
2. Select Layout.
3. Add Description.
4. Define Issue Matching Criteria.
5. Create Rule.
6. Save Rules.

### SBAC – Scope-Based Access Control
دي نقطة مهمة جداً.

SBAC بتتحكم في مين يقدر يدير Tags وEntities المرتبطة بالـ Tags داخل الـ Tenant.

المسار:

`Settings > Configurations > Access Management > Users`

بعدها:

1. Right-click على User.
2. Select Update User.
3. افتح Scope Tab.
4. حدد Tag Family والـ Scope المطلوب.

بشكل افتراضي، المستخدمين عندهم Management Access لكل Tags في الـ Tenant، لكن لما Admin يخصص Scope لمستخدم، صلاحيات إدارته بتقتصر على الـ Tags والـ Entities المسموح بيها.

## 5. Issue Exclusions
دي بتستخدم لإخفاء Issues مستقبلية تطابق شروط معينة، خصوصاً الـ Non-threatening Issues اللي بتسبب Noise.

![image](assets/data-025.jpg)

### مثال عملي
افترض عندك Issue بيتكرر يومياً بسبب Activity معروفة ومصرح بيها.

بدل ما كل يوم تعمل Triage لنفس الـ Issue، ممكن تعمل Exclusion Rule بناءً على Criteria محددة.

النتيجة:

- تقليل False Positives أو Non-actionable Issues.
- تقليل Alert Noise.
- تحسين تركيز الـ SOC Team.

**خلي بالك:** Exclusion مش معناها إنك بتعالج التهديد، أنت بتتحكم في ظهور الـ Issues المطابقة للشروط مستقبلاً.

وكمان تذكر إن Exclusion Rule لها أولوية على Starring Rule.

## 6. Notification Forwarding Configurations
الميزة دي بتسمح لك تبعت Notifications وLogs من Cortex إلى External Platforms.

![image](assets/data-026.jpg)

### Supported Destinations
- Email.
- Slack.
- Syslog Receiver.

### Supported Log Types
| Log Type | Description |
| --- | --- |
| Issues | Issue notifications |
| Agent Audit Logs | Agent-related audit activities |
| Management Audit Logs | Administrative activities |
| Data Ingestion Health | Data collection health events |

### Configuration Steps
المسار:

`Settings > Configurations > General > Notifications`

بعدها:

1. اضغط على Plus (+).
2. حدد Name وDescription.
3. اختار Log Type.
4. حدد Filters وScope.
5. اضبط Forwarding Destination.
6. Save.

### Additional Options
- Email Configuration.
- Email Grouping Time Frame.
- Auto-generated Subject Lines.
- Slack Integration.
- Syslog Receiver.

وتقدر تعمل Edit أو Disable أو Delete للـ Forwarding Configuration.

## Part 2: Case Domains
## 7. What are Case Domains?
الـ Case Domains هي طريقة لتنظيم Cases حسب طبيعة العمل والـ Operational Requirements.

Cortex فيه 3 Built-in Domains:

[IT-Sicherheit im Mittelstand: Der vollständige Leitfaden 2025](https://images.openai.com/static-rsc-4/ZBrwTNGNu7qQS0EYj4h0nsudgiS3HqKPyq7mMYquXulVw2J1WtDLg57l2xfc2u1qVZSxQAeT8tJieCvKjoxelG_5wEJEqrbMLDPHoU-__JoylxaKIVqruCjKBLF3WjLhSNsPKOtI8VvoK11-KdQV3SMkNOjO27Cj_IhR1d1b1ZY?purpose=inline)

**1. Security Domain**

مخصص للـ Security Incidents والتهديدات.

أمثلة:

- Malware.
- Suspicious Login.
- Data Exfiltration.
- Endpoint Compromise.

[Introduction to Motadata ObserveOps \|  Motadata ObserveOps](https://images.openai.com/static-rsc-4/GjIGq3rY_3cogBdU8_PtuBUP6WqsR4QZyuB4C9MzPQ14sW2JPOErQxVIdz1msEnCO_E-kTAzthjqVDalNzVfagbKa8qQu98x7lxJltbA3L8Jf9giO5n7DIsFAMbw1kRxoidTzSzqcxfwgl_bnCwCIiI6meUO9KZhHgD5-H0UyeE?purpose=inline)

**2. IT Domain**

مخصص للـ IT Operations.

أمثلة:

- Server Outage.
- Network Connectivity.
- Application Performance.
- System Availability.

**3. Hunting Domain**

مخصص للبحث الاستباقي عن التهديدات.

أمثلة:

- Threat Hunting.
- Network Traffic Analysis.
- Log Analysis.
- Vulnerability Assessment.

## 8. Domain Configuration
تقدر تشوف وتدير الـ Domains من:

`Configurations > Object Setup > Cases > Domains`

من هنا تقدر:

- Customize Built-in Domains.
- Create Custom Domains.
- Manage Existing Domains.

**مهم:** إنشاء Custom Domains يحتاج RBAC Permissions مناسبة على Case Properties.
