# Automation

## Overview

## Cortex XDR – Complete Overview

خلينا نبدأ دراسة Palo Alto Cortex XDR من منظور SOC Analyst، بحيث تفهم المنتج، مكوناته، طريقة عمله، وإزاي تستخدمه في التحقيق في الـ Incidents والـ Threat Hunting.

![](assets/automation-ext-001.jpg)

SOC / EDR / XDR

## 1. What is Cortex XDR?

Cortex XDR هو منصة Cybersecurity من شركة Palo Alto Networks، وظيفتها اكتشاف الهجمات والتحقيق فيها والاستجابة لها (Detection, Investigation & Response).

بمعنى أبسط:

تخيل إن عندك شركة فيها:

- 200 Windows devices.
- 50 Linux servers.
- Firewalls.
- Active Directory.
- Cloud workloads.
- Network traffic.

بدل ما تراقب كل نظام بشكل منفصل، Cortex XDR بيجمع ويربط الـ Security Telemetry علشان يكتشف الهجمات ويعرضها في صورة Incidents مترابطة.

## 2. EDR vs XDR

| EDR | XDR |
| --- | --- |
| Endpoint Detection & Response | Extended Detection & Response |
| بيركز على الأجهزة | بيربط مصادر أمنية متعددة |
| Process, File, Registry | Endpoint, Network, Cloud وغيرها |
| يكتشف Endpoint attacks | يربط الهجمات عبر مصادر مختلفة |

مثال عملي:

مهاجم عمل:

1. Phishing email.
2. سرق User Credentials.
3. عمل Login على جهاز.
4. شغّل PowerShell.
5. حاول يعمل Lateral Movement.
6. حاول يسحب بيانات.

EDR ممكن يكتشف سلوك الجهاز، بينما XDR يقدر يربط إشارات من مصادر مختلفة لتكوين صورة أوضح عن الهجوم.

## 3. Cortex XDR Architecture

![](assets/automation-ext-002.jpg)

خلينا نفهم الـ Architecture:

1. Data Sources: مصادر البيانات، مثل Endpoints وFirewalls وCloud.
2. Collection: تجميع الـ Telemetry والـ Logs.
3. Analytics: تحليل الأحداث وربطها واكتشاف السلوك المشبوه.
4. Detection: إنشاء Alerts عند اكتشاف Threat.
5. Investigation: تحليل الأحداث وربطها داخل Incident.
6. Response: تنفيذ إجراءات احتواء ومعالجة الهجوم.

## 4. Main Components of Cortex XDR

دي أهم الأقسام اللي لازم تتعرف عليها داخل الـ Console.

![](assets/automation-ext-003.jpg)

1\. Dashboard

الصفحة الرئيسية، ومنها تتابع:

- Security alerts.
- Incidents.
- Endpoint status.
- Threat statistics.
- Security posture.

![](assets/automation-ext-004.jpg)

2\. Incidents

من أهم الأقسام للـ SOC Analyst.

بتشوف فيه:

- Incident severity.
- Incident status.
- Related alerts.
- Impacted endpoints.
- Investigation details.

![](assets/automation-ext-005.jpg)

3\. Alerts

كل Alert بيمثل Detection لحدث أو سلوك مشبوه.

مثال:

- Malicious PowerShell.
- Suspicious Process Execution.
- Credential Dumping.
- Malware Detection.

![](assets/automation-ext-006.jpg)

4\. Endpoints

إدارة الأجهزة الموجودة في الشركة:

- Windows / Linux / macOS.
- Agent status.
- Endpoint isolation.
- Agent versions.
- Endpoint groups.

![](assets/automation-ext-007.jpg)

5\. Prevention Profiles & Policies

بتتحكم في الحماية على الأجهزة، مثل:

- Malware protection.
- Exploit protection.
- Behavioral threat protection.
- Ransomware protection.

![](assets/automation-ext-008.jpg)

6\. Investigation / XQL

بتستخدمه في البحث والتحقيق في الـ Telemetry.

تقدر تبحث عن:

- Process execution.
- Network connections.
- File activity.
- Registry activity.
- User activity.

الصور توضيحية لواجهات المنتج، وقد تختلف أسماء القوائم ومواقعها حسب إصدار Cortex XDR والـ License والـ Permissions.

## 5. How Cortex XDR Works – Practical Scenario

خلينا نفترض إن عندك جهاز اسمه `HR-PC01` والمستخدم فتح ملف Excel خبيث.

![](assets/automation-ext-009.jpg)

الهجوم حصل بالشكل ده:

EXCEL.EXE

User opens malicious document

cmd.exe

Excel launches command prompt

powershell.exe

Executes suspicious script

Malicious Activity

Downloads payload and attempts persistence

Detection / Alert

Cortex XDR Incident

Related alerts and endpoint evidence

## 6. Important Cortex XDR Terminology

| Term | Meaning |
| --- | --- |
| Agent | Software installed on endpoint |
| Telemetry | Collected endpoint/security data |
| Alert | Detection of suspicious activity |
| Incident | Group of related security alerts |
| Causality | Relationships between events/processes |
| IOC | Indicator of Compromise |
| BIOC | Behavioral Indicator of Compromise |
| XQL | Cortex Query Language |
| Endpoint Isolation | Network isolation of a device |
| Live Terminal | Remote endpoint investigation |
| WildFire | Palo Alto cloud malware analysis service |
| MITRE ATT&CK | Framework for attacker techniques |

فرق مهم جداً بين Alert و Incident:

- Alert = Detection واحدة.
- Incident = مجموعة Alerts مرتبطة ببعضها، وبتساعدك تفهم الهجوم ككل.

## 7. Detection Types

في Cortex XDR هتقابل أنواع مهمة من Detection Rules:

- IOC Rules: البحث عن Indicators معروفة، مثل malicious IP أو file hash.
- BIOC Rules: اكتشاف سلوك مشبوه، مثل Office application spawning PowerShell.
- Correlation Rules: ربط أحداث متعددة للوصول إلى Detection أكثر دلالة.

مثال BIOC:

`WINWORD.EXE → PowerShell.exe`

ده سلوك يستحق التحقيق، لكنه مش دليل قاطع وحده على وجود Malware.

## 8. أهم Topics تذاكرها بالترتيب

ده الـ Roadmap اللي أنصحك تمشي عليه كـ SOC Analyst:

1. Cortex XDR Architecture
   

   افهم الـ Agent والـ Data Collection والـ Cloud Console.
   

2. Endpoint Management
   

   Agent Installation, Agent Groups, Policies, Profiles.
   

3. Incidents & Alerts
   

   Severity, Status, Alert Investigation, Incident Management.
   

4. Causality & Process Tree
   

   Parent/Child Process, Command Line, Process Execution.
   

5. XQL
   

   تعلم كتابة Queries والبحث في الـ Endpoint Telemetry.
   

6. Detection Rules
   

   IOC, BIOC, Correlation Rules.
   

7. Threat Hunting
   

   MITRE ATT&CK, IOCs, Suspicious Behaviors.
   

8. Response & Remediation
   

   Isolate Endpoint, Kill Process, Quarantine File, Live Terminal.
   

9. Automation
   

   Response Actions, Playbooks, Automation Workflows.
   

## Automation Overview

 Automation Architecture الخاصة بـ Cortex XSOAR (منصة SOAR)، وليس مجرد Cortex XDR EDR. الاتنين ممكن يتكاملوا مع بعض، لكن لكل واحد وظيفة مختلفة.

![image](assets/automation-001.jpg)

Cortex XDR

Detection, Investigation & Response

![image](assets/automation-002.jpg)

Cortex XSOAR

Security Orchestration, Automation & Response

مثال سريع:

- XDR يكتشف إن جهاز عليه Malware.
- XSOAR يستقبل الـ Alert ويشغل Playbook.
- Playbook يجمع معلومات عن الجهاز والملف.
- يقرر هل يحتاج Analyst Approval.
- ينفذ إجراءات مثل Quarantine أو Endpoint Isolation من خلال التكاملات المتاحة.

## 1. What is Automation?

الـ Automation معناها إنك تخلي النظام ينفذ خطوات متكررة بشكل تلقائي بدل ما الـ SOC Analyst يعمل كل خطوة يدوياً.

تخيل إن عندك 100 Malware Alerts في اليوم.

من غير Automation، الـ Analyst محتاج:

1. يفتح كل Alert.
2. يبحث عن File Hash.
3. يفحص IP Address.
4. يبحث عن الجهاز المصاب.
5. يجمع معلومات المستخدم.
6. يحدد Severity.
7. يقرر يعمل Quarantine ولا لأ.
8. يكتب تقرير.

مع Automation، ممكن النظام ينفذ معظم الخطوات دي تلقائياً، ويطلب تدخل الإنسان عند القرارات الحساسة.

![image](assets/automation-003.jpg)

الهدف الأساسي: تقليل MTTD وMTTR وتحسين جودة الاستجابة.

- MTTD = Mean Time To Detect.
- MTTR = Mean Time To Respond/Recover حسب تعريف المؤسسة.

## 2. Detailed Automation Workflow

الـ Workflow الموجود في الدرس بيتكون من 10 مراحل.

خلينا ناخد مثال: اكتشاف Malware على جهاز موظف HR.

## Automation Lifecycle

1. Issue Creation
   

   إنشاء Security Issue داخل المنصة.
   

   

   مثال: Malware detection على `HR-PC01`.
   

2. Playbook Triggering
   

   تشغيل Playbook مناسب بناءً على نوع الـ Issue.
   

   

   مثال: Malware Investigation Playbook.
   

3. Workflow Execution
   

   تنفيذ مجموعة Tasks محددة مسبقاً.
   

   

   مثال: جمع File Hash وHostname.
   

4. Data Analysis
   

   تحليل البيانات باستخدام Filters وTransformers.
   

   

   مثال: تحديد الـ Hashes المشبوهة وتحويل Timestamp.
   

5. Collaboration & Communication
   

   إرسال Notifications للـ SOC Team.
   

   

   مثال: إشعار Analyst بوجود Malware.
   

6. Task & Sub-playbook Execution
   

   تنفيذ Tasks إضافية أو استدعاء Playbook آخر.
   

   

   مثال: استدعاء Threat Intelligence Playbook.
   

7. Issue Field Updates
   

   تحديث بيانات الـ Issue.
   

   

   مثال: إضافة Severity = High.
   

8. Issue Closure or Escalation
   

   إغلاق الحالة أو تصعيدها للـ L2.
   

   

   مثال: Escalation إذا ظهر Credential Theft.
   

9. Logging & Reporting
   

   تسجيل جميع الإجراءات والنتائج.
   

   

   مثال: تسجيل وقت العزل واسم الـ Analyst.
   

10. Post-Case Analysis
    

    مراجعة الحالة واستخراج الأنماط والدروس المستفادة.
    

لاحظ إن مش كل Playbook لازم ينفذ المراحل العشرة بنفس الترتيب؛ ده نموذج توضيحي، والـ Workflow بيتحدد حسب تصميم المؤسسة.

## 3. Automation Components

دي أهم نقطة في الدرس. عندك 5 Components أساسية لازم تفرق بينهم.

![image](assets/automation-004.jpg)

A. Marketplace

Content & Integrations

الـ Marketplace هو المكان اللي بتحمّل منه الإمكانيات الجاهزة للمنصة.

مثلاً:

- Integrations.
- Playbooks.
- Scripts.
- Incident Types.
- Classifiers.
- Dashboards.

مثال: عايز تربط XSOAR بـ VirusTotal، تقدر تثبت Integration من الـ Marketplace.

![image](assets/automation-005.jpg)

B. Playbooks

Automation Engine

ده العقل المدبر للـ Automation.

بيحدد:

- إيه الخطوة الأولى؟
- إيه الخطوة اللي بعدها؟
- إمتى يعمل Condition؟
- إمتى يطلب Approval؟
- إمتى ينفذ Response؟

مثال: Malware Investigation Playbook.

![image](assets/automation-006.jpg)

C. Filters & Transformers

مسؤولين عن معالجة البيانات قبل استخدامها في باقي الـ Tasks.

- Filter: اختيار البيانات المطلوبة.
- Transformer: تحويل شكل البيانات أو قيمها.

مثال: استخراج Domain من URL، أو تحويل Timestamp لصيغة مفهومة.

![image](assets/automation-007.jpg)

D. Scripts

بتسمحلك تنفذ Logic مخصص باستخدام Scripts.

مثال:

- حساب Risk Score.
- تحليل JSON.
- استخراج IOCs.
- تنفيذ عمليات معالجة بيانات معقدة.

![image](assets/automation-008.jpg)

E. Integrations

بتربط المنصة بأنظمة خارجية علشان تنفذ أوامر أو تجيب بيانات.

مثال:

- VirusTotal.
- Microsoft Defender.
- Active Directory.
- ServiceNow.
- Firewall.
- Threat Intelligence Platforms.

### الفرق بين الخمسة

| Component | وظيفته |
| --- | --- |
| Marketplace | تحميل وتثبيت المحتوى |
| Playbook | تنظيم خطوات الـ Workflow |
| Filter | اختيار بيانات محددة |
| Transformer | تعديل وتحويل البيانات |
| Script | تنفيذ Logic مخصص |
| Integration | التواصل مع الأنظمة الخارجية |

احفظ الجملة دي للـ Interview:

Playbooks orchestrate the workflow, integrations communicate with external products, scripts execute custom logic, and filters and transformers manipulate the data.

## 4. Playbooks – The Core of Automation

خلينا نتعمق شوية في أهم Component.

الـ Playbook عبارة عن مجموعة Steps متصلة ببعض، وكل Step بتنفذ وظيفة معينة.

![image](assets/automation-009.jpg)

### أنواع الـ Tasks داخل Playbook

| Task Type | الوظيفة | مثال |
| --- | --- | --- |
| Conditional | اتخاذ قرار بناءً على شرط | If Severity = High |
| Automation | تشغيل Script أو Automation | Calculate Risk Score |
| Data Collection | جمع بيانات | Get Endpoint Details |
| Integration | تنفيذ أمر من Integration | Search VirusTotal |
| Manual | طلب تدخل Analyst | Approve Isolation |
| Sub-playbook | تشغيل Playbook آخر | Phishing Investigation |

### مثال عملي: Malware Response Playbook

![image](assets/automation-010.jpg)

لاحظ إن الـ Analyst Approval موجود قبل إجراءات الاحتواء؛ لأن قرار عزل جهاز Production ممكن يؤثر على شغل المؤسسة.

## 5. Filters and Transformers

دي نقطة مهمة جداً في الدرس، وخصوصاً لو هتشتغل على Playbooks.

تخيل إن عندك JSON بالشكل ده:

```txt
{
  "hostname": "HR-PC01",
  "severity": "High",
  "file_hash": "abc123",
  "malicious": true,
  "timestamp": 1794502800
}
```

### A. Filters

الـ Filter بيختار بيانات معينة بناءً على شروط.

مثلاً:

- هات الـ Incidents اللي Severity بتاعتها High.
- هات الـ Files اللي malicious = true.
- هات الـ Endpoints اللي Status بتاعتها Infected.

![image](assets/automation-011.jpg)

مثال منطقي:

```txt
if severity == "High":    continue_investigation()
```

ده مجرد توضيح للفكرة، مش صيغة Filter فعلية داخل المنتج.

### B. Transformers

الـ Transformer بيحول البيانات من شكل لشكل تاني.

أمثلة:

| Input | Transformer | Output |
| --- | --- | --- |
| URL | Extract Domain | example.com |
| Timestamp | Date Conversion | Readable Date |
| String | To Uppercase | HIGH |
| List | Join | A,B,C |

![image](assets/automation-012.jpg)

مثال مهم:

عندك:

```txt
https://malicious-site.com/login
```

عايز تستخرج الـ Domain فقط:

```txt
malicious-site.com
```

هنا استخدمت Transformer لاستخراج جزء من البيانات.

### الفرق الأساسي

- Filter = Which data do I need?
- Transformer = How should I change this data?

## 6. Scripts in Cortex

الـ Scripts بتديك إمكانية تنفيذ عمليات مش متوفرة بشكل جاهز في الـ Tasks.

مثلاً عندك 3 شروط لتحديد Risk Score:

```txt
risk_score = 0if malicious_hash:    risk_score += 50if suspicious_ip:    risk_score += 30if critical_endpoint:    risk_score += 20if risk_score >= 80:    severity = "High"else:    severity = "Medium"
```

الـ Script هنا بيحسب Risk Score بناءً على المعلومات اللي جمعها الـ Playbook.

![image](assets/automation-013.jpg)

ممكن تستخدم Scripts في:

- Data Parsing.
- JSON Manipulation.
- IOC Extraction.
- Risk Calculation.
- Custom Validation.
- Data Enrichment.

معلومة: الـ Scripts والـ Automations في XSOAR بتعتمد على بيئة التنفيذ والإصدار، ومش كل Python library تقدر تستخدمها تلقائياً.

## 7. Why Automation Is Important?

الدرس ذكر 6 فوائد أساسية.

1\. Rapid Case Response

سرعة التعامل مع الـ Security Incidents.

مثال: بمجرد اكتشاف Malware يتم فحص الـ Hash تلقائياً بدلاً من انتظار Analyst.

2\. Consistency

تنفيذ نفس الإجراءات بنفس الترتيب في كل Incident.

مثال: كل Phishing Alert يمر بنفس خطوات التحقيق.

3\. Improved Efficiency

تقليل المهام اليدوية المتكررة.

مثال: جمع IP وHash وHostname تلقائياً.

4\. Scalability

التعامل مع عدد أكبر من الـ Incidents بدون زيادة عدد الـ Analysts بنفس النسبة.

5\. Reduction of Issue Fatigue

تقليل إرهاق الـ Analysts بسبب كثرة الـ Alerts.

مثال: تصنيف الـ Alerts وتحديد أولوياتها تلقائياً.

6\. Resolution / Closure

تسريع حل الـ Incidents وإغلاق الحالات التي تم التأكد من معالجتها.

مهم: مش كل Incident ينفع يتقفل أوتوماتيكياً؛ لازم يكون فيه شروط واضحة للتحقق من نجاح المعالجة.

## Marketplace

## 1. What is Cortex Marketplace?

![image](assets/automation-014.jpg)

الـ Cortex Marketplace هو مكان مركزي بتلاقي فيه Content Packs جاهزة تقدر تستخدمها لإضافة إمكانيات جديدة للمنصة.

بدل ما تبني كل حاجة بنفسك، تقدر تثبت حزمة جاهزة تحتوي مثلاً على:

- Integrations.
- Playbooks.
- Scripts.
- Dashboards.
- Reports.
- Rules.
- Issue Types.
- Fields and Layouts.

مثال عملي:

أنت عندك Cortex وعايز تربطه بـ VirusTotal.

بدل ما تبرمج الاتصال بنفسك، تدخل Marketplace وتبحث عن VirusTotal Integration، وبعد تثبيتها تقدر تستخدمها في الـ Automation حسب المنتج والـ License والـ Configuration.

بمعنى:

![image](assets/automation-015.jpg)

## 2. Lite Experience vs Full Experience

الـ Marketplace بيختلف حسب المنتج اللي بتستخدمه.

Lite Experience

Cortex XDR / Cloud

إدارة المحتوى المثبت والمستخدم بالفعل.

![image](assets/automation-016.jpg)

Full Experience

Cortex XSIAM

استعراض وتثبيت وإدارة Content Packs.

## A. Lite Experience

موجودة في Cortex XDR وCortex Cloud .

بتسمح لك بإدارة المحتوى المثبت بالفعل والمستخدم في الـ Playbooks أو Scripts أو Actions.

مثلاً:

- تشوف الـ Integrations المثبتة.
- تدير Scripts.
- تتابع Playbooks المستخدمة.
- تدير Reports وDashboards المتاحة.

لكن مش هتلاقي تجربة Browse الكاملة لتصفح وتثبيت Content Packs من Marketplace.

## B. Full Experience

موجودة في Cortex XSIAM.

بتوفر لك تجربة أوسع:

- Browse Content Packs.
- Search.
- Install.
- Update.
- Delete.
- Version History.
- Dependencies Management.

يعني عندك تحكم أكبر في دورة حياة الـ Content Packs.

Lite = Manage adopted/installed content.

Full = Browse + Install + Manage content packs.

ملاحظة: مش معنى إنك عندك Cortex XDR إنك هتقدر تستخدم كل خصائص Marketplace الموجودة في XSIAM؛ الإمكانيات بتختلف حسب المنتج والإصدار والترخيص.

## 3. Content Pack Features

دي أهم مكونات الـ Content Pack اللي الدرس بيشرحها.

## 3.1 Integrations

![image](assets/automation-017.jpg)

What is Integration?

الـ Integration هي وسيلة ربط Cortex مع Third-party Products.

يعني بتخلي Cortex يتواصل مع أنظمة خارجية علشان:

- يستقبل Alerts.
- يجمع معلومات.
- ينفذ Commands.
- يرسل Response Actions.

### أمثلة مهمة

| Integration | الاستخدام |
| --- | --- |
| VirusTotal | فحص IP / URL / Hash |
| Microsoft Defender | Endpoint investigation and response |
| Active Directory | User information and account actions |
| ServiceNow | Ticket management |
| Palo Alto Firewall | Network security actions |
| Threat Intelligence | IOC enrichment |

### Integration Types

الدرس ذكر نوعين مهمين:

1\. SOAR Integrations

دي بتستخدم في الـ Automation.

مثلاً عندك Malware Alert، الـ Playbook يطلب من VirusTotal يفحص الـ Hash.

النتيجة ترجع للـ Playbook علشان يكمل التحقيق.

2\. Collection Integrations

دي مسؤولة عن جمع Raw Event Data من مصادر مختلفة.

مثلاً جمع Firewall Events أو Authentication Logs لتحليلها واكتشاف التهديدات.

Integration Workflow

External Product

VirusTotal / Defender / Firewall

Cortex Integration

Data / Commands / Results

الفرق المهم:

- SOAR Integration: تركيزها على تنفيذ عمليات الـ Orchestration والـ Automation.
- Collection Integration: تركيزها على جمع الأحداث والبيانات.

## 3.2 Playbooks and Scripts

![image](assets/automation-018.jpg)

Playbooks

تحدد ترتيب خطوات التحقيق والاستجابة.

![image](assets/automation-019.jpg)

Scripts

تنفذ منطق مخصص وعمليات برمجية.

### Playbooks

الـ Playbook بيشتغل لما Issue يتم استقباله، ويحدد سلسلة من الإجراءات المناسبة لنوع الحالة.

مثال:

Phishing Playbook:

1. Extract Email Sender.
2. Extract URLs.
3. Check URL Reputation.
4. Analyze Attachments.
5. Identify Affected Users.
6. Request Analyst Approval.
7. Remove Malicious Emails إذا كان التكامل يدعم ذلك.

### Scripts

الـ Scripts بتساعدك تنفذ عمليات مخصصة داخل الـ Automation.

مثلاً:

- استخراج IOC من JSON.
- حساب Risk Score.
- تحويل Data.
- تنفيذ Validation.
- تحليل نتائج الـ Threat Intelligence.

الفرق:

Playbook = What should happen and in which order?

Script = How should a specific custom operation be performed?

## 4. Issue Types and Issue Fields

دي نقطة مهمة جداً لفهم إدارة الـ Security Cases.

## 4.1 Issue Types

[Third-Party Integrations Using a Full-Featured XSOAR Server](https://images.openai.com/static-rsc-4/AFLN1oA7To07WFxxZl0NpiyAJ-wlmE4cpSd2sVwL4q7RBr6gf_PO8Ki7LkEZIsR6pVv510B2xghLdCr8-5itH50y0Bh4G4-bfD9jZXL_broavSwjpXzGdelWobaIkxCd6OwwxU2pT09Z2L_l6-05IysALIUREAvDI1oh7l2Dpvo?purpose=inline)

[origin-docs.paloaltonetworks.com](https://origin-docs.paloaltonetworks.com/iot/integration/get-started-with-iot-security-integrations/third-party-integrations-using-a-full-featured-xsoar-server?utm_source=chatgpt.com)

الـ Issue Type بيحدد نوع المشكلة الأمنية اللي دخلت المنصة.

مثلاً:

- Phishing.
- Malware.
- Brute Force.
- Data Exfiltration.
- Suspicious Login.

ليه بنحتاج Issue Types؟

لأن كل نوع Incident محتاج طريقة تحقيق مختلفة.

مثلاً:

| Issue Type | Investigation |
| --- | --- |
| Phishing | Email, URL, Attachment |
| Malware | Hash, Process, Endpoint |
| Brute Force | Source IP, Username, Login Events |
| Data Exfiltration | Network Traffic, Data Transfer |

بمعنى إن Issue Type بيحدد التصنيف ونوع الـ Workflow المناسب.

## 4.2 Issue Fields

![image](assets/automation-020.jpg)

الـ Issue Fields هي البيانات والتفاصيل اللي بتتخزن داخل الـ Issue.

مثلاً عندك Malware Issue:

| Field | Value |
| --- | --- |
| Issue ID | 10025 |
| Hostname | HR-PC01 |
| Username | Ahmed |
| File Hash | abc123 |
| Source IP | 192.168.1.10 |
| Severity | High |
| Status | Investigating |

الـ Fields بتخلي الـ Analyst يقدر يشوف المعلومات المهمة وينفذ Investigation بشكل منظم.

### الفرق بين Issue Type و Issue Field

- Issue Type = نوع المشكلة.
- Issue Field = تفاصيل المشكلة.

مثال:

Malware هو Issue Type.

Hostname وFile Hash وSeverity هي Issue Fields.

## 5. Rules in Marketplace

الـ Rules بتساعد Cortex في تحليل البيانات واكتشاف التهديدات وتنظيم الأحداث.

الدرس ذكر 3 أنواع:

![image](assets/automation-021.jpg)

1\. Correlation Rules

بتربط مجموعة أحداث ببعض علشان تكتشف نشاط مشبوه.

مثال:

- 10 Failed Logins.
- نفس Source IP.
- خلال 5 دقائق.

النتيجة: Potential Brute Force Detection.

![image](assets/automation-022.jpg)

2\. Data Model Rules

بتحدد كيفية تنظيم وتمثيل البيانات في Data Models بحيث تكون قابلة للاستخدام في التحليل والبحث.

مثال: توحيد معلومات Network Events في نموذج موحد.

![image](assets/automation-023.jpg)

3\. Parsing Rules

مسؤولة عن معالجة البيانات الواردة واستخراج الحقول منها وتحسين شكلها.

مثال: استخراج Source IP وDestination IP وUsername من Raw Logs.

## Parsing Rules – بالتفصيل

دي بالذات مهمة جداً لأي شخص شغال SIEM.

تخيل إن الـ Firewall بعت Log بالشكل ده:

```txt
2026-11-12 10:30:00
src=192.168.1.10
dst=8.8.8.8
action=deny
user=mostafa
```

الـ Parsing Rule بتساعد في تحويل البيانات إلى Fields منظمة:

```txt
{
  "source_ip": "192.168.1.10",
  "destination_ip": "8.8.8.8",
  "action": "deny",
  "username": "mostafa"
}
```

![image](assets/automation-024.jpg)

ليه Parsing مهم؟

1. تحسين Data Quality.
2. استخراج المعلومات المهمة.
3. توحيد شكل البيانات.
4. تسهيل عمليات البحث والتحليل.
5. تقليل البيانات غير الضرورية عندما تكون قواعد المعالجة مصممة لذلك.

ملحوظة تقنية: الـ Parsing لا يعني دائماً حذف البيانات أو تقليل حجم التخزين؛ دوره الأساسي هو تفسير وتنظيم البيانات، وأي تقليل في الحجم يعتمد على طريقة المعالجة والاحتفاظ بالبيانات.

### الفرق بين الثلاثة

| Rule | السؤال اللي بتجاوب عليه |
| --- | --- |
| Parsing | إزاي أستخرج وأنظم البيانات؟ |
| Data Model | إزاي أمثل البيانات بشكل موحد؟ |
| Correlation | إزاي أربط الأحداث لاكتشاف هجوم؟ |

## 6. Dashboards and Reports

![image](assets/automation-025.jpg)

Dashboards

عرض البيانات بشكل مرئي وتفاعلي.

![image](assets/automation-026.jpg)

Reports

عرض النتائج والإحصائيات ومشاركتها.

## Dashboards

الـ Dashboard عبارة عن شاشة بتعرض Security Metrics باستخدام Widgets.

مثلاً SOC Dashboard ممكن تحتوي على:

- Total Incidents.
- Critical Incidents.
- Open Alerts.
- Malware Detections.
- Top Attacked Endpoints.
- Top Source IPs.

مثال:

SOC Dashboard – Example

Open Incidents

![image](assets/automation-027.jpg)

Sample dashboard data for learning, not live telemetry.

## Reports

الـ Reports بتساعدك تعرض وتحلل النتائج وتشاركها مع الإدارة أو Security Team.

مثلاً:

- Weekly SOC Report.
- Monthly Incident Report.
- Malware Statistics.
- Incident Response Performance.
- Top Attack Sources.

الفرق:

Dashboard = Monitoring and visualization.

Report = Structured presentation of findings and statistics.

الدرس بيذكر إن Reports مشتقة من Dashboards؛ لكن تفاصيل إنشاء التقارير ومصادر بياناتها ممكن تختلف حسب المنتج والإصدار.

## 7. Content Pack Management

دلوقتي وصلنا لجزء مهم جداً: إزاي تدير Content Packs بعد ما تثبتها؟

الدرس بيشرح 7 عمليات أساسية.

## 7.1 Search and Navigate

![image](assets/automation-028.jpg)

لما تفتح Marketplace في الـ Full Experience هتقدر تبحث عن Content Packs باستخدام:

- Search by name.
- Search by use case.
- Categories.
- Integrations.
- Certified content.
- User-supported content.

مثال: عايز تعمل Phishing Investigation.

تبحث عن Phishing، وهتلاقي محتوى متعلق بالـ Playbooks والـ Integrations والـ Scripts.

Certified vs User-supported:

- Certified: محتوى حاصل على اعتماد أو تحقق من الجهة المقدمة وفق تصنيف Marketplace.
- User-supported: محتوى يعتمد على مساهمات ودعم المجتمع أو المستخدمين.

مش معنى User-supported إنه خطر، لكن محتاج مراجعة وتقييم قبل استخدامه في Production.

## 7.2 Updates

![image](assets/automation-029.jpg)

الـ Content Packs بتصدر لها Updates بصورة دورية.

الـ Updates ممكن تشمل:

- Bug Fixes.
- New Features.
- Security Improvements.
- New Integrations.
- Playbook Enhancements.

نقطة مهمة من الدرس:

التحديثات مش بتتثبت Automatically.

الـ Administrator هو اللي بيقرر إمتى يعمل Update.

والدرس بيذكر إن Marketplace بيتم تحديثه كل ساعتين، وده متعلق بتحديث بيانات الكتالوج وليس تثبيت الحزم على بيئتك تلقائياً.

## 7.3 Version History

![image](assets/automation-030.jpg)

كل Content Pack ليها Version.

مثلاً:

| Version | Description |
| --- | --- |
| 1.0.0 | Initial Release |
| 1.1.0 | New Features |
| 1.2.0 | Bug Fixes |
| 2.0.0 | Major Changes |

الـ Version History بتخليك تشوف:

- Installed Version.
- Previous Versions.
- Available Updates.
- إمكانية Revert لإصدار أقدم حسب الدعم والتوافق.

سيناريو عملي:

أنت عملت Update للـ VirusTotal Content Pack من 1.1 إلى 1.2.

بعد التحديث اكتشفت إن Playbook معين بقى فيه مشكلة.

تقدر تراجع Version History وتدرس إمكانية الرجوع للإصدار السابق.

لكن لازم تتأكد من Dependencies وتأثير الرجوع على باقي المحتوى.

## 7.4 Dependencies

![image](assets/automation-031.jpg)

دي من أهم النقاط اللي لازم تفهمها كويس.

Dependency معناها إن Content Pack محتاجة Component أو Content Pack تانية علشان تشتغل بشكل صحيح.

مثال:

أنت عايز تثبت Phishing Playbook.

الـ Playbook دي ممكن تحتاج:

- Email Integration.
- VirusTotal Integration.
- Common Scripts.
- Other Content Packs.

Dependency Relationship

Phishing Playbook

Email Integration

VirusTotal

Common Scripts

### Mandatory vs Optional Dependencies

| Mandatory | Optional |
| --- | --- |
| ضرورية لعمل المحتوى | ممكن تثبتها أو تتخطاها |
| يتم تضمينها تلقائياً أثناء التثبيت حسب متطلبات الحزمة | يمكن التحكم فيها من Cart |
| عدم وجودها قد يمنع تشغيل المحتوى | تضيف إمكانيات إضافية |

احفظ:

Mandatory = Required.

Optional = Recommended or additional, but not required.

## 7.5 Content Pack Installation

[Unlock Cortex XSOAR for MSSP Security - Palo Alto Networks](https://images.openai.com/static-rsc-4/usUuZ8Y6psZXBorJb37dy5NNnIdKu2PQlKAjp_DDfVlCg9P-RqD6XD12L3EIt7-Vg4ydPacajErcA8_Obu7HkjeD139yCeoNYPMqktvvVEwa7XcVG_rYthcj5en8OA8-G6NnD1QjjAxTtVSpyJEoA3sBosyF5NMznYKC9ZqeryU?purpose=inline)

[paloaltonetworks.com](https://www.paloaltonetworks.com/cortex/cortex-xsoar-mssp?utm_source=chatgpt.com)

خطوات تثبيت Content Pack:

1. افتح Marketplace.
2. ابحث عن الـ Content Pack.
3. افتح تفاصيلها.
4. راجع Description.
5. راجع Dependencies.
6. راجع Version History.
7. راجع Reviews إن وجدت.
8. اختار Install.
9. راجع الـ Cart.
10. وافق على تثبيت الحزمة والمتطلبات.

مثال:

عايز تثبت VirusTotal Integration.

قبل التثبيت راجع:

- هل الـ Pack موثوقة؟
- هل الإصدار متوافق؟
- هل في Dependencies؟
- هل عندك API Key؟
- هل صلاحيات الاتصال متوفرة؟

مهم: تثبيت Integration لا يعني إن الاتصال أصبح جاهزاً. غالباً هتحتاج تعمل Instance Configuration وتضيف API Credentials وتختبر الاتصال.

## 7.6 Deletion

حذف Content Pack عملية حساسة.

لما تحذف Pack، ممكن يتم حذف كل المحتوى المرتبط بيها، بما فيه:

- Playbooks.
- Scripts.
- Integrations.
- Fields.
- Customized Elements.
- Detached Elements.

### مثال

عندك Pack اسمها `Phishing Pack`.

فيها:

- Phishing Playbook.
- Email Scripts.
- Custom Incident Fields.

لو حذفت الـ Pack، ممكن تفقد العناصر دي حتى لو كنت عدلت عليها أو فصلتها عن ارتباطها الأصلي.

Important Warning

قبل الحذف:

1. افحص Dependencies.
2. افحص الـ Playbooks المستخدمة.
3. راجع الـ Customizations.
4. تأكد إن مفيش Production Workflow بيعتمد عليها.
5. اختبر تأثير الحذف في بيئة تجريبية.

## 7.7 Update Content Packs

التحديث معناه الانتقال من إصدار قديم لإصدار أحدث.

مثلاً:

`VirusTotal 1.1.0 → VirusTotal 1.2.0`

الدرس بيذكر إن الـ Customizations بتتم المحافظة عليها ودمجها مع التحديث.

كمان الـ Dependent Content Packs ممكن يتم تحديثها مع الحزمة الأساسية حسب متطلبات التوافق.

لكن خد بالك: الحفاظ على التعديلات لا يضمن عدم حدوث Conflicts أو تغيّر في سلوك الـ Playbooks.

## 7.8 Reverting

![image](assets/automation-032.jpg)

Reverting يعني الرجوع إلى إصدار سابق.

## Playbook

## 1. What is a Playbook?

الـ Playbook هو Automated Workflow بيشغّل مجموعة Tasks بترتيب معين علشان يعمل Investigation وResponse بشكل تلقائي.

مثال: اكتشاف Phishing Email → استخراج URL → فحصه → حظره لو Malicious.

## 2. Playbook Lifecycle

الـ Playbooks بتشتغل في مرحلة Investigation & Response، لكن تصميمها بيبدأ من التخطيط.

| Step | الوظيفة |
| --- | --- |
| 1. Investigation & Response | التحقيق والاستجابة |
| 2. Design Use Case | تحديد السيناريو الأمني |
| 3. Create / Update | إنشاء وتحديث Playbook |
| 4. Issue Handling | تحديد طريقة التعامل مع Issue |
| 5. Logical Flow | ترتيب المهام والشروط |
| 6. Remediation Criteria | تحديد شروط نجاح المعالجة |
| 7. Continuous Improvement | تحسين الـ Playbook باستمرار |

## 3. Types of Playbook Tasks

1\. Manual Task

Human

محتاجة تدخل أو موافقة من Analyst.

مثال: الموافقة على عزل جهاز.

2\. Conditional Task

Decision

بتختبر Condition وتحدد المسار التالي.

مثال: هل الـ IP Malicious؟

3\. Communication Task

Communication

للتواصل مع المستخدم أو الفريق.

مثال: إرسال Email أو Notification.

4\. Automation Task

Automatic

تنفيذ إجراء باستخدام Integration.

مثال: Block IP أو Isolate Endpoint.

## 4. Playbook Components

| Component | وظيفته |
| --- | --- |
| Tasks | تنفيذ الخطوات |
| Conditions | اتخاذ القرارات |
| Automations | تنفيذ الإجراءات تلقائياً |
| Commands | تنفيذ أوامر وعمليات |
| Loops | تكرار الخطوات على عدة عناصر |

Loop Example: عندك 10 URLs، تعمل نفس Reputation Check على كل URL.

## 5. Best Practices

| Practice | الهدف |
| --- | --- |
| Quiet Mode | تقليل الضوضاء والإشعارات غير الضرورية |
| Limit Indicator Extraction | استخراج الـ Indicators المطلوبة فقط |
| Sub-Playbooks | تقسيم الـ Playbook الكبير لأجزاء صغيرة قابلة لإعادة الاستخدام |
| Update Scripts | استخدام أحدث إصدارات Scripts |
| Remove Unused Tasks | حذف المهام غير المستخدمة |

## 6. Remediation Criteria

يعني تحديد الشروط التي تثبت إن المشكلة اتحلت فعلاً.

مثال Malware:

1. حذف Malware.
2. عمل Scan للجهاز.
3. التأكد إن النتيجة Clean.
4. التأكد من عدم وجود نشاط خبيث جديد.
5. بعدها يتم إغلاق الـ Issue.

مهم جداً:

- Remediation Action = تنفيذ الحل.
- Remediation Validation = التأكد من نجاح الحل.
- Issue Closure = إغلاق القضية.

## 7. Practical SOC Scenario

## Phishing Playbook

1

New Phishing Issue

استقبال البلاغ

2

Extract Indicators

استخراج URL وHash

3

Threat Intelligence

فحص الـ Indicators

4

Conditional Task

هل الرابط Malicious؟

5

Automation Task

حظر الرابط إذا كان خبيثاً

6

Communication Task

إبلاغ SOC Team

7

Validate & Close

التأكد من نجاح المعالجة

## 8. Interview Questions

| Question | Short Answer |
| --- | --- |
| What is a Playbook? | An automated security workflow. |
| Manual vs Automation? | Human approval vs automatic execution. |
| What is a Conditional Task? | Evaluates conditions and controls workflow direction. |
| What is a Sub-Playbook? | A reusable smaller workflow. |
| Why use Loops? | To process multiple indicators. |
| What is Remediation Criteria? | Conditions that verify successful remediation. |

احفظ الأربع أنواع دول كويس:

- Manual = Human.
- Conditional = Decision.
- Communication = Notification.
- Automation = Action.

وده ملخص الجزء كله من غير الدخول في تفاصيل تنفيذ كل Task داخل واجهة Cortex

## Playbook Tasks – أنواع المهام

دي أهم جزئية في الدرس.

[Cybersecurity Expert Monitors Multiple Attack Alerts](https://images.openai.com/static-rsc-4/CJOppYeypweLiFfMPE_BVRwY09M8OWqcq8Xgvm4bBbI-dSrtwiYzEpbvdIF5vliFolRaVWPcaVd2sutN6pjMyvCb7he_JsH6k6BV1VWri6sUXaYi7LCCcZdArJsN5wAgyR37ma-tRk5u5mIpeYkYk7uAiCYBWiwZRYoV-t6-cJ5yPKvrf6X9CKkl5m1nbfm3?purpose=inline)

A. Manual Task

محتاجة تدخل بشري من Analyst.

مثال: الموافقة على عزل Endpoint.

[Flowchart Symbols: Included Shapes \| ShapeChef](https://images.openai.com/static-rsc-4/YSkeRhn3Xww27JNFG_mLRVLx0c3bwzh1FtW1kG5ND5sv5JQksgA4-eBWB0tMxRln1SgLQafGmmBrT2OPo5eqoceWUs02JAMOOKQCupXKdGdzoL2yZyTDOsvt-Si-mZHwJBCfnLBLBFnv-ctSyUb5Sc9fnQ_qr_uIluBWqqjoxbY?purpose=inline)

B. Conditional Task

بتختبر شرط وتحدد الخطوة التالية.

مثال: هل الـ IP Malicious؟

[vector illustration design of notification message on laptop.](https://images.openai.com/static-rsc-4/k1T1dvCzpQvH1aQHBjmn-PFwaY3Ku6YwLpNfwrOS_AWoqWta5miNM0LQ_axBQqn-Fo4OyTvhC_vR8GyCCVlJEc2l2Kreo_dc8oixT--r7Ce54BaD2Li2xk-eYz3ksnmTdRQ5_GOqxifibi4dMI7z8PJvud9Yc1jl7S_M5gEZ8or4y2sMDfvuo7taxJ0uON2v?purpose=inline)

C. Communication Task

للتواصل مع المستخدم أو فريق SOC.

مثال: إرسال Email أو Notification.

[Automate Network Security with Cortex - Palo Alto Networks](https://images.openai.com/static-rsc-4/TNgtBfRjH0fOaEuriKd66I8fpjRg6zlWaVP6nn4Fuc1n7OrE2Pm8MxGoNOvTrmj4-sHJ1cOSGrdI0QxqZu7aEMY2THjxTf8O069F_ZyaUYZwkmN_sacFxzS0X2eHnPEcPO5c9L-_ELR2tu9eqpPvGOdRqwvxNA2R-zfp0iYuV44?purpose=inline)

D. Automation Task

تنفيذ إجراء تلقائي باستخدام Integrations.

مثال: Block IP أو Isolate Endpoint.

احفظ الفرق:

- Manual = Human.
- Conditional = Decision.
- Communication = Notification.
- Automation = Action.

## 4. Playbook Components

| Component | الوظيفة |
| --- | --- |
| Tasks | الخطوات التنفيذية |
| Conditions | اتخاذ القرارات |
| Automations | تشغيل إجراءات تلقائية |
| Commands | تنفيذ أوامر أو عمليات |
| Loops | تكرار الخطوات على عدة عناصر |

### مثال على Loop

لو عندك Email يحتوي على 5 URLs، بدل ما تعمل 5 خطوات منفصلة، تعمل Loop يفحص كل URL بنفس الطريقة.

[Web Crawling With Python \| HasData](https://images.openai.com/static-rsc-4/ANyF3-9t_89GhzppDr-PuprrZFv71qxfE_bw2T2itMOhGUbkyR6OUQGB-HLrHbYGuRpYzd_l77YYkMD8onuoDSnYNo2RL6vV8xIDofBuCl1gNReTA947hTKnFGrwKgI7s2O8ohvIb9K2ywhitYC1JsRrnHfKxj_5BNEb9sPx1Es?purpose=inline)

[hasdata.com](https://hasdata.com/blog/web-crawling-with-python?utm_source=chatgpt.com)

## 5. Best Practices

| Best Practice | الهدف |
| --- | --- |
| Quiet Mode | تقليل الـ Notifications والضوضاء غير الضرورية |
| Limit Indicator Extraction | استخراج الـ Indicators المطلوبة فقط |
| Sub-Playbooks | تقسيم Workflow كبير إلى أجزاء صغيرة |
| Update Scripts | تحديث الـ Scripts باستمرار |
| Remove Unused Tasks | حذف المهام غير المستخدمة |

Sub-Playbook مثال:

بدل Playbook واحد ضخم، نقسمه إلى:

- IOC Extraction.
- Threat Intelligence.
- Endpoint Response.
- Notification.

وده بيخلي الإدارة والصيانة أسهل.

## 6. Remediation Criteria

دي نقطة مهمة جداً في الـ SOC.

معناها: إزاي أتأكد إن المشكلة اتحلت بالفعل؟

مثال Malware Incident:

Remediation Validation

Malware Removed

Endpoint Scan is Clean

No New Malicious Activity

Ready to Close

بعد التأكد من نجاح المعالجة، يمكن إغلاق الـ Issue وفق سياسة المؤسسة.

الفرق بين المصطلحات:

- Remediation Action = تنفيذ الحل.
- Validation = التأكد من نجاحه.
- Closure = إغلاق الـ Issue.

## 7. Practical Scenario – Phishing

[Leverage Threat Intelligence with Cortex - Palo Alto Networks](https://images.openai.com/static-rsc-4/SmriVmfY2GExdtOZYhEWCP-VRISgiodwDvT9qSxzQ3ypGxXkux5AvzN6vCi5NTc5EBEFF9-OCuEtmTWeQn07h1UbNnUaZ-pTkDZ_6q7cdeK_gCQGODfQifr9-VdTndYroIRCPsdUuSBfx3RzQGTnQux7L2myw3LuxxmsFv70N1w?purpose=inline)

[paloaltonetworks.ca](https://www.paloaltonetworks.ca/cortex/threat-intelligence?utm_source=chatgpt.com)

خلينا نربط كل اللي فات في سيناريو واحد:

1. Trigger: وصول Phishing Issue.
2. Extract: استخراج URL وHash.
3. Enrichment: فحص الـ URL في Threat Intelligence.
4. Condition: هل الرابط Malicious؟
5. Automation: حظر الرابط من خلال Integration مناسبة.
6. Communication: إخطار SOC Team.
7. Validation: التأكد من نجاح المعالجة.
8. Close: إغلاق الـ Issue بعد استيفاء الشروط.

## Scripts

## Cortex Scripts

الدرس ده بيشرح الـ Scripts داخل Cortex، وإزاي نستخدمها لتنفيذ عمليات مخصصة داخل الـ Investigation والـ Automation.

أهم حاجة تفهمها:

- Playbook: بينظم خطوات الـ Workflow.
- Script: بينفذ منطق أو عملية محددة داخل الـ Workflow.

مثلاً: الـ Playbook يستقبل Phishing Incident، والـ Script يستخرج الـ URLs والـ Hashes من بيانات الرسالة.

## 1. What are Scripts in Cortex?

الـ Scripts عبارة عن أكواد برمجية بتنفذ Actions محددة باستخدام Commands، وبتقدر تتعامل مع APIs الخاصة بـ Cortex.

مكانها في الواجهة حسب الدرس:

`Investigation & Response → Automation → Scripts`

اللغات المدعومة في المادة:

- JavaScript
- Python
- PowerShell

### استخدامات Scripts

1. استخراج Indicators مثل IP وURL وFile Hash.
2. تحليل بيانات الـ Issue.
3. التعامل مع Investigations.
4. قراءة وإضافة بيانات في War Room.
5. تنفيذ عمليات مخصصة داخل Playbooks.

Script Execution – Example

Playbook

Phishing Investigation

Script

Extract Indicators

IP

URL

Hash

Script Output

Results returned to the Playbook

## 2. Script Management

الجزء ده مهم جداً؛ لأن Scripts ممكن تكون جاية من Marketplace Content Packs.

### Attached vs Detached

Attached Script

لما تثبت Content Pack من Marketplace، الـ Script بتكون Attached افتراضياً.

- مرتبطة بالـ Content Pack.
- لا يمكنك تعديل النسخة المرتبطة مباشرةً وفق الدرس.
- يمكنها الاستفادة من تحديثات الـ Content Pack.

Detached Script

لو عايز تعدل Script جاية من Marketplace، ممكن تعمل Detach.

- تصبح مستقلة عن الـ Content Pack.
- تقدر تعدلها.
- لن تستقبل تحديثات الـ Content Pack الأصلية تلقائياً.

| Attached | Detached |
| --- | --- |
| مرتبطة بالـ Content Pack | مستقلة عنه |
| غير قابلة للتعديل مباشرة | قابلة للتعديل |
| تستفيد من تحديثات الحزمة | لا تستقبل تحديثاتها تلقائياً |

مهم: فيه اختيار تاني وهو Duplicate، يعني تعمل نسخة مستقلة وتعدل عليها مع الاحتفاظ بالنسخة الأصلية.

### Enable / Disable

تقدر تعمل Enable أو Disable للـ Script من Settings.

- Enable: السماح باستخدامها.
- Disable: تعطيلها.

## Work Plan

الـ Work Plan هو المكان اللي بتتابع منه تنفيذ الـ Playbook المرتبط بالـ Case أو Issue، وبتشوف كل Task وصلت لفين، وإيه اللي اتنفذ وإيه اللي محتاج تدخل منك.

بمعنى أبسط:

- Playbook: بيحدد خطوات العمل (Workflow).
- Work Plan: بيعرض خطوات الـ Playbook أثناء تنفيذها على Case معينة، وبيوثّق حالة كل خطوة.

## 1. Work Plan Overview

![image](assets/automation-033.jpg)

لما تدخل:

`Cases & Issues → Cases → Select Case → Overview → Automation`

هتلاقي الـ Playbooks المرتبطة بالـ Case.

ممكن تشوف 3 حالات أساسية:

| الحالة | معناها |
| --- | --- |
| Completed | الـ Playbook أو المهمة خلصت |
| Pending Action | مستنية تدخل أو موافقة |
| Failed | حصل خطأ أثناء التنفيذ |

كمان النظام ممكن يقترح عليك Playbooks مناسبة للـ Case.

## 2. Viewing Work Plan

لما تضغط على Playbook من قسم Automation، هيفتح لك Work Plan View.

![image](assets/automation-034.jpg)

هتقدر تتابع:

- Tasks الموجودة في الـ Playbook.
- حالة كل Task.
- الـ Inputs والـ Outputs.
- المهام اللي محتاجة Manual Action.
- المهام اللي فشلت أو اكتملت.

مثال SOC: Phishing Incident

1. Collect email details.
2. Extract URLs and attachments.
3. Analyze URLs.
4. Check sender reputation.
5. Block malicious URL.
6. Notify security team.

الـ Work Plan بيسجل حالة كل خطوة ونتيجتها.

## 3. Work Plan Options

### Change the Playbook

لو اكتشفت إن الـ Playbook الحالي مش مناسب للـ Case، تقدر تختار Playbook تاني من قائمة الـ Playbooks.

Important

تغيير الـ Playbook يؤدي إلى حذف كل الـ Completed Tasks، والعملية لا يمكن التراجع عنها (Cannot be undone).

مثال:

عندك Case خاصة بـ Malware، لكن تم تشغيل Phishing Playbook بالخطأ. تقدر تغيّره إلى Malware Investigation Playbook، لكن المهام المكتملة السابقة هتتم إزالتها.

## 4. Playbook Management

ده الجزء الخاص بإدارة وتحسين الـ Playbooks.

### A. Sub-Playbook Loops

![image](assets/automation-035.jpg)

الـ Sub-Playbook هو Playbook صغير بيتم استدعاؤه من Parent Playbook.

أما الـ Loop فهو تكرار تشغيل الـ Sub-Playbook على مجموعة من العناصر.

مثال SOC:

عندك Email يحتوي على 5 URLs مشبوهة.

بدل ما تعمل 5 خطوات منفصلة، تعمل Sub-Playbook اسمه `URL Analysis` وتخليه يشتغل على كل URL.

![image](assets/automation-036.jpg)

Loop Exit Conditions:

- For Each Input: يكرر التنفيذ على كل عنصر موجود في الـ Input.
- Built-in: يستخدم آلية Loop داخلية حسب إعدادات الـ Playbook.

### B. Playbook Polling

![image](assets/automation-037.jpg)

Polling معناه إن الـ Playbook يتابع حالة عملية أو Task بشكل دوري، بدل ما ينتظر بدون متابعة.

مثال:

- Playbook يرسل File إلى Sandbox.
- ينتظر نتيجة التحليل.
- يعمل Polling لمعرفة هل التحليل انتهى.
- لما النتيجة تظهر، يكمل خطوات التحقيق.

### C. Playbook Debugger

![image](assets/automation-038.jpg)

أداة لاختبار وتتبع تنفيذ الـ Playbook واكتشاف الأخطاء.

تساعدك تعرف:

- أي Task فشلت؟
- إيه قيمة الـ Input؟
- إيه الـ Output؟
- هل الـ Condition اشتغلت صح؟
- هل الـ Script رجّع Error؟

مثال: Script متوقع منه يرجع `Malicious` لكنه رجّع `Null`، فتستخدم Debugger لمعرفة سبب المشكلة.

### D. Issue Field Management

![image](assets/automation-039.jpg)

الـ Issue Fields هي الحقول التي تخزن معلومات عن الـ Issue.

مثلاً:

| Field | Example |
| --- | --- |
| Severity | High |
| Malware Family | Emotet |
| Source IP | 192.168.1.10 |
| Analyst | SOC Analyst |
| Verdict | Malicious |

تقدر تستخدم هذه الحقول لتخزين نتائج الـ Playbook وتحديث بيانات الـ Issue، بحيث تكون المعلومات متاحة أثناء التحقيق

## Playbook Tasks

## What Are Playbook Tasks?

الـ Task هي أصغر وحدة تنفيذ داخل الـ Playbook، وكل Task مسؤولة عن خطوة معينة في الـ Workflow.

مثلاً لو عندك Phishing Incident، الـ Playbook ممكن يتكون من:

1. Collect Email Information.
2. Extract URLs.
3. Analyze URLs.
4. Check Threat Intelligence.
5. Decide if the URL is malicious.
6. Block URL.
7. Notify SOC Team.

كل خطوة من دول تعتبر Task.

![image](assets/automation-040.jpg)

### أنواع الـ Tasks الأساسية

| Task Type | الوظيفة |
| --- | --- |
| Standard Task | تنفيذ Action أو Script |
| Conditional Task | اتخاذ قرار بناءً على Condition |
| Data Collection | جمع معلومات من خلال أسئلة |
| Section Header | تنظيم وتقسيم الـ Playbook |

## 2. Creating a Playbook Task

![image](assets/automation-041.jpg)

عشان تعمل Task جديدة:

![image](assets/automation-042.jpg)

اتبع الخطوات:

1. افتح `Investigation & Response`.
2. اختار `Automations`.
3. افتح `Playbooks`.
4. اعمل Create أو اختار Playbook موجود.
5. اضغط `Blank Task` من Task Library.
6. اختار Task Type.
7. اختار Script المناسب.
8. اضغط Save.

ملاحظة: الـ Script هو اللي بينفذ الـ Action في الـ Automated Task، بينما الـ Task بتحدد مكان وطريقة تنفيذ الخطوة داخل الـ Workflow.

## 3. Task Execution and Management

![image](assets/automation-043.jpg)

في Cortex، الـ Playbooks ممكن تشتغل تلقائياً عند استقبال Cases حسب إعدادات الـ Automation والـ Playbook.

تقدر تديرها من مكانين:

- Playbooks Page: إنشاء وتعديل وإدارة الـ Playbooks.
- Work Plan: متابعة تنفيذ الـ Tasks على Case أو Issue محددة.

ومن إعدادات الـ Playbook تقدر تتحكم في:

- Name: اسم الـ Playbook.
- Editing Permissions: مين يقدر يعدل.
- Quiet Mode: تقليل الإشعارات والـ Noise أثناء التنفيذ.
- Search: البحث عن Playbooks باستخدام Free Text Search.

1. Metadata
2. Version Control

الاتنين مهمين في الـ Troubleshooting وإدارة التغييرات على الـ Playbooks.

## 1. Metadata

![image](assets/automation-044.jpg)

### يعني إيه Playbook Metadata؟

الـ Metadata هي معلومات تفصيلية عن الـ Playbook والـ Tasks اللي اتنفذت داخله.

بتساعدك تفهم:

- الـ Inputs اللي دخلت لكل Task.
- الـ Outputs اللي رجعت من كل Task.
- حجم البيانات المخزنة (Storage Usage).
- أنواع الـ Tasks الموجودة.
- معلومات تساعد في تحليل مشاكل الأداء (Performance Issues).

## 2.Version Control

### يعني إيه Version Control؟

هي ميزة بتسمح لك تحتفظ بإصدارات مختلفة من نفس الـ Playbook، مع إضافة Comments توضح التعديلات اللي حصلت.

بدل ما تعدل Playbook وتخسر النسخة القديمة، تقدر تحفظ نسخة جديدة وترجع لنسخة سابقة عند الحاجة.

![image](assets/automation-045.jpg)

### مثال عملي

عندك Playbook اسمه `Phishing Investigation`.

Phishing Investigation – Version History

1. Version 1.0
   

   Initial
   

   

   Basic email investigation and URL extraction.
   

2. Version 2.0
   

   Added VirusTotal reputation checking.
   

3. Version 3.0
   

   Added automatic URL blocking and analyst notification.
   

## 4. Task Types and Fields

كل Task Type ممكن يكون ليه إعدادات وحقول مختلفة.

![image](assets/automation-046.jpg)

أهم الحقول:

| Field | وظيفته |
| --- | --- |
| Manual Task Settings | إعدادات المهام التي تحتاج Analyst |
| Advanced Settings | إعدادات متقدمة للتنفيذ |
| Details | وصف المهمة وتعليماتها |
| Timers | التحكم في الوقت والانتظار |
| Error Handling | تحديد التصرف عند حدوث خطأ |
| Timing | تحديد توقيت تنفيذ المهمة |

مثال:

لو عندك Task بتعمل Malware Analysis، ممكن تضبط Timeout بحيث لو التحليل استغرق وقتاً أطول من المسموح، يتم التعامل مع الخطأ بدلاً من تعليق الـ Workflow.

## 5. Authentication for Communication Tasks

دي نقطة مهمة.

الـ Communication Task بتستخدم للتواصل مع أشخاص خارج أو داخل المؤسسة، مثلاً إرسال Form لشخص عشان يجمع معلومات أثناء التحقيق.

لو الشخص External User، ممكن تحتاج Authentication باستخدام SSO (Single Sign-On).

![image](assets/automation-047.jpg)

![image](assets/automation-048.jpg)

بيتم إعداد التكامل مع Identity Provider مثل Okta.

أهم Parameters:

| Parameter | وظيفته |
| --- | --- |
| Single Sign-On URL | عنوان تسجيل الدخول الخاص بالتطبيق |
| Audience URI | يحدد الجهة المستهدفة داخل SSO |
| IdP SSO URL | عنوان تسجيل الدخول الخاص بالـ Identity Provider |

مثال SOC:

حصل Incident متعلق بموظف، والـ SOC محتاج يسأله عن Email مشبوه. ممكن يبعت له Communication Form، والموظف يسجل الدخول باستخدام SSO قبل ما يجاوب.

## 6. Task Icons and Colors

مهم جداً للامتحان

. لازم تحفظ شكل كل Icon والوظيفة بتاعته.

![image](assets/automation-049.jpg)

## أنواع الـ Icons

1\. Standard Automated Task

![image](assets/automation-050.jpg)

تظهر كلمة Script تحت الـ Task.

بتنفيذ تلقائي بدون تدخل Analyst.

2\. Manual Task

![image](assets/automation-051.jpg)

Blue Arrow فقط.

الـ Analyst هو اللي ينفذ المهمة ويعمل Mark as Completed.

3\. Conditional Task

![image](assets/automation-052.jpg)

White Diamond on Violet Square.

بتعمل Decision بناءً على Condition.

4\. Data Collection

![image](assets/automation-053.jpg)

White Speech Bubble on Aqua Square.

بتجمع معلومات من خلال Multi-question Survey.

5\. Completed Task

![image](assets/automation-054.jpg)

Green Square.

المهمة اكتملت، والـ White Icon بيوضح نوعها.

6\. Pending Manual Task

![image](assets/automation-055.jpg)

White Arrow on Orange Square.

مستنية تدخل الـ Analyst عشان يكملها.

7\. Failed Task

![image](assets/automation-056.jpg)

Small Red Triangle.

المهمة فشلت وتحتاج Investigation وTroubleshooting.

8\. Sub-Playbook Task

![image](assets/automation-057.jpg)

Playbook icon inside a square.

معناها إن الـ Task بتستدعي Playbook آخر داخل Parent Playbook.

## Playbook Task Actions

الجزء ده مهم في Cortex XSIAM لأنه بيشرح إزاي الـ SOC Analyst يتحكم في الـ Tasks أثناء تنفيذ الـ Playbook من خلال Task Details.

عندك 6 Actions أساسية:

## 1. Add Comment

![image](assets/automation-058.jpg)

بتسمح لك تضيف Comment أو ملاحظة على أي Task.

- متاحة في جميع أنواع الـ Tasks.
- بتستخدم لتوثيق نتائج التحقيق.
- بتساعد باقي الـ Analysts يفهموا اللي حصل.

## 2. Default Assignee

![image](assets/automation-059.jpg)

بتحدد الشخص المسؤول عن تنفيذ الـ Task.

تقدر تختار:

- SOC Analyst.
- Incident Responder.
- Team Member.

مثال:

عندك Task اسمها `Investigate Malware`.

تقدر تعيّنها للـ Malware Analyst بدلاً من تركها بدون مسؤول.

الفائدة: تحديد المسؤوليات ومنع ضياع المهام.

## 3. Set Reminder At

![image](assets/automation-060.jpg)

بتحدد Reminder عشان تفكّرك بإكمال الـ Task في وقت معين.

مثال:

عندك Task اسمها:

`Wait for User Confirmation`

تقدر تضبط Reminder بعد ساعة لمتابعة رد المستخدم.

الفائدة: منع نسيان المهام ومتابعة الـ Incident في الوقت المناسب.

## 4. Mark Completed

![image](assets/automation-061.jpg)

![](assets/automation-ext-010.jpg)

بتغيّر حالة الـ Task إلى Completed، وبيظهر Green Check Mark.

تُستخدم مع:

- Manual Tasks.
- Tasks التي تحتوي على Errors، عندما تكون قررت إنهاءها أو تجاوزها.

Important

Mark Completed مش معناها إن الـ Script نجح أو إن المشكلة اتحلت بالضرورة؛ هي بتغيّر حالة المهمة إلى Completed.

مثال:

الـ Playbook طلب منك:

`Review suspicious login activity`

بعد ما تراجع الـ Logs وتوثّق النتيجة، تضغط Mark Completed.

ولو Task فشلت، لازم تفحص الخطأ قبل ما تعتبرها مكتملة.

## 5. Reopen Task

![image](assets/automation-062.jpg)

![](assets/automation-ext-011.jpg)

بتسمح لك تفتح Task سبق واتعمل لها Completed، عشان تنفذها أو تراجعها مرة تانية.

مثال SOC:

- عملت Investigation على Malware.
- ضغطت Mark Completed.
- بعد كده ظهرت معلومات جديدة إن Malware انتشر على جهاز تاني.
- تحتاج ترجع للـ Task وتراجع التحقيق.

هنا تستخدم Reopen Task.

الفائدة: إعادة مراجعة المهام المكتملة عند ظهور معلومات جديدة أو عند الحاجة إلى Troubleshooting.

## 6. Open Sub-Playbook

![image](assets/automation-063.jpg)

![](assets/automation-ext-012.jpg)

## Playbook Tasks Types

## Playbook Task Types 
الـ Playbook بيتكوّن من Tasks، وكل Task ليها وظيفة مختلفة: تنفيذ Action، اتخاذ قرار، جمع معلومات، أو تنظيم خطوات التحقيق.

## 1. Standard Task
![image](assets/automation-064.jpg)

الـ **Standard Task** بتستخدم لتنفيذ إجراءات سواء Manual أو Automated.

عندنا نوعين:

**A. Manual Standard Task**

مهمة محتاجة تدخل من الـ Analyst.

أمثلة:

- Create a Case.
- Escalate an existing Case.
- Review suspicious activity.
- Approve device isolation.

**B. Automated Standard Task**

مهمة بتتنفذ باستخدام Script موجود في النظام.

أمثلة:

- Assign analyst to case.
- Enrich Indicators.
- Retrieve IP reputation.
- Collect endpoint information.

مثال SOC:

عندك Suspicious IP، الـ Playbook يشغّل Script يعمل Lookup على Threat Intelligence ويجيب الـ Reputation تلقائياً.

Exam Tip

Standard = Manual Actions + Automated Scripts.

## 2. Conditional Task
[Create a Conditional Task \| Cortex XSOAR](https://images.openai.com/static-rsc-4/2lzjyj15OwhrhaiaoMzgO78cRBGYR9VZdhV7Q0mIFfM9vsLqACwi34TOnjCkpcQTkHxXHdZMCJWfYP40YDo_4iIQZfR5YluLbF7VwrqXmG8MPuc4bPHEuWy_h4GBlFbaMhpmWsYxlDf2L-2ZqzAlbiQIWk8wG28v4t_TQHvXKZU?purpose=inline)

[xsoar.pan.dev](https://xsoar.pan.dev/docs/playbooks/playbooks-create-conditional-task?utm_source=chatgpt.com)

![image](assets/automation-065.jpg)

الـ **Conditional Task** بتستخدم لاتخاذ قرار داخل الـ Workflow، وبتعمل Decision Tree بناءً على شرط معين.

![image](assets/automation-066.jpg)

مثلاً:

هل الـ Case Severity تساوي High؟

![image](assets/automation-067.jpg)

ممكن تستخدمها أيضاً للتأكد من:

- هل Integration متاحة؟
- هل Integration Enabled؟
- هل الـ Indicator Malicious؟
- هل الـ Case Severity High؟

**مثال آخر:**

لو VirusTotal رجّع Malicious، كمل خطوات الـ Remediation. لو Clean، كمل التحقيق بدون عزل الجهاز.

## 3. Data Collection Task
![image](assets/automation-068.jpg)

الـ **Data Collection Task** بتستخدم لجمع معلومات من المستخدمين عن طريق Survey أو Form يحتوي على مجموعة أسئلة.

الـ Survey بيكون مستضاف على External Site، وطبقاً للمادة المرسلة، لا يتطلب Authentication، وبالتالي المستلم يقدر يرد بدون تسجيل دخول.

![image](assets/automation-069.jpg)

### مثال SOC
وصل Email مشبوه لموظف، والـ SOC محتاج يعرف:

- هل فتحت الـ Email؟
- هل ضغطت على الرابط؟
- هل أدخلت Username أو Password؟
- هل حمّلت أي Attachment؟

تقدر تبعت له Survey بالأسئلة دي.

بعد ما المستخدم يجاوب، الإجابات بتتحول إلى **Inputs** للـ Tasks التالية في الـ Playbook.

ده مثال توضيحي للتدريب، مش Survey متصل فعلياً بـ Cortex.

**Exam Tip:**

Data Collection = Survey + User Interaction + Answers as Inputs to Subsequent Tasks.

## 4. Section Header
![image](assets/automation-070.jpg)

الـ **Section Header** وظيفتها تنظيم الـ Playbook وتقسيمه إلى أجزاء واضحة.

![image](assets/automation-071.jpg)

مش هدفها تنفيذ Script أو اتخاذ قرار.

مثلاً Playbook خاص بـ Malware Investigation:

![image](assets/automation-072.jpg)

**Exam Tip:**

Section Header = Organize and Group Related Tasks.

## 5. مقارنة الأنواع الأربعة
| Task Type | الوظيفة الأساسية | مثال |
| --- | --- | --- |
| Standard | تنفيذ إجراء Manual أو Automated | Enrich IP |
| Conditional | اتخاذ قرار | Severity High? |
| Data Collection | جمع معلومات من المستخدم | Phishing Survey |
| Section Header | تنظيم الـ Workflow | Investigation Section |

## Inputs and Outputs

## 1. Inputs and Outputs
أول حاجة لازم تفهمها إن الـ Playbook عبارة عن مجموعة Tasks مرتبطة ببعض عن طريق البيانات.

**Data Flow داخل Playbook**

![image](assets/automation-073.jpg)

## A. Playbook Inputs
![image](assets/automation-074.jpg)

الـ Input هو البيانات اللي الـ Task محتاجاها علشان تنفذ شغلها.

مصادر الـ Inputs ممكن تكون:

- **Issue / Case:** بيانات موجودة بالفعل في الـ Case.
- **Integration:** بيانات جاية من أدوات متصلة بالمنصة.
- **Previous Task:** نتائج Task سابقة.

مثال:

عندك Phishing Case، والـ Case فيها:

```txt
Username: mostafa
Email: mostafa@company.com
Source IP: 192.168.1.10
Severity: High
```

ممكن تعمل Task تستخدم الـ Username كـ Input وتطلب بيانات المستخدم من Active Directory.

مثلاً:

```txt
!ad-get-user name="mostafa"
```

الـ Active Directory Integration هترجع بيانات المستخدم، زي:

- Display Name
- Email
- Department
- Manager
- Account Status

هنا الـ Username كان Input، وبيانات المستخدم اللي رجعت تعتبر Output.

## B. Playbook Outputs
![image](assets/automation-075.jpg)

الـ Output هو البيانات اللي بتنتج بعد تنفيذ Task.

مثلاً عندك Task بتعمل Endpoint Investigation وترجع:

```txt
{
  "hostname": "WS-001",
  "ip": "192.168.1.50",
  "mac": "00:1A:2B:3C:4D:5E"
}
```

النتيجة دي ممكن تستخدمها في Task تانية علشان:

1. تعمل Endpoint Enrichment.
2. تجيب معلومات الجهاز من EDR.
3. تعمل Isolate للجهاز لو ثبت إنه Compromised.

**مهم جداً:** Output من Task ممكن يتحول إلى Input في Task تانية.

وده أساس الـ Data Flow في Playbooks.

## 2. Task Cheatsheet
دي من أهم الأدوات اللي هتستخدمها وأنت بتبني Playbooks.

**Task Cheatsheet** بتساعدك تختار Context Fields الموجودة بالفعل في النظام، بدل ما تكتب أسماء المتغيرات بنفسك.

![image](assets/automation-076.jpg)

### إزاي تستخدمها؟
1. افتح الـ Playbook.
2. اختار الـ Task اللي بتعملها.
3. افتح إعدادات الـ Task Input.
4. اضغط على أيقونة `{ }`.
5. افتح Cheatsheet.
6. اختار الـ Field المطلوب.

مثلاً عايز تستخدم Severity الموجودة في الـ Case.

بدل ما تكتب Context Key بنفسك، تختارها من Cheatsheet.

مثال على Context Paths:

```txt
incident.severity
incident.name
incident.id
incident.owner
```

ومثال على بيانات Indicators:

```txt
IP
Domain
URL
File
```

*ملحوظة:* أسماء الـ Context Paths الفعلية بتختلف حسب الـ Product Version والـ Integration والـ Task.

### ليه Cheatsheet مهمة؟
- تقلل أخطاء كتابة Context Keys.
- تساعدك تعرف البيانات المتاحة.
- تسهّل ربط Outputs بالـ Inputs.
- تسرّع تصميم الـ Playbook.

![image](assets/automation-077.jpg)

## 3. Indicator Extraction
دي نقطة مهمة جداً في SOC Automation.

**Indicator Extraction** معناها إن Cortex تستخرج الـ Indicators من النصوص والبيانات الموجودة في الـ Case أو War Room أو نتائج الـ Tasks.

مثلاً وصل لك Phishing Email فيه:

```txt
Subject: Urgent Account Verification

Click here:
http://malicious-example.com/login

Sender IP: 185.199.110.153

Attachment: invoice.exe
```

المنصة ممكن تستخرج:

| Indicator | Type |
| --- | --- |
| malicious-example.com | Domain |
| 185.199.110.153 | IP |
| [http://malicious-example.com/login](http://malicious-example.com/login?utm_source=chatgpt.com) | URL |
| invoice.exe | File |

بعد استخراجها تقدر تعمل Enrichment باستخدام Threat Intelligence Integration.

## Indicator Extraction Modes
عندك 3 Modes:

**1. None**

No extraction

مش هيتم استخراج Indicators تلقائياً.

تستخدمها لما تكون مش محتاج استخراج Indicators من نتيجة الـ Task.

**2. Inline**

Synchronous

استخراج الـ Indicators بيحصل بشكل مباشر ومتزامن مع تنفيذ العملية.

يعني الـ Task تستنى عملية الاستخراج ضمن تنفيذها قبل ما تكمل.

**3. Out-of-Band**

Asynchronous

استخراج الـ Indicators بيتم بشكل غير متزامن، والـ Task مش مضطرة تستنى اكتمال الاستخراج بنفس طريقة Inline.

مفيد لتقليل تأثير الاستخراج على سير تنفيذ الـ Playbook.

### الفرق بينهم في مثال
عندك Task بتعمل تحليل Email:

- None: مش هتستخرج URLs أو IPs تلقائياً.
- Inline: تستخرج Indicators بشكل متزامن.
- Out-of-Band: تبدأ عملية الاستخراج بشكل غير متزامن.

## Indicator Extractor Defaults
الجدول ده مهم في الامتحان:

| Component | Default Mode |
| --- | --- |
| Case Creation | Inline |
| Case Field Change | Out-of-Band |
| Tasks | None |
| Manual / CLI | Out-of-Band |

خلينا نفهم كل واحدة:

**Case Creation – Inline**

لما Case جديدة تتعمل، النظام يستخرج Indicators من الـ Associated Fields.

**Case Field Change – Out-of-Band**

لو حصل تغيير في Field داخل Case، يبدأ استخراج Indicators بشكل غير متزامن.

**Tasks – None**

نتائج الـ Tasks مش بيتم استخراج Indicators منها تلقائياً بشكل افتراضي.

**Manual – Out-of-Band**

لما تشغل Commands من CLI، الافتراضي بيكون Out-of-Band.

تقدر تغير الإعدادات حسب الـ Case Type أو Task أو Command.

## Indicator Extraction Commands
في الدرس ظهر 3 Commands مهمة:

| Command | الاستخدام |
| --- | --- |
| `extractIndicators` | استخراج Indicators من البيانات |
| `!ip` | التعامل مع IP Indicator |
| `enrichIndicators` | عمل Enrichment للـ Indicators |

مثال:

```txt
!extractIndicators
```

وبعد استخراج الـ Indicators:

```txt
!enrichIndicators
```

الفكرة إنك تستخرج الـ IOCs الأول، وبعد كده تعمل عليها Enrichment.

### مثال SOC عملي
**Phishing Email Investigation**

1. **Receive Email**
   

   استلام الـ Original Email داخل الـ Case.
   

2. **Extract Indicators**
   

   استخراج URLs وIPs وDomains.
   

3. **Enrich Indicators**
   

   فحص الـ IOCs باستخدام Threat Intelligence.
   

4. **Conditional Task**
   

   هل الـ URL Malicious؟
   

5. **Response**
   

   لو Malicious، اعمل Block للـ URL واتخذ إجراءات حماية مناسبة.
   

**ملاحظة مهمة:** لو عايز تستخرج Indicators من Phishing Email، لازم تتأكد إنك بتتعامل مع محتوى الرسالة الأصلية، مش مجرد وصف أو Summary للرسالة؛ لأن الـ Original Email ممكن يحتوي على بيانات مش موجودة في الـ Summary.

## 4. Extending Context
دي نقطة متقدمة شوية.

قبل ما نشرحها، لازم نفهم يعني إيه Context.

الـ Context هو المكان اللي Cortex بتخزن فيه البيانات اللي بتستخدمها الـ Tasks أثناء تنفيذ الـ Playbook.

مثلاً:

```txt
Username = mostafa
IP = 192.168.1.50
Hostname = WS-001
Department = IT
```

**Extending Context** معناها إنك تضيف بيانات جديدة للـ Context علشان تقدر تستخدمها في Tasks تانية.

## A. Advanced Tab – Extend Issue Context
افتح الـ Task، وبعد كده ادخل على:

```txt
Task Settings
    ↓
Advanced
    ↓
Extend Issue Context
```

هنا تقدر تحدد:

- Field Name
- Field Value

مثلاً عندك Command:

```txt
!ad-get-user name="John" attributes=displayname
```

عايز تخزن اسم المستخدم في Context Key اسمها:

```txt
displayName
```

الـ Command بترجع قيمة Display Name، والـ Extend Issue Context بيتيح لك إضافة النتيجة إلى الـ Context بالـ Key اللي تحدده.

تقدر كمان تضيف أكثر من Field.

### Ignore Outputs
عندك Option اسمها:

**Ignore outputs**

دي مفيدة لما تكون مش محتاج كل الـ Outputs اللي بترجع من الـ Integration أو Command.

مثلاً أنت طلبت فقط:

```txt
displayName
```

لكن الـ Integration رجعت بيانات كثيرة:

```txt
{
  "displayName": "John Smith",
  "email": "john@company.com",
  "department": "IT",
  "manager": "Ahmed",
  "phone": "123456"
}
```

لو أنت محتاج قيمة معينة فقط، تجاهل الـ Outputs غير المطلوبة ممكن يساعد في تقليل البيانات غير الضرورية في الـ Context.

## B. Command Line Context Extension
نفس الفكرة تقدر تعملها من خلال الـ CLI داخل الـ Case أو Issue War Room.

مثلاً:

```txt
!ad-get-user name="John" raw-response=true
```

### يعني إيه raw-response=true؟
بيطلب الـ Raw Response من الـ Command، بدل الاعتماد فقط على الـ Output المنظم المعتاد.

وده بيساعدك تفحص شكل البيانات الفعلية اللي رجعتها الـ Integration وتحدد منها المعلومات اللي عايز تستخدمها في Context Extension.

مثال توضيحي:

```txt
{
  "raw_response": {
    "displayName": "John Smith",
    "mail": "john@company.com"
  }
}
```

لو عايز تضيف معلومة معينة للـ Context، لازم تحدد الـ Key والـ Value المناسبين حسب الـ Command والـ Task configuration.

## 5. سيناريو عملي يجمع الدرس كله
تخيل إن SOC استقبل Alert من Microsoft Defender عن جهاز مشبوه.

**Suspicious Endpoint Investigation**

**Initial Case Inputs**

```txt
Hostname: WS-001
Username: mostafa
IP: 192.168.1.50
Severity: High
```

**Task 1 – AD User Lookup**

Input: Username

Command: `!ad-get-user`

Output: Display Name, Department, Email

**Task 2 – Extend Context**

إضافة Department وDisplay Name إلى Context.

**Task 3 – Indicator Extraction**

استخراج IP وDomain وURL من نتائج التحقيق.

**Task 4 – Enrichment**

فحص الـ Indicators باستخدام Threat Intelligence.

**Task 5 – Conditional**

لو الـ Indicator Malicious → Continue Response.

لو Benign → Continue Monitoring.

## Filters and Transformers

الاتنين بيشتغلوا على البيانات، لكن كل واحد له وظيفة مختلفة.

Filters

**اختيار البيانات المطلوبة**

بتحدد أنهي Records أو Elements عايز تحتفظ بيها بناءً على شروط معينة.

Example: Get only EXE files from all attachments.

---

Transformers

**تغيير شكل البيانات أو قيمتها**

بتحوّل البيانات أو ترتبها أو تحسب عليها عمليات معينة.

Example: Convert date to Unix timestamp or count the elements.

---

خلينا ناخد مثال:

عندك Case فيها 5 Files:

```txt
[
  {"name": "invoice.exe", "size": 500},
  {"name": "report.pdf", "size": 200},
  {"name": "malware.exe", "size": 900},
  {"name": "image.png", "size": 300},
  {"name": "document.docx", "size": 400}
]
```

أنت عايز تستخرج ملفات EXE فقط.

- Filter: يختار `invoice.exe` و`malware.exe`.
- Transformer: ممكن يحسب عدد الملفات المختارة أو يرتبها حسب الحجم.

**Visual Data Flow**

**Original Data – 5 Files**

**Filter: Extension = exe**

- invoice.exe
- malware.exe

**Transformer: Count**

## 2
Number of matching files

## 2. Filters
الـ Filter وظيفته إنه يستخرج البيانات اللي مطابقة لشروط معينة.

مثلاً عندك Issue فيها Attachments بأنواع مختلفة، وعايز تختار الملفات اللي امتدادها `.exe`.

## Filter Configuration
في الغالب هتتعامل مع 3 حاجات أساسية:

1. **Context Root:** المكان اللي موجود فيه الداتا.
2. **Filter Condition:** الشرط اللي هتطبقه.
3. **Output:** النتيجة اللي هتطلع بعد تطبيق الفلتر.

مثال توضيحي:

```txt
Context Root:
File

Filter:
extension is equal to "exe"
```

النتيجة:

```txt
[
  {
    "name": "invoice.exe",
    "extension": "exe"
  },
  {
    "name": "malware.exe",
    "extension": "exe"
  }
]
```

## A. Context Root
يعني نقطة البداية اللي Cortex هتقرأ منها البيانات.

مثلاً:

```txt
File
```

أو Context Key تانية تحتوي على مجموعة Attachments.

لو اخترت Context Root غلط، ممكن الفلتر يرجع نتيجة فاضية حتى لو البيانات موجودة.

## B. Multiple Filters
تقدر تضيف أكتر من شرط.

مثلاً:

عايز الملفات اللي:

- Extension = exe
- Size أكبر من 500

المنطق هنا:

```txt
extension = exe
AND
size > 500
```

النتيجة:

```txt
[
  {
    "name": "malware.exe",
    "size": 900
  }
]
```

وتقدر تستخدم أكتر من Filter حسب السيناريو.

## C. Nested Filters
يعني تعمل Filters داخل Filters أو تجمع شروط منطقية معقدة.

مثلاً:

```txt
(
    extension = exe
    AND
    size > 500
)
OR
(
    extension = dll
    AND
    size > 1000
)
```

ده مفيد جداً لما يكون عندك أكثر من نوع Indicator أو File وعايز تحدد شروط مختلفة لكل نوع.

![image](assets/automation-078.jpg)

## 3. Filter Categories
الدرس بيقسم Filters إلى 6 Categories، وكل Category مناسبة لنوع بيانات معين.

| Category | الاستخدام |
| --- | --- |
| Boolean | True / False |
| Date | مقارنة التواريخ |
| General | عمليات عامة على البيانات |
| String | النصوص |
| Number | الأرقام |
| Unknown | أنواع غير محددة أو غير معروفة |

خلينا نفهم كل واحدة.

### 1. Boolean Filters
بتتعامل مع القيم المنطقية:

```txt
true
false
```

مثال SOC:

```txt
isMalicious = true
```

عايز تجيب الـ Indicators اللي تم تصنيفها Malicious.

### 2. Date Filters
بتتعامل مع التاريخ والوقت.

مثلاً:

```txt
Detection Time > 2026-11-01
```

تستخدمها لو عايز تجيب Alerts اللي ظهرت خلال فترة معينة.

### 3. General Filters
عمليات عامة مش مرتبطة بنوع بيانات واحد فقط.

مثلاً التحقق من وجود قيمة أو عدم وجودها، حسب الـ Operators المتاحة.

### 4. String Filters
بتتعامل مع النصوص.

مثال:

```txt
FileName contains "invoice"
```

أو:

```txt
Domain is equal to "example.com"
```

مفيدة في البحث عن أسماء الملفات والـ Domains والـ Usernames.

### 5. Number Filters
بتتعامل مع الأرقام.

مثال:

```txt
RiskScore > 80
```

أو:

```txt
FileSize >= 500
```

### 6. Unknown Filters
بتظهر لما نوع البيانات مش معروف أو مش متصنف ضمن الأنواع المعتادة.

**Exam Tip:** احفظ أسماء الـ Six Categories بالترتيب، لأنها ممكن تظهر في أسئلة مباشرة.

## 4. Transformers
الـ Transformer مش هدفه الأساسي اختيار Records معينة، لكن تعديل أو تحويل البيانات.

مثلاً عندك:

```txt
2026-11-14 10:30:00
```

وعايز تحول التاريخ إلى Unix Timestamp.

أو عندك 20 IP وعايز تعرف عددهم فقط.

## Transformer Categories
الدرس بيقسم Transformers إلى 3 أنواع:

**1. Date Transformers**

لتحويل ومعالجة التاريخ والوقت.

مثال: Date String → Unix Timestamp.

**2. General Transformers**

لمعالجة البيانات بشكل عام.

أمثلة:

- Sort
- Splice
- Count

**3. Custom Transformers**

Transformers مخصصة يقدر المستخدم ينشئها علشان ينفذ عمليات خاصة.

## A. Date Transformers
مثال:

```txt
Input:
2026-11-14 10:30:00
```

عايز تحول التاريخ إلى Unix Timestamp.

الـ Unix Timestamp هو عدد الثواني من بداية Unix Epoch:

```txt
1970-01-01 00:00:00 UTC
```

مثال توضيحي:

```txt
Date String
    ↓
Date Transformer
    ↓
Unix Timestamp
```

مهم تعرف إن الـ Timezone لازم يكون محدد صح علشان التحويل يطلع مضبوط.

## B. General Transformers
دي مهمة جداً.

### Count
بتحسب عدد العناصر.

Input:

```txt
["192.168.1.1", "10.0.0.1", "8.8.8.8"]
```

Transformer:

```txt
Count
```

Output:

```txt
3
```

### Sort
بترتب البيانات.

مثلاً:

```txt
[90, 20, 70, 10]
```

بعد Sort تصاعدي:

```txt
[10, 20, 70, 90]
```

في SOC ممكن تستخدمها لترتيب Alerts حسب Risk Score.

### Splice
بتستخرج أو تعدّل جزء من Array حسب الـ Parameters المحددة.

مثال:

```txt
["A", "B", "C", "D", "E"]
```

لو استخدمت Splice علشان تختار جزء من الـ Array، ممكن تكون النتيجة:

```txt
["B", "C"]
```

النتيجة الدقيقة بتعتمد على Start وLength أو Parameters الخاصة بالـ Transformer.

## C. Custom Transformers
لو الـ Built-in Transformers مش كافية، تقدر تعمل Custom Transformer.

مثلاً عايز تعمل تحويل خاص لأسماء الـ Hostnames أو تنسيق معين للبيانات.

بدل ما تكرر نفس منطق التحويل في كل Playbook، تعمل Transformer مخصص وتعيد استخدامه.

## 5. Transformer Order – ترتيب الـ Transformers
دي نقطة مهمة جداً في الدرس.

ترتيب الـ Transformers بيأثر على النتيجة النهائية.

مثلاً عندك:

```txt
[90, 20, 70, 10]
```

لو عملت:

```txt
Sort → Count
```

النتيجة الوسيطة:

```txt
[10, 20, 70, 90]
```

والنتيجة النهائية:

```txt
4
```

ولو عملت:

```txt
Count → Sort
```

أنت حسبت العدد الأول، وبالتالي النتيجة أصبحت رقم واحد:

```txt
4
```

ومبقاش عندك Array ترتبها.

إذن ترتيب العمليات مهم جداً، وخصوصاً لما تكون بتستخدم أكتر من Transformer.

## 6. تطبيق Filters & Transformers داخل Playbook
الاتنين ممكن تستخدمهم أثناء إنشاء أو تعديل Task.

الـ Workflow:

1. افتح Playbook.
2. اختار Task.
3. افتح إعدادات الـ Input أو البيانات المطلوبة.
4. حدد Context Data.
5. افتح Filters.
6. أضف شروط الاختيار.
7. أضف Transformers لو محتاج تعديل أو تحويل.
8. اختبر النتيجة.
9. احفظ الـ Task.

[Ingesting Incidents \| Cortex XSOAR](https://images.openai.com/static-rsc-4/xCY7QJSjw_SW3EQJvGhgGQsbVbArbBq2tK2Y1uBWBoXp3cR2x8H_vafHpWhes3mdtW_VVcbaK_AJhrprW2BO03R1XbbYSHRp-CfYfIYVetliuCoriQQcdtIOL-emRU64Em_bidIHqgapbY4ikQGTI_PGlETKeU8DMKnKc4VY1LU?purpose=inline)

[xsoar.pan.dev](https://xsoar.pan.dev/docs/reference/packs/incident-lifecycle?utm_source=chatgpt.com)

## 7. تطبيق عملي: Phishing Investigation
خلينا نعمل مثال قريب من شغل SOC.

عندك Email فيه مجموعة Attachments:

```txt
[
  {"name":"invoice.exe","size":900},
  {"name":"report.pdf","size":200},
  {"name":"payload.exe","size":1500},
  {"name":"image.png","size":300},
  {"name":"readme.txt","size":50}
]
```

المطلوب:

- استخراج ملفات EXE فقط.
- الاحتفاظ بالملفات الأكبر من 500.
- حساب عدد الملفات المطابقة.
- ترتيب الملفات حسب الحجم.

**Step 1 – Filter**

extension = exe AND size > 500

**Step 2 – Output**

```txt
[
  {"name":"invoice.exe","size":900},
  {"name":"payload.exe","size":1500}
]
```

**Step 3 – Transformer: Sort**

Sort by size – Descending

```txt
[
  {"name":"payload.exe","size":1500},
  {"name":"invoice.exe","size":900}
]
```

**Step 4 – Transformer: Count**

## 2
Matching EXE files

النتيجة دي ممكن تستخدمها في Conditional Task:

```txt
IF Count > 0
    → Continue Malware Investigation
ELSE
    → Continue Normal Workflow
```

**Lists **

الفكرة ببساطة إن Cortex بتسمح لك تعمل Lists وتخزن فيها بيانات، وبعد كده تستخدمها أو تعدّلها من خلال الـ CLI أو Automation أو Playbook.

## 1. يعني إيه Lists في Cortex؟
الـ List عبارة عن مجموعة بيانات بتخزنها داخل Cortex علشان تقدر تستخدمها في التحقيقات والـ Playbooks.

مثلاً أنت شغال SOC وعايز تحتفظ بقائمة من الـ Malicious IPs:

```txt
192.168.1.100
10.10.10.50
185.199.110.153
```

ممكن تعمل List باسم:

```txt
SOC_Blocked_IPs
```

وبعد كده تستخدمها في Playbook علشان تتحقق هل الـ IP اللي ظهر في Alert موجود في القائمة ولا لأ.

## 2. مكان تنفيذ Commands
تقدر تنفذ List Commands من:

```txt
Case / Issue
    ↓
War Room
    ↓
CLI (Bottom of War Room)
    ↓
Execute Command
```

[Cortex XSOAR Tips & Tricks – Execute Commands Using The API – NVISO Labs](https://images.openai.com/static-rsc-4/N_Smg-k2rblAuCAolojoiKq6Iszz4BeyukW9ke07xKoFAc69Y-qS-t8FGaNZp9Yn_10Q9ll1b8V7XhdX9BvADwwp8SiZ7RuBCizlAtF3FN2MZdrd0xtZCCrQHh7jDqPcj-HFMsQlqPgIhpOSAeWE0HDCqwNn3qsrA7JjfaUAgfA?purpose=inline)

[blog.nviso.eu](https://blog.nviso.eu/2022/04/28/cortex-xsoar-tips-tricks-execute-commands-using-the-api/?utm_source=chatgpt.com)

## 3. أهم List Management Commands
عندك 5 Commands أساسية في الدرس:

**1. createList**

Create

إنشاء List جديدة باسم وبيانات.

```txt
!createList listName="SOC_Blocked_IPs" listData="192.168.1.100"
```

النتيجة: إنشاء List جديدة.

**2. getList**

Read

استخراج محتويات List موجودة.

```txt
!getList listName="SOC_Blocked_IPs"
```

النتيجة: عرض البيانات الموجودة في القائمة.

**3. addToList**

Add

إضافة عنصر واحد أو أكثر إلى List موجودة.

```txt
!addToList listName="SOC_Blocked_IPs" listData="10.10.10.50"
```

النتيجة: إضافة IP جديد مع الاحتفاظ بالعناصر الموجودة.

**4. removeFromList**

Remove

حذف عنصر محدد من List.

```txt
!removeFromList listName="SOC_Blocked_IPs" listData="10.10.10.50"
```

النتيجة: حذف العنصر المحدد.

**5. setList**

Overwrite

استبدال محتويات List بالبيانات الجديدة.

```txt
!setList listName="SOC_Blocked_IPs" listData="8.8.8.8"
```

النتيجة: استبدال المحتوى السابق بالبيانات الجديدة، وليس مجرد إضافة عنصر.

*ملاحظة: الأمثلة توضيحية لصيغة الاستخدام؛ راجع الـ Command Help في بيئتك للتأكد من صيغة Arguments المدعومة.*

## 4. الفرق بين AddToList و SetList
دي أهم نقطة لازم تفرق بينها في الامتحان.

| Command | الوظيفة |
| --- | --- |
| `createList` | إنشاء List جديدة |
| `getList` | قراءة محتويات List |
| `addToList` | إضافة عناصر مع الاحتفاظ بالقديم |
| `removeFromList` | حذف عناصر محددة |
| `setList` | استبدال المحتوى بالكامل |

مثال عملي:

عندك List:

```txt
SOC_Blocked_IPs

192.168.1.100
10.10.10.50
```

لو استخدمت:

```txt
!addToList
```

وأضفت `8.8.8.8`، هتبقى:

```txt
192.168.1.100
10.10.10.50
8.8.8.8
```

لكن لو استخدمت:

```txt
!setList
```

بالقيمة `8.8.8.8`، المحتوى القديم هيتم استبداله بالقيمة الجديدة.
