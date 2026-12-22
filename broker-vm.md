# Broker VM

## Broker VMOverview

## What is Broker VM?
الـ **Broker VM (Virtual Machine)** عبارة عن Secure Virtual Appliance بتشتغل داخل الـ Internal Network عندك، وبتعمل كوسيط بين الشبكة الداخلية وCortex الموجود على الـ Cloud.

يعني بدل ما كل جهاز أو Security Device يتصل مباشرة بالـ Cortex Cloud، ممكن يمرر البيانات من خلال Broker VM.

![image](assets/broker-vm-001.jpg)

**وظائفه الأساسية:**

- Collect Logs من Third-party devices.
- Forward data to Cortex Cloud.
- Route Cortex Agent traffic.
- Cache Agent Installers and Content Updates.
- Run different Applets لتوفير خدمات مختلفة.

### مثال عملي في SOC
افترض إن عندك البيئة دي:

| Device | Data |
| --- | --- |
| Windows Endpoints | Process / File Events |
| FortiGate | Firewall Syslog |
| Windows Domain Controller | Windows Event Logs |
| Linux Server | System Logs |

الـ Broker VM ممكن يستقبل البيانات من الأجهزة دي ويرسلها إلى Cortex.

**Data Flow**

**Internal Network**

Windows / FortiGate / Domain Controller

**Broker VM**

Secure Communication + Applets

**Cortex Cloud**

Data Layer → Analytics → Detection → Issues

## 2. Broker VM with Agents vs Without Agents
دي نقطة مهمة جدًا .

![image](assets/broker-vm-002.jpg)

**With Agents**

الأجهزة عليها Cortex XDR Agent، والـ Broker VM ممكن يعمل Gateway أو Proxy لاتصالها بالـ Cortex.

![image](assets/broker-vm-003.jpg)

**Without Agents**

أجهزة Third-party زي FortiGate وSyslog Servers بتحتاج طريقة لإرسال الـ Logs إلى Cortex، والـ Broker VM يوفر قناة الاتصال.

**خلي بالك:** مش كل جهاز لازم يكون عليه Cortex Agent علشان بياناته توصل لـ Cortex.

## 3. Broker VM as a Platform
الـ Broker VM مش مجرد Log Collector، لكنه كمان Platform بيشغل خدمات اسمها:

**Applets**

كل Applet مسؤول عن وظيفة معينة، وبيشتغل بشكل مستقل عن باقي الـ Applets.

### Applet Architecture
| Feature | Explanation |
| --- | --- |
| Isolation | كل Applet معزول عن التاني |
| Resource Allocation | كل Applet له Resource Pool خاص به |
| Activation | لازم تفعّل الـ Applet قبل استخدامه |
| Authentication | بيستخدم Cortex Server Authentication |

مثال: لو Syslog Collector Applet حصل له مشكلة، ده مش معناه بالضرورة إن Windows Event Collector Applet يتأثر.

## 4. أهم Broker VM Applets
دي أهم جزئية في الدرس، وهنشرح كل Applet واستخدامه في بيئة SOC.

### A. Local Agent Settings Applet
![image](assets/broker-vm-004.jpg)

مسؤول عن:

- Caching Agent Installation Packages.
- Caching Agent Upgrades.
- Caching Content Updates.
- Routing Agent Traffic through Broker VM.

**معلومة مهمة جدًا:**

- بيعمل Fetch لأحدث Installers وContent Files كل **15 minutes**.
- بيحتفظ بالملفات لمدة **30 days since the last request from an agent**.
- ممكن يدعم حتى **50,000 XDR Agents** من خلال الـ Proxy functionality المذكورة في الدرس.
- Default Agent Connection Port: **8888**.

مثال عملي:

عندك 500 Endpoint، ومش عايز كل جهاز يعمل Download للـ Agent Updates من الإنترنت بشكل منفصل.

تخلي الـ Endpoints تتصل بالـ Broker VM، وهو يعمل Cache للـ Updates ويوفرها للأجهزة.

**مهم:** لو الـ Broker VM مش قادر يتواصل مع Cortex، الـ Agents ممكن تحاول تتصل مباشرة بالـ Cortex عبر الإنترنت.

### B. Syslog Collector Applet
![image](assets/broker-vm-005.jpg)

ده مهم جدًا لأي SOC Engineer.

وظيفته استقبال Syslog من Third-party Devices وإرساله إلى Cortex للتحليل والـ Correlation.

يدعم Formats مثل:

- CEF
- LEEF
- Cisco
- Corelight Zeek

**بيشتغل إزاي؟**

**1. Syslog Collector Server**

يستقبل Logs ويخزنها في Memory.

**2. Aggregator**

يجمع Logs ويعمل Batching وCompression.

**3. Dispatcher**

يقرأ الـ Batches ويرسلها إلى Cortex عبر Secure Channel.

مثال: FortiGate يرسل Firewall Logs إلى Syslog Collector، وبعدها Cortex يقدر يعمل Analytics وCorrelation على البيانات.

### C. Windows Event Collector (WEC) Applet
![image](assets/broker-vm-006.jpg)

مسؤول عن جمع Windows Event Logs من الـ Domain Controllers.

بيعتمد على Windows Event Forwarding (WEF).

**الـ Workflow:**

1. تعمل Configuration للـ Domain Controller كـ Windows Event Forwarder.
2. تحدد الـ Events اللي عايز تجمعها.
3. الـ DC يرسل الأحداث إلى WEC Applet.
4. الـ Applet يستقبل الأحداث ويخزنها في Memory.
5. Aggregator يعمل Batch وCompression.
6. Dispatcher يرسلها إلى Cortex.
7. Cortex Analytics يحلل الأحداث ويقدر ينتج Issues.

مثال SOC:

لو عندك Domain Controller وعايز تراقب:

- Failed Login Attempts.
- Successful Logons.
- Account Changes.
- Password Changes.

تقدر تجمع الأحداث دي من خلال WEC Applet.

**Certificate Important:**

- شهادة الثقة بين DC وWEC Applet صادرة من Cortex Server.
- Default Certificate Expiration: **2 Years**.
- Expiration Notifications تبدأ قبل انتهاء الشهادة بـ **30 Days**.

### D. Network Mapper Applet
[Nmap Cheat Sheet: All Commands & Switches (2026) \| Edwhere \| Edwhere Education](https://images.openai.com/static-rsc-4/1Fgqb1Vh1NJsKiQHLTnNC26gE5gSs2OY8J54rDGHbqWu935KJPII2KyuuSTNt35rWMHAoEgJAUeqI2JY7BmFlnAv4Q2eonQ0Ez2gfm61L0EmOu28rjY6NfE0k604PFLB2iN-2JmQCFoNFcFvzKYI84tgEpG_4PxJE_ZBBovhPXs?purpose=inline)

[learn.edwhere.com](https://learn.edwhere.com/blog/nmap-cheat-sheet-commands-2026?utm_source=chatgpt.com)

وظيفته اكتشاف الأجهزة الموجودة على الشبكة الداخلية، خصوصًا الأجهزة غير المُدارة (Unmanaged Devices).

بيستخدم **Nmap** في عمليات الـ Scanning.

يدعم:

- ICMP Scans.
- TCP SYN Scans.
- تحديد Ports أو Port Ranges.
- Daily / Weekly / Monthly Scans.
- Scan Now.

**مثال عملي:**

عندك شبكة فيها 200 جهاز، لكن Cortex شايف 150 جهاز فقط.

Network Mapper ممكن يساعدك تكتشف الـ 50 جهاز غير المعروفين وتحدد الـ Security Exposure.

**Requirement:** لازم Broker VM يكون عنده Network Access للأجهزة المستهدفة من خلال ICMP أو TCP Ports المحددة.

### E. AppSec Transporter Applet
![image](assets/broker-vm-007.jpg)

بيوفر Secure Communication بين Self-hosted Version Control Systems زي GitHub Server وبين Cortex.

بيستخدم Long-lived WebSocket Tunnels.

بيساعد في Security Scanning للـ Repositories، مثل:

- Exposed Secrets.
- IaC Misconfigurations.
- Vulnerabilities.
- Package Operational Risks.
- License Compliance.

**Ports:**

- TCP 4052 Inbound.
- TCP 443 Outbound.

**Requirement:** Broker VM Version 28 or above.

### F. Other Collector Applets
| Applet | الوظيفة |
| --- | --- |
| CSV Collector | جمع CSV Logs من Windows Shared Directory |
| Kafka Collector | جمع Events من Kafka Topics |
| Database Collector | جمع بيانات من Relational Databases |
| Files and Folders Collector | جمع Logs من Network Shares |
| FTP Collector | جمع ملفات Logs عبر FTP / FTPS / SFTP |

نقطتان مهمتان للامتحان:

- Files and Folders Collector يبدأ جمع الملفات الأكبر من **256 Bytes**، ويدعم NFSv4.
- FTP Collector يدعم Maximum File Size = **500 MB**.

## 5. Broker VM Features
### Auto Upgrade
عندك اختيارين:

| Enabled | Disabled |
| --- | --- |
| Broker يجلب Upgrade Package ويعمل Upgrade تلقائيًا | لا يحدث Upgrade إلا بطلب Manual من Admin |
| تقدر تحدد أيام وساعات التحديث | Admin مسؤول عن بدء التحديث |

**Exam Tip:** الـ Upgrade Time Window لازم تكون على الأقل **4 Hours**.

### Accessing Broker VM CLI
الـ Broker VM عنده WebUI منفصل عن Cortex Management Console.

تقدر تدخل Command Line باستخدام:

- SSH من خلال Broker VM Console.
- Remote Terminal من Cortex Console.

ومن خلال CLI تقدر:

- Change Hostname.
- Configure Static Routes.

## Broker VM Setup

## 1. What is Broker VM Image?
الـ Broker VM عبارة عن Virtual Appliance جاهز من Palo Alto Networks، بتنزّله وتعمله Deployment على الـ Hypervisor أو Cloud Environment.

الـ Image Format بيختلف حسب البيئة اللي هتشغّل عليها الـ VM.

![image](assets/broker-vm-008.jpg)

## 2. Types of Broker VM Images
عندنا 3 أنواع أساسية لازم تفرق بينهم:

![image](assets/broker-vm-009.jpg)

**1. VHD – Virtual Hard Disk**

بيُستخدم مع:

- Microsoft Hyper-V 2012 or later.
- Microsoft Azure.

![image](assets/broker-vm-010.jpg)

**2. VMDK – Virtual Machine Disk**

الدرس بيذكر استخدامه مع:

- AWS
- GCP
- QEMU / KVM (مع Qcow2 environments).

**3. OVA – Open Virtual Appliance**

![image](assets/broker-vm-011.jpg)

بيُستخدم مع:

- VMware ESXi.

عبارة عن Archive يحتوي الملفات اللازمة لنشر VM باستخدام OVF.

### الفرق بين OVA و OVF
- **OVA:** ملف واحد بيحتوي على ملفات الـ Virtual Appliance مجمعة.
- **OVF:** Open Virtualization Format، وهو وصف قياسي للـ Virtual Machine وملفاتها.

ببساطة: OVA عبارة عن Package جاهز لتسهيل نقل ونشر الـ VM.

## 3. How to Download Broker VM OVA?
دي أهم نقطة عملية في الدرس.

[S](https://images.openai.com/static-rsc-4/UCjCs2uzWwRBnl1vWtRAIWsJmqxbxBruxoxVol4yfgjWRTr-OgpHA8g_PK9rpr082nwuoTu-bMaQgrhReg6EQCgAhgoaAuYJHcT7vhkkYFvZxXDGaICBvmJ_Ajvm55wokZ-jZlL8PrN1Ue3i8lz-SAa4-Gr88aDedID_ZyHnDR8?purpose=inline)

![image](assets/broker-vm-012.jpg)

اتبع الخطوات:

1. افتح Cortex Management Console.
2. سجل الدخول إلى الـ Tenant.
3. انتقل إلى:

`Settings > Configurations > Broker VM > Add Broker`

![image](assets/broker-vm-013.jpg)

1. اختار Image Format.
2. اختار **OVA** لو هتعمل Deployment على VMware ESXi.
3. نزّل الملف على جهازك.

## Configure Broker VM
بعد ما تعمل Deployment للـ Broker VM وتعمل Registration مع Cortex Tenant، تقدر تتحكم فيه من خلال Cortex Management Console.

## الوصول إلى Broker VM
المسار:

`Settings > Configurations > Data Broker > Broker VMs`

![image](assets/broker-vm-014.jpg)

هتلاقي جدول فيه الـ Registered Broker VMs.

أهم المعلومات:

| Column | معناها |
| --- | --- |
| Name | اسم الـ Broker VM |
| Status | حالة الـ Broker VM |
| Version | إصدار الـ Broker VM |
| APPS | حالة الـ Applets والـ Activation |

**مثال:**

لو عندك Broker VM اسمه `SOC-Broker-01`:

- Name: SOC-Broker-01
- Status: Connected
- Version: 28
- APPS: Syslog Collector Active

ده معناه إن الـ Broker VM متصل بـ Cortex وإن الـ Syslog Collector مفعّل.

## Broker Management Shortcut Menu
علشان تعدل إعدادات الـ Broker:

1. افتح Broker VMs.
2. اعمل Right-click على الـ Broker VM.
3. اختار Configure.

![image](assets/broker-vm-015.jpg)

هتفتح صفحة Broker VM Configurations.

هتلاقي Components في القائمة الجانبية، وتقدر تعدل كل Component عن طريق الضغط على علامة القلم (Edit).

حسب الدرس، الإعدادات تشمل:

- Device Name.
- Network Interface.
- Proxy Server.
- Upgrade Method.

### Broker VM Configuration Import
ميزة مهمة لو عندك أكتر من Broker VM.

تقدر تنسخ Configuration من Broker VM إلى Broker VM آخر.

الخطوات:

1. Right-click على Broker VM اللي عايز تحدث إعداداته.
2. اختار **Import Configuration**.
3. اختار الـ Broker VM المصدر.
4. يتم نسخ Configuration بما فيها Applet Settings.

![image](assets/broker-vm-016.jpg)

**مثال عملي:**

عندك:

- SOC-Broker-01: معمول له Configuration بالكامل.
- SOC-Broker-02: جديد.

بدل ما تعيد إعداد كل Applet يدويًا، تقدر تعمل Import Configuration من الأول للتاني.

## 2. Activate Broker VM Applets
دي نقطة مهمة جدًا.

**وجود Applet على Broker VM لا يعني إنه شغال بالفعل.**

لازم تعمل له Activation من Cortex Management Console.

## خطوات Activation
المسار:

`Settings > Configurations > Data Broker > Broker VMs`

بعد كده:

1. اختار Broker VM.
2. افتح Broker VM Menu.
3. اختار الـ Applet المطلوب.
4. اختار Activate.
5. افتح صفحة إعدادات الـ Applet.
6. أكمل Configuration المطلوبة.

![image](assets/broker-vm-017.jpg)

### مثال: Syslog Collector Activation
افترض إنك عايز تستقبل Logs من FortiGate Firewall.

هتحتاج:

- تفعيل Syslog Collector Applet.
- تحديد Listening Port.
- تحديد Protocol.
- تحديد Log Format المدعوم.

بعدها FortiGate يرسل Syslog إلى Broker VM.

**Practical Syslog Flow**

**FortiGate Firewall**

Syslog Events

**Broker VM**

Syslog Collector Applet

**Cortex Cloud**

Analytics and Detection

لو الـ Applet مش Activated، مش هتقدر تعتمد عليه في تنفيذ وظيفة الجمع دي.

## 3. Broker VM Clusters – High Availability
دي من أهم أجزاء الدرس بالنسبة للـ Enterprise SOC.

## What is Broker VM HA Cluster?
الـ HA Cluster عبارة عن مجموعة من Broker VMs بتشتغل مع بعض علشان توفر:

- High Availability.
- Redundancy.
- Failover.
- Load Balancing.
- Easier Maintenance and Upgrades.

الفكرة الأساسية إنك متعتمدش على Broker VM واحد فقط.

## المشكلة: Single Point of Failure
تخيل إن عندك Broker VM واحد مسؤول عن استقبال Firewall Logs.

**FortiGate**

**Broker VM 01**

Failed

Single Point of Failure

**Cortex**

Log ingestion may be interrupted

لو الـ Broker VM وقع، ممكن يحصل انقطاع في استقبال البيانات من المصادر المعتمدة عليه.

## الحل: HA Cluster
بدل Broker VM واحد، تعمل Cluster يحتوي على أكتر من Node.

![image](assets/broker-vm-018.jpg)

**Broker VM HA Cluster**

**Broker VM 01**

Operational

Node 1

**Broker VM 02**

Operational

Node 2

**Cortex Cloud**

لو Node حصل له Failure، الـ Cluster يوفر Failover إلى Node متاح حسب آلية الـ HA.

**ملحوظة:** الـ HA Cluster مش مجرد تجميع VMs؛ لازم تكون الـ Nodes والـ Applets والـ Cluster Configuration معدّة بشكل صحيح.

## Prerequisites for Creating a Broker VM Cluster
حسب الدرس، الشرط المذكور هو:

**At least one Operational Node.**

يعني لازم يكون عندك على الأقل Broker VM Node شغال علشان الـ Cluster يبدأ يشتغل ويوفر الخدمات.

## 4. How to Create a Broker VM Cluster
عندك طريقتين:

## Method 1: Create a New Cluster from Scratch
![image](assets/broker-vm-019.jpg)

الخطوات:

1\. افتح:

`Settings > Configurations > Data Broker > Broker VMs`

1. اضغط **Add Cluster**.
2. اكتب اسم الـ Cluster.
3. اضغط Save.
4. بعد إنشاء الـ Cluster، اعمل Right-click على Broker VMs.
5. أضف الـ Nodes إلى الـ Cluster.

## Method 2: Create Cluster from Existing Broker VM
![image](assets/broker-vm-020.jpg)

لو عندك Broker VM شغال بالفعل كـ Standalone:

1. اعمل Right-click على الـ Standalone Broker VM.
2. اختار **Create a Cluster from this Broker**.
3. اكتب اسم الـ Cluster.
4. اضغط Save.

## Broker VM Management

## 1. Broker VM Configuration Details
### الوصول إلى Configuration
من Cortex XSIAM Management Console:

`Settings > Configurations > Data Broker > Broker VMs`

![image](assets/broker-vm-021.jpg)

هتلاقي الـ Registered Broker VMs في تبويب **Brokers**.

علشان تدخل على إعدادات جهاز معين:

1. Right-click على Broker VM.
2. اختار **Configure**.
3. هتفتح Broker VM Configurations Page.
4. تقدر تشوف وتعدّل الإعدادات حسب الـ Component.

### نقطة مهمة جدًا للامتحان
الدرس بيوضح فرق بين View وEdit:

| Broker VM Status | View Configuration | Edit Configuration |
| --- | --- | --- |
| Connected | Yes | Yes |
| Disconnected | Yes | No |

يعني حتى لو الـ Broker VM مش متصل بـ Cortex، تقدر تشوف إعداداته، لكن مش هتقدر تعدّلها إلا لما يرجع Connected.

### Device Name
الـ Device Name Configuration بتحتوي على:

- **Device Name:** اسم الـ Broker VM.
- **FQDN:** Fully Qualified Domain Name.

مثال:

```txt
Device Name: SOC-Broker-01
FQDN: soc-broker-01.company.local
```

الـ FQDN هو الاسم الكامل للجهاز داخل الـ DNS Domain.

وفيه علامة معلومات ⓘ بجانب FQDN تقدر تضغط عليها علشان تعرف تأثير الإعداد والاعتبارات الخاصة باستخدامه.

## 2. Broker VM Logs
دي من أهم الأجزاء العملية للـ SOC Engineer.

الـ Broker VM بيحتفظ بمجموعة Logs بتساعدك تعمل Troubleshooting لمشاكل:

- Authentication.
- Network Connectivity.
- Applets.
- Internal Services.
- Performance.
- Administration.

### How to Download Broker VM Logs
![image](assets/broker-vm-022.jpg)

الخطوات:

1. افتح Broker VMs Page.
2. Right-click على الـ Broker VM.
3. اختار **Generate New Logs**.
4. انتظر ظهور رسالة `Action Succeeded`.
5. لما الـ Logs تكون جاهزة، هيظهر اختيار **Download logs**.
6. اضغط عليه لتنزيل الـ Archive.

Important

ظهور

```txt
Action Succeeded
```

معناه إن طلب توليد الـ Logs اتبعت بنجاح، مش بالضرورة إن الملفات أصبحت جاهزة للتحميل فورًا.

### Extract the Logs
الملفات بتنزل بصيغة:

`.tar.gz`

على Linux:

```txt
gunzip broker_logs.tar.gz
```

ثم:

```txt
tar -xvf broker_logs.tar
```

أو تقدر تستخدم أمر واحد:

```txt
tar -xvzf broker_logs.tar.gz
```

على Windows:

```txt
tar -xvzf broker_logs.tar.gz
```

بعد فك الضغط هتلاقي مجموعة Folders.

## 3. Understanding Broker VM Log Folders
احفظ وظيفة كل Folder؛ لأنها ممكن تيجي في MCQ أو تحتاجها في Troubleshooting حقيقي.

![image](assets/broker-vm-023.jpg)

### A. Stats Folder
بيحتوي على Text Files فيها Statistics من موارد النظام والشبكة.

ممكن تستخدمه في متابعة:

- System Statistics.
- Network Statistics.
- Resource Utilization.

**SOC Scenario:** لو Broker VM عنده مشكلة Performance، تبدأ بمراجعة الـ Statistics لمعرفة حالة موارد النظام والشبكة.

### B. Auth Folder
بيحتوي على ملف:

`auth.log`

مسؤول عن تسجيل Authentication Activities، مثل:

- User Creation.
- Group Creation.
- Session Login.
- Session Logout.

**SOC Scenario:**

لو عايز تحقق مين عمل Login على Broker VM أو تراجع عمليات إنشاء المستخدمين، تراجع `auth.log`.

### C. Logs Folder
بيحتوي على Logs الخاصة بالـ Applets.

أهم الـ Subfolders المذكورة في الدرس:

| Folder | Applet |
| --- | --- |
| anubis | Syslog Collector |
| network\_mapper | Network Mapper |
| odysseus | Pathfinder |

**مثال:** لو FortiGate Logs مش بتوصل إلى Cortex، ابدأ بفحص Syslog Collector Logs داخل `anubis`.

### D. Services Folder
بيحتوي على Logs الخاصة بالـ Internal Broker VM Services.

احفظ أسماء الملفات دي:

| Log File | Purpose |
| --- | --- |
| cloud\_sync.log | Cloud Synchronization |
| clean\_install.log | Installation Activities |
| rabbitmq\_watchdog.log | Internal Messaging Service |

**ملحوظة:** RabbitMQ هنا مرتبط بالـ Internal Messaging Service داخل Broker VM.

### E. Console Log
موجود ضمن Services Folder.

بيسجل أنشطة مرتبطة بالـ Broker VM Web UI، ومنها:

- Enabling Web UI.
- Disabling Web UI.

### ملخص حفظ الـ Folders
**stats**

System / Network Statistics

**auth**

Authentication

**logs**

Applet Logs

**services**

Internal Services

## 4. Reboot Broker VM
ممكن تعمل Reboot للـ Broker VM من Cortex XSIAM Console.

![image](assets/broker-vm-024.jpg)

الخطوات:

1. افتح Broker VMs Table.
2. Right-click على الـ Broker VM.
3. اختار **Reboot VM**.
4. هتظهر Confirmation Window.
5. اضغط **Reboot**.

بعد كده هتظهر رسالة تأكيد إن طلب الـ Reboot تم إرساله إلى Broker VM.

### Important Warning
Palo Alto Networks لا تنصح بعمل Reboot إلا في حالات Troubleshooting محدودة جدًا.

أثناء الـ Reboot:

- مش هتقدر تدخل على Broker VM Web UI باستخدام IP Address.
- مش هتقدر تدخل باستخدام FQDN.
- تقدر تحاول الاتصال مرة أخرى بعد عدة دقائق.

**SOC Scenario:**

لو Syslog Collector مش شغال، متبدأش مباشرة بعمل Reboot للـ Broker VM.

الأفضل:

1. افحص Applet Logs.
2. افحص Internal Services Logs.
3. افحص Connectivity.
4. استخدم Live Terminal للتحقق من حالة الخدمات.
5. فكر في Reboot فقط لو فيه سبب يستدعيه.

## 5. Broker VM Live Terminal
![image](assets/broker-vm-025.jpg)

الـ **Live Terminal** بيسمح لك تدخل على Command Line الخاص بالـ Broker VM مباشرة من Cortex XSIAM Management Console.

وده مفيد جدًا في Troubleshooting بدل ما تحتاج تدخل على الجهاز من خلال Browser أو SSH بشكل منفصل.

### What can you do with Live Terminal?
| Function | Description |
| --- | --- |
| Access Logs | استعراض ملفات الـ Logs |
| File Manipulation | التعامل مع الملفات |
| Start Applets | تشغيل Applets |
| Restart Applets | إعادة تشغيل Applets |
| Stop Applets | إيقاف Applets |
| Check Status | مراجعة حالة Applets |
| Manage Services | التحكم في Internal Services |
| Reset Web UI Password | إعادة ضبط كلمة مرور Web UI |
| Network Capture | التقاط Network Traffic |

### Practical SOC Example
افترض إنك مش شايف Firewall Logs في Cortex.

ممكن تستخدم Live Terminal علشان:

1. تفحص Syslog Collector Logs.
2. تراجع حالة الـ Applet.
3. تتحقق من Network Connectivity.
4. تعمل Network Traffic Capture عند الحاجة.
5. تعمل Restart للـ Applet لو المشكلة تستدعي ذلك.

مثال على أوامر Linux القياسية التي قد تستخدمها حسب صلاحيات وبيئة الـ Terminal:

```txt
ls
```

لعرض الملفات.

```txt
cat auth.log
```

لقراءة ملف Log.

```txt
grep -i error logfile
```

للبحث عن Error داخل Log.

```txt
tcpdump -i any
```

لالتقاط Network Traffic.

الأوامر دي أمثلة Linux عامة؛ أسماء أوامر إدارة Applets والخدمات نفسها تعتمد على واجهة وأوامر Broker VM المتاحة في إصدارك.
