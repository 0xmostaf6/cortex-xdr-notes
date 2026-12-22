# Platform Management

## Platform Portfolio

## 1. Current SOC Challenges
![image](assets/platform-management-001.jpg)

المشكلة الأساسية: **Too Much Information, Too Many Silos, Not Enough Insight.**

يعني عندنا بيانات أمنية كتير، لكنها متوزعة على أنظمة مختلفة:

- Network Data → NTA
- Endpoint Data → XDR
- Logs → SIEM
- Identity Data → Identity Systems
- Cloud Data → Cloud Security Tools

**المشكلة:** كل نظام عنده جزء من الصورة، والـ Analyst محتاج يتنقل بين أنظمة كتير علشان يفهم الهجوم.

النتيجة:

- آلاف Alerts يوميًا.
- نقص الـ Context.
- صعوبة اكتشاف Root Cause.
- زيادة وقت التحقيق والاستجابة.

## 2. The Three SOC Challenges
الدرس بيقدم 3 تحديات رئيسية:

1. Data: تجميع بيانات أمنية متكاملة وموثوقة.
2. Analytics: تحليل البيانات وربط الأحداث ببعض.
3. Automation: أتمتة المهام وتقليل التدخل اليدوي.

**الفكرة:** بدل ما الـ Analyst يستقبل كل الـ Alerts ويحللها يدويًا، نخلي Machines وAI وAutomation تعمل التحليل الأولي، والـ Analyst يركز على القرارات المهمة.

## 3. Introducing Cortex XDR
![image](assets/platform-management-002.jpg)

**Cortex XDR** بيجمع Prevention وDetection وInvestigation وResponse في منصة واحدة.

أهم مميزاته:

- **Breaking Data Silos:** دمج بيانات Endpoint وNetwork وCloud وIdentity.
- **Global Analytics:** تحليل البيانات وربط الأحداث.
- **Network Traffic Analysis:** رؤية وتحليل Network Traffic، مع دعم NGFW.

## أهم 3 Use Cases
| الوظيفة | معناها |
| --- | --- |
| Detecting Threats | اكتشاف الهجمات باستخدام ML وBehavioral Analytics وBIOC |
| Blocking Threats | منع Malware وRansomware وExploits |
| Investigating Threats | تحليل Root Cause وTimeline وThreat Hunting |

### Cortex XDR Core Functions
1. Prevent Known and Unknown Threats.
2. Detect Advanced Threats.
3. Reduce Investigation Time — الدرس يذكر تقليل وقت التحقيق بنسبة تصل إلى 90%.

أمثلة على تقنيات Prevention:

- Next-Generation Antivirus.
- Exploit Protection.
- Behavioral Analysis.
- Device Control.
- Host Firewall.

## 4. Introducing Cortex XSOAR
![image](assets/platform-management-003.jpg)

**XSOAR = Security Orchestration, Automation and Response.**

الهدف الأساسي: أتمتة عمليات الـ SOC وربط الأدوات المختلفة ببعض.

أهم المميزات:

- **Playbooks:** تنفيذ خطوات الاستجابة تلقائيًا.
- **Integrations:** أكثر من 1000 Integration وPlaybook جاهز حسب الدرس.
- **Case Management:** إدارة التحقيقات.
- **War Room:** تعاون الـ Analysts.
- **Threat Intelligence Management:** تجميع وتحليل Threat Intelligence.

### XSOAR Use Cases
- Phishing Investigation.
- Malware Investigation and Remediation.
- Vulnerability Management.
- Threat Intelligence Management.
- Network Security.
- Cloud Security.

**مثال:** وصول Phishing Email → Playbook يفحص الـ URL والـ Hash → يعمل Enrichment → يحدد خطورة الرسالة → ينفذ إجراءات الاستجابة المناسبة.

## 5. Introducing Cortex XSIAM
![image](assets/platform-management-004.jpg)

**XSIAM = Extended Security Intelligence and Automation Management.**

منصة SOC متكاملة بتجمع قدرات مختلفة في مكان واحد:

- SIEM
- XDR / EDR
- SOAR
- ASM
- UEBA
- TIP
- CDR
- EPP

## أهم 3 Differentiators
**1. Converged Platform**

دمج أدوات وبيانات الـ SOC في منصة واحدة بدل التنقل بين Consoles مختلفة.

**2. AI-Driven Outcomes**

استخدام AI وMachine Learning لربط الأحداث، وتجميع Issues، وتحديد أولويات الـ Cases.

**3. Automation-First Approach**

تشغيل Playbooks وAutomations تلقائيًا، حتى قبل تدخل الـ Analyst في بعض الحالات.

## XSIAM Capabilities
| Capability | الوظيفة |
| --- | --- |
| SIEM | Log Management, Correlation, Alerting |
| XDR | Detection and Response |
| ASM | Asset Discovery and Vulnerability Assessment |
| SOAR | Automation and Playbooks |
| TIP | Threat Intelligence |
| EPP | Endpoint Prevention |
| UEBA | User Behavior Analytics |
| CDR | Cloud Detection and Response |

## 6. Introducing Cortex Cloud
![image](assets/platform-management-005.jpg)

الهدف: حماية الـ Cloud من مرحلة تطوير التطبيقات لحد التشغيل والـ SOC.

المنصة بتجمع أربع قدرات أساسية:

**1. Application Security**

اكتشاف ثغرات ومخاطر التطبيقات قبل وصولها إلى Production.

**2. Cloud Posture Security**

اكتشاف Misconfigurations وIdentity Risks وVulnerabilities في بيئة Cloud.

**3. Cloud Runtime Security**

حماية Workloads وVMs وContainers وKubernetes أثناء التشغيل.

**4. Cloud SOC**

اكتشاف وتحليل والاستجابة لهجمات Cloud من خلال Console موحدة وAutomation.

## مصطلحات مهمة في Cortex Cloud
| المصطلح | المعنى |
| --- | --- |
| CSPM | Cloud Security Posture Management |
| CIEM | Cloud Infrastructure Entitlement Management |
| DSPM | Data Security Posture Management |
| AI-SPM | AI Security Posture Management |
| CWP | Cloud Workload Protection |
| CDR | Cloud Detection and Response |

**Cloud SOC Features:**

- SmartScoring: تحديد أولوية الـ Cases.
- SmartGrouping: تجميع الـ Issues المرتبطة ببعض.
- Automation-First Response: تنفيذ Playbooks لتسريع الاستجابة.

## 7. مقارنة مهمة للامتحان
| Product | الوظيفة الأساسية |
| --- | --- |
| Cortex XDR | Prevention, Detection, Investigation, Response |
| Cortex XSOAR | Orchestration and Automation |
| Cortex XSIAM | Unified SOC Platform |
| Cortex Cloud | Cloud Security from Code to SOC |

**احفظ الفرق ده:**

- XDR → Detect & Respond.
- XSOAR → Automate & Orchestrate.
- XSIAM → Unify the SOC.
- Cortex Cloud → Secure the Cloud.

## Cortex Components

## What Is a Cortex Instance?
الـ **Cortex Instance** هي بيئة Cortex مستقلة مخصصة لـ Tenant معين.

والـ Tenant ممكن يكون:

- Organization.
- Company.
- Team.

تخيل إن شركة عندها SOC وبتستخدم Cortex XSIAM. الشركة دي بيكون ليها Instance خاصة بيها، فيها إعداداتها وبياناتها ومستخدميها وصلاحياتهم.

![image](assets/platform-management-006.jpg)

### العلاقة بين Tenant وInstance
في سياق الدرس:

- Tenant: المؤسسة أو الجهة المالكة للبيئة.
- Instance: بيئة Cortex التي تم إنشاؤها لهذا الـ Tenant.

يعني لما نقول إن شركة عندها Cortex Instance، المقصود إن عندها بيئة Cortex مخصصة ليها.

### أين يتم إنشاء الـ Instance؟
طبقاً للمادة، يتم إنشاء الـ Instance على:

**Google Cloud Platform (GCP)**

وده معناه إن Palo Alto بتجهز مكونات الخدمة السحابية المطلوبة لتشغيل البيئة.

أثناء عملية التفعيل، بيتم إنشاء مكونات مختلفة، منها:

- Middle-tier services.
- Databases.
- مكونات تشغيل وإدارة أخرى.

معظم المكونات دي مش ظاهرة للمستخدم، وبيكون فريق Cortex DevOps هو المسؤول عن الوصول المباشر ليها عند الحاجة.

**مهم:** أنت كمستخدم بتتعامل مع Cortex من خلال الـ Management Console أو API، مش بتدخل مباشرة على قواعد البيانات أو مكونات الـ Backend.

## 2. Why Do Organizations Need Multiple Instances?
السؤال هنا: ليه شركة تعمل أكثر من Cortex Instance بدل ما تستخدم Instance واحدة؟

فيه سببين أساسيين في الدرس.

### A. Test and Production Separation
شركة عندها بيئة Production شغالة فعلياً، وعايزة تجرب عليها Detection Rules أو Integrations جديدة.

الأفضل تعمل:

**Production Instance**

Live Environment

- بيانات الشركة الحقيقية.
- Security Policies الفعلية.
- SOC Analysts بيشتغلوا عليها.

Separate environments

**Test Instance**

Testing Environment

- تجربة Detection Rules.
- اختبار Integrations.
- تجربة Configurations.
- اختبار Playbooks.

مثال SOC عملي:

أنت عايز تعمل Custom BIOC Rule لاكتشاف سلوك PowerShell مشبوه.

بدل ما تجرب Rule جديدة مباشرة على Production، تقدر تختبرها في Test Instance الأول، وتتأكد إنها مش بتعمل False Positives أو تأثير غير مرغوب فيه.

### B. Geographic and Data Privacy Separation
الشركات متعددة الجنسيات ممكن يكون عندها فروع في دول مختلفة.

بعض الدول عندها متطلبات خاصة بمكان تخزين البيانات أو طريقة التعامل معها.

مثلاً:

- شركة عندها فرع في أوروبا.
- وفرع في منطقة الشرق الأوسط.
- وفرع في آسيا.

ممكن تستخدم Instances في Regions مختلفة للمساعدة في تحقيق متطلبات Data Privacy وCompliance.

**Exam Tip:** Multiple Instances تُستخدم بشكل أساسي لـ Test/Production Separation وGeographic Data Privacy.

## 3. Instance Activation
الـ Instance مش بتكون جاهزة بمجرد إن الشركة اشترت المنتج؛ لازم تعمل Activation.

طبقاً للدرس، الـ Instance Activation وTenant Activation هما نفس العملية.

### What is required for activation?
تحتاج إلى License في صورة:

**Serial Number**

الـ Serial Number مرتبط بالترخيص الذي يسمح بتفعيل الـ Instance.

### Activation Process
![image](assets/platform-management-007.jpg)

### Important Facts
| النقطة | المعلومة |
| --- | --- |
| Activation requirement | License Serial Number |
| Activation type | One-time task |
| Expected duration | Up to one hour |
| Cloud provider | Google Cloud Platform |
| Backend management | Cortex DevOps |

**خلي بالك:** الـ Activation عملية تجهيز وإنشاء البيئة، مش عملية تسجيل دخول المستخدم.

## 4. How Can Users Interact with Cortex?
بعد تفعيل الـ Instance، المستخدمين يقدروا يتعاملوا معاها بثلاث طرق رئيسية.

**C**

![image](assets/platform-management-008.jpg)

### A. Management Console
دي واجهة الويب اللي الـ SOC Analyst بيستخدمها يومياً.

من خلالها تقدر:

- تشوف Security Incidents وIssues.
- تعمل Threat Hunting.
- تراجع Endpoint Activity.
- تعمل Investigation.
- تدير Detection Rules.
- تراجع Security Configurations.

مثال: لو عندك Incident بسبب Suspicious PowerShell Execution، تقدر تدخل على Console وتراجع Process Tree وCausality View.

### B. Application Programming Interface (API)
الـ API بتسمح للأنظمة والبرامج تتعامل مع Cortex بشكل برمجي.

مثلاً:

- سحب بيانات Incidents.
- الاستعلام عن Alerts.
- تنفيذ عمليات إدارية مدعومة.
- ربط Cortex مع نظام داخلي.
- أتمتة بعض العمليات باستخدام Scripts.

مثال SOC:

ممكن تعمل Python Script يستعلم عن Incidents من Cortex API ويجمع النتائج في تقرير يومي.

الفرق هنا إنك مش محتاج تعمل كل حاجة يدوياً من الـ GUI.

### C. External Integrations
دي بتسمح لـ Cortex يتواصل مع أنظمة خارجية.

مثلاً:

- Threat Intelligence Platforms.
- Firewalls.
- Ticketing Systems.
- Security Automation Tools.
- أنظمة أخرى في بيئة الشركة.

الـ API طريقة للتواصل البرمجي، أما Integration فهي ربط عملي بين Cortex وخدمة خارجية، وغالباً بتستخدم APIs أو آليات اتصال أخرى.

## 5. Authentication and Authorization (A2)
ده من أهم أجزاء الدرس، ومهم جداً في الامتحان وفي شغل الـ SOC.

A2 اختصار لـ:

**Authentication and Authorization**

الاتنين مختلفين تماماً.

### Authentication — Who Are You?
يعني النظام بيتأكد من هويتك.

مثلاً:

- Username.
- Password.
- MFA.
- SSO.

لو أنت عندك CSP Account وسجلت الدخول بنجاح، النظام قدر يتأكد من هويتك.

### Authorization — What Are You Allowed to Do?
بعد ما النظام يتأكد إنك الشخص الصحيح، بيحدد إيه الصلاحيات المتاحة ليك.

مثلاً:

| User Role | Permissions |
| --- | --- |
| SOC Analyst | View and investigate incidents |
| Security Admin | Manage security configurations |
| Administrator | Manage users and permissions |

الأدوار دي أمثلة توضيحية، والصلاحيات الفعلية بتعتمد على الـ Roles المعرّفة في البيئة.

**مثال عملي**

![image](assets/platform-management-009.jpg)

مثال: ممكن تكون قادر تدخل Cortex بنجاح، لكن لما تحاول تعمل Create User أو تعدل Role يظهر لك Access Denied.

ليه؟

لأن Authentication نجحت، لكن Authorization مش سامح لك بالعملية دي.

## 6. Customer Support Portal (CSP)
![image](assets/platform-management-010.jpg)

**Customer Support Portal**

Official Palo Alto Networks customer portal

[Open Customer Support Portal](https://support.paloaltonetworks.com/?utm_source=chatgpt.com)

الـ CSP هو البوابة الأساسية لإدارة منتجات Palo Alto Networks والـ Licenses والـ Support.

يعني لو عندك مشكلة في منتج Palo Alto، أو محتاج تحمل Software Update، أو تراجع License، غالباً هتستخدم CSP.

### أهم وظائف CSP
**A. Support Cases**

لو عندك مشكلة تقنية في Cortex أو Firewall، تقدر تفتح Support Case مع Palo Alto Support.

مثال:

- Cortex Agent مش بيعمل Check-in.
- مشكلة في License Activation.
- مشكلة في Product Functionality.

**B. Device Registration**

تسجيل الأجهزة المرتبطة بحساب المؤسسة، وإدارة الأصول (Assets).

**C. License Management**

تقدر تراجع تراخيص المنتجات، ومنها Cortex وStrata Logging Service.

المسار المذكور في الدرس:

`Products → Cloud Services`

من هنا تقدر تشوف معلومات زي:

| Field | معناه |
| --- | --- |
| Description | وصف المنتج أو الترخيص |
| Serial Number | الرقم التسلسلي |
| Expiration Date | تاريخ انتهاء الترخيص |
| Install Region | المنطقة المرتبطة بالتثبيت |

**D. Software Downloads**

تقدر تحمل Software وملفات التحديث الخاصة بمنتجات Palo Alto.

**E. Dynamic Updates**

المسار:

`Updates → Dynamic Updates`

الدرس بيذكر اختيار Traps لمراجعة Content Updates.

الـ Dynamic Updates أو Content Updates في سياق XDR ممكن تتضمن:

- Signatures.
- Configurations.
- LUA Scripts.

يعني مش كل تحديث لازم يكون تحديث كامل للبرنامج نفسه؛ ممكن يكون تحديث لمحتوى أو تعريفات أو إعدادات يستخدمها المنتج.

**مثال عملي**

لو عندك Cortex XDR وعايز تراجع Content Update معين:

1. تدخل CSP.
2. تفتح Updates.
3. تختار Dynamic Updates.
4. تختار Traps.
5. تحدد النسخة المطلوبة وتحمل ملف ZIP.

المسار المذكور حسب المادة التدريبية.

**الخلاصة:** CSP مسؤول عن إدارة منتجات Palo Alto من ناحية الدعم والتراخيص والأجهزة والتحميلات والتحديثات.

## 7. Cortex Gateway
![image](assets/platform-management-011.jpg)

**Cortex Gateway**

Cortex instance and access management

[Open Cortex Gateway](https://cortex-gateway.paloaltonetworks.com/?utm_source=chatgpt.com)

الـ Cortex Gateway مختلف عن CSP.

هو البوابة المستخدمة لإدارة Cortex Instances والتحكم في الوصول إليها.

### أهم وظائف Cortex Gateway
1. **Activate New Instances:** تفعيل Instance جديدة.
2. **View Available Instances:** عرض الـ Instances المتاحة لحسابك.
3. **Access Authorized Instances:** الدخول إلى الـ Instances اللي عندك صلاحية عليها.
4. **RBAC Management:** إدارة صلاحيات المستخدمين.
5. **Role Management:** استخدام Roles جاهزة أو إنشاء Roles جديدة.

### A. Available Tenants
لما تسجل دخول إلى Cortex Gateway باستخدام CSP Credentials، هتظهر لك صفحة فيها الـ Tenants المتاحة لحسابك.

افتكر:

**Tenant = Cortex Instance في سياق الدرس.**

مثال:

شركة عندها بيئتين:

- Production Tenant.
- Testing Tenant.

لو حسابك عنده صلاحية على الاتنين، ممكن تشوف الاتنين في صفحة Available Tenants.

لكن لو عندك صلاحية على Production فقط، مش بالضرورة تشوف أو تقدر تدخل على Testing.

### B. Summary Information
الدرس بيذكر إنك لما تعمل Hover على Instance، هتظهر نافذة فيها Summary Information.

يعني تقدر تشوف ملخص معلومات عن الـ Instance قبل ما تدخل عليها.

### C. CSP Username
في أعلى يمين الصفحة هتلاقي اسم المستخدم الخاص بحساب CSP.

من خلاله تقدر:

- تغير Color Theme.
- تعمل Logout.

### D. Permission Management
دي نقطة مهمة جداً.

بجانب اسم CSP Username فيه Permission Management.

من هنا تقدر تدخل على إدارة الصلاحيات الخاصة بالـ Cortex Instances باستخدام RBAC.

## 8. RBAC — Role-Based Access Control
RBAC معناه إنك بتحدد صلاحيات المستخدم عن طريق الـ Role اللي مرتبط بحسابه.

بدل ما تدي كل مستخدم صلاحيات بشكل منفصل، بتعمل Role يحتوي على مجموعة Permissions، وبعد كده تربط المستخدم بالـ Role.

### مثال عملي
تخيل عندك SOC فيه 3 أنواع من المستخدمين:

| Role | مثال للصلاحيات |
| --- | --- |
| SOC Analyst | مراجعة وتحليل الحوادث |
| SOC Supervisor | صلاحيات إشرافية وإدارة مهام محددة |
| Security Administrator | إدارة إعدادات وصلاحيات المنصة |

دي أمثلة للتوضيح وليست أسماء Roles ثابتة بالضرورة في Cortex.

### كيف يعمل RBAC؟
**User**

Mostafa

**Assigned Role**

SOC Analyst

**Permissions**

View Incidents

Investigate Alerts

Manage Users

### Predefined Roles vs Custom Roles
الدرس بيذكر نوعين:

- **Predefined Roles:** أدوار جاهزة من Palo Alto.
- **Custom Roles:** أدوار تقدر تنشئها حسب احتياجات المؤسسة.

مثلاً، ممكن تعمل Role مخصص لمجموعة Analysts بحيث يسمح لهم بالـ Investigation، لكن يمنعهم من تغيير إعدادات الإدارة.

والـ Roles اللي بتنشئها ممكن تستخدمها عبر جميع الـ Instances حسب آلية الإدارة والصلاحيات الموضحة في الدرس.

**نقطة مهمة:** RBAC مش هو Authentication. هو جزء من Authorization.

## 9. Single Sign-On (SSO)
الدرس بيذكر إن CSP وCortex Gateway بيستخدموا SSO لتوفير طريقة موحدة لتسجيل الدخول.

### يعني إيه SSO؟
Single Sign-On يعني المستخدم يسجل دخوله مرة واحدة، وبعدها يقدر ينتقل بين التطبيقات والخدمات المرتبطة بجلسة الدخول، بدون ما يحتاج يعيد إدخال بيانات الاعتماد في كل مرة، حسب إعدادات الـ SSO والجلسة.

مثال:

**CSP Credentials**

User authenticates

SSO authentication

**CSP**

Support & Licenses

**Cortex Gateway**

Instances & Access

**مهم جداً:** SSO بيسهل عملية Authentication، لكنه لا يمنح المستخدم تلقائياً كل الصلاحيات. الـ Authorization وRBAC لسه بيحددوا المستخدم يقدر يعمل إيه.

## 10. العلاقة بين CSP وCortex Gateway وCortex Instance
دي أهم نقطة في الدرس كله. خلينا نربط المعلومات ببعض من خلال سيناريو شركة حقيقية.

تخيل شركة اشترت Cortex XSIAM وعايزة تبدأ تستخدمه.

## End-to-End Workflow
1. **Customer Support Portal (CSP)**
   

   الشركة عندها CSP Account وLicense Serial Number.
   

2. **Cortex Gateway**
   

   مسؤول النظام يدخل Gateway ويبدأ Instance Activation.
   

3. **Cortex Instance Creation**
   

   يتم تجهيز الـ Instance على GCP.
   

4. **Permission Management**
   

   المسؤول يحدد المستخدمين والـ Roles والـ Permissions باستخدام RBAC.
   

5. **User Authentication**
   

   المستخدم يسجل الدخول باستخدام CSP Credentials وSSO.
   

6. **Authorization**
   

   النظام يتحقق من الصلاحيات الممنوحة للمستخدم.
   

7. **Cortex Management Console**
   

   المستخدم يدخل ويستخدم الوظائف المسموح بها حسب دوره.
   

## Management Console

## What is Cortex Management Console?
الـ **Cortex Management Console** هي واجهة الإدارة الرئيسية اللي المستخدم بيتعامل من خلالها مع Cortex Instance.

المستخدمين الأساسيين ليها:

- SOC Operators.
- SOC Analysts.
- Security Engineers.

بمعنى أبسط: دي الـ GUI اللي بتستخدمها عشان تراقب وتحلل الحوادث الأمنية وتدير إعدادات الحماية.

![image](assets/platform-management-012.jpg)

### أهم الاستخدامات
المادة قسمت الاستخدامات إلى أربع وظائف رئيسية:

**Investigate**

تحليل Incidents وAlerts والتحقيق في التهديدات والاستجابة لها.

**Manage**

إدارة حماية Endpoints باستخدام Policies وProfiles.

**Create**

تحديث Agents وإنشاء Agent Installation Packages.

**View**

عرض Dashboards وإنشاء Reports.

مثال عملي:

لو وصلك Incident بسبب تنفيذ PowerShell بشكل مشبوه:

1. تستخدم Investigation لتحليل الـ Process.
2. تراجع السياسات المرتبطة بالـ Endpoint من Manage.
3. لو محتاج تنشر Agent أو Package تستخدم Create.
4. تراجع إحصائيات الحوادث من View.

## 2. Accessing the Cortex Management Console
فيه طريقتين للدخول إلى الـ Management Console:

**الطريقة الأولى: من Cortex Gateway**

تدخل على Cortex Gateway، وتختار الـ Tenant أو Instance اللي عندك صلاحية عليها، وبعدها تفتح الـ Management Console.

**الطريقة الثانية: باستخدام FQDN**

تستخدم الـ Fully Qualified Domain Name (FQDN) المحدد أثناء Instance Activation.

الـ FQDN هو الاسم الكامل للدومين الخاص بالـ Instance، واللي بتستخدمه للوصول إليها.

### Authentication Requirements
عشان تدخل لازم يكون عندك:

- CSP Username.
- CSP Password.
- Appropriate Cortex Application Roles.

خلي بالك: امتلاك CSP Account وحده مش معناه إن عندك كل صلاحيات Cortex.

لازم تكون الـ Application Roles المناسبة متعيّنة لحسابك.

### SAML and SSO
Palo Alto Networks بتستخدم:

**SAML — Security Assertion Markup Language**

وهو Standard بيستخدم في تبادل معلومات المصادقة بين Identity Provider وService Provider، وبيساعد في توفير Single Sign-On.

المادة بتوضح إن:

8 Hours

**SAML Session Validity = 8 Hours**

يعني بعد مرور 8 ساعات من صلاحية الجلسة، هتحتاج تعمل Sign in مرة تانية.

مثال:

لو سجلت الدخول الساعة 9 صباحاً، فبعد انتهاء مدة الجلسة المحددة في الدرس، هتحتاج تعيد تسجيل الدخول.

**مهم:** مدة الـ SAML Session المذكورة في الدرس مختلفة عن إعدادات Session Expiration اللي هنشرحها بعد شوية.

## 3. Default Dashboard After Login
لما تسجل الدخول إلى Cortex، النظام بيعرض افتراضياً:

**Incident Management Dashboard**

لكن تقدر تغيّر الـ Default Dashboard بحيث تظهر Dashboard مختلفة بعد تسجيل الدخول.

وده بيتم عن طريق:

**Dashboards & Reports → Customize → Dashboards Manager**

مثلاً:

- SOC Analyst ممكن يفضل Dashboard تعرض Incidents وAlerts.
- SOC Manager ممكن يفضل Dashboard تعرض Security Trends وIncident Statistics.

يعني كل شخص ممكن يختار Dashboard تناسب طبيعة شغله.

## 4. Navigation Pane
الـ Navigation Pane هي القائمة الرئيسية اللي بتستخدمها للتنقل بين أقسام Cortex.

حسب المادة، القائمة موجودة على الجانب الشمال (Left Side)، وبتفضل مثبتة أثناء استخدام المنصة، وتقدر تعملها Minimize لو محتاج مساحة أكبر.

![image](assets/platform-management-013.jpg)

[licensecounter.jp](https://licensecounter.jp/engineer-voice/blog/articles/20260105_palo_altocortexagentixai_soc.html?utm_source=chatgpt.com)

### أهم الأقسام الموجودة في Navigation Pane
المادة بتذكر الأقسام الرئيسية التالية:

- Dashboards & Reports.
- Incident Response.
- Detection Rules.
- Assets.
- Endpoints.

وفيه أقسام أخرى بتظهر في القائمة، زي:

- Cases and Issues.
- Investigation and Response.
- Threat Intel Management.
- Posture Management.
- Inventory.
- Modules.
- Marketplace.

خلينا نفهم أهم الأقسام.

### A. Dashboards & Reports
مسؤول عن عرض البيانات والإحصائيات والتقارير.

تقدر من خلاله:

- تتابع Security Metrics.
- تعرض Incidents Statistics.
- تعمل Custom Dashboards.
- تنشئ Reports.
- تتابع نتائج XQL Widgets.

هنفصله في جزء مستقل.

### B. Cases and Issues
ده القسم المرتبط بإدارة ومتابعة الـ Cases والـ Issues.

**Case:** بيجمع المعلومات المتعلقة بموضوع أمني يحتاج متابعة وتحقيق.

**Issue:** يمثل مشكلة أو نشاطاً أمنياً تم اكتشافه ويحتاج إلى مراجعة أو معالجة حسب طبيعة النظام وإعداداته.

مثال:

لو Cortex اكتشف Suspicious PowerShell Activity، ممكن تظهر Issue مرتبطة بالنشاط، وتدخل في Case لمتابعة التحقيق والاستجابة.

### C. Investigation and Response
ده من أهم الأقسام بالنسبة للـ SOC Analyst، لأنه بيحتوي على أدوات التحليل المتقدم والاستجابة.

المادة بتقسمه إلى أربع وظائف أساسية:

**1. Search**

إجراء Deep-Dive Investigation على البيانات المجمعة باستخدام Query Language.

**2. Automation**

إنشاء واختبار وإدارة Playbooks وScripts وScheduled Jobs.

**3. Response**

تنفيذ إجراءات استجابة على Assets من خلال Action Center وLive Terminal.

**4. Forensics**

جمع وتحليل البيانات الجنائية من Endpoints لإجراء تحقيقات متعمقة.

**نفهم كل وظيفة بمثال:**

#### Search
تستخدمها لما تحتاج تبحث في بيانات ضخمة باستخدام XQL.

مثلاً عايز تعرف كل عمليات PowerShell اللي اشتغلت على أجهزة الشركة خلال فترة معينة.

هنا تستخدم XQL Search وتحدد الـ Dataset والـ Conditions المطلوبة.

#### Automation
تستخدمها لبناء Playbooks وScripts.

مثال: لما يتم اكتشاف Malware:

1. تعمل Enrichment للـ Hash.
2. تتحقق من Threat Intelligence.
3. تنفذ إجراءات الاستجابة المناسبة.

الخطوات دي ممكن تتجمع في Playbook.

#### Response
هنا بتنفذ إجراءات مباشرة على الأجهزة والأصول.

مثلاً:

- تنفيذ Response Action على Endpoint.
- استخدام Live Terminal للاتصال عن بُعد بجهاز.
- اتخاذ إجراء Remediation مناسب.

#### Forensics
تستخدمها لجمع وتحليل الأدلة من الأجهزة.

مثلاً:

- جمع ملفات معينة.
- تحليل Registry Data.
- مراجعة Artifacts.
- إنشاء Timeline للأحداث.

**فرق مهم للامتحان:**

| الوظيفة | الاستخدام |
| --- | --- |
| Search | البحث والتحليل باستخدام Queries |
| Automation | Playbooks وScripts |
| Response | Remediation وLive Terminal |
| Forensics | جمع وتحليل الأدلة |

### D. Detection Rules
القسم الخاص بإدارة قواعد اكتشاف التهديدات.

من خلاله تتعامل مع أنواع مختلفة من Detection Rules، حسب المنتجات والإعدادات المتاحة، مثل BIOC وIOC وCorrelation Rules.

مثال SOC:

عايز تكتشف سلوك معين باستخدام Custom BIOC Rule، هتحتاج تروح لقسم Detection Rules لإدارة القاعدة.

### E. Assets
بيوفر معلومات مرتبطة بالأصول الموجودة في بيئة المؤسسة، ويساعدك في فهم الأصول المرتبطة بالنشاط الأمني.

### F. Endpoints
القسم المرتبط بأجهزة المستخدمين والسيرفرات اللي عليها Cortex Agent.

مثلاً تقدر تراجع معلومات الأجهزة وحالة الـ Agent وتفاصيلها، وفقاً للصلاحيات والخصائص المتاحة.

### G. Threat Intel Management
مسؤول عن إدارة المعلومات والمؤشرات المرتبطة بالتهديدات.

مثل:

- Malicious IPs.
- Domains.
- File Hashes.
- Threat Intelligence Sources.

### H. Posture Management
بيساعد في متابعة الوضع الأمني والإعدادات والمخاطر المرتبطة بالبيئة، حسب الـ Modules المتاحة في الـ Instance.

### I. Inventory
لعرض وإدارة معلومات الـ Inventory المرتبطة بالبيئة.

### J. Modules
للوصول إلى الوحدات والخصائص المختلفة المتاحة في Cortex.

### K. Marketplace
مكان الوصول إلى المحتوى والتكاملات المتاحة، مثل Integrations وAutomation Content وContent Packs بحسب المنتج والاشتراك.**5. Navigation Pane Favorites**

لو بتستخدم صفحة معينة باستمرار، مش لازم كل مرة تدخل على نفس المسار من البداية.

تقدر تضيف الصفحة إلى Favorites.

### مثال: إضافة Query Builder
1. افتح Query Builder.
2. اضغط على علامة النجمة (Star) الموجودة بجانب اسم الصفحة.
3. هيظهر قسم Favorites في Navigation Pane.
4. هتلاقي Query Builder اتضاف للقائمة.

![image](assets/platform-management-014.jpg)

[live.paloaltonetworks.com](https://live.paloaltonetworks.com/t5/cortex-xdr-discussions/cortex-xdr-browser-version/td-p/538563?utm_source=chatgpt.com)

**مثال عملي ليك كـ SOC Analyst:**

ممكن تضيف الصفحات اللي بتستخدمها يومياً زي:

- Query Builder.
- Cases and Issues.
- Incidents.
- Endpoints.

ده بيوفر وقت التنقل داخل المنصة.

كمان تقدر تضغط على Cortex Logo أعلى الـ Navigation Pane عشان ترجع إلى الـ Default Dashboard، حتى لو القائمة في وضع Minimized.

## 6. Configuration and Session Security Settings
الجزء ده مهم من منظور Security Administration.

المسؤول يقدر يتحكم في طريقة استخدام الجلسات (Sessions) ويقلل مخاطر الوصول غير المصرح به.

المسار:

`Settings → Configurations → General → Security Settings`

![image](assets/platform-management-015.jpg)

[sc1.checkpoint.com](https://sc1.checkpoint.com/documents/Infinity_Portal/WebAdminGuides/EN/Threat-Exposure-Management-Admin-Guide/Content/Topics-TEM_AG/Palo_Alto_Cortex_XDR.htm?utm_source=chatgpt.com)

المادة بتقسم Session Security Settings إلى ثلاث مجموعات:

1. Session Expiration.
2. Allowed Sessions.
3. User Expiration.

### A. Session Expiration
الهدف منها تحديد مدة صلاحية جلسة المستخدم.

فيه إعدادين مهمين:

**User Login Expiration**

بيحدد مدة الـ Session لجميع المستخدمين اللي سجلوا الدخول.

مثلاً:

لو المسؤول حدد Session Timeout لمدة 30 دقيقة، فالجلسة تنتهي بعد المدة المحددة وفقاً لسلوك النظام وإعداداته.

الفكرة الأمنية هنا إن لو المستخدم ساب الجهاز مفتوح ومشي، ما تفضلش الجلسة مفتوحة إلى أجل غير محدد.

**Dashboard Expiration**

ده بيحدد مدة مختلفة خاصة بصفحة Dashboard.

يعني تقدر تتحكم في مدة صلاحية جلسة Dashboard بشكل منفصل عن User Login Expiration.

| Setting | الوظيفة |
| --- | --- |
| User Login Expiration | مدة جلسة تسجيل الدخول للمستخدم |
| Dashboard Expiration | مدة جلسة صفحة Dashboard |

**ملاحظة:** ما تخلطش بين الإعدادين دول وبين SAML Session اللي المادة حددت مدتها بـ 8 ساعات. دي إعدادات مختلفة.

### B. Allowed Sessions
دي من أهم إعدادات الحماية في الدرس.

وظيفتها تقييد الوصول إلى Management Console بناءً على Client Systems.

المادة بتوضح إنك تقدر تحدد:

- Approved Domains.
- Approved IP Addresses.

يعني مش أي مستخدم يقدر يدخل من أي Domain أو IP.

لازم يكون مصدر الاتصال ضمن المصادر المسموح بها.

**مثال عملي**

الشركة عندها SOC داخلي، وعايزة تسمح بالوصول للـ Cortex Management Console من شبكة الشركة فقط.

**Approved IP**

المستخدم بيتصل من IP مسموح به، فيمكنه اجتياز هذا الشرط.

**Unapproved IP**

المستخدم بيتصل من IP غير مسموح به، فيتم تقييد الاتصال بالـ Management Console.

**SOC Use Case:** لو لاحظت محاولات دخول من مصادر غير معتادة، تقدر تستفيد من Allowed Sessions كطبقة إضافية لتقييد الوصول.

لكن خلي بالك: ده مش بديل عن MFA أو RBAC.

### C. User Expiration
الوظيفة دي بتساعد في إدارة الحسابات غير النشطة.

اسم الإعداد:

**Deactivate Inactive User**

بعد تفعيل الإعداد، بتحدد فترة زمنية، وبعدها النظام يقدر يعطّل المستخدمين غير النشطين تلقائياً.

مثلاً:

شركة عندها مستخدمين كانوا بيشتغلوا على Cortex، لكن بعضهم بطل يستخدم المنصة.

بدل ما تفضل الحسابات غير النشطة موجودة وفعالة، ممكن تحدد فترة للتعطيل التلقائي.

**User Expiration Workflow**

1. Enable Deactivate Inactive User.
2. Set the inactivity period.
3. System monitors user inactivity.
4. Inactive users are automatically deactivated after the configured period.

**ليه ده مهم أمنياً؟**

لأن الحسابات غير المستخدمة ممكن تتحول إلى نقطة ضعف لو فضلت مفعلة بدون داعٍ.

### مقارنة Session Security Settings
| Setting | بيحمي من / يعالج |
| --- | --- |
| Session Expiration | الجلسات المفتوحة لفترة طويلة |
| Allowed Sessions | الوصول من Domains وIP غير معتمدة |
| User Expiration | الحسابات غير النشطة |

## 7. Dashboards & Reports
ده قسم مهم جداً للـ SOC Analyst والـ SOC Manager، لأنه بيساعدهم يتابعوا حالة البيئة الأمنية من خلال المعلومات المعروضة في شكل رسومات وجداول وتقارير.

المسار الرئيسي:

`Dashboards & Reports`

[Unit 42 Managed Detection and Response Service - Palo Alto Networks](https://images.openai.com/static-rsc-4/3JtBV5Q8pY2zzezsiRooCVxTx5YHKIIaSAvkKy3GiUsOkIo4tp8oXafTySMF7cDatSHA7lI7fEewN8MDwjH7wgkhde2uESftgnWzlSOX18K_NFl_kP9f9lmdCu51TzfRHnMvNcXTGXFnroSwjO1nW8__JLlasrtB26VTSUYnMug?purpose=inline)

[paloaltonetworks.sg](https://www.paloaltonetworks.sg/resources/datasheets/unit42-managed-detection-and-response?utm_source=chatgpt.com)

القسم ده فيه 5 مكونات أساسية:

1. Dashboard.
2. Reports.
3. Dashboards Manager.
4. Reports Template.
5. Widget Library.

### A. Dashboard
الـ Dashboard عبارة عن صفحة بتعرض مجموعة من الـ Widgets.

كل Widget بتعرض معلومة أو مجموعة بيانات بشكل معين، مثل:

- Charts.
- Graphs.
- Tables.
- Statistics.

مثلاً Dashboard خاصة بالـ SOC ممكن تعرض:

| Widget | البيانات |
| --- | --- |
| Total Incidents | إجمالي الحوادث |
| High Severity Issues | الحوادث عالية الخطورة |
| Endpoint Status | حالة الأجهزة |
| Malware Detection | اكتشافات Malware |
| Incident Trends | اتجاهات الحوادث بمرور الوقت |

الفكرة إنك بدل ما تدخل على كل صفحة لوحدها، بتشوف أهم المعلومات في مكان واحد.

**Default Dashboard**

هي الـ Dashboard اللي بتظهر تلقائياً لما تسجل الدخول.

وتقدر تغيرها من خلال Dashboards Manager.

### B. Reports
الـ Reports بتسمح لك بمراجعة التقارير اللي تم إنشاؤها وتشغيلها بالفعل.

مثلاً:

- تقرير عن عدد Incidents خلال الأسبوع.
- تقرير عن Threat Detections.
- تقرير عن Endpoint Security Status.
- تقرير عن أنشطة معينة خلال فترة زمنية.

المادة بتذكر إن الـ Reports ممكن يتم إعدادها للإرسال عبر:

- Email.
- Slack.

لكن خلي بالك: الإرسال إلى Email أو Slack مش بيكون متكوّن تلقائياً (Not Configured by Default).

يعني لازم يتم إعداد طريقة الإرسال المناسبة.

### C. Dashboards Manager
المسار:

`Dashboards & Reports → Customize → Dashboards Manager`

ده المكان اللي بتدير منه الـ Dashboards الموجودة.

تقدر تعمل:

- View.
- Edit.
- Disable.
- Duplicate.
- Delete.
- Set as Default.

#### مثال عملي
عندك Dashboard اسمها SOC Overview وعايز تخليها أول صفحة تظهر بعد تسجيل الدخول.

1. افتح Dashboards Manager.
2. اختار SOC Overview.
3. اعمل Right-click.
4. اختار Set as Default.

بكده تبقى هي الـ Default Dashboard.

### D. Reports Template
الـ Report Template هو القالب اللي بتحدد فيه شكل ومحتوى التقرير اللي هيتولد بعد كده.

فيه طريقتين لإنشاء Report Template:

**الطريقة الأولى: من Dashboard موجودة**

1. افتح Dashboards & Reports.
2. ادخل Dashboard Manager.
3. اعمل Right-click على Dashboard المطلوبة.
4. اختار Save as report template.
5. اكتب Report Name.
6. أضف Description اختيارياً.
7. اضغط Save.

بكده أنشأت Report Template مبني على Dashboard موجودة.

**الطريقة الثانية: من الصفر**

تقدر تنشئ Report Template جديد من البداية بدل استخدام Dashboard موجودة.

### E. Widget Library
دي المكتبة اللي بتحتوي على الـ Widgets الموجودة في النظام.

تقدر من خلالها:

- تبحث عن Widgets.
- تشوف Default Widgets.
- تنشئ Custom Widgets.
- تعدل Custom Widgets الموجودة.

ومن أهم الحاجات في الدرس إنك تقدر تعمل Custom Widget باستخدام XQL Search Query.

هنشرحها بالتفصيل.

## 8. Generate a Report
بعد ما تنشئ Report Template، تقدر تولّد تقرير منه.

المسار:

`Dashboards & Reports → Customize → Reports Templates`

### خطوات إنشاء التقرير
1. **Open Reports Templates**
   

   ادخل على Reports Templates.
   

2. **Select a Template**
   

   اعمل Right-click على التقرير المطلوب.
   

3. **Generate Report**
   

   اختار Generate Report لتشغيل التقرير فوراً.
   

4. **Schedule (Optional)**
   

   تقدر تعدل الـ Template وتحدد Schedule لتشغيل التقرير تلقائياً.
   

5. **Download Report**
   

   بعد ما التقرير يكتمل، تقدر تحمله من Reports Page.
   

### On-Demand vs Scheduled Report
| On-Demand | Scheduled |
| --- | --- |
| تشغيل التقرير يدوياً | تشغيل التقرير حسب جدول محدد |
| عند الحاجة | بشكل دوري |
| مناسب للتحقيقات الفورية | مناسب للتقارير الدورية |

مثال:

مدير الـ SOC محتاج تقرير أسبوعي عن عدد الحوادث الأمنية.

بدل ما ينشئ التقرير يدوياً كل أسبوع، ممكن يعمل Schedule للـ Report Template.

## 9. Widget Library — Creating Custom Widgets Using XQL
دي من أهم النقاط العملية في الدرس، خصوصاً لو بتستخدم XQL في Threat Hunting.

الـ Widget ممكن تعرض نتائج Query بشكل مرئي داخل Dashboard.

يعني تقدر تحول نتيجة XQL Search إلى Chart أو Table داخل Dashboard.

![image](assets/platform-management-016.jpg)

[paloaltonetworks.com](https://www.paloaltonetworks.com/blog/2021/02/cortex-xdr-incident-scoring/?utm_source=chatgpt.com)

### خطوات إنشاء Custom Widget
#### Step 1: Create Custom Widget
افتح Widget Library واضغط علامة:

`+`

ده بيبدأ عملية إنشاء Custom XQL Widget.

#### Step 2: Add Name and Description
هتدخل:

- Widget Name.
- Description (اختياري).
- XQL Query.

تقدر تستخدم XQL Helper عشان تشوف أمثلة على:

- XQL Search.
- Dataset Schema.

بعد كتابة الـ Query اضغط Preview.

**Preview** معناها إنك بتشوف نتائج الاستعلام قبل حفظ الـ Widget.

#### Step 3: Save Widget
بعد ظهور النتائج، تحدد طريقة عرض البيانات (Visualization).

مثلاً:

- Table.
- Chart.
- Graph.

وبعدها تضغط Save Widget.

#### Step 4: Locate Widget
بعد الحفظ، الـ Custom Widget بتظهر في قائمة الـ Widgets الموجودة داخل Widget Library.

وبكده تقدر تستخدمها في Dashboard.

### مثال SOC عملي
تخيل إنك عايز تعمل Widget تعرض عدد الـ Incidents حسب Severity.

ممكن تستخدم XQL Query تجيب البيانات المطلوبة من الـ Dataset المناسبة، وبعد كده تعرض النتيجة في Chart.

الـ Workflow هيكون:

**XQL Query**

Retrieve security data

**Preview Results**

Validate query output

**Choose Visualization**

Table / Chart / Graph

**Save Custom Widget**

Available in Widget Library

**الفرق بين XQL Search وCustom Widget:**

- XQL Search: بتستخدم Query للبحث وتحليل البيانات.

## Dashboardsand & Reports

دي الصفحة المسؤولة عن عرض وتحليل الـ Security Data بشكل مرئي، من خلال Graphs وTables وWidgets.

الهدف منها إنك تقدر تتابع حالة الـ Security Environment من مكان واحد بدل ما تبحث في كل Dataset أو Alert بشكل منفصل.

مثلاً تقدر تتابع:

- عدد الـ Security Issues.
- عدد الـ Cases المفتوحة.
- Endpoint Security Status.
- Malware Detection.
- Top Alerted Users.
- Network Activity.
- Threat Detection Trends.

**معلومة مهمة:** من XSIAM 3.0 أصبح المصطلح:

- Alerts → Issues
- Incidents → Cases

## 2. Main Components
**1. Dashboards**

بتعرض Security Information في شكل Widgets سواء Graphs أو Tables.

مثال: Dashboard يعرض عدد الـ Issues حسب Severity أو عدد الـ Endpoints المصابة.

![image](assets/platform-management-017.jpg)

**2. Reports**

![image](assets/platform-management-018.jpg)

هنا بتشوف التقارير اللي تم إنشاؤها وتشغيلها بالفعل.

ممكن تحدد إرسال التقارير عن طريق Email أو Slack، لكن الإرسال مش مفعل افتراضياً.

**3. Dashboard Manager**

مسؤول عن إدارة الـ Dashboards.

تقدر:

- Set Default Dashboard.
- Create Dashboard.
- Duplicate.
- Edit.
- Disable.
- Delete.

**4. Report Templates**

بتحدد شكل ومحتوى التقرير قبل تشغيله.

تقدر تعمل Template جديد أو تعدّل Template موجود وتحدد Schedule للتقرير.

**5. Widget Library**

مكتبة بتحتوي على Default Widgets وCustom Widgets.

تقدر تبحث عن Widget أو تنشئ Widget جديد أو تعدّل Custom Widget موجود.

## 3. OOTB vs Custom Dashboards
دي نقطة مهمة جداً.

| Type | Description |
| --- | --- |
| OOTB Dashboards | Dashboards جاهزة من Palo Alto |
| Custom Dashboards | Dashboards تنشئها وتخصصها حسب احتياجاتك |

مثال:

**XSIAM Command Center** هو مثال على Out-of-the-Box Dashboard غير قابل للتخصيص مباشرة.

لكن تقدر تعمل Clone لبعض الـ OOTB Dashboards وتعدّل النسخة الجديدة.

يعني:

- OOTB Dashboard غير قابل للتعديل مباشرة.
- Cloned Dashboard قابل للتعديل.
- تقدر تعمل Dashboard من الصفر.

## 4. Generate a Report
خلينا نفهم الـ Workflow:

![image](assets/platform-management-019.jpg)

**On-demand:** تشغل التقرير وقت ما تحتاجه.

**Scheduled:** تحدد Schedule بحيث يتم تشغيل التقرير تلقائياً وفق الإعدادات.

ملحوظة: Email وSlack مش بيتم إرسال التقارير إليهم تلقائياً بمجرد إنشائها؛ لازم تحدد إعدادات الإرسال.

## 5. Widget Library – Create Custom Widget
دي من أهم أجزاء الدرس بالنسبة للـ SOC Analyst.

تقدر تستخدم XQL Query لإنشاء Widget يعرض Security Data بطريقة مرئية.

الخطوات:

**Step 1 – Create Custom Widget**

![image](assets/platform-management-020.jpg)

اضغط علامة (+) لإنشاء Widget جديد باستخدام XQL.

![image](assets/platform-management-021.jpg)

**Step 2 – Name and Description**

حدد اسم الـ Widget ووصفه، واكتب XQL Query.

تقدر تستخدم XQL Helper لمساعدتك في كتابة الـ Query وفهم الـ Schema.

![image](assets/platform-management-022.jpg)

**Step 3 – Configure Visualization**

اختار طريقة عرض النتائج، مثلاً Graph أو Table، ثم اضغط Save Widget.

![image](assets/platform-management-023.jpg)

**Step 4 – Locate Widget**

بعد الحفظ هتلاقي الـ Custom Widget داخل Widget Library.

### مثال عملي من شغل SOC
تخيل إنك عايز تعمل Dashboard Widget يعرض عدد الـ Security Events حسب الـ Severity.

تكتب XQL Query مناسبة للـ Dataset الموجود عندك، وبعدها تختار Visualization مناسبة.

مثلاً:

- XQL Query → تجميع البيانات.
- Bar Chart → مقارنة الـ Severity.
- Table → عرض التفاصيل.
- Save Widget → حفظ الـ Widget.

**الفكرة الأساسية:** XQL مسؤولة عن استخراج وتحليل البيانات، والـ Widget مسؤولة عن عرض النتائج بصرياً.

## 6. Exporting and Importing
Cortex بيدعم تصدير واستيراد:

- Dashboards
- Report Templates

بصيغة JSON.

| Operation | Purpose |
| --- | --- |
| Export | تصدير Configuration إلى JSON |
| Import | استيراد JSON إلى Cortex |

**مثال SOC عملي:**

عندك Development Tenant وعملت عليه Dashboard ممتاز، وعايز تنقله إلى Production Tenant.

1. Export Dashboard as JSON.
2. افتح Production Tenant.
3. اختار Import.
4. ارفع JSON File.

وده مفيد في:

- Backup.
- Migration.
- Sharing configurations.
- Onboarding new environments

## Compliance in CyberSecurity

## 1. What Is Compliance?
**Compliance** معناها الالتزام بالقوانين واللوائح والمعايير (Regulations and Standards) اللي بتنظم طريقة عمل المؤسسات وحماية البيانات.

بمعنى إن الشركة مش بس مطالبة إنها تحمي نفسها من Cyberattacks، لكنها كمان لازم تثبت إنها بتتبع متطلبات قانونية وأمنية معينة.

مثال:

شركة بتتعامل مع بيانات Credit Cards.

لازم تطبق ضوابط لحماية بيانات البطاقات، وتثبت للـ Auditors إنها ملتزمة بمتطلبات PCI DSS.

**الفرق المهم:**

- Security: هل أنا بحمي الأنظمة والبيانات؟
- Compliance: هل أنا ملتزم بالمتطلبات القانونية والتنظيمية؟
- Audit: هل أقدر أثبت بالأدلة إني ملتزم؟

## 2. Common Compliance Regulations
في الدرس عندنا 4 Regulations أساسية.

**1. GDPR – General Data Protection Regulation**

European Union

![image](assets/platform-management-024.jpg)

قانون لحماية البيانات الشخصية للأفراد داخل الاتحاد الأوروبي.

بيهتم بـ:

- Personal Data Protection.
- Data Processing.
- Data Controllers and Processors.
- Individual Privacy Rights.

**مثال SOC:** لو حصل Data Breach وتسربت بيانات شخصية، الشركة لازم تتعامل مع الحادث وفق متطلبات الإبلاغ والاستجابة في GDPR.

**2. PCI DSS – Payment Card Industry Data Security Standard**

![image](assets/platform-management-025.jpg)

Payment Card Industry

معيار أمني خاص بالمؤسسات اللي بتخزن أو تعالج أو تنقل بيانات بطاقات الدفع.

بيهتم بـ:

- Secure Network.
- Access Control.
- Encryption.
- Vulnerability Management.
- Security Monitoring.

**مثال SOC:** مراقبة محاولات الوصول غير المصرح بها إلى Payment Card Environment.

**3. HIPAA – Health Insurance Portability and Accountability Act**

![image](assets/platform-management-026.jpg)

United States Healthcare

قانون أمريكي لحماية المعلومات الصحية، خصوصاً PHI.

PHI = Protected Health Information.

بيهتم بـ:

- Patient Privacy.
- Healthcare Data Security.
- Access Control.
- Data Confidentiality.

**مثال SOC:** اكتشاف موظف بيحاول الوصول إلى Patient Records بدون صلاحية.

**4. SOX – Sarbanes–Oxley Act**

![image](assets/platform-management-027.jpg)

United States Financial Reporting

قانون أمريكي مرتبط بمصداقية التقارير المالية والرقابة الداخلية على الشركات العامة.

بيهتم بـ:

- Financial Reporting Integrity.
- Internal Controls.
- Accountability.
- Protection of Financial Records.

**مثال SOC:** مراقبة التعديلات غير المصرح بها على الأنظمة المسؤولة عن Financial Records.

### احفظ الفرق بينهم
| Regulation | Main Focus |
| --- | --- |
| GDPR | Personal Data Privacy |
| PCI DSS | Payment Card Data |
| HIPAA | Healthcare Information |
| SOX | Financial Reporting |

## 3. NIST and Cybersecurity Framework
هنا الدرس بينتقل من Regulations إلى Security Frameworks.

## NIST – National Institute of Standards and Technology
هي مؤسسة أمريكية بتطور Standards وGuidelines لمساعدة المؤسسات على تحسين الأمن وإدارة المخاطر.

NIST Cybersecurity Framework (CSF) هو Framework طوعي لإدارة Cybersecurity Risk.

من أهم وظائفه:

**NIST CSF 2.0 – Six Functions**

![image](assets/platform-management-028.jpg)

ملحوظة: الدرس الأصلي بيتكلم عن NIST CSF بشكل عام، لكن CSF 2.0 أضاف وظيفة Govern وأصبح مكوناً من 6 Functions بدلاً من 5.

## NIST Special Publications
فيه معيارين مهمين لازم تفرق بينهم:

**NIST SP 800-171**

بيحدد Security Requirements لحماية Controlled Unclassified Information (CUI) الموجودة في أنظمة المؤسسات والمتعاقدين مع الحكومة الفيدرالية الأمريكية.

**NIST SP 800-53**

مجموعة Security and Privacy Controls للأنظمة والمؤسسات الفيدرالية، وبتساعد في تلبية متطلبات FISMA.

| Standard | Focus |
| --- | --- |
| NIST 800-171 | Protect CUI |
| NIST 800-53 | Security and Privacy Controls |

## 4. Historical Timeline
الدرس وضح تاريخ ظهور PCI DSS.

قبل PCI DSS، شركات بطاقات الدفع الكبيرة كان لكل شركة منها Security Standards خاصة بيها.

الشركات الخمس:

- Visa
- Mastercard
- American Express
- Discover
- JCB

في 2004 تم دمج المعايير المختلفة في PCI DSS.

الفكرة كانت توحيد المتطلبات الأمنية على المؤسسات اللي بتتعامل مع Cardholder Data.

## 5. Compliance Enforcement
إزاي نعرف إن الشركة ملتزمة فعلاً؟

عن طريق Auditing.

الدرس بيشرح 3 مراحل أساسية:

**1. Enforce by Certified Entities**

بيتم الاستعانة بجهات متخصصة في الـ Auditing لمراجعة مدى الالتزام بالمتطلبات.

أمثلة: Deloitte, BDO, Protiviti.

**2. Validated via Evidence Collection**

الـ Auditors بيجمعوا Evidence من الأنظمة والعمليات الأمنية ويتحققوا منها.

مثال:

- Firewall Configurations.
- Access Logs.
- Vulnerability Scan Results.
- Incident Response Records.
- Security Policies.

**3. Provide Attestation via Reports**

بعد انتهاء الـ Audit، يتم إصدار تقارير توضح نتائج التقييم ومدى الالتزام والمتطلبات التي تم التحقق منها.

**مثال الدرس:** Palo Alto Networks بتستخدم BDO في Annual SOC 2 Type II Audit.

ملحوظة: SOC 2 Type II هو Attestation Report وليس قانوناً مثل GDPR أو HIPAA.

## 6. How Often Do Organizations Get Audited?
مش كل الشركات بتخضع لنفس مستوى التدقيق.

Audit Frequency بتعتمد على:

- نوع الـ Regulation.
- حجم المؤسسة.
- نوع الخدمة أو المنتج.
- الصناعة.
- عدد المعاملات المالية.

مثلاً في PCI DSS، مستوى التدقيق بيختلف حسب عدد Payment Card Transactions وطبيعة المؤسسة ودورها في بيئة الدفع.

كلما زادت المسؤولية وحجم المعاملات، ممكن تزيد متطلبات التحقق والتدقيق.

## 7. How Do Auditors Validate Compliance?
الـ Auditors بيجمعوا Evidence علشان يتأكدوا إن الشركة بتطبق المتطلبات.

مثلاً لو المتطلب بيقول إن الوصول للأنظمة الحساسة لازم يكون محدوداً:

الـ Auditor ممكن يطلب:

1. Active Directory User Lists.
2. Group Memberships.
3. Access Control Policies.
4. Authentication Logs.
5. Evidence of Periodic Access Reviews.

**نقطة مهمة في الدرس:** مش شرط Evidence مقبولة عند Auditor تكون مقبولة بنفس الشكل عند Auditor آخر.

الـ Evidence لازم تكون مرتبطة بالـ Requirement وتثبت تطبيقه فعلياً.

## 8. Compliance and Cybersecurity
هنا نربط الموضوع بشغلك كـ SOC Analyst.

الشركات مش كفاية إنها تقول إنها بتطبق Security Controls؛ لازم تكون قادرة تثبت ده.

أمثلة:

| Compliance Requirement | Cybersecurity Evidence |
| --- | --- |
| Access Control | IAM Logs, RBAC Policies |
| Endpoint Protection | EDR Deployment Reports |
| Network Security | Firewall Logs and Rules |
| Vulnerability Management | VA Scan Reports |
| Incident Response | Incident and Case Records |
| Monitoring | SIEM Alerts and Dashboards |
| Data Protection | DLP Events and Encryption Policies |

يعني الـ SOC مش بس بيكتشف الهجمات، لكنه كمان بيساهم في توفير Evidence للـ Compliance Audits.

## 9. Consequences of Non-Compliance
إيه اللي ممكن يحصل لو الشركة مش ملتزمة؟

**Fines and Penalties**

غرامات مالية وعقوبات قانونية.

**Loss of Customer Trust**

فقدان ثقة العملاء والسمعة.

**Forced Leadership Departure**

استقالة أو إقالة مسؤولين في الإدارة.

**Reduced Organization Valuation**

انخفاض قيمة الشركة.

**Potential Jail Time**

احتمال التعرض لعقوبات جنائية في بعض الحالات.

## Real-World Example: Anthem HIPAA Breach
![image](assets/platform-management-029.jpg)

شركة Anthem حصل عندها Data Breach أدى إلى تعرض بيانات صحية وشخصية للخطر.

حسب الدرس:

- دفعت \$16 Million لتسوية مع HHS/OCR بسبب HIPAA violations.
- دفعت \$115 Million في Class Action Settlement مع المتضررين.

أسباب المخالفات تضمنت:

- عدم إجراء Enterprise-wide Risk Analysis بشكل كافٍ.
- ضعف Security Monitoring.
- عدم كفاية Incident Detection and Response.
- ضعف Access Controls.

**الدرس المستفاد:** عدم تطبيق Security Controls مش بس بيزود احتمالية الاختراق، لكنه ممكن يؤدي إلى مسؤولية قانونية ومالية كبيرة.

## 10. Cortex XSIAM and Compliance
دي أهم نقطة في ربط الدرس بالمنتج اللي بتدرسه.

إزاي Cortex XSIAM يساعد المؤسسات في الـ Compliance؟

عن طريق توفير:

1. **Dashboards:** عرض Security Metrics بشكل واضح.
2. **Reports:** إنشاء تقارير قابلة للمراجعة.
3. **XQL:** استخراج وتحليل البيانات من مصادر مختلفة.
4. **Evidence Collection:** توفير بيانات تساعد في إثبات تطبيق Security Controls.
5. **Monitoring:** متابعة الأنشطة الأمنية واكتشاف المخالفا

## Cortex Infrastructure and Access Management

## Cortex Infrastructure Services
## أولًا: يعني إيه Infrastructure Services؟
Cortex instance مش بيشتغل لوحده؛ هو بيعتمد على خدمات Cloud من Palo Alto Networks بتوفر له إمكانيات إضافية.

كل Cortex instance لازم يكون مربوط بالخدمات المناسبة، والخدمات دي لازم تكون في **نفس الـ Region** الخاص بالـ Cortex instance.

مثال:

لو الـ Cortex instance بتاع شركتك موجود في Europe Region، لازم الخدمات المرتبطة بيه تكون متوافقة مع نفس الـ Region.

السبب الأساسي هو **Data Residency**:

يعني البيانات تفضل داخل المنطقة الجغرافية المحددة، بدل ما تنتقل لمنطقة Cloud مختلفة.

## أهم Infrastructure Services
**WildFire**

![image](assets/platform-management-030.jpg)

Included service

- بيحلل الملفات غير المعروفة (Unknown Files) لاكتشاف التهديدات.
- بيوفر Real-time Threat Analysis.
- الملفات المعروفة بيكون ليها Verdict جاهز.
- مش بتنشئ WildFire instance خاصة بيك؛ بتستخدم الخدمة المشتركة المتاحة في الـ Region.

![image](assets/platform-management-031.jpg)

**Cloud Identity Engine (CIE)**

Optional service

- بيجيب Identity Information من الـ Directory بتاع المؤسسة.
- بيدعم ربط Cortex بمعلومات Active Directory.
- بيساعد في استخدام Users وGroups وOrganizational Units في Policies.
- تقدر تنشئ Custom CIE instance.

**خلي بالك من نقطة امتحان مهمة:**

| المقارنة | WildFire | CIE |
| --- | --- | --- |
| الوظيفة | File threat analysis | Identity information |
| الحالة | Included | Optional |
| Instance | Shared regional service | Custom instance ممكن |
| License | لا يحتاج | لا يحتاج |
| Integration | غالبًا تلقائي مع Cortex الجديد | يحتاج إعداد وربط |

## Regional Architecture
كل Cortex instance بيكون مربوط بـ Region محدد.

مثال عملي:

- Cortex Instance: Europe
- WildFire: Europe
- CIE: Europe

الهدف إن البيانات تفضل في نفس الـ Region.

**معلومة مهمة:** لما Palo Alto تعلن عن Region جديد لـ Cortex، مش شرط تلاقي WildFire Cloud متاح فيه فورًا.

كمان الملفات اللي بتترفع إلى WildFire بتفضل في المنطقة المرتبطة بالـ Cortex instance.

## إدارة Infrastructure Services
عندنا 3 منصات أساسية:

| Platform | الاستخدام الأساسي |
| --- | --- |
| Cortex Gateway | إدارة خدمات وInstances وصلاحيات عبر أكثر من Cortex instance |
| Customer Support Portal (CSP) | إدارة حسابات وخدمات Palo Alto المرتبطة بالعميل |
| Palo Alto Networks Hub | الوصول للتطبيقات والخدمات، ويُستخدم بشكل أساسي لإدارة CIE |

**Palo Alto Networks Hub:**

- الدخول باستخدام CSP credentials.
- المستخدم بيشوف التطبيقات والخدمات المسموح له بالوصول ليها فقط.
- ممكن تغيّر الـ CSP account الحالي لو عندك صلاحية على أكثر من حساب.

## 2. Cloud Identity Engine (CIE)
## CIE بيعمل إيه؟
CIE هو Cloud Service بيوفر لـ Cortex معلومات الهوية من الـ Directory الخاص بالشركة.

كان اسمه القديم:

**Directory Sync Service (DSS)**

تخيل عندك Active Directory فيه:

- Users
- Groups
- Computers
- Organizational Units (OUs)

CIE بيجمع المعلومات دي ويوصلها لـ Cortex علشان تقدر تستخدمها في بناء Policies مبنية على هوية المستخدم أو المجموعة.

مثال:

بدل ما تعمل Policy على IP Address فقط، ممكن تستخدم معلومات زي:

- User belongs to Domain Admins.
- User belongs to Finance Group.
- Computer belongs to a specific OU.

وده بيخلي الـ Policy أكثر ارتباطًا بهوية المستخدم.

## CIE Architecture
![image](assets/platform-management-032.jpg)

الـ Deployment بيتكون من جزئين:

1. **Cloud-based CIE Instance:** الخدمة الموجودة على Cloud.
2. **On-premises Windows Agents:** Agents متصلة بالـ Domain Controllers.

الـ Workflow:

**Active Directory**

Users / Groups / Computers / OUs

**CIE Windows Agents**

Connected to Domain Controllers

Directory information uploaded periodically

**Cloud Identity Engine**

Cloud-based CIE instance

**Cortex Instance**

Uses identity information in policies

### Data Synchronization
الـ Agents بتبعت Directory Data للـ CIE كل:

- 6 hours
- 12 hours
- 24 hours

والـ frequency دي قابلة للتعديل من Web Interface الخاص بالـ CIE.

**نقطة مهمة:** ده مش معناه إن CIE بيعمل Real-time synchronization؛ حسب الدرس، البيانات بتترفع بشكل دوري.

### CIE Relationship
- Cortex instance واحدة بتتربط بـ **CIE instance واحدة**.
- CIE instance واحدة ممكن تتصل بأكثر من **AD Domain**.

مثال:

CIE واحدة ممكن تجمع معلومات من:

- `company.local`
- `branch.company.local`
- `subsidiary.local`

وبعد كده Cortex يستخدم الـ Identity Data.

### Pairing CIE with Cortex
المسار داخل Cortex Management Console:

`Settings > Configurations > Integrations > Cloud Identity Engine`

من هناك تقدر:

- **Edit:** تعديل الـ Pairing.
- **Delete:** حذف الـ Pairing.
- اختيار CIE instance من الـ Instances المتاحة.

## 3. Access Control
هنا بننتقل من الخدمات اللي Cortex بيعتمد عليها إلى التحكم في المستخدمين اللي بيدخلوا على الـ Management Console.

الفكرة إن مش كل شخص في الـ SOC المفروض يكون عنده نفس الصلاحيات.

مثلًا:

- SOC Analyst T1: يشوف Alerts/Issues ويعمل Investigation.
- SOC Team Lead: يراجع الحالات ويدير بعض العمليات.
- Administrator: يدير إعدادات النظام والمستخدمين والصلاحيات.

عندنا مفهومين لازم تفرق بينهم:

1. **Role-Based Permissions:** المستخدم مسموح له يعمل إيه؟
2. **Scope-Based Access Control (SBAC):** المستخدم مسموح له يشتغل على أنهي موارد أو Endpoints؟

## Cortex Role Management
إدارة الـ Roles ممكن تتم من مكانين:

| المكان | نطاق الإدارة |
| --- | --- |
| Cortex Gateway | إدارة Roles وPermissions لأكثر من Cortex instance مرتبطة بنفس CSP account |
| Cortex Management Console | إدارة Roles وPermissions للـ Cortex instance الحالية فقط |

دي نقطة امتحان مهمة: الفرق الأساسي هو **Scope of Management**.

## Predefined Cortex Roles
Palo Alto بتوفر Roles جاهزة، وأهم مثالين في الدرس:

**Account Admin**

Account-level privileges

- عنده صلاحيات كاملة على CSP account.
- يقدر يعمل Activate لـ Cortex instances جديدة على الحساب.

**Instance Administrator**

Instance-level privileges

- عنده صلاحيات كاملة على Cortex instance محددة.
- الـ Instance لازم تكون اتعملها Activation بالفعل بواسطة Account Admin.

**مثال عملي:**

شركة عندها Cortex instance في Europe وواحدة في US.

- Account Admin يقدر يدير الحساب ويعمل Activation للـ Instances.
- Instance Administrator مسؤول عن إدارة Instance معينة، مش بالضرورة كل الـ Instances.

## Custom Roles
تقدر تعمل Role بنفسك وتحدد الصلاحيات المطلوبة.

المسار:

`Settings > Configurations > Access Management > Roles`

بعدها:

1. اضغط **+ New Role**.
2. اكتب Role Name.
3. حدد الـ Permissions.
4. اختار نوع الصلاحية:
   - **View:** مشاهدة فقط.
   - **View/Edit:** مشاهدة وتعديل.
5. اضغط Save.

مثال: تعمل Role باسم `SOC-T1-Analyst` وتديه صلاحيات مشاهدة الـ Issues والـ Cases وبعض وظائف التحقيق، من غير ما تديه صلاحيات تعديل إعدادات النظام.

## 4. Scope-Based Access Control (SBAC)
دي من أهم النقاط في الدرس.

## يعني إيه SBAC؟
SBAC اختصار لـ **Scope-Based Access Control**.

وظيفته إنه يحدد نطاق الموارد اللي المستخدم يقدر يوصل لها داخل Cortex.

بمعنى:

- Role بيحدد المستخدم يقدر يعمل إيه.
- Scope بيحدد المستخدم يقدر يعمل ده على أنهي موارد.

### مثال عملي
عندك شركتين أو إدارتين داخل المؤسسة:

- Finance Department
- IT Department

وعندك Analyst مسؤول عن أجهزة Finance فقط.

ممكن تديه:

- Role: يسمح له بعمل Investigation.
- Scope: يسمح له بالوصول إلى Finance Endpoints فقط.

بالتالي، حتى لو عنده صلاحية Investigation، مش هيكون عنده نفس الوصول لأجهزة IT خارج الـ Scope المحدد له.

## SBAC Scoping Methods
الـ Scope بيتحدد باستخدام **Tags**، والدرس بيذكر إن Endpoint Groups القديمة بقت ممثلة باستخدام Endpoint Group Tags، من غير ما يتغير الـ Scope الموجود بالفعل.

SBAC ممكن يؤثر على أكثر من جزء في Cortex:

| Functional Area | تأثير SBAC |
| --- | --- |
| Endpoint Administration | إدارة الـ Endpoints المسموح بها فقط |
| Action Center | تنفيذ ومتابعة Actions على الـ Endpoints المسموح بها فقط |
| Dashboards & Reports | التحكم في الوصول إلى Agent-related widgets الخاصة بالـ Endpoints المسموح بها |
| Cases & Issues | التحكم في الوصول إلى Cases وIssues الفردية |

### مثال من شغل SOC
تخيل إن عندك Analyst مسؤول عن مجموعة أجهزة اسمها `Finance-Endpoints`.

لو الـ Scope بتاعه مربوط بالمجموعة دي:

- يقدر يدير الأجهزة الموجودة داخل النطاق المسموح.
- يقدر ينفذ Actions على الأجهزة المسموح بها.
- يقدر يشوف بيانات الـ Agent المرتبطة بالأجهزة دي في الـ Dashboards.
- يقدر يوصل إلى الـ Cases والـ Issues المسموح له بها.

**مهم:** SBAC مش مجرد إخفاء أجهزة من الـ Dashboard؛ هو بيحدد نطاق الوصول والعمليات في الأجزاء المدعومة من المنصة.

## Configure SBAC
المسار:

`Settings > Configurations > Access Management > Users`

الخطوات:

1. ابحث عن المستخدم.
2. اعرض الـ User Details.
3. راجع **Endpoint Scope**.
4. استخدم Action Icons الموجودة في نهاية صف المستخدم لتعديل أو إزالة الـ Scope.

مثال الدرس: المستخدم `Admin` عنده Endpoint Scope بقيمة `All Endpoints`.

وده معناه إن نطاق الـ Endpoints المسموح له بيشمل كل الأجهزة.

## الفرق بين Role وSBAC — احفظها
Role

**What can the user do?**

مثال: View Issues, Edit Configurations, Perform Actions.

SBAC / Scope

**Which resources can the user access?**

مثال: Finance Endpoints only, specific Cases or Issues.

يعني ممكن مستخدمين يكون عندهم نفس الـ Role، لكن كل واحد عنده Scope مختلف.

## Bring Your Own Keys (BYOK)

## What is BYOK?
**BYOK = Bring Your Own Keys**

هي ميزة بتسمح للمؤسسة إنها تستخدم مفاتيح التشفير الخاصة بيها لتشفير بيانات الـ Cortex Tenant **at rest**.

يعني إيه At Rest؟

البيانات ممكن تكون:

- Data stored in databases.
- Security logs.
- Events.
- Tenant information.

عند تخزين البيانات، بيتم تشفيرها باستخدام Encryption Key.

مع BYOK، المؤسسة بتقدر تستورد مفاتيحها الخاصة وتتحكم بشكل أكبر في عملية إدارة مفاتيح التشفير.

![image](assets/platform-management-033.jpg)

**ملحوظة مهمة:** BYOK مش معناه إن البيانات بتتنقل عندك On-premises، أو إنك بتلغي الـ Cloud KMS. في الدرس، Cortex بيستخدم Dedicated KMS موجود في GCP Tenant الخاص بالمؤسسة، وبيتم استيراد المفاتيح إليه.

## 2. BYOK Capabilities and Requirements
## Core Key Management Capabilities
الدرس بيركز على مجموعة إمكانيات:

- Import Encryption Keys: استيراد مفاتيح التشفير الخاصة بالمؤسسة.
- Key Rotation: تغيير مفاتيح التشفير بشكل دوري.
- Audit Logs: تسجيل عمليات إدارة المفاتيح.
- Key Disabling: تعطيل المفاتيح عند الحاجة.

## BYOK Requirements
دي من أهم النقاط اللي ممكن تيجي في الامتحان.

| Requirement | التفاصيل |
| --- | --- |
| Tenant Availability | متاح للـ New Tenants فقط، وليس Existing Tenants حسب الدرس |
| XSIAM License | جميع أنواع XSIAM licenses |
| XDR | من خلال Feature Flag |
| XSOAR | من خلال Feature Flag |
| Key Length | 32 Bytes |
| Key Type | Symmetric Encryption Key |
| Key Format | Unencoded Binary Data |
| Setup Time | إكمال العملية خلال 3 أيام من بدايتها |

### ليه 32 Bytes؟
لأن المفتاح المطلوب طوله 32 Bytes.

\\\[
32 \\times 8 = 256 \\text\{ bits\}
\\\]

وده يتوافق مع AES-256 key length.

**خلي بالك من الفرق:**

- 32 Bytes = 256 Bits.
- 32 Characters مش شرط تساوي 32 Bytes.
- لو المفتاح موجود في Base64 أو أي Encoding، لازم يتم Decode قبل التأكد من الطول الفعلي.

مثال:

لو عندك مفتاح Base64 طوله 44 Character، ده مش معناه إن المفتاح نفسه 44 Bytes؛ بعد Decode ممكن يكون 32 Bytes.

### Three-Day Requirement
بمجرد ما تبدأ عملية Import Key، عندك 3 أيام لإكمال العملية.

لو الوقت انتهى قبل ما تخلص:

- عملية الاستيراد الحالية لا تكتمل.
- لازم تبدأ العملية من جديد.

## 3. BYOK Architecture
## Dedicated KMS
Cortex BYOK بيستخدم Dedicated Key Management System داخل GCP Tenant الخاص بالمؤسسة.

يعني في Multi-Tenant Environment، كل Tenant بيكون له KMS وKeys منفصلة ومدارة بشكل مستقل.

مثال:

**Organization — GCP Environment**

**Tenant A**

KMS A

Keys for Tenant A

**Tenant B**

KMS B

Keys for Tenant B

Each tenant has its own separately managed KMS and key material.

بالتالي، لو المؤسسة عندها 3 Cortex Tenants، لازم تولّد وتستورد المفاتيح لكل Tenant بشكل منفصل.

## Two Encryption Keys
Cortex BYOK بيستخدم مفتاحين لتشفير البيانات At Rest:

| Key | الاستخدام |
| --- | --- |
| Key 1 | BigQuery |
| Key 2 | باقي الخدمات داخل الـ Tenant |

ممكن تستخدم نفس المفتاح للاتنين، لكن التوصية الأمنية هي إنشاء مفتاحين منفصلين.

**ليه؟**

ده بيحقق Better Separation of Duties ويقلل تأثير اختراق أو مشكلة في مفتاح واحد على باقي الخدمات.

## 4. Key Import Workflow
دي أهم نقطة تقنية في الدرس.

## أولًا: يعني إيه Key Wrapping؟
Key Wrapping هو حماية مفتاح التشفير نفسه باستخدام Cryptographic Key آخر أثناء نقله.

بدل ما تبعت المفتاح الأصلي مباشرة، بيتم تغليفه تشفيريًا قبل الإرسال.

الفكرة:

**Original Symmetric Key**

32-byte key material

**Public Key**

Wraps the symmetric key

**Wrapped Key Material**

Protected during transit

**Google Cloud KMS**

Uses the private key to unwrap it

### Public Key vs Private Key
| Key | الوظيفة |
| --- | --- |
| Public Key | يستخدم في تشفير/Wrap المفتاح المراد استيراده |
| Private Key | موجود داخل Google Cloud، ويستخدم لفك الـ Wrapping |

الـ Private Key بيكون محميًا داخل Google Cloud، وبيكون الوصول إليه محدودًا بنطاق عملية الـ Import Job.

الهدف إن Google Cloud ما يقدرش يستخدم الـ Private Key لفك المفتاح المستورد خارج نطاق عملية الاستيراد المصرح بها.

## Step 1: Generate New Key
في الخطوة دي:

1. الـ Administrator يولّد Symmetric Encryption Key جديد.
2. ينشئ Import Job.
3. يحدد Target Key Ring.
4. يحدد Target Key.
5. يتم استخدام Public Key لعمل Wrapping للمفتاح.

**مصطلحات لازم تفرق بينها:**

- Key Material: البيانات الفعلية اللي بتكوّن المفتاح.
- Key Ring: Container لتنظيم المفاتيح داخل KMS.
- Import Job: عملية مخصصة لاستيراد Key Material.
- Wrapping Key: المفتاح المستخدم لحماية المفتاح أثناء النقل.

## 5. Benefits of BYOK
| Benefit | المعنى |
| --- | --- |
| Greater Control | المؤسسة تتحكم بشكل أكبر في مفاتيح التشفير |
| Eliminate Reliance | تقليل الاعتماد على المفاتيح الافتراضية أو أنظمة إدارة مفاتيح خارجية |
| Compliance | دعم متطلبات الامتثال من خلال Key Rotation وAudit Logs |
| Minimize External Risks | تقليل المخاطر المرتبطة بالاعتماد على بيئات خارجية |

## مثال SOC / Compliance
تخيل إن شركة Financial Institution بتخزن Security Logs على Cortex، وعندها متطلبات تنظيمية بخصوص التحكم في مفاتيح التشفير.

الـ Auditor ممكن يطلب:

- إثبات إن البيانات مشفرة At Rest.
- معرفة مين يقدر يدير Encryption Keys.
- سجل عمليات Key Rotation.
- إثبات إن عمليات إدارة المفاتيح متراقبة.

BYOK بيساعد الشركة في تقديم Evidence عن إدارة المفاتيح والتحكم فيها.

**مهم:** BYOK بيساعد في تلبية متطلبات Compliance، لكنه مش معناه إن المؤسسة أصبحت Compliant تلقائيًا.

## AES-256
الدرس بيذكر إن التشفير الافتراضي للبيانات At Rest بيستخدم AES-256، مع Key Management System مخصص وضوابط وصول وتدقيق.

AES هو Symmetric Encryption Algorithm.

يعني نفس المفتاح بيُستخدم للتشفير وفك التشفير.

## 6. Setup and Manage BYOK
## BYOK Setup
الـ BYOK بيتعمل أثناء **Tenant Activation**.

المسار العام:

1. افتح Cortex Gateway.
2. اختار Tenant.
3. اضغط Activate لو بتفعّله لأول مرة.
4. اتبع Tenant Activation Wizard.
5. اختار Set Up Encryption Keys.
6. أكمل خطوات استيراد المفاتيح.

لو عملية Activation بدأت قبل كده واتوقفت، تقدر تلاقي الـ Tenant في Available Tenants وتكمل من Set Up Encryption Keys.

## Managing Keys
عندك 3 عمليات أساسية:

### A. Rotate Encryption Key
Key Rotation معناها استبدال مفتاح التشفير بمفتاح جديد.

المسار:

`Cortex Gateway > Tenant > Additional Options > Rotate Encryption Key`

بعدها اتبع خطوات BYOK Setup.

**لو العملية اتوقفت:**

تقدر تستأنفها من:

`Additional Options > Continue Rotation`

**لو عايز تلغيها قبل ما تكتمل:**

تقدر تختار Cancel Rotation من نفس القائمة.

### نقطة مهمة جدًا: What happens to existing data?
حسب الدرس:

بعد اكتمال Rotation:

- المفتاح الجديد يصبح Primary Encryption Key للبيانات الجديدة.
- البيانات القديمة تظل متاحة باستخدام المفتاح القديم.
- مش مطلوب إعادة تشفير كل البيانات القديمة.

**Key Rotation Example**

**Old Key**

Existing Data

**New Key**

New Data

Old data remains accessible through the old key; new data uses the new primary key.

### B. Verify Key Rotation
تقدر تتأكد إن Key Rotation اكتملت عن طريق:

**Audit Logs**

وده مهم جدًا للـ Compliance والـ Auditing.

### C. Disable All Keys & Deactivate Tenant
المسار:

`Cortex Gateway > Tenant > Additional Options > Disable All Keys & Deactivate Tenant`

Critical operation

العملية دي خطيرة جدًا.

**مين يقدر ينفذها؟**

فقط المستخدم اللي عنده **Account Admin** Role.

**إيه اللي بيحصل؟**

- كل Encryption Keys بتتعطل.
- الـ Tenant بيتعمله Deactivation.
- الـ Tenant يصبح Inaccessible وغير Operational.
- التواصل مع Agents ممكن يتأثر.
- Agents ممكن تفشل في استقبال Policy Updates وConfigurations ومعلومات مهمة.
- ممكن يحصل Data Loss.

إعادة تفعيل المفاتيح والـ Tenant مش مجرد ضغطة زر؛ بتحتاج تدخل يدوي من **Cortex XSIAM Customer Success Team**.

## Cortex Enterprise Multi-Tenant License Management

## Multitenancy

## What Is Multitenancy?
**Multitenancy** هي Software Architecture بتسمح لـ Single Application Instance إنها تخدم مجموعات مستقلة من المستخدمين اسمها **Tenants**.

في مجال Security Operations، ده معناه إنك تقدر تدير عدة Customers أو Subsidiaries من منصة مركزية واحدة، مع ضمان Data Segregation.

مثال عملي:

شركة MSSP بتقدم SOC Services لـ 10 شركات مختلفة.

بدل ما تعمل إدارة منفصلة بالكامل لكل عميل، تقدر تستخدم Main Tenant لإدارة Child Tenants من مكان مركزي.

![image](assets/platform-management-034.jpg)

## 2. Cortex Multitenancy Architecture
عندنا نوعين أساسيين:

![image](assets/platform-management-035.jpg)

### A. Main Tenant (Parent Tenant)
هو نقطة الإدارة المركزية.

مسؤولياته:

- Access and manage Child Tenants.
- Allocate licenses.
- Configure users and roles.
- Monitor overall security.
- Centralized administration.

**SOC Example:** SOC Manager يقدر يدير بيئات العملاء المختلفة من الـ Main Tenant.

### B. Child Tenant
يمثل Customer أو Subsidiary داخل النظام.

كل Child Tenant عنده:

- Isolated Cortex XSIAM instance.
- Dedicated data storage.
- Independent configurations.
- Data isolated from other Child Tenants.

**SOC Example:**

لو Customer A عنده Security Incident، بياناته موجودة في Child Tenant الخاص به، ومش متاحة مباشرة لـ Customer B.

## 3. Benefits of Multitenancy
الدرس بيحدد 3 فوائد رئيسية:

### 1. Data Segregation
Data Isolation

- Each tenant's data is completely isolated.
- Ensures privacy and compliance.
- No data is shared between tenants.
- No tenant data is stored on the Main Tenant.

**SOC Example:**

Customer A عنده Incident يحتوي على IPs وUsernames وEndpoint Logs.

Customer B لا يستطيع الوصول إلى البيانات دي.

**Exam Keyword:** Data Isolation / Privacy / Compliance.

### 2. Centralized Management
Single Console

- Administrators can monitor and manage all tenants from one console.
- Centralized license pool.
- Licenses can be allocated to Child Tenants.

**SOC Example:**

MSSP عنده 20 Customer، والـ Account Administrator يقدر يدير توزيع الـ Licenses من Main Tenant بدل إدارة كل Tenant بشكل منفصل.

**Exam Keyword:** Single Console / License Allocation / Central Administration.

### 3. Flexibility and Scalability
- Customize security configurations for each tenant.
- Customize security policies individually.
- Dynamically allocate resources as needed.
- Scale as organizational requirements change.

**SOC Example:**

Customer A محتاج Policy صارمة للـ Endpoint Protection، بينما Customer B محتاج Configuration مختلفة.

تقدر تخصص Security Configuration لكل Tenant بشكل مستقل.

**Exam Keyword:** Customization / Dynamic Resource Allocation / Scalability.

## 4. MSSP vs Large Enterprise
| MSSP | Large Enterprise |
| --- | --- |
| Manages multiple customers | Manages subsidiaries |
| Customer A, B, C | Company divisions |
| Customer data isolation | Business unit isolation |
| Central SOC operations | Central security administration |

الاثنين بيستخدموا Multitenancy لنفس الهدف الأساسي: **Centralized Security Management with Data Isolation.**

## Multi-Tenant Licensing Models & Child Tenant Activation

الجزء ده بيشرح موضوعين مهمين:

1. أنواع تراخيص الـ Multitenancy.
2. خطوات إضافة وربط Child Tenant مع Main Tenant.

خلينا نشرحهم من منظور SOC وAccount Administration.

## Part 1: Multi-Tenant Licensing Models
عندنا نوعين من Licensing Models:

Model 1

**Customer-Owned Licensing**

Also known as **Co-Managed**.

كل Customer بيشتري XSIAM License خاص بيه بشكل مستقل.

Model 2

**Central Licensing**

Also known as **Fully Managed**.

الـ Parent Organization بتشتري Main Tenant License بالإضافة إلى Resource Pool لتوزيعه على Child Tenants.

## 1. Customer-Owned Licensing (Co-Managed)
في النموذج ده، كل شركة بتشتري الترخيص الخاص بيها بشكل منفصل.

**Example: MSSP**

تخيل MSSP عنده 3 عملاء:

![image](assets/platform-management-036.jpg)

كل Customer عنده:

- XSIAM License خاص به.
- Contract مستقل.
- Tenant مستقل.

بعد شراء التراخيص، بيتم عمل **Manual Pairing** بين Parent Tenant والـ Child Tenants.

**Important:** في Customer-Owned، كل عميل مسؤول عن شراء الترخيص الخاص به، والـ Pairing بيتم يدويًا.

## 2. Central Licensing (Fully Managed)
النموذج ده غالبًا مخصص للـ Large Enterprises اللي عندها Subsidiaries كثيرة.

الـ Parent Organization بتشتري:

- Main Tenant License.
- Pool of Resources للـ Child Tenants.

الـ Resource Pool بيشمل:

| Resource | Description |
| --- | --- |
| Number of Child Tenants | عدد البيئات الفرعية |
| Number of Employees (FTE) | عدد الموظفين |
| Data Ingestion (GB/day) | كمية البيانات اليومية |

### Example from the lesson
Enterprise عندها:

- 7,500 Full-Time Employees.
- 750 GB/day Data Ingestion.
- 3 Subsidiaries.

الـ Account Administrator يوزّع الموارد حسب احتياجات كل Subsidiary.

**Central Resource Pool**

![image](assets/platform-management-037.jpg)

يعني الـ Parent Tenant عنده Resource Pool، والـ Account Administrator بيحدد لكل Child Tenant حصته.

## 3. Dynamic License Allocation
دي من أهم نقاط .

في Central Licensing، الـ Administrator يقدر يدير الموارد بشكل Dynamic من خلال **Cortex Gateway**.

عنده 3 عمليات رئيسية:

### A. Tenant Allocations
يقدر يعمل:

- Increase allocation.
- Decrease allocation.

مثلاً يرفع Ingestion من 100 GB/day إلى 150 GB/day لو فيه Resources متاحة.

### B. Adding Tenants
لو فيه Resources متاحة في الـ Central Pool، يقدر يضيف Child Tenant جديد من Cortex Gateway.

### C. Deleting Tenants
لو حذف Child Tenant:

- كل بيانات الـ Child Tenant يتم حذفها نهائيًا.
- الموارد المخصصة له ترجع إلى Main Tenant Pool.

Important Exam Point

Deleting a Child Tenant permanently removes all its data.

## Part 2: Child Tenant Activation Process
الجزء ده بيشرح إزاي نضيف Child Tenant حسب نوع الـ Licensing Model.

## A. Central Licensing – Adding Child Tenant
العملية تتم من خلال **Cortex Gateway**، ويجب تسجيل الدخول بحساب Account Administrator الخاص بالـ Parent Tenant.

1. **Step 1 – Login**
   

   افتح Cortex Gateway وسجّل الدخول باستخدام Account Administrator الخاص بالـ Parent Tenant.
   

2. **Step 2 – Add Child Tenant**
   

   اضغط على Ellipsis (⋯) الموجودة بجوار Parent Tenant، ثم اختار:
   

   

   `Add Child Tenant`
   

   

![image](assets/platform-management-038.jpg)

3. **Step 3 – Fill Mandatory Fields**
   

   هتدخل البيانات التالية:
   

   

![image](assets/platform-management-039.jpg)

   | Field | Meaning |
   | --- | --- |
   | Child Tenant Name | اسم الـ Tenant |
   | Child Tenant Subdomain | Subdomain الخاص بالـ Public FQDN |
   | Assign # of Employees | عدد الموظفين المخصصين |
   | Assign # of Gigabytes | معدل Ingestion المخصص GB/day |
4. **Step 4 – Optional Add-ons**
   

   راجع Add-On fields لو المؤسسة اشترت أي License Add-ons مع الـ Multi-Tenant License.
   

![image](assets/platform-management-040.jpg)

1. **Step 5 – Encryption & Activation**
   - اختار Encryption Method من Advanced Menu.
   - وافق على Terms of Service.
   - اضغط Activate.

![image](assets/platform-management-041.jpg)

### Verify Activation
بعد الضغط على Activate:

**Activation In Progress**

الـ XSIAM Child Tenant بيتم Provisioning له، والعملية ممكن تستغرق حوالي ساعة.

احفظ إن وقت Provisioning المذكور في الدرس هو **About one hour**.

## B. Customer-Owned Licensing – Pairing Process
هنا فيه اختلاف مهم جدًا.

في Customer-Owned، الـ Child Tenant عنده License مستقل، والـ Main Tenant هو اللي بيبعت Pairing Request.

1. **Step 1 – Main Tenant**
   

   سجّل الدخول على Main Tenant باستخدام Account Admin.
   

   

   اذهب إلى:
   

   

   `Settings > Configurations > Tenant Management`
   

   

   ثم اضغط:
   

   

   `+ Pair Tenant`
   

   

![image](assets/platform-management-042.jpg)

2. **Step 2 – Select Child Tenant**
   

   من Pair Tenant Dialog اختار Child Tenant من القائمة.
   

   

   القائمة بتعرض فقط الـ Tenants المسموح بعمل Pairing معها.
   

   

   اضغط Pair لإرسال الطلب.
   

   

![image](assets/platform-management-043.jpg)

3. **Step 3 – Check Pairing Status**
   

   راجع عمود:
   

   

   `PAIRING STATUS`
   

   

![image](assets/platform-management-044.jpg)

   

   لو الحالة Pending، معناها إن Child Tenant لم يقبل أو يرفض الطلب حتى الآن.
   

4. **Step 4 – Child Tenant Approval**
   

   سجّل الدخول إلى Child Tenant.
   

   

   افتح Notifications.
   

   

   هتلاقي Pairing Request، وبعدها اختار:
   

   

   `Approve` أو `Decline`.
   

   

![image](assets/platform-management-045.jpg)

5. **Step 5 – Verify Pairing**
   

   ارجع إلى Main Tenant وافتح Tenant Management.
   

   

   لو العملية نجحت، الحالة هتتحول إلى:
   

   

   Paired
   

   

![image](assets/platform-management-046.jpg)

### What does Declined mean?
الدرس بيذكر سببين:

1. Child Tenant Administrator اختار Decline.
2. Child Tenant Administrator بدأ عملية Unpairing.
