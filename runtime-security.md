# Runtime Security

## Endpoint Protection and Management

## Endpoint Security

## What Are Endpoints?
** ال Endpoint** هو أي جهاز Computing بيتصل بالشبكة وبيبعت ويستقبل بيانات منها.

أمثلة:

- Desktops
- Laptops
- Smartphones
- Tablets
- Servers
- Workstations
- IoT Devices

![image](assets/runtime-security-001.jpg)

![image](assets/runtime-security-002.jpg)

9

![image](assets/runtime-security-003.jpg)

## Why Are Endpoints Vulnerable?
الـ Endpoints من أهم نقاط دخول المهاجمين؛ لأن عليها بيتم:

- تنفيذ Malicious Code.
- استغلال Software Vulnerabilities.
- تشفير الملفات باستخدام Ransomware.
- سرقة أو تسريب البيانات.
- استخدام الجهاز كنقطة انطلاق لمهاجمة أجهزة أخرى.

### لماذا نحتاج Endpoint Security؟
| السبب | الشرح |
| --- | --- |
| Data Access | حماية البيانات الحساسة التي يصل إليها المستخدم |
| Threat Entry Points | منع Malware وRansomware من دخول الشبكة عبر الأجهزة |
| User Productivity | حماية المستخدم دون تعطيل عمله |
| Compliance | الالتزام بمتطلبات حماية البيانات والخصوصية |
| Data Loss Prevention | منع سرقة أو تسريب البيانات |

**مثال SOC:**

موظف فتح Email Attachment خبيث، والملف بدأ ينفذ PowerShell ويحمّل Malware.

هنا الـ Endpoint Security مطلوب لاكتشاف ومنع السلوك قبل ما المهاجم يقدر يسرق البيانات أو ينتشر داخل الشبكة.

## 2. Endpoint Protection Modules (EPM)
دي نقطة مهمة جدًا.

**Endpoint Protection Modules (EPM)** هي مجموعة من الحمايات، كل Module بتستهدف نوعًا معينًا من الـ Exploits أو مراحل الهجوم.

حسب الدرس، Cortex عنده أكثر من 50 Endpoint Protection Modules.

### أهم أنواع الحماية المذكورة
**WildFire**

![image](assets/runtime-security-004.jpg)

بيستخدم Threat Intelligence لتحديد إذا كان الملف Malicious أم لا، ويرسل الملفات غير المعروفة للتحليل.

**Reconnaissance Prevention**

منع أو اكتشاف محاولات جمع المعلومات عن النظام.

**Memory Corruption Prevention**

الحماية من استغلال أخطاء الذاكرة مثل Buffer Overflow.

**Code Execution Prevention**

منع تنفيذ الأكواد الخبيثة الناتجة عن استغلال الثغرات.

**Kernel Protection**

حماية الـ Kernel من محاولات الاستغلال والتلاعب.

الفكرة إن كل Module لها وظيفة معينة، والـ Security Profile بيجمع مجموعة Modules مناسبة لنوع الحماية المطلوبة.

## 3. Endpoint Protection Capabilities
قبل ما نفهم الـ Security Profiles، لازم نفرّق بين Exploit وVulnerability.

- **Vulnerability:** ضعف أو خطأ في Software ممكن المهاجم يستغله.
- **Exploit:** طريقة أو تسلسل أوامر يستغل الـ Vulnerability لتحقيق هدف هجومي.

مثال:

برنامج فيه Buffer Overflow Vulnerability.

المهاجم يستخدم Exploit لاستغلال الخطأ وتنفيذ Malicious Code.

لو Cortex منع محاولة الاستغلال في أي مرحلة من سلسلة الهجوم، ممكن يمنع عملية الاستغلال بالكامل.

## A. Exploit Security Profile
الهدف منه حماية التطبيقات والـ OS من محاولات استغلال الثغرات.

الدرس ذكر 3 قدرات أساسية:

1. حماية التطبيقات الشائعة وعمليات النظام من الثغرات المعروفة.
2. الحماية من الهجمات التي تستغل آليات نظام التشغيل مثل DLL Loading لتنفيذ Malicious Code.
3. حماية Web Browsers من محاولات الاستغلال، مثل Malicious Web Pages وExploit Kits.

**مثال SOC:**

مستخدم فتح صفحة ويب خبيثة، والصفحة حاولت استغلال ثغرة في المتصفح لتنفيذ Code.

Exploit Security Profile بيوفر الحماية ضد النوع ده من الهجمات.

## B. Malware Security Profile
الهدف منه الحماية من الأنشطة المرتبطة بالـ Malware.

الدرس ذكر 3 قدرات:

| Capability | الوظيفة |
| --- | --- |
| Webshell Prevention | مراقبة العمليات التي تحاول إنشاء أو إسقاط ملفات خبيثة لمنع Webshell Attacks |
| Credential Theft Prevention | استهداف ومنع محاولات الوصول إلى كلمات المرور وسرقة Credentials |
| Causality Chain Monitoring | مراقبة ترابط أنشطة العمليات لمنع الهجمات المعقدة التي تستخدم أدوات النظام المدمجة |

**مثال عملي:**

مهاجم شغّل PowerShell، وبعدها حاول الوصول إلى Credentials باستخدام أدوات Windows.

Causality Chain Monitoring يساعد على ربط الأنشطة ببعضها بدل تحليل كل Process بشكل منفصل.

## 4. Endpoint Security Profiles
Cortex يوفر Default Security Profiles، والهدف منها تسهيل تطبيق الحماية على مجموعات مختلفة من الأجهزة.

يعني بدل ما تضبط كل جهاز بشكل منفصل، تقدر تستخدم Security Profiles وتعيد استخدامها على مجموعات Endpoints.

حسب الدرس:

- Cortex Agent يكتشف سلوكًا يتوافق مع Security Rule.
- يتم تطبيق الـ Associated Security Profile لمزيد من التقييم والحماية.

## Types of Endpoint Security Profiles
المادة بدأت بشرح أول نوع:

### Restrictions Profiles
![image](assets/runtime-security-005.jpg)

الهدف منها التحكم في الأماكن التي يُسمح بتشغيل Executables منها على الـ Endpoint.

مثلاً تقدر تحدد قيودًا على تشغيل الملفات التنفيذية من:

- Local Folders معينة.
- Removable Media مثل USB.

**مثال SOC:**

موظف وصل USB بالجهاز وحاول تشغيل ملف EXE منه.

Restrictions Profile يمكنه تقييد تشغيل الملفات من Removable Media حسب الـ Policy Configuration.

مكان الوصول للـ Security Profiles حسب الدرس:

`Inventory > Endpoints > Policy Management`

**1. Restrictions Profiles**

![image](assets/runtime-security-006.jpg)

Control Execution Locations

وظيفتها التحكم في الأماكن المسموح تشغيل ملفات الـ Executables منها.

أمثلة:

- منع تشغيل EXE files من مجلدات Local معينة.
- تقييد تشغيل البرامج من Removable Media مثل USB.

**SOC Scenario:**

موظف وصل USB فيه ملف `invoice.exe` وحاول يشغله. الـ Restrictions Profile ممكن يمنع تشغيله بسبب مصدر الملف.

**احفظ:** Restrictions = Where executables can run.

## 2. Exploit Profiles
![image](assets/runtime-security-007.jpg)

Exploit Prevention

وظيفتها منع محاولات استغلال الثغرات في:

- Web Browsers
- Operating Systems

وتحمي من:

- Exploit Kits
- Illegal Code Execution
- Browser and OS Exploitation

Supported Platforms: Windows, Mac, Linux

**SOC Scenario:**

مستخدم فتح صفحة ويب خبيثة بتحاول استغلال Vulnerability في المتصفح لتنفيذ كود خبيث. الـ Exploit Profile يوفر الحماية ضد محاولة الاستغلال.

**احفظ:** Exploit = Block vulnerability exploitation.

## 3. Agent Settings Profiles
Agent Configuration

![image](assets/runtime-security-008.jpg)

وظيفتها تخصيص إعدادات Cortex Agent نفسه.

تشمل:

- Disk Space Quotas: تحديد مساحة تخزين الـ Logs والاحتفاظ بها.
- User Interface Options: إعدادات واجهة Cortex Console.
- Accessibility: إعدادات سهولة الوصول.
- Notifications: إعدادات الإشعارات.

Supported Platforms: Mac, Windows

**SOC Scenario:**

مؤسسة عايزة تتحكم في مساحة التخزين المخصصة للاحتفاظ بالـ Logs على الأجهزة، وتضبط إعدادات واجهة الـ Agent.

**احفظ:** Agent Settings = Configure the Cortex Agent.

## 4. Malware Profiles
Malware Prevention

![image](assets/runtime-security-009.jpg)

وظيفتها منع تشغيل أنواع مختلفة من البرامج الخبيثة، مثل:

- Trojans
- Viruses
- Worms
- Grayware

ولها وظيفتان أساسيتان:

1. تحديد كيفية التعامل مع السلوكيات الشائعة للـ Malware، مثل Ransomware وScript-based Attacks.
2. تحديد كيفية التعامل مع Known Malware وUnknown Files.

Supported Platforms: All Platforms

**SOC Scenario:**

ملف Unknown تم تحميله على جهاز موظف. الـ Malware Profile يحدد كيفية التعامل مع الملفات المعروفة وغير المعروفة والسلوكيات المشبوهة.

**احفظ:** Malware = Known/Unknown Files + Malicious Behavior.

## 5. Exceptions Profiles
Policy Exceptions

![image](assets/runtime-security-010.jpg)

وظيفتها عمل استثناءات محددة من Security Policies.

تسمح بـ:

- السماح لملفات أو Processes معينة بالعمل.
- تعطيل BTP (Behavioral Threat Protection) Rules محددة.
- السماح بـ Known Digital Signers.
- استيراد Exceptions من Cortex Support Team.

Supported Platforms: Windows, Mac, Linux

**SOC Scenario:**

برنامج داخلي موثوق يتم اكتشافه بالخطأ باعتباره Threat، والمؤسسة محتاجة تسمح له بالتشغيل. يمكن استخدام Exception Profile لعمل استثناء مناسب.

**احفظ:** Exceptions = Override selected security policies.

## Endpoint Protection

## 1. File Analysis and Protection Flow
الفكرة الأساسية إن Cortex بيستخدم أكتر من طبقة حماية، مش مجرد Antivirus بيفحص الملف ويقرر Malicious أو Benign.

## A. Exploit Protection for Protected Processes
خلينا نفهم السيناريو:

مهاجم بيحاول يستغل Vulnerability داخل برنامج موجود على الجهاز، مثل Browser أو Application.

ممكن يستخدم تقنية زي:

- Buffer Overflow
- Memory Corruption
- Exploiting vulnerable memory allocation
- Exploiting handlers

**Buffer Overflow** مثلًا: المهاجم يحاول يكتب بيانات أكتر من المساحة المخصصة لها في الذاكرة، وده ممكن يؤدي لتنفيذ Code غير مصرح به.

### Cortex بيعمل إيه؟
لما Executable File يتفتح بواسطة Protected Process:

1. Cortex بيحقن Code مبكرًا في عملية تشغيل الـ Process.
2. الـ Code ده بيفعّل Protection Modules.
3. الـ Modules بتحط Traps أو Roadblocks أمام مراحل الاستغلال.
4. لو المهاجم حاول ينفذ Exploitation Technique، Cortex يحاول يمنعها عند إحدى مراحل الهجوم.

![image](assets/runtime-security-011.jpg)

**مثال SOC عملي:**

مستخدم فتح ملف PDF، والملف حاول يستغل Vulnerability في PDF Reader لتنفيذ Malicious Code.

بدل ما Cortex يستنى الـ Malware يشتغل بالكامل، Exploit Protection ممكن يمنع محاولة الاستغلال أثناء مراحل تنفيذها.

- Exploit Protection هدفه منع استغلال Vulnerabilities.
- Cortex يحقن Code مبكرًا داخل Protected Processes.
- بيستخدم Protection Modules لمواجهة تقنيات الاستغلال المختلفة.

## B. Malware Protection
الجزء ده بيتكلم عن مراحل تقييم الملف قبل السماح له بالتنفيذ.

المصدر بيحدد أربع مراحل:

**Malware Protection Evaluation Phases**

1. **Evaluation of Child Process Protection Policy**
   

   تقييم سياسة حماية الـ Child Process.
   

2. **Evaluation of the Restriction Policy**
   

   تقييم سياسة الـ Restrictions.
   

3. **Hash Verdict Determination**
   

   تحديد حكم الملف اعتمادًا على الـ Hash.
   

4. **Evaluation of Malware Protection Policy**
   

   تقييم سياسة الحماية من الـ Malware.
   

خلينا نفهم المصطلحات:

| المرحلة | معناها |
| --- | --- |
| Child Process Protection Policy | تقييم سياسة حماية العمليات التي ينشئها Process آخر |
| Restriction Policy | تقييم القيود المفروضة على تشغيل الملفات |
| Hash Verdict Determination | تحديد نتيجة تقييم الملف باستخدام Hash |
| Malware Protection Policy | تقييم سياسة مكافحة البرمجيات الخبيثة |

**ملاحظة مهمة:** المحتوى اللي بعته بيذكر أسماء المراحل فقط، لكنه مش موضح تفاصيل شروط التقييم أو ترتيب القرارات الداخلية لكل مرحلة؛ لذلك مش هنفترض تفاصيل إضافية عنها.

## 2. Differences Across Platforms
Cortex بيوفر إطار حماية وإدارة للمنصات المختلفة، لكن قدرات الحماية بتختلف حسب طبيعة كل Operating System.

**Windows**

![image](assets/runtime-security-012.jpg)

حماية من نطاق واسع من Exploitation Attempts.

[Mac Logo, Minimalist Mark, Creative Badge, Iconic Symbol, Sleek Branding PNG](https://images.openai.com/static-rsc-4/yNU7LfFsm_8iyxvd61E02iSrrLiMQQyrsG1MsgY9R2kNF4KR8oNy0WmT61CjtudSX6RliZSS2rJNzDSsSOjqwLLrreMXCtNIwGwkabJ5Wo3xnW7HF1Fyi49wpnG5fdF9gYAF3WEI9KU-nCqjtBWvdkmFZADAQi32ZckPe_ONsfs?purpose=inline)

**macOS**

![image](assets/runtime-security-013.jpg)

حماية من نطاق واسع من Exploitation Attempts.

**Linux**

![image](assets/runtime-security-014.jpg)

حماية ضد Known Vulnerable Processes.

**Android**

![image](assets/runtime-security-015.jpg)

فحص ومنع Android APK files الخبيثة.

**iOS**

![image](assets/runtime-security-016.jpg)

حماية من تهديدات الاتصالات، مثل SMS وMMS، مع Spam Reports وحظر المكالمات والرسائل.

### ركز على المقارنة دي
| Platform | Protection Capability |
| --- | --- |
| Windows | Broad exploitation protection |
| macOS | Broad exploitation protection |
| Linux | Known vulnerable processes |
| Android | Malicious APK examination and prevention |
| iOS | SMS/MMS threats, spam reports, call/message blocking |

**Exam Tip:**

- Malicious APK → Android.
- SMS / MMS protection → iOS.
- Known Vulnerable Processes → Linux.
- Broad Exploitation Protection → Windows and Mac.

## 3. Agent-Server Communication
ده من أهم أجزاء الدرس بالنسبة لشغلك في الـ SOC.

عندنا طرفين:

- **Cortex Agent:** موجود على الـ Endpoint.
- **Cortex Server:** مسؤول عن إدارة الـ Agents والسياسات واستقبال المعلومات وإرسال الأوامر.

الاتصال بينهم Two-way Communication.

يعني:

- الـ Agent يرسل معلومات للـ Server.
- الـ Server يرسل Policies وActions للـ Agent.

## A. Agent Log Collection
Cortex بيجمع Agent Logs بشكل افتراضي بهدف تحسين ومتابعة Agent Stability.

الميزة دي ممكن تتعطل لو المؤسسة محتاجة تعمل كده.

المسار:

`Settings > Configurations > General > Agent Configurations`

![image](assets/runtime-security-017.jpg)

**Exam Point:** Agent Log Collection is enabled by default.

## B. Communication Initiations
عندنا نوعين من الاتصال:

**1. Agent-Initiated Communication**

Agent → Server

- الـ Agent بيبدأ الاتصال بالـ Cortex كل 5 دقائق عن طريق Heartbeat.
- الـ Heartbeat بيحتوي على معلومات مهمة عن الـ Agent والـ Endpoint.
- Policy Updates وContent Versions بتوصل من خلال الـ Heartbeats.
- Security Events المهمة بتتبعت فورًا، مش لازم تستنى الـ Heartbeat.
- Status Reports غير الحرجة بتتبعت مرة كل ساعة.

**2. Server-Initiated Communication**

Server → Agent

- Cortex Server يقدر يبدأ Actions فورية على الـ Endpoint.
- بيستخدم WebSocket Connection مستمرة لتنفيذ الأوامر.

### الفرق بين Heartbeat و WebSocket
![image](assets/runtime-security-018.jpg)

| Feature | Heartbeat | WebSocket |
| --- | --- | --- |
| Initiation | Agent | Server |
| Frequency | Every 5 minutes | Maintained connection |
| Purpose | Status and policy communication | Immediate actions |
| Example | Policy Updates | Endpoint Isolation |

### أمثلة على Server-Initiated Actions
Cortex Server يقدر ينفذ Actions على الـ Endpoint، منها:

- Quarantine Files
- Restore Files
- Process Termination
- Endpoint Isolation
- Live Terminal Initiation

**مثال SOC عملي:**

أنت SOC Analyst وظهر عندك Incident فيه Malware على جهاز موظف.

1. بتراجع الـ Alert.
2. بتقرر تعمل Endpoint Isolation.
3. Cortex Server بيبعت الأمر للـ Agent باستخدام WebSocket.
4. الـ Agent ينفذ Isolation على الجهاز.

بالتالي مش محتاج تستنى الـ 5-minute Heartbeat لو WebSocket شغالة.

### ماذا يحدث لو WebSocket فشلت؟
دي نقطة امتحان مهمة جدًا:

لو WebSocket Communication حصل فيها مشكلة، الـ Action هيتنفذ عند **أول Heartbeat ناجح بعد كده**.

يعني:

![image](assets/runtime-security-019.jpg)

والـ Communication بتكون متوافقة مع الـ Capabilities اللي بيدعمها إصدار الـ Agent الحالي.

## Endpoint Management

## 1. Endpoints in the Console
## يعني إيه Managed Endpoint؟
أي جهاز تم تثبيت Cortex Agent عليه وعمل Registration بنجاح مع Cortex Instance يعتبر **Managed Endpoint**.

عملية التسجيل بتحصل كالتالي:

1. تثبيت Cortex Agent على الجهاز.
2. الـ Agent يتصل بالـ Cortex Instance.
3. الـ Agent يطلب License.
4. يتم تسجيله كـ Licensed Product.
5. يظهر الجهاز في قائمة Endpoints داخل الـ Console.

**مكان عرض الأجهزة:**

`Inventory > Endpoints > All Endpoints`

![image](assets/runtime-security-020.jpg)

الصفحة دي Auto-populated، يعني بتتعرض فيها الأجهزة المسجلة والمدارة من خلال Cortex.

## 2. Navigating the Endpoints Page
لما تختار Endpoint من القائمة، هتظهرلك **Endpoint Information Pane** على الجانب.

الـ Pane دي بتوفر معلومات إضافية عن الجهاز.

## A. Endpoint Information Pane
بتختار جهاز معين، فتقدر تشوف معلوماته من خلال الـ Side Pane.

![image](assets/runtime-security-021.jpg)

## B. Tab Sections
الـ Information Pane فيها أربع أقسام أساسية:

| Tab | بتعرض إيه؟ |
| --- | --- |
| Endpoint Details | تفاصيل الجهاز نفسه |
| Agent Details | معلومات الـ Cortex Agent |
| Network | معلومات الشبكة |
| Policy | السياسات المرتبطة بالجهاز |

**مثال SOC عملي:**

لو عندك Alert على جهاز معين، ممكن تفتح الـ Endpoint Information Pane وتراجع:

- بيانات الجهاز من Endpoint Details.
- معلومات الـ Agent من Agent Details.
- معلومات الشبكة من Network.
- السياسات المطبقة من Policy.

## C. Applicable Actions
في أعلى يمين الـ Information Pane هتلاقي Icons.

لما تعمل Hover عليها، بتظهر الـ Applicable Actions، ومنها:

- Asset View.
- View Related Information.

يعني تقدر تنتقل لمعلومات مرتبطة بالـ Endpoint أو تعرضه كـ Asset.

المصدر يذكر أمثلة لهذه الإجراءات، لكنه لا يقدم قائمة كاملة بكل الـ Actions أو تفاصيل تنفيذ كل واحدة.

## 3. Actions on Endpoints
المقصود بـ Endpoint Actions هو العمليات اللي تقدر تنفذها على الجهاز من خلال Cortex Console.

المصدر بيصنف الهدف منها بشكل عام إلى:

| المجال | الهدف |
| --- | --- |
| Agent Management | إدارة الـ Agent |
| Security Enforcement | تطبيق إجراءات الحماية |
| Data Collection | جمع البيانات |
| Configuration Changes | تغيير الإعدادات |

الهدف النهائي:

- الحفاظ على Security Posture قوية.
- الاستجابة للتهديدات بسرعة.
- التأكد من التزام الأجهزة بسياسات المؤسسة.

**اربط ده بشغلك في SOC:**

لو ظهر Incident على جهاز، الـ Endpoint Management بيساعدك تتعامل مع الجهاز وتراجع معلوماته وتدير إجراءات الحماية المرتبطة بيه.

## 4. Endpoint Groups
**ال Endpoint Groups** بتسمحلك تجمع مجموعة من الأجهزة وتطبق عليها Policy Rules بسهولة بدل ما تتعامل مع كل Endpoint بشكل منفصل.

عندنا نوعين:

**1. Static Endpoint Group**

Manual Membership

أنت بنفسك بتحدد الأجهزة اللي هتكون داخل الـ Group عن طريق اختيارها مباشرة.

![image](assets/runtime-security-022.jpg)

مثال: تختار 5 أجهزة خاصة بفريق الـ SOC وتضيفهم في Group اسمها `SOC-Endpoints`.

**2. Dynamic Endpoint Group**

Criteria-Based Membership

بتحدد شروط، والـ Group بتعتمد على خصائص الأجهزة لتحديد العضوية.

![image](assets/runtime-security-023.jpg)

مثال: كل الأجهزة اللي اسمها بيبدأ بـ `FIN-` أو اللي عندها Agent Version معينة.

## Static vs Dynamic
| المقارنة | Static | Dynamic |
| --- | --- | --- |
| تحديد الأجهزة | يدوي | باستخدام Criteria |
| Membership | Endpoints مختارة مباشرة | Endpoints تحقق الشروط |
| التعديل | تختار الأجهزة بنفسك | تعدل شروط الفلترة |
| مثال | أجهزة فريق SOC محددة | كل أجهزة Finance |

## Dynamic Group Criteria
 ممكن تعتمد على الخصائص دي:

1. Partial Hostnames أو Aliases.
2. Full أو Partial Domain Names.
3. IP Address Ranges أو Subnets.
4. Agent Versions.
5. Operating System Versions.

**مثال عملي:**

عايز تعمل Group اسمها `Windows-Agents-v8`.

تحط Criteria تعتمد على:

- Operating System = Windows.
- Agent Version = الإصدار المحدد.

الأجهزة اللي تحقق الشروط تدخل ضمن المجموعة حسب تقييم الـ Dynamic Criteria.

## 5. Creating Endpoint Groups
مكان إدارة الـ Groups:

`Endpoints > Endpoint Groups`

الصفحة بتعرض:

- كل Endpoint Groups الموجودة.
- عدد الـ Endpoints داخل كل Group.

## A. Create New Endpoint Group
لما تفتح Create New Endpoint Group، عندك نوعين من الإعدادات:

1. Group Name وDescription.
2. Group Membership.

في البداية زر الإنشاء بيكون Disabled لحد ما تحدد نوع الـ Membership وتكمل الاختيار المطلوب.

## B. Create Static Group
الخطوات:

1. افتح Create New Endpoint Group.
2. اكتب Group Name وDescription.
3. اختار Static Membership.
4. حدد الأجهزة من خلال Checkboxes في أول عمود.
5. زر الإنشاء يتحول إلى `Create Static Group`.
6. اضغط لإنشاء المجموعة.

![image](assets/runtime-security-024.jpg)

## C. Create Dynamic Group
الخطوات:

1. افتح Create New Endpoint Group.
2. اكتب Group Name وDescription.
3. اختار Dynamic Membership.
4. ابنِ Filter Criteria باستخدام خصائص الأجهزة.
5. بعد تحديد الشروط، زر الإنشاء يتفعل.
6. اضغط لإنشاء المجموعة.

## Agent Deployment

## 1. Agent Deployment
قبل ما تبدأ تثبّت Cortex Agent على الأجهزة، لازم تخطط لعملية الـ Deployment.

 بيحدد إن استراتيجية النشر بتعتمد على وضع المؤسسة:

- هل بتعمل Setup لـ New Cortex Tenant؟
- ولا بتعمل Migration من Traps Endpoint Security Manager؟

## Deployment Considerations
فيه 4 عوامل أساسية لازم تدرسها:

| العامل | المقصود |
| --- | --- |
| Log Storage Needs | تحديد احتياجات تخزين الـ Logs |
| Hosting Region | اختيار المنطقة الجغرافية لاستضافة Cortex |
| Supported OS & Versions | تحديد الأجهزة وأنظمة التشغيل والإصدارات المدعومة |
| Bandwidth Requirements | حساب الـ Bandwidth المطلوب حسب عدد الـ Agents |

### مثال عملي
لو مؤسسة عندها 1,000 Endpoint:

- لازم تحدد احتياجات تخزين الـ Logs.
- تختار Cortex Hosting Region.
- تتأكد إن الأجهزة بتستخدم Operating Systems مدعومة.
- تحسب الـ Network Bandwidth المطلوب لدعم الاتصال بين الـ Agents والـ Cortex Instance.

**Exam Tip:** قبل Deployment لازم تراجع Log Storage وHosting Region وOS Compatibility وBandwidth.

## 2. Creating Installation Packages
دي أهم نقطة في الدرس.

قبل ما تثبّت Cortex Agent على الأجهزة، لازم تنشئ **Agent Installation Package**.

الـ Package دي بتكون مخصصة حسب احتياجات المؤسسة، وبتستخدم لتسهيل توزيع الـ Agent مع الإعدادات المطلوبة.

![image](assets/runtime-security-025.jpg)

## A. Agent Installation Package Creation
أول خطوة هي إنشاء Installation Package مخصصة.

الهدف منها:

- تجهيز Agent للتثبيت.
- تحديد الإعدادات المطلوبة.
- تسهيل عملية Deployment.
- الحفاظ على التحكم والـ Visibility على الأجهزة.

بمعنى إنك مش بتبدأ بتثبيت Agent عشوائيًا؛ الأول بتجهز Package مناسبة للبيئة.

## B. Platform-Specific Options
أثناء إنشاء Package، بتختار الـ Platform اللي هتستخدمها.

**Windows**

**macOS**

**Linux**

**Kubernetes**

**Android**

كل Platform ليه خيارات بتناسب طبيعة بيئته وطريقة الـ Deployment الخاصة بيه.

**Exam Tip:** لو السؤال عن اختيار نظام التشغيل أثناء إنشاء Installation Package، افتكر Windows, macOS, Linux, Kubernetes, Android.

## C. Tailored Configuration
أثناء إنشاء الـ Package تقدر تخصص إعدادات إضافية.

| Configuration | الاستخدام |
| --- | --- |
| Agent Version | تحديد إصدار الـ Agent |
| Daemon Namespace | إعداد مرتبط بـ Kubernetes |
| Communication Proxies | تحديد Proxy للاتصالات |
| Node Selectors | اختيار Nodes معينة في Kubernetes |

### نفهم كل واحدة بمثال
**1. Agent Version**

تحدد إصدار Cortex Agent اللي عايز تنشره.

مثال: تختار إصدار معين متوافق مع بيئة المؤسسة.

**2. Daemon Namespace**

إعداد خاص بـ Kubernetes، بيحدد الـ Namespace المرتبط بتشغيل الـ Daemon.

**3. Communication Proxies**

لو المؤسسة بتستخدم Proxy للاتصال الخارجي، تقدر تحدد إعدادات الاتصال من خلاله.

**4. Node Selectors**

في Kubernetes، بتستخدمها لتحديد الـ Nodes اللي تستهدفها عملية النشر بناءً على خصائصها.

![image](assets/runtime-security-026.jpg)

**احفظ الربط ده:**

- Agent Version → إصدار الـ Agent.
- Daemon Namespace → Kubernetes.
- Communication Proxy → اتصال الـ Agent.
- Node Selectors → Kubernetes Nodes.

## 3. Package Management
بعد ما تنشئ Installation Package، تقدر تديرها من Cortex Console.

**Download**

تنزيل Installation Package لاستخدامها في Deployment.

**Edit**

تعديل تفاصيل الـ Package.

**Delete**

حذف الـ Package عند الحاجة.

**Hide**

إخفاء الـ Package للحفاظ على تنظيم الـ Management Console.

## نقطة مهمة جدًا: Deleting Packages
المصدر بيحذر إن حذف Installation Package ممكن يؤثر على Agent Registration.

يعني لازم تكون حذر قبل حذف Package مستخدمة في عملية التسجيل.

**خلي بالك من الفرق:**

- Hide: إخفاء الـ Package من العرض.
- Delete: حذف الـ Package، وقد يؤثر على Agent Registration.

ما تفترضش إن Hide وDelete بيعملوا نفس الوظيفة.

## Agent Updates
بعد تثبيت Cortex Agent بنجاح وعمل Registration مع Cortex، تقدر تعمل Upgrade لإصدار الـ Agent.

## Platform-Specific Upgrade Methods
طريقة التحديث بتختلف حسب نظام التشغيل:

| Platform | Upgrade Method |
| --- | --- |
| Android | Google Play Store أو Endpoint Management System |
| Windows | إنشاء Installation Package جديدة وتوزيعها |
| macOS | إنشاء Installation Package جديدة وتوزيعها |
| Linux | إنشاء Installation Package جديدة وتوزيعها |

**مثال عملي:**

عندك 500 Windows Endpoints وعايز تحدث Cortex Agent:

1. تنشئ Installation Package بالإصدار الجديد.
2. توزع الـ Package على الأجهزة.
3. تتابع Upgrade Status.
4. تتأكد إن الأجهزة حدثت بنجاح.

## Monitoring Upgrade Status
تقدر تتابع عملية التحديث من خلال:

- **Action Center:** متابعة حالة الـ Upgrade، عرض تفاصيل إضافية، وإلغاء العملية عند الحاجة.
- **Custom Dashboards:** متابعة حالة التحديثات.
- **All Endpoints:** رؤية حالة الـ Upgrade للأجهزة.

![image](assets/runtime-security-027.jpg)

## Reboot Considerations
خلال تحديث الـ Agent، ممكن Operating System يطلب Reboot.

لكن ركز في النقطة دي:

**A reboot is NOT required for the Cortex Agent upgrade process, except for specific situations.**

يعني الـ Upgrade في الطبيعي مش محتاج Restart، إلا في حالات معينة.

## 2. Deleting Agents in Cortex
هنا بنتكلم عن حذف Endpoint من Cortex Management Console.

ممكن تحتاج تعمل Delete في حالات زي:

- الجهاز مبقاش مستخدم.
- الجهاز انفصل عن Cortex.
- الـ Cortex Agent اتعمله Uninstall من الجهاز.

## خطوات حذف Endpoint
المسار:

`Inventory > Endpoints > All Endpoints`

بعد كده:

1. اعمل Right-click على Endpoint.
2. اختار `Endpoint Control`.
3. اختار `Delete Endpoint`.
4. اضغط `OK`.

![image](assets/runtime-security-028.jpg)

## What Happens After Deletion?
لما تعمل Delete للـ Endpoint:

| العنصر | النتيجة |
| --- | --- |
| Endpoint Status | Deleted |
| License | بيرجع إلى License Pool |
| Associated Data | بتفضل متاحة 90 يوم |
| Console Display | Endpoint Name - N/A (Deleted) |

### Data Preservation
رغم إنك حذفت الـ Endpoint، البيانات المرتبطة بيه مش بتتمسح فورًا.

بتفضل متاحة لمدة **90 Days** في:

- Action Center Tables.
- Causality View.

كمان الـ Issues اللي اتعملت قبل الحذف وبتحتوي على بيانات الـ Endpoint بتفضل موجودة بدون تأثر.

**مثال SOC عملي:**

جهاز موظف قديم اتشال من المؤسسة، وعملت Delete للـ Endpoint من Cortex.

بعدها احتجت تراجع Incident قديم مرتبط بالجهاز.

تقدر ترجع للبيانات المتاحة خلال فترة الاحتفاظ البالغة 90 يومًا.

## 3. Uninstalling Agents from the Endpoint
هنا الفرق الأساسي عن Delete.

**Uninstall Agent** معناها إزالة Cortex Agent نفسه من الجهاز، وبالتالي الجهاز هيفقد الحماية اللي كان بيوفرها الـ Agent.

## خطوات Uninstall
المسار:

`Inventory > Endpoints > All Endpoints`

بعد كده:

1. اعمل Right-click على Endpoint.
2. اختار `Endpoint Control`.
3. اختار `Uninstall Agent`.
4. اضغط `OK`.

![image](assets/runtime-security-029.jpg)

## Uninstalling Workflow
### A. Supported Platforms
تقدر تعمل Uninstall من Cortex Management Console على:

- Windows
- macOS
- Linux

أما Android، فلازم تعمل Uninstall مباشرة من الـ Android Endpoint نفسه.

### B. Immediate Action
بمجرد تنفيذ Uninstall:

- Agent Files بتتشال من الجهاز.
- Protective Measures بتتشال.
- Security Services اللي بيقدمها الـ Agent بتتوقف.
- الجهاز بيرجع لحالة Unprotected.

Security Impact

دي نقطة مهمة جدًا: إزالة الـ Agent معناها إن الجهاز مش هيستفيد من الحماية اللي كان بيقدمها Cortex Agent.

### C. Status Update
بعد الـ Uninstall:

| العنصر | النتيجة |
| --- | --- |
| Endpoint Status | Uninstalled |
| License | بيرجع إلى License Pool |
| Associated Data | بتفضل متاحة 7 أيام |
| Console Display | Endpoint Name - N/A (Uninstalled) |

### D. Issues and Data Retention
حتى بعد Uninstall:

- البيانات المرتبطة بالـ Endpoint بتفضل متاحة لمدة **7 Days**.
- البيانات بتفضل قابلة للمراجعة والتحليل خلال الفترة دي.
- الـ Issues اللي اتعملت قبل Uninstall بتفضل موجودة بدون تأثر.

## 4. Delete vs Uninstall — أهم مقارنة في الدرس
احفظ الجدول ده كويس؛ لأنه من أكثر النقاط اللي ممكن يختبرك فيها السؤال.

| Comparison | Delete Endpoint | Uninstall Agent |
| --- | --- | --- |
| الهدف | حذف Endpoint من Console | إزالة Agent من الجهاز |
| Agent Files | مش معناها إزالتها | بتتشال |
| Protection | الحذف وحده لا يزيل الحماية | الحماية بتتوقف |
| Endpoint Status | Deleted | Uninstalled |
| License | يرجع للـ Pool | يرجع للـ Pool |
| Data Retention | 90 Days | 7 Days |
| Historical Issues | لا تتأثر | لا تتأثر |
| Android | الحذف من Console | Uninstall من الجهاز نفسه |

**مثال يثبت الفرق**

**Delete Endpoint**

أنت بتشيل تسجيل الجهاز من قائمة الإدارة، لكن ده مش أمر لإزالة الـ Agent من الجهاز.

**Uninstall Agent**

أنت بتزيل برنامج الحماية نفسه من الجهاز، وبتوقف الخدمات الوقائية المرتبطة بيه.

## RuntimeSecurity

## Agent

## 1. Cortex XDR Agent
الـ Agent هو الـ **Runtime / Endpoint Component** في Cortex، يعني الجزء اللي بيتثبت على الأجهزة وبيوفر الحماية الفعلية.

![image](assets/runtime-security-030.jpg)

### الوظائف الأساسية
1. **Malware and Exploit Protection:** حماية الجهاز من Malware وExploits.
2. **Endpoint Information Collection:** جمع معلومات عن الجهاز والـ Processes والـ Network Connections.
3. **Data Upload:** رفع البيانات إلى Cortex Instance لتحليلها واكتشاف التهديدات.
4. **Agent Upgrade:** تحديث الـ Agent يدويًا أو تلقائيًا من Management Console.

### Malware and Exploit Prevention
الـ Agent بيستخدم أكتر من طريقة للحماية:

| التقنية | وظيفتها |
| --- | --- |
| Machine Learning | اكتشاف Malware غير المعروف |
| Static Analysis | فحص الملفات بدون تشغيلها |
| Behavioral Analysis | تحليل سلوك الـ Processes أثناء التشغيل |
| Exploit Prevention | منع استغلال الثغرات |
| Zero-day Protection | الحماية من استغلال ثغرات غير معروفة أو غير مُعالجة |

**مثال SOC:**

لو User حمل ملف جديد غير موجود في Malware Signatures:

- الـ Agent يقدر يفحص الملف باستخدام Local Machine Learning Engine.
- يعمل Static Analysis للملف.
- يراقب سلوك الـ Process باستخدام Rule-based Behavioral Analysis.
- يقدر يمنع التهديد حتى لو الـ Malware غير معروف مسبقًا.

### Network Packet Inspection Engine
الـ Engine ده بيضيف قدرات Deep Packet Inspection إلى Endpoint Security.

وبيستخدم:

- Network Inspection Rules.
- مجموعة من Threat Signatures.
- APP-ID Signatures المحدثة باستمرار للـ Next-Generation Firewalls.

**APP-ID** بيساعد في تحديد التطبيقات والتعرف على Network Traffic المرتبط بيها.

## 2. Supported OS and Cloud Platforms
الـ Cortex Agent متاح لأنظمة تشغيل مختلفة، لكن مش كل الخصائص متاحة على كل Platform.

**Cloud Platforms**

- AWS
- Microsoft Azure
- Google Cloud Platform (GCP)
- Alibaba Cloud
- IBM Cloud
- Oracle Cloud Infrastructure (OCI)
- Linux Cloud Platform

### VDI Support
الـ Cortex Agent بيدعم نوعين من Virtual Desktop Infrastructure:

| النوع | طريقة التعامل مع License |
| --- | --- |
| Persistent VDI | الجهاز بيحتفظ بالـ Agent والـ License |
| Non-persistent VDI | الـ Session مؤقتة، وعند Logout يتم تحرير الـ License وإعادته إلى Free License Pool |

**مثال:** شركة عندها 100 موظف بيستخدموا Virtual Desktops مؤقتة. لما الموظف يعمل Logout من Non-persistent VDI، الـ License المستخدم بواسطة الـ Agent بيرجع للـ Free Pool.

## 3. Cortex XDR Agent Components
الـ Agent بيتكون من Components مختلفة حسب الـ OS.

يعني نسخة Windows مش بالضرورة يكون فيها نفس الـ Components الموجودة في Linux أو Android.

خلي بالك: الدرس بيشير إلى صورة توضيحية لمكونات Windows Agent، لكنه مش بيعرض أسماء المكونات بالتفصيل في النص؛ لذلك مش هنفترض أسماء غير مذكورة.

## 4. Interacting with Cortex XDR Agent
عندك طريقتين أساسيتين للتعامل مع الـ Agent من الـ Endpoint:

**1. Cortex XDR Agent Console**

![image](assets/runtime-security-031.jpg)

واجهة رسومية GUI لعرض حالة الـ Agent وبعض المعلومات الأمنية.

**2. Cytool**

![image](assets/runtime-security-032.jpg)

Command Line Application للتحكم المتقدم في الـ Agent وإجراء Troubleshooting.

### Cortex XDR Agent Console
بتوفر معلومات عن:

- Server Connection Status.
- Enabled / Disabled Features.
- Security Event (Issue) History.

في Windows بتقدر تفتحها من الـ Agent Tray Icon الموجود في Taskbar.

والـ Administrator يقدر يخفي الأيقونة أو يمنع المستخدمين من فتح الـ Console.

### Cytool Command Line
دي أداة متقدمة بتيجي مع تثبيت الـ Cortex Agent.

أهميتها إنها بتوفر Management Capabilities مش موجودة في الـ GUI Console.

مثال مهم جدًا:

- Start Agent.
- Stop Agent.
- Agent Configuration Management.
- Troubleshooting.

**الفرق المهم:**

| Feature | Agent Console | Cytool |
| --- | --- | --- |
| GUI | Yes | No |
| CLI | No | Yes |
| View connection status | Yes | حسب الوظيفة |
| View enabled features | Yes | حسب الوظيفة |
| Start / Stop Agent | لا حسب الدرس | Yes |
| Advanced management | محدود | Yes |

الـ Cytool بيشتغل بصلاحيات المستخدم الحالي، وطبقًا للدرس يحتاج **Uninstall Password / Supervisor Password** عند إجراء تغييرات على إعدادات الـ Agent.

القيمة الافتراضية المذكورة في الدرس هي `Password1`، لكن في بيئة العمل الفعلية يجب تغييرها وعدم الاعتماد على القيمة الافتراضية.

## 5. Communication Between Cortex Instance and Agents
الـ Agent والـ Cortex Instance بيتواصلوا باستخدام بروتوكولين:

**HTTPS vs WebSocket**

HTTPS

**Agent-Initiated Communication**

الـ Agent هو اللي بيبدأ الاتصال ويبعت Request، والـ Cortex بيرد عليه.

- Periodic Heartbeat.
- Uploading Issue Prevention Data.
- Agent requests and responses.

WebSocket

**Persistent / Server-Initiated Communication**

اتصال مستمر يسمح للـ Cortex إنه يرسل Actions للـ Agent بشكل فوري، بدل ما يستنى الـ Agent يبدأ Request جديد.

### HTTPS-Based Communication
الـ HTTPS بيستخدم لما الـ Agent يبدأ الاتصال بنفسه.

مثال:

1. الـ Agent يعمل Heartbeat.
2. يبعت Request إلى Cortex.
3. Cortex يستقبل البيانات.
4. Cortex يرد بالـ Response.

**ليه Cortex مش بيقدر يبدأ اتصال جديد عن طريق HTTPS في السيناريو ده؟**

لأن HTTPS في الدرس موصوف بأنه Stateless، والاتصال بيبدأ من الـ Client، وهو هنا الـ Agent.

### WebSocket-Based Communication
بيوفر اتصال مستمر بين الـ Agent والـ Cortex Instance، وده بيسمح بإرسال Actions من السيرفر للـ Endpoint.

مثال Actions:

- Quarantine / Restore Files.
- Process Termination.
- Endpoint Isolation.
- Live Terminal.

**مثال SOC عملي:**

اكتشفت Malware على جهاز موظف، وقررت تعمل Endpoint Isolation:

- الـ Analyst يصدر أمر Isolation من Cortex Console.
- Cortex يرسل الأمر للـ Agent عبر WebSocket.
- الـ Agent ينفذ الأمر على الجهاز.

لو WebSocket مش متاح، ارجع للمعلومة اللي اتعلمناها في الدرس السابق: الـ Action ممكن يتنفذ عند نجاح الـ Agent في الاتصال القادم عبر Heartbeat.

## 6. Uploading Issues and Logs
دي من أهم أجزاء الدرس، وخصوصًا لو شغلك SOC Analyst.

الـ Agent بيرفع نوعين من البيانات إلى Cortex:

**Issues**

Immediately

Issues هي بيانات بتتكون لما يحصل Suspicious Activity أو Security Event.

أمثلة على المعلومات الموجودة:

- Malicious Process Name.
- File Path.
- Process ID (PID).
- Attack Date and Time.
- Prevention Module Name.

**Logs**

Periodically

Logs بتترفع بشكل دوري، عادةً كل 5 دقائق، وممكن تحتوي على:

- OS Events.
- Process Hierarchy.
- Parent and Child Processes.
- Instantaneous Network Connections.
- OS Resource Snapshots.

### الفرق بين Issues وLogs
| Comparison | Issues | Logs |
| --- | --- | --- |
| Upload timing | Immediately | Usually every 5 minutes |
| Main purpose | Capture suspicious activity | Provide endpoint activity context |
| Attack-related | نعم، مرتبطة بأحداث مشبوهة | مش بالضرورة |
| Process information | معلومات عن العملية المرتبطة بالحدث | Process hierarchy وغيرها |

**نقطة مهمة جدًا:**

الـ Issue لوحده مش كافي لعمل Behavioral Threat Analysis؛ لأنه بيتكون بسرعة ومش بالضرورة يحتوي على كل تفاصيل التفاعلات بين الـ Processes والـ Resources.

أما الـ Logs فبتوفر Context إضافي يساعد في فهم سلوك الجهاز.

**مثال عملي:**

ظهر عندك Issue بعنوان Suspicious PowerShell Execution.

- الـ Issue يوضح اسم العملية والـ PID ووقت الحدث.
- الـ Logs تساعدك تعرف مين الـ Parent Process، وإيه الـ Child Processes، وهل حصلت Network Connections.

وبالتالي تقدر تبني Process Tree وتفهم الـ Attack Chain بشكل أفضل.

## 7. Agent Auto-Upgrade
الميزة دي بتخلي Cortex Agent يتحدث تلقائيًا إلى إصدارات أحدث.

Not enabled by default

لتفعيلها:

`Inventory > Endpoints > Policy Management > Prevention Profiles`

وبعدها تروح إلى Agent Settings Profile وتبحث عن قسم **Agent Upgrade**.

### خيارات Auto-Upgrade Scope
حسب الدرس، تقدر تحدد الـ Scope كالتالي:

1. Latest Release.
2. One Release Before Latest.
3. Maintenance Releases Only.
4. Maintenance Releases for a Specific Version.

وتقدر كمان تأخر عملية التحديث لمدة تتراوح من **7 إلى 45 days**.

### Monitoring Failed Upgrades
من خلال Action Center تقدر:

- تتابع حالة الـ Upgrade.
- تعرف الأجهزة اللي فشل تحديثها من Status.
- تنشئ Upgrade Action للأجهزة الفاشلة.

وكمان تقدر تراجع Agent Audit Logs لمتابعة الأجهزة اللي فشل تحديثها.

## 8. Content Updates
دي نقطة لازم تفرق بينها وبين Agent Software Updates.

**Content Updates** هي تحديثات للمحتوى الأمني اللي بيستخدمه الـ Agent في الحماية والكشف، مش تحديث للبرنامج نفسه.

### أمثلة على Content Updates
- Default Profile Settings.
- Protected Processes Lists.
- Trusted and Known Signers.
- Block-listed Files by Signers.
- Local Analysis Models and Rules.
- Behavioral Threat Protection (BTP) Rules.
- Agent Scripts.
- Python Scripts provided by Palo Alto Networks.

### Major vs Minor Content Updates
| Major Updates | Minor Updates |
| --- | --- |
| تحتوي على بيانات أكثر | تحتوي على بيانات أقل |
| أقل تكرارًا | أكثر تكرارًا |
| يتم استقبالها افتراضيًا حسب الدرس | غير مفعلة افتراضيًا |
| تحديثات أكبر | تحديثات أصغر ومتكررة |

لتفعيل Minor Content Updates:

`Settings > Configurations > General > Agent Configurations`

وكمان تقدر تحدد Content Download Source من Agent Settings Profile.

**معلومة امتحان:** الدرس بيذكر إمكانية تأخير Content Configuration لمدة من **1 إلى 30 days**.

### Software Update vs Content Update
| Software Update | Content Update |
| --- | --- |
| تحديث برنامج الـ Agent نفسه | تحديث المحتوى الأمني |
| يغير Agent Version | يضيف أو يحدث Signatures وRules وغيرها |
| يمكن إدارته من Management Console | يتم إرساله تلقائيًا للـ Agents |
| مثال: تحديث Agent من إصدار لآخر | مثال: تحديث BTP Rules |

## 9. Agent Logs
الـ Agent Log Collection مفعلة افتراضيًا، والدرس بيوصي بتركها مفعلة.

تقدر تتحكم فيها من:

`Settings > General > Agent Configurations > Cortex XDR Log Collection`

ممكن تعطّل جمع الـ Logs، لكن لازم تكون فاهم إن الـ Logs بتوفر معلومات مهمة عن الـ Endpoint، وبتساعد في Behavioral Threat Analysis.

## 10. Agent Deployment Flow
بعد تفعيل Cortex Tenant، تبدأ عملية نشر الـ Agent على الأجهزة.

1. **Create an Installation Package**
   

   إنشاء Installation Package لكل Platform وتحديد إصدار الـ Agent المطلوب.
   

2. **Download Package to Endpoint**
   

   تنزيل الـ Installer على الجهاز أو جهاز الإدارة.
   

3. **Run Package**
   

   نقل الـ Package للجهاز المستهدف وتشغيله لتثبيت الـ Agent.
   

### Installation Methods
**Single Endpoint:**

- GUI Installation على Windows أو macOS.
- Silent / Non-GUI Installation.

**Bulk Deployment:**

استخدام Third-party Deployment Tool لتثبيت الـ Agent على عدد كبير من الأجهزة عن بُعد.

### Windows Installer Options
عند تنزيل Windows Package، فيه اختيارين حسب الدرس:

- Download Installer Only.
- Download Installer + Latest Content Updates.

وده مفيد لو الجهاز محتاج يتثبت عليه الـ Agent ومعاه أحدث Security Content متاح في الـ Package.

## 11. Agent Peer-to-Peer (P2P) Distribution
Enabled by default

الـ P2P Distribution بتسمح للـ Agents على نفس الـ Subnet بمشاركة ملفات التحديثات مع بعض بدل ما كل جهاز يحمل الملفات من Cortex Server.

![image](assets/runtime-security-033.jpg)

### How P2P Works
لما Agent يحتاج Version جديد أو ملفات تحديث:

1. يعمل Broadcast للـ Peer Agents الموجودين على نفس الـ Subnet.
2. أول محاولة بتحصل خلال أول ساعة.
3. المحاولة الثانية بتحصل خلال الخمس ساعات التالية.
4. لو مقدرش يحصل على الملفات من Peer Agents في المحاولتين، ينتقل إلى Download Source التالي المحدد في Profile.

**ليه P2P مفيد؟**

تخيل شركة عندها 500 Endpoint في نفس الشبكة، بدل ما كل جهاز يحمل التحديثات من Cortex Server، ممكن الأجهزة تستفيد من الملفات المتاحة عند بعضها.

وده بيساعد في تقليل استهلاك الـ Internet Bandwidth والضغط على مصدر التحديثات.

### Download Sources
تقدر تتحكم في مصادر تحميل التحديثات من:

`Profiles > Agent Settings > General Information > Download Source`

المصادر المتاحة:

| Source | Description |
| --- | --- |
| P2P | تحميل الملفات من Peer Agents |
| Broker VM | التحميل من Broker VM لو تم إعداده |
| Cortex Server | التحميل مباشرة من Cortex Server |

الترتيب الافتراضي المذكور في الدرس:

1. P2P
2. Broker VM (if configured)
3. Cortex Server

الـ Agent بيحاول استخدام المصادر بالترتيب المحدد في الـ Profile.

## Core Conceptsand Health Management

## 1. Unique Agent IDs
ال Cortex بيستخدم نوعين من الـ IDs للتعرف على الـ Agent والـ Hardware:

**Endpoint ID**

هو الـ ID اللي بيستخدمه Cortex للتعرف على الـ Endpoint داخل الـ Management Console.

**Machine ID**

هو الـ ID المرتبط بتحديد الـ Hardware الخاص بالجهاز.

### مكان تخزين الـ IDs في Windows
الملفات موجودة في:

```txt
%PROGRAMDATA%\Cyvera\LocalSystem\OsPersistence
```

| File | ID |
| --- | --- |
| `agent.id` | Endpoint ID |
| `hardware.id` | Machine ID |

**معلومة مهمة :**

- ال Cortex Management Console بيعرض الـ Endpoint ID.
- الـ Machine ID مش ظاهر في صفحة الـ Endpoint .

### Agent Identification Considerations
دي نقطة مهمة جدًا في عمليات Uninstall وReinstall.

 لما تعمل Uninstall للـ Cortex Agent، الملفين دول مش بيتم حذفهم:

- `agent.id`
- `hardware.id`

ولما تثبت الـ Agent مرة تانية على نفس الجهاز، بيستخدم نفس الـ IDs المخزنة.

**مثال عملي**

1. عندك جهاز اسمه `SOC-PC-01` وعليه Cortex Agent.
2. الـ Agent عنده Endpoint ID وMachine ID.
3. عملت Uninstall للـ Agent.
4. الملفات التي تحتوي على الـ IDs تظل موجودة.
5. عملت Reinstall للـ Agent.
6. الـ IDs القديمة يتم استخدامها مرة أخرى، مما يساعد على منع ظهور Duplicate Endpoint Entry.

**ليه ده مهم؟**

تخيل إنك عملت Reinstall للجهاز وظهر عندك Endpoint قديم وEndpoint جديد لنفس الجهاز.

ده ممكن يسبب:

- Duplicate Records.
- Confusion في الـ Asset Inventory.
- مشاكل في الـ Reporting.
- صعوبة في Incident Investigation.

الاحتفاظ بالـ IDs وإعادة استخدامها بيساعد في تجنب المشكلة دي.

## 2. Agent Health Checks in Cortex
الـ Agent Health Check هو عملية فحص دورية للتأكد إن الـ Agents شغالة بكفاءة ومحدثة وجاهزة للحماية.

 **5 عناصر أساسية** لازم تراجعها:

## The 5 Health Check Areas
1. **Agent Version**
   

   هل كل الأجهزة بتستخدم Supported Agent Version؟
   

2. **Content Version**
   

   هل كل الأجهزة عندها أحدث Security Content؟
   

3. **Operational Status**
   

   هل الـ Agents شغالة بشكل سليم؟
   

4. **Content Gap**
   

   هل فيه اختلاف أو تأخير في Content Versions بين الأجهزة؟
   

5. **Duplicate and Outdated Endpoint Records**
   

   هل فيه أجهزة مكررة أو Records قديمة محتاجة مراجعة؟
   

خلينا نفهم كل عنصر بالتفصيل.

## 3. Agent Version
المقصود هنا مراجعة إصدار برنامج Cortex Agent المثبت على كل Endpoint.

مش كفاية إن الـ Agent يكون Installed؛ لازم يكون بيشتغل بإصدار مدعوم ومحدث.

### أهم 5 نقاط
**1. Version Verification**

التأكد إن الأجهزة بتستخدم أحدث Supported Versions.

**2. End-of-Life (EOL) Assessment**

التأكد إن إصدار الـ Agent مش وصل إلى End of Life.

**3. Operational Impact**

الإصدارات القديمة ممكن تفتقد Security Features وPatches مهمة.

**4. Prompt Updating**

تحديد الأجهزة القديمة وتحديثها بسرعة.

**5. Minimizing Vulnerabilities**

تقليل فرص استغلال ثغرات موجودة في إصدارات قديمة وغير مدعومة.

### مثال SOC عملي
عندك 200 Endpoint:

- 180 جهاز على إصدار حديث ومدعوم.
- 15 جهاز على إصدار قديم.
- 5 أجهزة على إصدار وصل إلى End of Support.

هنا لازم تعمل:

1. Identify الأجهزة المتأخرة.
2. Verify الـ Compatibility.
3. Schedule Agent Upgrade.
4. Monitor Upgrade Status.
5. Verify إن كل الأجهزة بقت على Supported Version.

**Exam Tip:** لو السؤال بيتكلم عن EOL أو Missing Security Patches أو Unsupported Version، فالإجابة مرتبطة بـ Agent Version Health Check.

## 4. Content Version
هنا بنراجع إصدار الـ Security Content الموجود على كل Agent.

خلي بالك من الفرق:

- **Agent Version:** إصدار برنامج Cortex Agent نفسه.
- **Content Version:** إصدار المعلومات والقواعد الأمنية اللي بيستخدمها الـ Agent في Detection and Prevention.

### إيه اللي بيكون موجود داخل Security Content؟
- Threat Intelligence Data.
- Indicators of Compromise (IOCs).
- Malware Signatures.
- Behavioral Threat Patterns.
- Security Rules.

### ليه لازم نتابع Content Version؟
الدرس بيركز على 5 فوائد أساسية:

| Aspect | الشرح |
| --- | --- |
| Content Relevance | التأكد إن الـ Security Content مناسب ومحدث |
| Timely Threat Detection | اكتشاف التهديدات الجديدة في الوقت المناسب |
| Reducing False Positives | تقليل التنبيهات الخاطئة |
| Improved Incident Response | تحسين سرعة ودقة الاستجابة للحوادث |
| Continuous Learning | الاستفادة من تحديثات المعلومات والقواعد الأمنية باستمرار |

### مثال عملي
تخيل إن فيه Malware جديد ظهر في بيئة العمل، وتم تحديث الـ Threat Intelligence والـ Detection Rules في Cortex.

لكن فيه جهازين عندهم Content Version قديم.

النتيجة المحتملة:

- باقي الأجهزة تستفيد من الـ Detection Updates الجديدة.
- الجهازين المتأخرين ممكن ما يكتشفوش نفس التهديد بنفس الكفاءة.

علشان كده لازم تراجع Content Version باستمرار.

**Exam Tip:** السؤال عن IOCs أو Malware Signatures أو Behavioral Threat Patterns غالبًا بيشير إلى Content Version.

## 5. Operational Status
ده بيجاوب على سؤال مهم:

**هل الـ Cortex Agent شغال فعليًا وبكفاءة على الـ Endpoint؟**

ممكن يكون الـ Agent مثبت وإصداره حديث، لكن عنده مشكلة في التشغيل أو الاتصال أو بعض الوظائف.

الدرس بيحدد عدة جوانب لتقييم Operational Status:

### 1. Performance and Functionality
التأكد إن الـ Agent بيشتغل بشكل طبيعي، وإن وظائفه متاحة وبتؤدي المطلوب.

مثال:

- Agent Services شغالة.
- وظائف الحماية متاحة.
- مفيش مشاكل تشغيل تؤثر على أداء الجهاز.

### 2. Security Compliance
التأكد إن الـ Agent ملتزم بمتطلبات الحماية والسياسات الأمنية المطلوبة.

### 3. Troubleshooting and Remediation
تحديد أسباب المشاكل وإصلاحها.

مثال:

- Agent عنده مشكلة في الاتصال.
- بعض الوظائف مش شغالة.
- فيه مشكلة في تحديثات الـ Agent.

### 4. Operational Insights
جمع معلومات تساعد الـ Administrators على فهم حالة الـ Agents وتحديد المشاكل التشغيلية.

### 5. Reporting and Transparency
توفير تقارير واضحة عن حالة الـ Agents، والمشاكل الموجودة، والإجراءات المطلوبة.

### 6. Automated Monitoring
متابعة حالة الـ Agents بشكل مستمر أو آلي، للمساعدة في اكتشاف المشاكل مبكرًا.

**مثال SOC عملي:**

ظهر عندك Endpoint حالته Degraded.

بدل ما تفترض إن الجهاز محمي بشكل طبيعي، تبدأ تراجع:

1. Agent Operational Status.
2. Agent Connection.
3. Enabled Protection Features.
4. المشاكل التشغيلية المسجلة.
5. الإجراءات اللازمة لاستعادة الحالة الطبيعية.

**الفرق بين Agent Version وOperational Status:**

| Agent Version | Operational Status |
| --- | --- |
| هل الإصدار حديث ومدعوم؟ | هل الـ Agent شغال بشكل سليم؟ |
| يركز على Software Version | يركز على التشغيل والوظائف |
| EOL / EOS / Upgrade | Degraded / Functionality / Troubleshooting |

## 6. Content Gap
الـ Content Gap معناه وجود اختلاف أو تأخر في Security Content بين مجموعة من الـ Endpoints.

يعني ممكن يكون عندك 100 جهاز، لكن مش كل الأجهزة عندها نفس مستوى تحديثات المحتوى الأمني.

[Review: Action1 – Simple and powerful patch management - Help Net Security](https://images.openai.com/static-rsc-4/Gew56ND7AEXiRikBdF1K2LLHday-O3iRq5jQMbdKD5jIi9QIl6kViZ87gdLzxlJplZpf8Gnkn3QhNiwCodgRccR84pmLoZqdkmYuw1OXCvA0tLr32lV3ftuLHqlfVcEEQxXJMWvAk9iQ-NHhQuxgwLtz0mCSZudCK2pdLlmIAUI?purpose=inline)

[helpnetsecurity.com](https://www.helpnetsecurity.com/2024/07/30/review-action1-simple-powerful-patch-management/?utm_source=chatgpt.com)

### مثال عملي
| Endpoint | Content Version | Status |
| --- | --- | --- |
| PC-01 | 100 | Current |
| PC-02 | 100 | Current |
| PC-03 | 100 | Current |
| PC-04 | 85 | Behind |
| PC-05 | 70 | Significant Gap |

الأجهزة PC-04 وPC-05 محتاجة مراجعة؛ لأن الـ Security Content عندها متأخر مقارنة بباقي الأجهزة.

### ليه Content Gap خطير؟
الدرس بيحدد 5 أسباب:

**1. Security Currency**

لازم كل الأجهزة تمتلك أحدث Threat Intelligence وSecurity Content، بما فيها:

- Malware Signatures.
- IOCs.
- Attack Patterns.
- Known Vulnerabilities.

**2. Threat Detection and Prevention**

الـ Endpoint اللي عنده Content قديم ممكن يفشل في اكتشاف أو منع تهديدات جديدة.

**3. Vulnerability Mitigation**

وجود Content Gap ممكن يسيب الجهاز معرضًا لثغرات أو تهديدات تم التعامل معها بالفعل من خلال تحديثات أمنية.

**4. Regulatory Compliance**

بعض المعايير والمتطلبات التنظيمية بتطلب تطبيق التحديثات الأمنية في الوقت المناسب.

**5. Risk Management**

تقليل Content Gaps بيقلل احتمالية وقوع Security Incidents وData Breaches.

### Content Version vs Content Gap
دي نقطة مهمة جدًا للامتحان:

| Content Version | Content Gap |
| --- | --- |
| مراجعة إصدار المحتوى الأمني | تحديد الاختلافات والتأخر بين الأجهزة |
| هل المحتوى محدث؟ | هل فيه أجهزة متأخرة عن الباقي؟ |
| Focus on Version | Focus on Discrepancy |

مثال: معرفة إن جهاز PC-01 عنده Content Version 100 ده Content Version Check.

لكن اكتشاف إن PC-02 عنده Version 70 بينما باقي الأجهزة عندها 100 ده Content Gap Assessment.

## 7. Duplicate and Outdated Endpoint Records
الجزء ده بيركز على تنظيف الـ Endpoint Inventory.

لازم نفرق بين نوعين:

- **Duplicate Endpoint Records:** أكتر من Record بيمثل نفس الجهاز.
- **Outdated Endpoint Records:** سجلات قديمة لأجهزة لم تعد مستخدمة أو بياناتها لم تعد تعكس الحالة الحالية.

### ليه لازم نعالج المشكلة دي؟
الدرس بيحدد 5 فوائد أساسية:

**1. Data Accuracy**

وجود Duplicate Records بيعمل Confusion في التقارير والتحليل.

مثال: نفس الجهاز ظاهر مرتين في الـ Inventory، والـ Analyst ممكن يفتكر إن عنده جهازين مختلفين.

**2. System Performance and Resource Efficiency**

إزالة التكرار بتحسن كفاءة استخدام:

- Storage.
- Processing Power.
- Network Bandwidth.

**3. Reducing False Positives**

وجود Records مكررة أو Agents قديمة ممكن يسبب Alert Noise ويصعّب تحديد الحوادث الحقيقية.

**4. Consistent Incident Response**

لو نفس الجهاز ظاهر في أكثر من Record، ممكن أكثر من Analyst يحقق في نفس المشكلة بدون ما يعرف إنهم بيتعاملوا مع نفس الجهاز.

**5. Compliance and Reporting**

البيانات الدقيقة وغير المكررة مهمة في:

- Auditing.
- Compliance.
- Security Reporting.
- Incident Management.

### مثال عملي من بيئة SOC
عندك Endpoint اسمه `FIN-PC-01`.

ظهر في Cortex بالشكل ده:

| Record | Hostname | الحالة |
| --- | --- | --- |
| 1 | FIN-PC-01 | Connected |
| 2 | FIN-PC-01 | Disconnected |
| 3 | FIN-PC-01 | Old Record |

لازم تعمل Investigation لتحديد هل دي سجلات مكررة لنفس الجهاز، ولا فيه أجهزة فعلًا لها نفس الاسم.

مهم: ما تحذفش أي Record لمجرد إن الـ Hostname متكرر؛ لازم تتحقق من هوية الجهاز والـ IDs وحالته أولًا.

## 8. ملخص شامل للمقارنة
## Cortex Agent Health Check – Quick Reference
| Health Check | السؤال الأساسي |
| --- | --- |
| Agent Version | هل إصدار الـ Agent مدعوم ومحدث؟ |
| Content Version | هل الـ Security Content حديث؟ |
| Operational Status | هل الـ Agent يعمل بكفاءة؟ |
| Content Gap | هل توجد أجهزة متأخرة في تحديث المحتوى؟ |
| Duplicate / Outdated Records | هل الـ Inventory دقيق وخالٍ من التكرار والسجلات القديمة؟ |

### أهم المعلومات اللي تحفظها للامتحان
| Question clue | Correct concept |
| --- | --- |
| `agent.id` | Endpoint ID |
| `hardware.id` | Machine ID |
| Endpoint ID visible in Console | Yes |
| Machine ID visible in Console | No |
| Uninstall preserves ID files | Yes |
| Reinstall reuses IDs | Yes |
| Unsupported / EOL Agent | Agent Version |
| Outdated IOCs / Signatures | Content Version |
| Degraded Agent | Operational Status |
| Different Content Versions | Content Gap |
| Repeated Endpoint Records | Duplicate Records |
| Accurate Audit Reports | Duplicate / Outdated Records |

## 9. اختبار تفاعلي – Agent Health Management
اختبار من 10 أسئلة بمستوى متوسط إلى متقدم. حاول تحل من غير الرجوع للشرح.

## Troubleshooting

## Troubleshooting Activities
الـ Troubleshooting مش مجرد تجربة أوامر عشوائية؛ هو Engineering Discipline محتاج مجموعة مهارات.

الدرس بيحدد 5 مجالات أساسية:

**1. Methodologies**

استخدام منهجيات منظمة لحل المشاكل وتحديد Root Cause بدل التخمين.

**2. Knowledge Base, Documentation, and Resources**

الرجوع إلى Administrator's Guide وRelease Notes والـ Documentation لمعرفة المشاكل المعروفة والـ Compatibility Issues.

**3. Troubleshooting Tools and Utilities**

استخدام الأدوات المناسبة لفحص مكونات النظام. بالنسبة لـ Cortex Agent، الأداة الأساسية هي Cytool.

**4. Logs and Traces**

جمع السجلات والـ Traces لفهم سلوك المكونات وتحديد وقت حدوث المشكلة.

**5. Working with Support**

تجهيز أكبر قدر ممكن من البيانات والأدلة قبل التواصل مع Support لتقليل عدد مرات تبادل الرسائل.

### الفرق بين Logs وTraces
دي نقطة مهمة جدًا:

| Logs | Traces |
| --- | --- |
| المكونات بتسجل نشاطها بصورة مستمرة حسب إعدادات التسجيل | بتحتاج تفعيل تسجيلها بعد حدوث المشكلة |
| ممكن ترجع لسجلات قبل وقت المشكلة | بتستخدم لجمع تفاصيل إضافية أثناء إعادة إنتاج المشكلة أو بعد اكتشافها |
| بتوضح الأحداث التي حصلت | بتوفر تتبعًا تفصيليًا لسلوك المكون |

**مثال عملي:**

عندك Cortex Agent فقد الاتصال بالـ Cortex Server الساعة 10:00 AM.

- تراجع Logs القديمة عشان تعرف هل الاتصال كان شغال قبل المشكلة وإمتى بدأ الفشل.
- لو محتاج تفاصيل إضافية، تفعّل Tracing وتجمع البيانات أثناء إعادة حدوث المشكلة.

**Exam Tip:** لو السؤال عن معلومات موجودة قبل حدوث المشكلة → Logs. لو السؤال عن تفعيل تسجيل تفصيلي بعد اكتشاف المشكلة → Traces.

## 2. DIReC Approach
DIReC هي منهجية لحل المشاكل مكونة من 4 خطوات:

1. **D – Define**
   

   **تحديد المشكلة بدقة**
   

   

   اكتب المشكلة في صورة واضحة وقابلة للقياس.
   

   

   مثال: Cortex Agent على 20 جهازًا لا يتصل بالـ Cortex Server منذ الساعة 10 صباحًا.
   

2. **I – Isolate**
   

   **عزل المشكلة وتحديد السبب**
   

   

   استخدم Tools وTechniques لتحديد مصدر المشكلة والتحقق من Root Cause.
   

   

   مثال: هل المشكلة في Agent نفسه، أم DNS، أم Proxy، أم Network Connectivity؟
   

3. **Re – Resolve**
   

   **حل المشكلة**
   

   

   خطط للإجراءات التصحيحية ونفذها بترتيب مناسب، وقد تحتاج إلى Maintenance Window.
   

   

   مثال: إصلاح إعدادات Proxy أو معالجة مشكلة الاتصال.
   

4. **C – Confirm**
   

   **التأكد من نجاح الحل**
   

   

   تحقق إن المشكلة اتحلت بشكل فعال ومستمر، مش مجرد تحسن مؤقت.
   

   

   مثال: التأكد من عودة Heartbeats ونجاح Agent Communication.
   

### مثال كامل من شغل SOC
افترض إن عندك 50 Endpoint ظهر عليهم Degraded Operational Status.

| DIReC | التطبيق |
| --- | --- |
| Define | 50 جهازًا فقدوا الاتصال |
| Isolate | اكتشفت إن الأجهزة كلها تستخدم Proxy معين |
| Resolve | إصلاح إعدادات الـ Proxy |
| Confirm | التأكد من عودة الاتصال وظهور Heartbeats طبيعية |

**أهم نقطة:** لو المشكلة ما اتحلتش بعد مرحلة Confirm، ممكن تكون حددت Root Cause بشكل غير دقيق، وبالتالي تعيد دورة DIReC.

## 3. General Troubleshooting Flow
بغض النظر عن المنهجية المستخدمة، فيه Flow عام لحل المشاكل مكون من 5 خطوات:

1. **Verify the Problem**
   

   تأكد إن المشكلة حقيقية وقابلة لإعادة الملاحظة، مش مجرد Alert أو تقرير غير دقيق.
   

   

   مثال: هل الـ Agent فعلًا Disconnected ولا المشكلة في عرض البيانات؟
   

2. **Gather Data**
   

   اجمع المعلومات اللازمة:
   

   - Agent Logs.
   - Error Messages.
   - Agent Version.
   - Network Information.
   - Time of Occurrence.
3. **Extract Hypothesis**
   

   كوّن مجموعة من الفرضيات المحتملة.
   

   

   مثال:
   

   - DNS Resolution Failure.
   - Proxy Issue.
   - Firewall Blocking.
   - Agent Service Failure.
4. **Reduce Hypothesis**
   

   اختبر الفرضيات واستبعد الأسباب غير المحتملة واحدة تلو الأخرى.
   

   

   مثال: لو DNS شغال والـ Proxy سليم، استبعدهم وانتقل لاختبار باقي الاحتمالات.
   

5. **Find the Root Cause**
   

   حدد السبب الحقيقي المدعوم بالأدلة، مش مجرد عرض المشكلة.
   

   

   مثال: اكتشفت إن Firewall Rule بتمنع الاتصال بعنوان Cortex Server.
   

### الفرق بين DIReC وGeneral Troubleshooting Flow
| DIReC | General Flow |
| --- | --- |
| Define | Verify the Problem |
| Isolate | Gather Data + Extract Hypothesis + Reduce Hypothesis |
| Resolve | تنفيذ الحل بعد تحديد السبب |
| Confirm | التأكد من فعالية الحل |

الـ DIReC إطار عام لإدارة عملية حل المشكلة، أما الـ General Flow بيوضح خطوات التحقيق الفني بصورة أكثر تفصيلًا.

### Proactive vs Reactive Troubleshooting
الدرس بيأكد إن الخطوات السابقة بتخص مرحلة ما بعد حدوث المشكلة (Post-problem).

لكن فيه كمان Proactive Approach هدفه تقليل تأثير المشاكل قبل وقوعها.

علشان تعمل Troubleshooting بكفاءة، لازم تعرف الوضع الطبيعي للبيئة:

- **Throughput:** معدل نقل البيانات.
- **Latency:** زمن التأخير.
- **Average Processor Burden:** متوسط الحمل على المعالج.

ليه؟

لأنك مش هتعرف إن فيه مشكلة في الأداء لو مش عارف الأداء الطبيعي أصلًا.

### استخدام OSI وTCP/IP Models
ممكن تستخدم OSI Reference Model أو TCP/IP Model لتنظيم خطوات فحص مشاكل الشبكة.

مثال لو Cortex Agent مش قادر يتصل بالسيرفر:

| Layer / Area | ماذا تفحص؟ |
| --- | --- |
| Physical | هل الاتصال بالشبكة موجود؟ |
| Data Link | هل فيه مشكلة في Layer 2؟ |
| Network | IP, Routing, Connectivity |
| Transport | TCP Connectivity |
| Application | DNS, HTTPS, Proxy, Agent Communication |

الفكرة إنك تمشي بطريقة منظمة بدل ما تفحص كل حاجة عشوائيًا.

## 4. Cortex Cytool App
الـ **Cytool** هو Command Line Interface مخصص لإدارة الـ Cortex XDR Agent على الـ Endpoint.

وهو جزء من Installation Package وبيتم تثبيته تلقائيًا مع الـ Agent.

![image](assets/runtime-security-034.jpg)

### مكان Cytool في Windows
```txt
%Program Files%\Palo Alto Networks\Traps
```

### Syntax
```txt
cytool <option> [<option parameters>]
```

تقدر تعرض Help لأي Option بإضافة:

```txt
cytool <option> /?
```

### Cytool Capabilities
- Query Agent Information.
- Manage Basic Agent Functions.
- Manage Advanced Agent Functions.
- Troubleshoot Agent Issues.
- Interact with Agent Configuration.

**معلومة مهمة:** أي Configuration Changes تعملها باستخدام Cytool ممكن يتم استبدالها بإعدادات الـ Cortex Management Console عند الـ Next Heartbeat.

يعني لو عملت Local Change، لكن الـ Management Console عنده Policy مختلفة، ممكن الـ Policy المركزية ترجع تطبق إعداداتها.

### Supervisor Password
بعض أوامر Cytool تحتاج Supervisor Password، وهو نفسه Uninstall Password.

مثال:

```txt
cytool protect disable
```

Requires supervisor password

بينما:

```txt
cytool protect enable
```

لا يحتاج إلى كلمة المرور طبقًا للدرس.

**Exam Tip:** السؤال عن تعطيل الحماية باستخدام `cytool protect disable` → يحتاج Supervisor Password.

### Cytool Performance Impact
مش كل أوامر Cytool بتستهلك نفس موارد الجهاز.

| Command | CPU Impact |
| --- | --- |
| `cytool scan` | لا يتجاوز 25% CPU |
| `cytool imageprep scan` | ممكن يستخدم كل الموارد المتاحة |

ليه `cytool scan` أقل استهلاكًا؟

لأنه بيشتغل كـ Low-Priority Thread.

أما `cytool imageprep scan` فقد يستهلك كل الموارد المتاحة.

**خلي بالك:** دي نقطة ممكن تيجي في الامتحان بصيغة مقارنة بين الأمرين.

## 5. Agent Configuration Data Locations
إعدادات وبيانات Cortex Agent مش كلها موجودة في مكان واحد؛ هي موزعة على عدة Locations وFiles في الـ Endpoint.

الدرس بيشير إلى مكانين مهمين:

1. Binary Files and Databases for Configuration.
2. Agent-Related Settings.

ومن ضمن الأماكن اللي ذكرها Windows Registry:

```txt
HKLM\SYSTEM\Cyvera
```

يعني أثناء Troubleshooting، مش لازم تعتمد على مكان واحد فقط للبحث عن إعدادات الـ Agent.

## 6. Agent Persistent Databases
الـ Agent Components بتستخدم On-Disk Key-Value Data علشان تخزن بياناتها الخاصة وتحتفظ بيها بشكل مستمر.

المسار:

```txt
%PROGRAMDATA%\Cyvera\LocalSystem\Persistence
```

### أهم Database Files المذكورة
| Database | الاسم |
| --- | --- |
| 1 | `agent_actions.db` |
| 2 | `agent_settings.db` |
| 3 | `cloud_frontend.db` |
| 4 | `hash_containers.db` |
| 5 | `hash_paths.db` |
| 6 | `post_detection.db` |
| 7 | `remediation_events.db` |
| 8 | `security_events.db` |

دي Partial List، يعني مش بالضرورة كل قواعد البيانات الموجودة.

### Cytool Persistent Database Commands
تقدر تستخدم Cytool للتعامل مع الـ Persistent Databases:

**1. List**

عرض أسماء قواعد البيانات:

```txt
cytool persist list
```

**2. Print**

عرض البيانات الموجودة داخل Database:

```txt
cytool persist print security_events.db
```

**3. Export**

تصدير Database إلى JSON:

```txt
cytool persist export cloud_frontend.db
```

**4. Import**

استيراد بيانات Database من ملف:

```txt
cytool persist import agent_settings.db <file>
```

### مكان ملفات Export في Windows
```txt
Documents\PaloAltoNetworks\Traps\cytool
```

### مثال عملي: Troubleshooting Communication
لو عايز تفحص معلومات الاتصال الموجودة في `cloud_frontend.db`:

```txt
cytool persist print cloud_frontend.db
```

طبقًا للدرس، الأمر ده ممكن يعرض معلومات مهمة عن Communication Settings، ومنها Network Addresses الخاصة بسيرفرات Cortex XDR Cloud.

وده مفيد لو بتبحث عن مشكلة اتصال بين Agent وCortex Instance.

**Exam Tip:**

| Command | Purpose |
| --- | --- |
| `persist list` | List databases |
| `persist print` | Display database information |
| `persist export` | Export database to JSON |
| `persist import` | Import database from file |

## 7. Cortex XDR Agent Log – trapsd.log
ده من أهم الملفات في Troubleshooting للـ Cortex Agent.

المكونات المختلفة للـ Agent بتكتب أنشطتها في ملف:

```txt
%PROGRAMDATA%\Cyvera\Logs\trapsd.log
```

[Windows 2016 patch(KB4561616), install slow and pending for long - Microsoft Q&A](https://images.openai.com/static-rsc-4/OJsB23NBOI4klxu1QjUUlkHdejDX0oiPN3v-Gr71Dv4hQUCG6Mc-rHHaBdLaWYx7KgX1H1LTACt-DgL_Cu9-xHtCFyDPeFyszVHnMZImmyE8QJ5GpTNJI8WGpILc_voFvN6sgDhywAr0JAsN6zzeRJCdHUD6b5DHpmUx0rGt1cM?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/answers/questions/70318/windows-2016-patch%28kb4561616%29-install-slow-and-pen?utm_source=chatgpt.com)

### إيه المعلومات الموجودة في trapsd.log؟
- Service Changes.
- Status Changes.
- Connection Changes.
- Policy Updates.
- Alert Creation.

### ترتيب السجلات
الملف بيكون Log-Formatted Text File.

والـ Logs بتكون مرتبة زمنيًا:

- الأقدم في البداية.
- الأحدث في النهاية.

يعني لو بتراجع مشكلة حصلت الساعة 11:30، ابدأ بتحديد الأحداث القريبة من التوقيت ده.

### Setting Log Level
تقدر تغير مستوى تسجيل الـ Logs باستخدام Cytool.

Syntax:

```txt
cytool log set_level <log_level> <components>
```

بالنسبة إلى Windows، الـ Components المتاحة المذكورة في الدرس:

```txt
cyserver
all
```

يعني تقدر تحدد:

- `cyserver`: تسجيل مكون cyserver.
- `all`: تسجيل كل المكونات المدعومة.

### Log Levels
المستويات بتبدأ من Trace إلى Fatal.

**Logging Levels – من الأقل إلى الأكثر خطورة**

1. Trace
2. Debug
3. Info
4. Warning
5. Error
6. Fatal

الدرس يذكر مستويات Trace إلى Fatal، مع Default Level = 6 (Info).

كلما اخترت Level أعلى، يتم تسجيل هذا المستوى والمستويات الأقل منه في الترتيب.

**Default Log Level = 6 (Info).**

### نقطة مهمة جدًا
بعد ما تنتهي من Troubleshooting وجمع الـ Logs، لازم ترجع Log Level إلى Default.

ليه؟

لأن رفع مستوى التسجيل ممكن ينتج كمية كبيرة من البيانات، وده ممكن يزيد استهلاك مساحة التخزين.

## 8. Cortex Documentation
أثناء Troubleshooting، لازم ترجع للمصادر الرسمية بدل الاعتماد على التخمين.

الدرس بيذكر عدة Documentation Resources:

### 1. Cortex Administrator's Guides
بتشرح:

- إعداد وإدارة Cortex Infrastructure.
- تثبيت الـ Agents.
- إدارة Endpoint Security Policies.
- إدارة Agent Settings.
- Incident Investigation.
- Response to Suspicious Activities.

وفيه اختلاف بين الـ Administrator's Guides حسب نوع الـ License.

### 2. Cortex XDR Agent Administrator's Guide
ده متخصص في إدارة الـ Cortex XDR Agents على الأجهزة.

مفيد في:

- Agent Installation.
- Agent Configuration.
- Agent Management.
- Troubleshooting.

### 3. Agent Release Notes
بتوضح إيه اللي اتغير في إصدار الـ Agent الجديد، وبتساعدك تفهم المشاكل المرتبطة بإصدارات معينة.

### 4. Compatibility Matrix
بتجاوب عن سؤال:

**Which operating systems support this Cortex XDR Agent version?**

يعني قبل ما تثبت Agent Version على Windows أو Linux، تراجع هل إصدار نظام التشغيل مدعوم ولا لأ.

### 5. Cortex XDR Release Notes
من أهم الأقسام اللي لازم تراجعها:

| Section | أهميته |
| --- | --- |
| Features Introduced | الخصائص الجديدة |
| Associated Software and Content Versions | إصدارات البرنامج والمحتوى المرتبطة |
| Limitations | القيود المعروفة |
| Known Issues | المشاكل المعروفة |

**مثال عملي:**

بعد تحديث Cortex Agent، بدأت تظهر مشكلة في الاتصال.

قبل ما تبدأ تغييرات عشوائية:

1. راجع Release Notes للإصدار الحالي.
2. ابحث عن Known Issues.
3. راجع Limitations.
4. تأكد من Compatibility مع OS Version.

ممكن تكتشف إن المشكلة معروفة ومرتبطة بالإصدار نفسه.

## 9. Cortex Community and Support Resources
الدرس بيذكر المصادر التالية:

**Customer Support Portal**

[Palo Alto Networks Support](https://support.paloaltonetworks.com/?utm_source=chatgpt.com)

فتح Support Cases والحصول على المساعدة الفنية. يتطلب Support Login.

**Cortex Documentation**

[Cortex XDR Documentation](https://docs-cortex.paloaltonetworks.com/p/XDR?utm_source=chatgpt.com)

Administrator Guides وAgent Documentation والمراجع الفنية.

**LIVEcommunity Portal**

[Palo Alto Networks LIVEcommunity](https://live.paloaltonetworks.com/?utm_source=chatgpt.com)

مجتمع المستخدمين والمناقشات الفنية. يتطلب Support Login.

**Palo Alto Networks Learning Center**

[Palo Alto Networks Beacon](https://beacon.paloaltonetworks.com/?utm_source=chatgpt.com)

التدريب والمواد التعليمية.

**YouTube Tutorials**

[Palo Alto Networks YouTube](https://www.youtube.com/user/paloaltonetworks?utm_source=chatgpt.com)

فيديوهات تعليمية وشروحات.

### Unit 42 وManaged Threat Hunting
مقدمة الدرس بتشير إلى خدمات ومصادر دعم إضافية مثل Unit 42 وManaged Threat Hunting للمساعدة في التعامل مع التهديدات والمشاكل الأمنية.

لكن النص المرسل لا يشرح تفاصيل الخدمات دي أو خطوات استخدامها، فمش هننسب لها وظائف محددة غير المذكور.

## 10. Troubleshooting Cheat Sheet
دي أهم الأوامر والمسارات اللي أنصحك تحفظها:

| Command / Path | Function |
| --- | --- |
| `cytool <option> /?` | Help for an option |
| `cytool protect disable` | Disable protection – password required |
| `cytool protect enable` | Enable protection – no password required حسب الدرس |
| `cytool persist list` | List persistent databases |
| `cytool persist print security_events.db` | Display database contents |
| `cytool persist export cloud_frontend.db` | Export database |
| `cytool persist import agent_settings.db <file>` | Import database |
| `cytool log set_level <log_level> <components>` | Change logging level |

**Important Locations**

```txt
Cytool:
%Program Files%\Palo Alto Networks\Traps

Agent Logs:
%PROGRAMDATA%\Cyvera\Logs\trapsd.log

Persistent Databases:
%PROGRAMDATA%\Cyvera\LocalSystem\Persistence

Registry:
HKLM\SYSTEM\Cyvera
```

## MalwareProtection

Malware Profiles

## 1. Malware Profiles Security Settings Overview
الـ **Malware Profile** هو مجموعة إعدادات مسؤولة عن تشغيل أو إيقاف وتحديد سلوك وحدات الحماية من الـ Malware.

الهدف منها منع:

- Trojans
- Viruses
- Worms
- Known Malware
- Unknown Malware

الـ Malware Profiles متاحة على كل المنصات المدعومة، لكن إمكانيات وإعدادات الحماية بتختلف حسب نظام التشغيل.

**مكان إنشاء Malware Profile:**

`Inventory > Endpoints > Prevention > Profiles > Add Profile`

![image](assets/runtime-security-035.jpg)

في Windows وmacOS وLinux، الـ Malware Profile بيحتوي على Sections مستقلة، يعني تقدر تعمل Enable أو Disable لكل Section بشكل منفصل.

**نقطة مهمة:** مش كل Protection Modules لازم تكون مفعّلة مع بعضها؛ كل واحدة ليها إعداداتها ووظيفتها.

## 2. Relating Issue Attributes to Protection Module Settings
في الـ Management Console، لما تفتح جدول **Issues** هتلاقي Attributes مهمة:

- **Action:** الإجراء اللي اتخذه الـ Protection Module.
- **Issue Name:** اسم المشكلة أو نوع التهديد المكتشف.

الـ Action والـ Issue Name غالبًا بيكون مصدرهم إعدادات الـ Protection Module داخل Malware Profile.

![image](assets/runtime-security-036.jpg)

**مثال SOC:**

لو Cortex XDR اكتشف سلوك Ransomware على Endpoint:

1. Protection Module يكتشف النشاط.
2. يحدد الـ Issue Name المرتبط بالسلوك.
3. يطبق الـ Action المحدد في إعدادات الـ Profile.
4. يظهر الـ Issue في الـ Management Console.

بالتالي، لما تحقق في Alert، راجع الـ Protection Module والـ Profile المرتبطين بالـ Endpoint عشان تفهم سبب الـ Action.

## 3. Pre-Execution vs Post-Execution Protection
دي أهم نقطة في الدرس.

**Pre-Execution Protection**

Before process creation

فحص الملف قبل ما نظام التشغيل ينشئ منه Process، والهدف منع الملفات الضارة قبل تشغيلها.

**Post-Execution Protection**

After process creation

مراقبة سلوك الـ Process بعد تشغيله لاكتشاف الأنشطة غير الطبيعية أو الخبيثة.

![image](assets/runtime-security-037.jpg)

### A. Pre-Execution Protection
الـ Pre-Execution Protection بيعمل فحص للملف قبل السماح له بالتشغيل.

يعني في المرحلة دي:

- الملف بيحاول يشتغل.
- Cortex XDR بيفحصه.
- نظام التشغيل لسه ما بدأش Process Creation من الملف.
- بيتم اتخاذ قرار Allow أو Block.

**الهدف:** منع الـ Malware قبل ما يبدأ التنفيذ.

حسب الدرس، كل محاولة تشغيل بتمر خلال Sequential Examination Flow.

يعني الفحص بيتم بالترتيب، وأي Module يوصل لقرار Allow أو Block بيوقف باقي الفحص.

#### ترتيب مجموعات الحماية
الدرس بيذكر 3 مجموعات بالترتيب:

1. Specific Malware Protection Modules
2. Restrictions
3. Portable Executable and DLL Examination

خلينا نفهم التفاصيل المتاحة من المحتوى:

**1. Specific Malware Protection Modules**

دي مجموعة وحدات حماية خاصة بالـ Malware، وبتدخل ضمن فحص الملف قبل التنفيذ.

المحتوى اللي بعته مش موضح أسماء أو تفاصيل كل Module داخل المجموعة، فمش هنفترض تفاصيل إضافية.

**2. Restrictions**

دي عبارة عن Lists بتحدد الـ Drives والـ Paths اللي مسموح للمستخدم يشغل منها الملفات.

مثال:

لو الشركة عايزة تمنع تشغيل ملفات من USB Drive، ممكن تستخدم Execution Restrictions.

Important

الـ Restrictions مش بتتعمل من Malware Profile، لكنها بتتظبط من **Restrictions Profile**.

**3. Portable Executable and DLL Examination**

المجموعة دي مرتبطة بفحص ملفات Windows التنفيذية:

- PE = Portable Executable
- DLL = Dynamic Link Library

### B. Post-Execution Protection
بعد ما مراحل Pre-Execution تخلص وتسمح للملف بالتشغيل:

1. نظام التشغيل ينشئ Process من الملف.
2. تبدأ Post-Execution Protection Modules.
3. الـ Agent يراقب نشاط الـ Process باستمرار.
4. يبحث عن Abnormal Behavior أو Malicious Patterns في استخدام موارد النظام.

**أمثلة على Post-Execution Modules حسب الدرس:**

**Password Theft Protection**

حماية ضد الأنشطة المرتبطة بسرقة كلمات المرور.

![image](assets/runtime-security-038.jpg)

**Ransomware Protection**

مراقبة الأنشطة المرتبطة بالـ Ransomware.

**Behavioral Threat Protection (BTP)**

مراقبة سلوك الـ Process واكتشاف الأنماط غير الطبيعية أو الخبيثة.

### مثال عملي من شغل SOC
افترض إن مستخدم حاول يشغل ملف `invoice.exe`:

| المرحلة | اللي بيحصل |
| --- | --- |
| Pre-Execution | Cortex يفحص الملف قبل التشغيل |
| Decision | يسمح بتشغيل الملف |
| Process Creation | Windows ينشئ Process |
| Post-Execution | يبدأ مراقبة سلوك الـ Process |
| Detection | لو ظهر سلوك Ransomware، ممكن يتم اكتشافه |

**احفظ الفرق:**

- Pre-Execution = File Examination before process creation.
- Post-Execution = Continuous Process Monitoring after execution.

## 4. Malware Profile Allow Lists
الـ **Allow List** بتسمح باستثناء ملف أو Path من الحماية حسب نوع الاستثناء ونطاقه.

عندك نوعين أساسيين:

**1. Global Exception**

Applies globally

استثناء على مستوى Global Allow List، مش مربوط بـ Malware Profile واحد.

تقدر تضيفه من:

- Issues Page
- Causality View
- XQL Result Tables
- Action Center باستخدام `+ New Action`

مكان عرض الـ Global Allow List:

`Investigation and Response > Response > Action Center > Currently Applied Actions > Allow List`

**2. Profile-Based Exception**

Specific profile

استثناء مرتبط بـ Malware Profile معين، وبالتالي مش بيأثر على باقي الـ Profiles.

### إضافة Global Allow List من Issues
حسب الدرس:

1. افتح Issues Page.
2. اعمل Right-click على الـ Issue.
3. اختار `Manage Issue`.
4. اختار `Add initiator SHA256 to Allow List`.

لاحظ إن الاختيار هنا بيضيف **SHA256** الخاص بالـ Initiator إلى الـ Allow List.

### إضافة Profile-Based Exception
المسار:

`Settings > Configurations > Legacy Agent Exceptions > Add Rule`

بتنشئ **Legacy Exception Rule** للـ Malware Profile المطلوب.

**مثال من الدرس:**

عندك Server عليه Malware Profile معين، وفيه تطبيق داخلي موثوق موجود في:

```txt
C:\CustomApp\*
```

عايز تستثني الـ Path ده من Behavioral Threat Protection في الـ Profile الخاص بالسيرفر ده فقط، من غير ما تأثر على باقي الـ Profiles.

هنا تستخدم Profile-Based Exception.

![image](assets/runtime-security-039.jpg)

### مقارنة Global vs Profile-Based
| المقارنة | Global Exception | Profile-Based Exception |
| --- | --- | --- |
| Scope | Global | Profile معين |
| التأثير | أوسع | محدود بالـ Profile |
| مكان الإضافة | Issues / Causality / XQL / Action Center | Legacy Agent Exceptions |
| مثال | Allow SHA256 globally | استثناء Path من BTP لملف معين |

**تنبيه SOC مهم:** إضافة ملف للـ Allow List قرار حساس؛ لازم تتأكد من مصدر الملف وSHA256 والتوقيع والسلوك، لأن الاستثناء الخاطئ ممكن يسمح بملف ضار يعدي الحماية.

**Portable Executables and DLL**

## 1. Portable Executables and DLL File Examination Flow
لما أي File يحاول يشتغل على Endpoint، Cortex XDR بيبدأ **File Examination Flow** قبل ما يسمح للـ OS بإنشاء Process منه.

أثناء الفحص، الـ Agent بيراجع مصادر مختلفة لاتخاذ القرار، منها:

- Verdict Sources
- Allow Lists
- Block Lists

### ترتيب مصادر الـ Verdict حسب الأولوية
احفظ الترتيب ده كويس جدًا:

## Verdict Precedence
Priority 1 – Highest

**Administrator Verdicts**

قرار مسؤول النظام: Allow أو Block.

Priority 2

**WildFire Official Verdicts**

القرار الرسمي القادم من WildFire.

Priority 3 – Lowest

**Local Analysis Temporary Verdicts**

تحليل محلي باستخدام Machine Learning.

**مثال مهم:**

افترض إن WildFire صنّف ملف على إنه Malware، لكن Administrator عمله Allow يدويًا.

هنا Administrator Verdict له الأولوية الأعلى، وبالتالي الملف ممكن يُسمح له بالتشغيل رغم تصنيف WildFire.

## 2. WildFire Threat Intelligence
![image](assets/runtime-security-040.jpg)

**ال WildFire** هو Cloud-based malware analysis service من Palo Alto Networks، بيساعد Cortex في تحليل الملفات وتحديد Verdict الخاص بيها.

ال WildFire بيوفر خدمتين أساسيتين لـ Cortex:

1. **File Analysis Service:** تحليل الملفات وإنشاء Verdicts.
2. **Cloud Verdict Service:** توفير Verdicts للـ Cortex Agent.

بمعنى أبسط:

- File Analysis: WildFire بيحلل الملف.
- Cloud Verdict: Cortex يستعلم عن نتيجة التحليل.

### WildFire File Analysis and Verdicts
WildFire بيقدر يكتشف Malware حتى لو الملف جديد ومشوفتوش قبل كده، عن طريق تحليل سلوكه.

بيستخدم 3 أنواع من التحليل:

**1. Static Analysis**

تحليل الملف بدون تشغيله، ومقارنته بقاعدة بيانات عالمية كبيرة من الـ Known Exploits والـ Malware.

![image](assets/runtime-security-041.jpg)

**2. Dynamic Analysis**

تشغيل الملف داخل Virtual Environment أو Sandbox ومراقبة سلوكه لاكتشاف Malware وZero-Day Exploits.

![image](assets/runtime-security-042.jpg)

**3. Bare Metal Analysis**

تحليل انتقائي باستخدام بيئة Hardware حقيقية بدل Virtual Machine، لاكتشاف VM-aware Malware اللي ممكن يغيّر سلوكه لما يكتشف إنه شغال داخل VM.

### WildFire Verdict Types
الدرس بيذكر 3 Verdicts أساسية:

| Verdict | المعنى |
| --- | --- |
| Malware | الملف خبيث |
| Benign | الملف سليم |
| Grayware | برنامج غير مرغوب فيه أو سلوكه غير مرغوب، لكنه مش بالضرورة Malware |

هنرجع للـ Grayware بالتفصيل في إعدادات Malware Profile.

## 3. Local Analysis
دي نقطة مهمة جدًا، خصوصًا في حالة إن الـ Endpoint مش قادر يتصل بـ WildFire أو WildFire مش عنده Verdict معروف للملف.

### إمتى Local Analysis بيشتغل؟
حسب الدرس، السيناريو كالتالي:

1. المستخدم يحاول يشغّل Portable Executable أو Macro.
2. Cortex يبحث عن Hash الملف في الـ Local Cache.
3. لو الـ Hash مش موجود، Cortex يستعلم عن WildFire.
4. لو الـ Endpoint disconnected، أو WildFire رجّع `Unknown` لملف لم يتم فحصه من قبل، الـ Agent يستدعي Local Analysis.
5. Local Analysis يفحص مئات الخصائص للملف ويصدر Temporary Verdict.

### إزاي Local Analysis بيشتغل؟
![image](assets/runtime-security-043.jpg)

بيعتمد على:

- Machine Learning Models.
- Models متدربة على بيانات WildFire.
- فحص مئات الخصائص للملف.
- تحديد احتمالية إن الملف Malware أو Benign.

**مهم:** Local Analysis بيصدر Temporary Verdict، مش WildFire Official Verdict.

### Models الخاصة بالـ File Types
فيه Model منفصل لكل نوع من الملفات:

| File Type | Model |
| --- | --- |
| Windows EXE | EXE Model |
| DLL | DLL Model |
| Macro | Macro Model |

الـ Models دي:

- مبنية على WildFire Data.
- متدربة على مليارات العينات المصنفة.
- بيتم تحديثها بشكل دوري.
- بتوصل للـ Endpoints عن طريق Regular Content Updates.

**مثال SOC:**

عندك جهاز Laptop خارج شبكة الشركة ومش متصل بالإنترنت، والمستخدم حاول يشغّل ملف جديد.

لو الملف مش موجود في الـ Cache، ومفيش اتصال بـ WildFire، الـ Agent يقدر يستخدم Local Analysis لتقييم الملف بدل ما يعتمد فقط على Cloud Verdict.

## 4. Caching File Verdicts Locally
الـ Cortex XDR Agent بيحتفظ بـ **Local Hash-Verdict Cache**.

فكر فيها كأنها Database صغيرة بتخزن نتائج فحص الملفات السابقة، علشان لو نفس الملف حاول يشتغل مرة تانية، الـ Agent يقدر يرجع للنتيجة بدل ما يعيد كل خطوات الفحص من البداية.

### إيه البيانات الموجودة في Cache؟
كل Examination Record بيحتوي بشكل أساسي على:

- File Hash.
- Verdict.
- Verdict Source.

مثال توضيحي:

| File Hash | Verdict | Verdict Source |
| --- | --- | --- |
| `ABC123...` | Malware | WildFire |
| `DEF456...` | Benign | WildFire |
| `XYZ789...` | Malware | Local Analysis |

دي أمثلة توضيحية وليست سجلات حقيقية.

![image](assets/runtime-security-044.jpg)

يعني:

- الـ Cache موجود في Memory.
- الـ Agent بيعمل Periodic Dump علشان يحفظه على Disk.
- عند Restart، بيحمّل الـ Cache من الـ Disk Image.

### Administrator Actions التي تؤثر على Cache
الدرس بيذكر نوعين من الإجراءات:

1. **Override Verdicts**
2. **Create New Entries**

يعني Administrator يقدر يأثر على محتوى الـ Cache إما بتغيير Verdict موجود أو بإضافة Entry جديدة.

## 5. Automatically Quarantine Malicious Files
الـ Quarantine معناها عزل الملف الخبيث عن مكانه الأصلي بحيث مايبقاش قابل للتنفيذ بالشكل الطبيعي.

لما Cortex XDR يعمل Automatic Quarantine:

1. ينقل الملف من الـ Original Location.
2. يحطه في Quarantine Folder محلية على الـ Endpoint.
3. يحوّل File Format إلى Non-Executable.

![image](assets/runtime-security-045.jpg)

### Default Settings
Disabled by default

الـ Automatic Malware Quarantine معطّل افتراضيًا، وتقدر تفعّله من الـ Applied Malware Profile.

### Quarantine Options
عندك 3 اختيارات في إعدادات Quarantine Malicious Executables:

| Setting | الوظيفة |
| --- | --- |
| Disabled | عدم تفعيل Automatic Quarantine |
| Quarantine WildFire malware verdict | عزل الملفات التي حصلت على Malware Verdict من WildFire |
| Quarantine WildFire and Local Analysis malware verdict | عزل الملفات التي حصلت على Malware Verdict من WildFire أو Local Analysis |

خلي بالك من الفرق بين الاختيارين الأخيرين: الثاني أوسع لأنه بيشمل Local Analysis كمان.

### Quarantine Limitations
فيه حالات Cortex مش هيقدر يعمل فيها Quarantine:

| الحالة | السبب |
| --- | --- |
| Network Folders | الملفات الموجودة على Network Folders لا يتم عزلها |
| Read-only Volumes | الـ Volume غير قابل للكتابة |
| EFS Encrypted Files | الملفات المشفرة باستخدام EFS |
| File exceeds logging quota | الملف أكبر من الـ Logging Quota المحددة |

**نقطة مهمة:** Quarantined Files بتستهلك نفس مساحة Disk المخصصة لـ Endpoint Event Logging في الـ Applied Agent Settings Profile.

### Quarantined File Location
WINDOWS PATH

`%PROGRAMDATA%\Cyvera\QuarantineV2`

Copy Path

### Manual Restoration
لو الملف اتعزل بالخطأ، ممكن تعمل Manual Restore باستخدام:

- Cortex XDR Management Console.
- Cytool App على الـ Endpoint.

وده مهم جدًا في حالات False Positive، لما ملف سليم يتصنف Malware ويتعمله Quarantine.

## 6. Trusted, Untrusted, and Known Signers
قبل ما ندخل في القوائم، لازم نفهم يعني إيه Digital Code Signing.

الـ Software Publisher ممكن يوقّع البرنامج باستخدام Digital Certificate.

الـ Digital Signature بتساعد في التأكد إن الكود لم يتم تغييره بعد توقيعه، وبتساعد في تحديد الـ Publisher.

لكن خلي بالك: **وجود Digital Signature مش معناه تلقائيًا إن البرنامج آمن.**

Cortex عنده 3 أنواع من Signer Lists:

### A. Trusted Signers – Allow List
الـ Trusted Signer List بتحتوي على Signers موثوقين، والـ Agent بيفحص القائمة دي قبل WildFire Verdict.

Allow

لو الملف موقع من Trusted Signer موجود في القائمة، الـ Agent يسمح له بالتشغيل مباشرة دون استكمال الفحص.

والأهم: ممكن الملف يتسمح له بالتشغيل حتى لو WildFire Verdict بتاعه Malware، لأن Trusted Signer List بتتراجع قبل WildFire.

**Custom Trusted Signers:** تقدر تضيف Signers مخصصة من خلال Malware Profile في Cortex Management Console.

### B. Known Signers
دي Allow List تانية، لكنها مختلفة عن Trusted Signers.

- تحتوي على عدد أقل من Trusted Signing Authorities.
- يتم فحصها بعد WildFire Verdict Examination.
- يتم إدارتها وتحديثها بواسطة Palo Alto Networks فقط.
- يتم تحديثها عن طريق Content Updates.
- لا يوجد في Management Console خيار `Any` للقائمة دي.

### C. Untrusted Signers – Block List
Block

دي قائمة Signers غير موثوقين.

لو المستخدم حاول يشغّل ملف موقع من Untrusted Signer:

1. Cortex يمنع تشغيل الملف.
2. يتم إنشاء Issue في Management Console.

القائمة دي:

- Predefined.
- يتم تحديثها بواسطة Content Updates.
- لا يمكن إضافة Entries جديدة إليها يدويًا.
- لو محتاج تعمل Exception، تقدر تعمل ده من Issues Page.
- لتعطيل Block Signers بالكامل، لازم تتواصل مع Support.

### مقارنة مهمة جدًا للامتحان
| Signer Type | Action | Check Order | Management |
| --- | --- | --- | --- |
| Trusted Signers | Allow | Before WildFire | Custom entries supported |
| Known Signers | Allow | After WildFire | Palo Alto maintained |
| Untrusted Signers | Block | Block list | Palo Alto maintained |

**احفظ الترتيب:**

- Trusted = Allow قبل WildFire.
- Known = Allow بعد WildFire.
- Untrusted = Block.

وده من الأسئلة اللي ممكن يختبروا فيها الفرق بين Trusted وKnown.

## 7. Malware Protection Module Settings
الجزء ده بيشرح الإعدادات الموجودة داخل:

**Portable Executables and DLL Examination**

الـ Section ده مسؤول عن مجموعة إعدادات تتحكم في File Examination Flow، سواء Allow أو Block أو Quarantine.

ومش مقتصر على Windows فقط، لكنه متاح على المنصات المدعومة لفحص أنواع ملفات مختلفة:

| Platform / File Type | Format |
| --- | --- |
| Linux | ELF |
| macOS | Mach-O |
| Android | APK |
| Windows | PE / DLL |

### A. Set Action Mode to Disabled
لو عملت Action Mode = Disabled:

- بيتوقف File Examination Flow بالكامل.
- الملفات يُسمح لها بالتشغيل.

Important

Disabled هنا مش معناه إن Malware اتسمح له بناءً على Verdict؛ معناه إن عملية الفحص نفسها متوقفة والملفات مسموح لها بالتشغيل.

### B. Quarantine Malicious Executables
زي ما شرحنا، الإعداد ده بيتحكم في Automatic Quarantine.

الاختيارات:

1. Disabled.
2. Quarantine WildFire malware verdict.
3. Quarantine WildFire and Local Analysis malware verdict.

### C. Action When File is Unknown to WildFire
لو WildFire مش عنده Verdict معروف للملف، تقدر تخلي Cortex يستخدم Local Analysis.

الـ Agent بيستخدم Local Static Analysis Engine لتحديد احتمالية إن الملف Malware أو Benign، وبعدها يصدر Temporary Verdict.

**احفظ:**

Unknown to WildFire → Local Analysis → Temporary Verdict.

### D. Benign and Benign with Low Confidence
WildFire عنده نوعين من Benign Verdicts:

- Benign
- Benign LC (Low Confidence)

الفرق إن Benign LC معناها إن WildFire عنده Low Confidence في تصنيف الملف على إنه سليم.

#### Enabling WildFire Analysis Scoring
علشان Cortex يستفيد من Benign LC Verdicts، لازم يكون WildFire Analysis Scoring Enabled.

المسار:

`Settings > Configurations > General > Agent Configurations`

Enabled by default

خلي بالك من نقطتين:

- الإعداد Global، يعني بيأثر على كل الـ Endpoints.
- تقدر تستخدم Malware Policies لتحديد Actions مختلفة للـ Agents رغم إن الإعداد Global.

#### Action When File is Benign Low Confidence
عندك 3 اختيارات:

| Option | Meaning |
| --- | --- |
| Allow | السماح بتشغيل الملف |
| Run Local Analysis | تشغيل Local Analysis لتقييم الملف |
| Block | منع تشغيل الملف |

**Exam Tip:** لو السؤال بيسألك عن الخيارات المتاحة للتعامل مع Benign LC، الإجابة هي Allow / Run Local Analysis / Block.

### E. Upload Unknown Files to WildFire
لما تفعّل الاختيار ده:

1. Cortex XDR Agent يكتشف ملف PE أو DLL غير معروف.
2. يرسل الملف إلى Cortex.
3. Cortex يرسله إلى WildFire للتحليل.
4. WildFire يحلل الملف ويحدد Verdict.

الهدف هو إرسال Unknown Files للتحليل السحابي بدل الاعتماد فقط على المعلومات المحلية.

### F. Treat Grayware as Malware
دي نقطة مهمة جدًا.

WildFire ممكن يرجع Verdict اسمه Grayware.

الاختيار ده بيحدد Cortex هيتعامل مع Grayware إزاي:

**Treat Grayware as Malware = Enabled**

Treated as Malware

Cortex يعتبر Grayware Malware، ويطبق عليه نفس Action المحدد للـ Malware.

**Treat Grayware as Malware = Disabled**

Treated as Benign

Cortex يعتبر Grayware Benign، وبالتالي مش هيتم منعه بواسطة الـ Agent بناءً على الـ Grayware Verdict.

**مثال:**

WildFire رجّع Grayware لبرنامج معين:

- لو Treat Grayware as Malware = Enabled، يتم تطبيق Malware Action.
- لو Disabled، يتم التعامل معه كـ Benign.

**Behavioral Threat Protection**

## Behavioral Threat Protection (BTP)
## 1. BTP Overview
**Behavioral Threat Protection (BTP)** هو Post-Execution Protection Module.

يعني بيبدأ شغله بعد ما الـ Process يتنفذ، وبدل ما يعتمد فقط على File Hash أو Signature، بيراقب نشاط الـ Endpoint باستمرار ويقارن الأنشطة بمجموعة Rules محددة مسبقًا.

![image](assets/runtime-security-046.jpg)

الفكرة الأساسية:

- ال Monitoring مستمر لنشاط الـ Endpoint.
- مراقبة العمليات التي تتم على Resources.
- مقارنة الأنشطة بـ Predefined BTP Rules.
- اكتشاف Attack Patterns حتى لو الهجوم مكوّن من عدة خطوات.

**الفرق بين Malware Examination وBTP:**

| Malware Examination | BTP |
| --- | --- |
| يركز على فحص الملف قبل التشغيل | يراقب سلوك العمليات بعد التشغيل |
| يعتمد على Verdicts وAnalysis | يعتمد على Behavioral Rules |
| File-centric | Behavior-centric |

## 2. Attack Types Detected by BTP
BTP مصمم بشكل أساسي لاكتشاف ومنع **Script-Based Attacks**، خصوصًا الهجمات متعددة المراحل.

ليه Script-Based Attacks خطيرة؟

لأن المهاجم ممكن يستخدم أدوات شرعية موجودة بالفعل في Windows، مثل PowerShell، لتنفيذ أنشطة ضارة.

مثال:

1. المستخدم يفتح ملف Office.
2. Macro ينفذ Script.
3. Script يشغّل PowerShell.
4. PowerShell ينزّل Payload.
5. Payload يحاول تنفيذ خطوات إضافية على الجهاز.

كل أداة ممكن تكون شرعية، لكن تسلسل استخدامها ممكن يشير إلى هجوم.

### Detection and Continuous Analysis
BTP بيراقب كل Event Activity Type على Resource ويقارن كل نشاط بالـ Predefined Ruleset.

يعني مش لازم يكون عنده ملف معروف مسبقًا إنه Malware؛ ممكن يكتشف الهجوم من خلال مجموعة الأنشطة المرتبطة ببعضها.

![image](assets/runtime-security-047.jpg)

## 3. BTP Rules
الـ BTP Rule هي مجموعة من العمليات المرتبطة منطقيًا ببعضها، واللي المهاجمين بيستخدموها بشكل متكرر على Resources.

### مثال من الدرس
Rule ممكن تحتوي على 3 عمليات:

1. Disabling Windows UAC Security.
2. Creating a Hidden File in System32.
3. Creating a Child Process.

كل عملية لوحدها ممكن تحتاج تحقيق، لكن اجتماعها ممكن يشير إلى Attack Pattern.

### مين بيعمل BTP Rules؟
**Palo Alto Networks Threat Research Team**

والـ Rules بتوصل إلى Cortex XDR Agents من خلال **Content Updates**.

### BTP Rule Modes
كل Rule لها اسم وواحد من 3 Modes:

**Block**

Prevention

يمنع النشاط المطابق للـ Rule.

**Report**

Detection

يسجل النشاط ويبلغ عنه، من غير ما يمنعه وفقًا لوضع Report.

**Silent**

Research

لا ينشئ Customer-Facing Event، ويُستخدم النشاط لمساعدة Threat Research Team في تحسين وضبط الـ Rule.

**Exam Tip:** Silent Mode لا يعني إن الـ Rule غير موجودة؛ معناها إن النشاط لا يظهر كـ Customer-Facing Event، ويُستخدم في Rule Tuning.

### هل ترتيب العمليات مهم؟
لا.

الدرس بيؤكد إن **Operation Order Does Not Matter**.

يعني لو الـ Rule بتحتوي على A وB وC، ممكن B تحصل الأول وبعدها A ثم C، وبرضه BTP يقدر يطابق النشاط مع الـ Rule.

دي نقطة امتحانية مهمة جدًا.

## 4. BTP Settings
فيه 3 إعدادات مهمة:

### A. Quarantine Malicious Files
تقدر تفعّل Quarantine للملفات الضارة اللي BTP اكتشفها.

بالتالي، الحماية مش بس اكتشاف أو منع النشاط؛ ممكن كمان عزل الملفات المسؤولة عنه.

### B. Vulnerable Drivers Protection
ال BTP يقدر يكتشف محاولات تحميل Vulnerable Drivers على Windows Endpoints.

الدرس يوصي بضبط:

Block

`Action Mode for Vulnerable Drivers Protection = Block`

وده مهم لأن بعض الهجمات تستغل Vulnerable Drivers للوصول إلى Kernel-level capabilities أو تجاوز بعض وسائل الحماية.

### C. Files/Folders in Allow List
تقدر تضيف Processes إلى Allow List باستخدام:

- Filename.
- File Path.
- Wildcard `*`.

النتيجة المهمة:

**الـ Process الموجود في Allow List لن يتم Terminate له بواسطة BTP، بغض النظر عن الـ Rules.**

لكن خلي بالك:

- الـ Module يظل قادرًا على إنشاء Issue.
- الـ Allow List تمنع Termination، مش بالضرورة تمنع Detection أو Issue Generation.

مثال:

```txt
C:\CustomApp\app.exe
C:\CustomApp\*
```

الأول يستثني ملف محدد، والثاني يستخدم Wildcard لمطابقة ملفات داخل المسار حسب قاعدة المطابقة.

##  Network Packet Inspection Engine
## 1. NPI Overview
**ال Network Packet Inspection Engine (NPI)** هو Module داخل Cortex XDR بيحلل Network Traffic على مستوى الـ Protocol Layer، أثناء مرور الـ Packets إلى Network Stack.

يعني هو مش مجرد مراقبة Process؛ ده بيفحص الـ Network Traffic نفسه.

![image](assets/runtime-security-048.jpg)

### إيه البروتوكولات والبيانات اللي بيفحصها؟
| Component | الاستخدام |
| --- | --- |
| TCP | فحص TCP Packets |
| UDP | فحص UDP Packets |
| HTTP | Application Signature |
| DNS | Application Signature |
| Application Headers | تحليل Headers الخاصة بالتطبيقات |

## 2. Network Packet Inspection Capabilities
### A. Block Malicious Network Packets
الـ Engine يقدر:

- Block Malicious Network Packets.
- يوفر Traffic Context أفضل للـ Cloud لمزيد من الفحص.
- يفك تشفير Traffic، بما في ذلك SMB 3.0.
- يدعم IPv4 وIPv6.

**ملحوظة:** دعم SMB3 Decryption مذكور في الدرس، لكن مش معنى كده إن كل أنواع الـ Encrypted Traffic يتم فك تشفيرها تلقائيًا.

### B. Leverage Palo Alto Networks NGFW Threat Signatures
الـ NPI بيستفيد من:

- Palo Alto Networks NGFW Threat Signatures.
- App-IDs.
- Network Inspection Rules.

الـ Signatures والـ App-IDs بتتحدث من خلال **Content Updates**، بالإضافة إلى Network Inspection Rules التي ينشئها Threat Research Team.

### C. Gets Content Updates
تقريبًا كل مكونات NPI Engine يمكن تحديثها من خلال Content Updates، بما فيها:

- Binary Components.
- Scripting Components.
- Threat Signatures.
- Network Inspection Rules.

وده معناه إن قدرات الكشف ممكن تتطور من غير ما تحتاج تعمل Reinstall للـ Agent في كل مرة.

## 3. NPI Default Setting
مكان الإعداد:

`Malware Profile > Network Packet Inspection Engine`

الـ Section ده يحتوي على Setting واحدة فقط:

**Action Mode**

Enabled by default

يعني NPI Engine مفعّل افتراضيًا.

![image](assets/runtime-security-049.jpg)

## 4. Cortex XDR Prevention Alert
لما Network Packet Inspection Engine يكتشف Attack، بيظهر:

**Cortex XDR Prevention Alert Popup**

![image](assets/runtime-security-050.jpg)

كمحلل SOC، ظهور Alert من NPI معناه إنك لازم تراجع:

- Source Endpoint.
- Destination IP.
- Network Protocol.
- Issue Details.
- Action Taken.

## Other Malware Protection Modules
الجزء ده بيشرح Modules إضافية في Cortex XDR، وكل واحدة متخصصة في نوع معين من الهجمات أو السلوكيات.

## 1. Office Files with Macros Examination
الـ Module ده مسؤول عن فحص الـ Macros الموجودة داخل Microsoft Office Files، زي Word وExcel، ومنع الـ Malicious Macros من اختراق الـ Endpoint.

### Macros Examination Flow
1. **File is Opened**
   

   المستخدم يحاول يفتح Word أو Excel يحتوي على Macro.
   

2. **Calculate Macro Hash**
   

   الـ Agent يحسب Hash للـ Macro Code نفسه، ويفحص الـ Local Cache.
   

3. **Query WildFire**
   

   لو مفيش Verdict في الـ Cache، الـ Agent يستعلم من WildFire باستخدام Macro Hash.
   

4. **WildFire Verdict**
   - Malware: يمنع فتح الملف.
   - Unknown: يستعين بـ Local Analysis لتحديد هل يسمح بفتح الملف.
5. **Submit File to WildFire**
   

   حسب إعداد Upload Unknown Files to WildFire، يمكن إرسال الملف المحتوي على الـ Macro إلى WildFire للتحليل الكامل.
   

### نقطة مهمة: Macro Hash vs Office File Hash
الـ Agent بيحسب Hash للـ **Macro Code فقط**، مش للـ Office Document بالكامل.

مثال:

عندك ملف:

```txt
Invoice.xlsx
```

وعدلت اسم الملف أو أضفت بيانات في Sheet، لكن ما غيرتش الـ Macro Code.

في الحالة دي، Macro Hash يفضل كما هو، وبالتالي ممكن يستفيد من الـ Cached Verdict.

لكن لو الـ Macro Code نفسه اتغير، الـ Hash هيتغير.

### ليه WildFire ممكن يحتاج الملف بالكامل؟
لأن الـ Macro ممكن يستخدم بيانات موجودة داخل المستند نفسه، زي:

- IP Address الخاص بـ C2 Server.
- بيانات أو Parameters يستخدمها الـ Script أثناء التنفيذ.

علشان كده، لو الـ Hash مش موجود في Cache، الـ Agent ممكن يرفع **الملف بالكامل** إلى WildFire للتحليل.

### Network Drives
تحليل Office Files الموجودة على Network Drives ممكن يسبب Performance Issues.

علشان كده، فيه إمكانية اختيار تفعيل أو تعطيل فحص Office Files الموجودة داخل Network Folders.

**Exam Tips:**

- Macro Hash = Hash of Macro Code, not entire Office file.
- Unknown Verdict = Local Analysis.
- Malware Verdict = Block opening the file.
- Unknown files can be submitted to WildFire according to the profile setting.

## 2. Malicious Child Process Protection
الـ Module ده بيمنع عمليات معينة من تشغيل Child Processes ممكن تُستخدم في أنشطة ضارة.

### يعني إيه Parent وChild Process؟
لما Process يشغّل Process تاني:

- الأول = Parent Process.
- الثاني = Child Process.

مثال:

![image](assets/runtime-security-051.jpg)

### سيناريو الهجوم المذكور في الدرس
1. المستخدم يفتح Word Document.
2. الملف يحتوي على Malicious Macro.
3. الـ Word Process يشغّل PowerShell كـ Child Process.
4. PowerShell ينزّل Malicious ZIP.
5. يتم Extract وInstall للملفات.
6. المهاجم يحاول نقلها إلى Endpoints أخرى داخل المؤسسة (Lateral Movement).

الـ Cortex XDR يقدر يمنع الـ Malicious Child Process Creation وفقًا لقواعد الحماية.

### الفرق بينه وبين Office Files with Macros Examination
| Office Macros Examination | Malicious Child Process Protection |
| --- | --- |
| يفحص Macro Code | يراقب Parent/Child Process Creation |
| يعتمد على Macro Hash وVerdicts | يعتمد على علاقة العمليات ومعايير التنفيذ |
| يمنع Malicious Office File من الفتح | يمنع عمليات معينة من تشغيل Child Processes |
| File-focused | Process-focused |

**مهم جدًا:** Malicious Child Process Protection لا يفحص الـ Macro نفسه بشكل مباشر.

### Allow Exceptions
ممكن تسمح لعملية معينة إنها تشغّل Child Process لو ده استخدام شرعي.

تقدر تحدد 3 Criteria:

1. Parent Process Name.
2. Child Process Name.
3. Child Process Command Line Params.

مثال توضيحي:

| Field | Example |
| --- | --- |
| Parent Process Name | `WINWORD.EXE` |
| Child Process Name | `POWERSHELL.EXE` |
| Child Process Command Line Params | Parameters محددة |

الـ Wildcards:

- `?` = Match a single character.
- `*` = Match any string of characters.

**Exam Tip:** لو السؤال عن السماح لبرنامج بتشغيل Child Process، افتكر Parent Name + Child Name + Command Line Parameters.

## 3. Ransomware Protection
الـ Ransomware بيحاول يشفر ملفات المستخدم أو يمنع الوصول ليها، وبعدها يطلب فدية مقابل استعادة البيانات.

ال Cortex XDR بيستخدم تقنية مهمة هنا اسمها:

**Decoy Files**

![image](assets/runtime-security-052.jpg)

### إزاي Decoy Files بتشتغل؟
1. الـ Agent ينشئ Decoy Files مخفية ومحمية.
2. يوزعها في أماكن مختلفة على File System.
3. لو Ransomware حاول يتعامل معاها، زي:
   - Write
   - Rename
   - Move
   - Delete
   - Encrypt
4. Cortex يقدر يكتشف السلوك ويمنع عملية الـ Ransomware حسب Action Mode.

الفكرة إن Decoy Files بتشتغل كـ Bait؛ لأنها ملفات مصطنعة هدفها جذب انتباه الـ Ransomware.

### مين بيحدد أسماء وأماكن Decoy Files؟
**Palo Alto Networks Unit 42 Research Team**

الفريق بيحلل عينات كثيرة من عائلات Ransomware مختلفة، ويحدد الأماكن اللي غالبًا بتبحث فيها عن الملفات.

والـ Decoy Filenames ممكن تتغير من خلال Content Updates.

### هل Decoy Files دائمًا أول ملفات يتم تشفيرها؟
لا.  إن فيه احتمال صغير إن Ransomware يشفر ملفات حقيقية قبل ما يوصل للـ Decoys.

لكن الحماية تظل مفيدة؛ لأن تشفير عدد قليل من الملفات أفضل من تشفير File System بالكامل.

### Ransomware Protection Capabilities
**A. Generates a Security Event**

في Report Action Mode، الـ Agent ينشئ Security Event لكل Attacking Process مرة واحدة كل دقيقة.

مثال:

- Process حاول يعدل Decoy File.
- Cortex سجل Security Event.
- نفس Process حاول يعدل Decoy تاني خلال نفس الدقيقة.
- الـ Agent يتجاهل الحدث الجديد لتجنب Excessive Logging.

**B. Detects and Blocks Process**

ال Cortex يقدر يكتشف ويمنع الـ Process بناءً على سلوكه تجاه Decoy Files.

والـ Ransomware ممكن يتم تشغيله بطرق مختلفة، مثل:

- Office Macro.
- JavaScript.
- Malicious DLL Injection into a legitimate process.

**C. Stimulates Decoy Files**

الـ Decoy Files:

- Hidden.
- Protected.
- Distributed across the file system.
- أسماؤها وأماكنها مبنية على أبحاث Unit 42.

### Aggressive Protection Mode
لو اخترت **Aggressive Mode**، المستخدم يقدر يشوف Decoy Files اللي كانت مخفية، حتى باستخدام أوامر مثل:

```txt
attrib
```

الأمر `attrib` بيعرض Attributes الخاصة بالملفات داخل Directory.

![image](assets/runtime-security-053.jpg)

**Exam Tips:**

- Ransomware Protection = Decoy Files.
- Unit 42 = Researches Decoy File names and locations.
- Report Mode = One Security Event per attacking process per minute.
- Aggressive Mode = Allows users to view otherwise hidden Decoy Files.

## 4. Password Theft Protection
الـ Module ده بيستهدف أدوات سرقة كلمات المرور، وأشهر مثال في الدرس:

**Mimikatz**

![image](assets/runtime-security-054.jpg)

### إيه هو Mimikatz؟
ال Mimikatz أداة كانت في الأصل Post-Exploitation Tool لأغراض مشروعة، لكنها أصبحت تُستخدم من المهاجمين لاستخراج Credentials من Windows Systems.

Cortex XDR يقدر يكتشف ويمنع تنفيذ Mimikatz.

### إعدادات Password Theft Protection
عندك وضعين:

- Enabled.
- Disabled.

Important

تفعيل Password Theft Protection يتطلب **System Restart**.

ونقطة امتحانية مهمة جدًا:

**الـ Module لا ينشئ Issue عندما يمنع Mimikatz.**

يعني مش كل عملية Prevention لازم ينتج عنها Issue ظاهر في الـ Console.

## 5. Respond to Malicious Causality Chains
الـ Module ده بيربط بين اكتشاف Malicious Activity وبين Network Connections الخاصة بالـ Processes المشاركة في الهجوم.

### طريقة العمل
![image](assets/runtime-security-055.jpg)

لو اكتشف IPs ضارة مرتبطة بالـ Processes المشاركة في الهجوم، يقدر الـ Module:

1. يقفل كل Network Connections الحالية.
2. يمنع أي Connection Requests جديدة من الـ IP Addresses دي.

### مدة الـ Blocking
الـ IP Address المحظور يفضل Blocked على نفس Endpoint إلى أن يتم Unblock من:

**Action Center**

وكمان تقدر تشوف قائمة بكل الـ Blocked IP Addresses الخاصة بكل Endpoint.

**مثال SOC:**

لو Process ضار اتصل بـ C2 IP، والـ Module اكتشف إن الـ IP مرتبط بالـ Malicious Causality Chain، يقدر يقفل الاتصال الحالي ويمنع الاتصالات الجديدة.

خلي بالك: الـ Blocking المذكور هنا بيكون Per Endpoint، مش بالضرورة Global Firewall Block لكل أجهزة الشركة.

## 6. Anti Webshell Protection Module
الـ Webshell عبارة عن ملف خبيث يتم وضعه على Web Server، وبيسمح للمهاجم بتنفيذ أوامر أو التحكم في السيرفر من خلال Web Application.

![image](assets/runtime-security-056.jpg)

### وظيفة Anti Webshell Protection
الـ Module بيراقب باستمرار العمليات التي تحاول Drop Malicious Files، ويقدر:

- Block النشاط.
- Report النشاط.
- Quarantine الملفات المسؤولة.

وكمان يدعم Allow List لملفات ومجلدات محددة عند تفعيل الحماية.

### مكان الإعداد
`Inventory > Endpoints > Policy Management > Prevention > Profiles > Windows > Malware > Edit Profile > Threat and Malware Protection > Anti Webshell Protection`

**Exam Tip:** Anti Webshell = Monitoring and blocking processes that attempt to drop malicious files.

## 7. Credential Gathering Protection Module
الـ Module ده بيستهدف العمليات اللي بتحاول:

- Access Passwords.
- Harvest Credentials.
- Steal Sensitive Credentials.

### Actions
عند اكتشاف النشاط، يقدر Cortex:

- Block.
- Report.
- Quarantine responsible files.

ويدعم Allow List لملفات ومجلدات محددة.

### مكان الإعداد
`Inventory > Endpoints > Policy Management > Prevention > Profiles > Windows > Malware > Edit Profile > Threat and Malware Protection > Credential Gathering Protection Module`

### الفرق بين Password Theft وCredential Gathering
الاتنين مرتبطين بسرقة بيانات الاعتماد، لكن الدرس بيفصل بينهم كـ Modules مختلفة:

| Password Theft Protection | Credential Gathering Protection |
| --- | --- |
| يركز على اكتشاف ومنع Mimikatz | يركز على عمليات Access / Harvest / Steal Credentials |
| Enabled / Disabled | Block / Report حسب وصف الدرس |
| يحتاج Restart عند التفعيل | يدعم Allow List وQuarantine |

ما تخلطش بينهم في أسئلة الامتحان.

## 8. Financial Malware Threat Protection
الـ Module ده بيحمي من أساليب Financial وBanking Malware اللي بتحاول الوصول إلى معلومات مالية حساسة أو سرقتها.

![image](assets/runtime-security-057.jpg)

### Actions
Cortex يقدر:

- Block.
- Report.
- Quarantine responsible files.

وكمان تقدر تستخدم Allow List لاستثناء ملفات أو Folders معينة.

**مثال SOC:** برنامج Banking Trojan يحاول الوصول إلى بيانات مالية حساسة؛ الـ Module يقدر يكتشف النشاط ويطبق الـ Action المحدد.

## 9. Cryptominers Protection
الـ Cryptomining Malware بيستخدم موارد الجهاز في تعدين العملات الرقمية بدون تصريح من المستخدم أو المؤسسة.

![image](assets/runtime-security-058.jpg)

### وظيفة Cryptominers Protection
بيراقب Processes اللي بتحاول:

- Locate Cryptocurrencies.
- Steal Cryptocurrencies.
- تنفيذ أنشطة Cryptomining غير مصرح بها.

### Actions
- Block activity.
- Report activity.
- Quarantine responsible files.

ويدعم Allow List لملفات ومجلدات محددة.

**مثال عملي:**

لو Endpoint بدأ يستهلك CPU بشكل غير طبيعي بسبب Process بيقوم بـ Unauthorized Cryptomining، الـ Module يقدر يتعامل مع النشاط وفق إعدادات الحماية.

## 10. In-Process Shellcode Protection
الـ Shellcode هو Code صغير يتم استخدامه في تنفيذ تعليمات ضارة داخل Process، وغالبًا يرتبط بهجمات In-Memory.

الـ Module ده بيمنع الهجمات اللي تستخدم Shellcode لتحميل وتشغيل Malicious Code داخل Process.

![image](assets/runtime-security-059.jpg)

### Actions
لما Cortex يكتشف In-Process Shellcode Activity، يقدر:

- Block Activity.
- Report Activity.
- Quarantine responsible files.

ويدعم Allow List لاستثناء ملفات ومجلدات محددة.

### Shellcode AI Protection
فيه Option إضافي اسمه:

**Shellcode AI Protection**

بيستخدم Precision AI Machine Learning Rules المصممة لتحسين الحماية ضد Sophisticated In-Memory Shellcode Attacks في Windows Environments.

**Exam Tip:** Shellcode AI Protection = Precision AI ML Rules for sophisticated in-memory shellcode attacks.

## 11. IIS Protection
**IIS = Internet Information Services**

ده Web Server من Microsoft يعمل على Windows.

IIS Protection بيستهدف التهديدات اللي بتحاول تهاجم IIS، ومنها محاولات تشغيل In-Process Shellcode لتحميل Malicious Code يستهدف Internet Information Servers.

والدرس بيذكر إن Cortex بيوفر In-Process Shellcode Protection لعمليات Windows 32-bit.

![image](assets/runtime-security-060.jpg)

### مكان الإعداد
`Inventory > Endpoints > Policy Management > Prevention > Profiles > Windows > Malware > Edit Profile > Threat and Malware Protection > IIS Protection`

**Exam Tip:** IIS Protection = Threats targeting IIS, including In-Process Shellcode attacks against Internet Information Servers.

** Endpoint Scanning**

## 1. Scanning Local Files
الـ Cortex XDR Agent يقدر يعمل Scan للملفات الموجودة محليًا على الـ Endpoint بهدف اكتشاف:

- **PE Files:** زي ملفات `.exe` و`.dll`.
- **Office Files with Macros:** زي Word و Excel files اللي تحتوي على VBA Macros.

الـ Scanning له طريقتين أساسيتين:

### Periodic Scanning
يعني الـ Agent يعمل Scan بشكل دوري وفقًا لجدول أو إعدادات الـ Scanning.

مثال SOC:

عندك جهاز موظف عليه Cortex XDR، والموظف عنده ملف Malware قديم موجود على الجهاز، لكنه لم يشغّله.

الـ Periodic Scan ممكن يكتشف الملف حتى لو لم يتم تنفيذه.

### On-Demand Scanning
يعني بدء عملية Scan عند الطلب، بدل انتظار موعد الـ Periodic Scan.

مثال: فريق الـ SOC أو الـ IT محتاج يفحص ملفات الجهاز بعد الاشتباه في وجود Malware، فيتم تشغيل Scan عند الحاجة.

**الفرق الأساسي:**

| Periodic Scanning | On-Demand Scanning |
| --- | --- |
| Scan دوري | Scan عند الطلب |
| يعتمد على الجدول والإعدادات | يبدأ عند الحاجة |
| يفحص الملفات لاكتشاف Malware | يفحص الملفات لاكتشاف Malware |

ملحوظة: النص المرسل لا يوضح تفاصيل الجدولة أو طريقة بدء On-Demand من الـ Management Console، لذلك مش هنفترض إعدادات غير مذكورة.

## 2. PE File Scan Flow
الـ PE File Scan بيتبع نفس Flow الخاص بـ **Portable Executables and DLL Examination**، لكن مع اختلاف مهم:

![image](assets/runtime-security-061.jpg)

في الـ Scanning فيه 3 نقاط مهمة:

1. **Local Analysis is excluded:** الـ PE scan لا يستخدم Local Analysis ضمن الـ flow المذكور في الدرس.
2. **Restrictions are excluded:** لا يتم تطبيق Restrictions Profile أثناء عملية الفحص.
3. **Malicious Child Process Protection is excluded:** لأنها مرتبطة بسلوك الـ Parent/Child Processes، وليس فحص الملفات نفسها.

أما Office Files with Macros Scan، فيتبع Flow الخاص بـ **Office Files with Macros Examination**.

## 3. Endpoint Scanning Verdicts
دي نقطة مهمة جدًا في الامتحان.

كل Verdict يحصل عليه الـ Agent أثناء الـ Scanning يتم تخزينه في الـ **Local Cache**.

لو اكتشف Malware أثناء الفحص، يقوم الـ Agent بإنشاء Issue باسم:

**Detected (Scanned)**

Medium Severity

**Initiated By: Empty**

السبب: الملف لم يتم تشغيله، وإنما تم اكتشافه أثناء الـ Scan.

### ليه Initiated By فاضي؟
خلينا نقارن حالتين:

| الحالة | ماذا حدث؟ | Initiated By |
| --- | --- | --- |
| Malware detected during execution | Process تم تشغيله واكتشاف نشاط ضار | ممكن يظهر Process أو Initiator |
| Malware detected during scanning | الملف اتكشف بدون تشغيله | Empty |

**مثال عملي:**

موظف قام بتحميل ملف `invoice.exe` من الإنترنت، لكن لم يفتحه.

بعد فترة، الـ Cortex Agent عمل Periodic Scan واكتشف إن الملف Malware.

النتيجة:

- Issue Name: `Detected (Scanned)`
- Severity: Medium
- Initiated By: Empty
- Verdict يتم تخزينه في Local Cache.

### هل الـ Agent يعمل Quarantine للملف؟
ده بيتحدد حسب إعدادات الـ Malware Profile المطبقة على الجهاز.

كذلك، لو الملف Unknown، ممكن يتم رفعه إلى WildFire حسب إعدادات الـ Profile.

يعني الـ Scanning نفسه مش معناه إن كل Malware هيتعمله Quarantine تلقائيًا؛ القرار مرتبط بالـ Malware Protection settings.

## 4. Endpoint Scanning Settings
### End-User Initiated Local Scan
في الـ Malware Profile يوجد Setting اسمه:

`End-User Initiated Local Scan`

الـ Administrator يقدر يعمل Enable أو Disable للإعداد ده.

لو Enabled، المستخدم يقدر:

1. يفتح File Explorer.
2. يعمل Right-click على Folder.
3. يختار **Scan with Cortex XDR**.
4. يتابع حالة الـ Scan من Cortex XDR Agent Console.

[Perform a Cortex XDR Virus and Malware Scan \| Information Technology](https://images.openai.com/static-rsc-4/FlAYiknN7CGNlRs1fPuD-qA_fxr-wSXUxfe_hFx5aIxS7O9Dl8yi3elMOpfMzHDX2pef9AJTLz2modX_xC8tERcz3ukvMx69gWaOzyILQT61yOWa6blw3ScHRnHyUd6FV7YPcFDV2Jiifefm-bTCSslXI4ngjiBDefMwTJpCzUA?purpose=inline)

![image](assets/runtime-security-062.jpg)

**Exam Tip:** لو السؤال بيقول إن المستخدم عايز يبدأ Scan بنفسه من File Explorer، دور على:

`End-User Initiated Local Scan`

![image](assets/runtime-security-063.jpg)

##  iOS Malware Protection Modules
الجزء ده مختلف عن Windows Malware Protection؛ لأن iOS عنده قيود على مستوى نظام التشغيل، وبالتالي بعض الحمايات بتحتاج صلاحيات وإعدادات خاصة.

## 1. Prerequisites
قبل تفعيل iOS Malware Profile، لازم تحقق المتطلبات العامة دي:

| Requirement | Required Version / Setting |
| --- | --- |
| iOS Version | iOS 15 or later |
| Cortex iOS Agent | Version 8.4 or higher |
| Network-oriented data protection | Device must be Supervised |

### يعني إيه Supervised Device؟
في Apple، الـ Supervised Device هو جهاز تم تسجيله وإدارته بمستوى تحكم إداري أعلى، غالبًا عن طريق MDM.

بيسمح للإدارة بتطبيق إعدادات وسياسات إضافية على الجهاز.

مثال: شركة بتوفر iPhones للموظفين، وبتستخدم Microsoft Intune أو MDM آخر لإدارتها.

لو الجهاز مش Supervised، بعض Network Protection features مش هتشتغل.

## 2. Feature-Specific Requirements
مش كل iOS security features لها نفس المتطلبات.

خلينا نفصلها:

| Feature | أهم المتطلبات |
| --- | --- |
| Network Extension-Based Protection | Supervised + MDM zero-touch deployment |
| Safari Browser Security | Admin enforcement + user approval للـ Safari extension + Agent 8.4+ |
| Network and EDR Security | Supervised + Network Filter enabled + payload configuration |
| Auto Detected Malicious URL Filtering | Enabled by default + Network Extension protection |
| URL Filtering | Network Extension enabled |
| Block Traffic by Application | Supervised + Network Extension + Application Bundle IDs |
| Block Traffic by IPs | Supervised + Network Extension + IP block list |

**نقطة امتحان:** وجود iOS 15 أو Agent 8.4 وحده مش كفاية لتشغيل كل الـ features.

## 3. iOS URL Filtering
الـ URL Filtering بيسمح للـ Administrator بإضافة:

- Allow List
- Block List

المسار:

`Inventory > Endpoints > Policy Management > Prevention > Profiles > iOS > Malware > Edit Profile > URL Filtering`

### طريقة عمل URL Filtering
لما الـ Network Security Extension يفحص Network Traffic:

1. يفحص الـ Manual Allow List والـ Block List.
2. يحدد إذا كان الـ URL مسموحًا أو محظورًا.
3. يسمح أو يمنع الـ outgoing traffic الخاص بالتطبيق الذي يحاول الوصول إلى الـ URL.

لاحظ إن الدرس بيؤكد إن سلوك الـ Blocking هنا مختلف عن Safari Browser Security وNetwork/EDR Modules.

## Allow List vs Block List
**Allow List**

تسمح بالوصول إلى URL حتى لو PAN-DB صنفته Malicious.

Overrides PAN-DB verdict

**Block List**

تمنع Network Traffic المتجه إلى URLs المحددة في القائمة.

### نقطة مهمة جدًا
لو URL Filtering Module اتعمله Disable:

- Manual Allow List لن تعمل.
- Manual Block List لن تعمل.
- PAN-DB override لن يعمل.

**مثال SOC:**

PAN-DB صنف موقع داخلي تابع للشركة على إنه Malicious بالخطأ.

تقدر تضيف الموقع إلى Allow List كـ Policy Override، بحيث يتم السماح به رغم تصنيف PAN-DB.

## 4. Spam Reports and Call and Messages Blocking
هنا عندنا Moduleين مختلفين:

## Spam Reports
وظيفته إنه يسمح للمستخدمين بالإبلاغ عن:

- Spam Phone Numbers.
- Spam SMS Messages.

المعلومات دي يتم إرسالها إلى Cortex، ويمكن استخدامها في عمليات Blocking.

المسار:

`Inventory > Endpoints > Policy Management > Prevention > Profiles > iOS > Malware > Edit Profile > Spam Reports`

## Call and Message Blocking
وظيفته منع المكالمات والرسائل المعروفة بأنها Spam.

المسار:

`Inventory > Endpoints > Policy Management > Prevention > Profiles > iOS > Edit Profile > Malware Call and Messages Blocking`

**احفظ الفرق:**

| Spam Reports | Call and Message Blocking |
| --- | --- |
| Reporting spam information to Cortex | Blocking known spam callers/messages |
| جمع معلومات عن Spam | منع Spam |

## 5. Safari Browser Security Module
![image](assets/runtime-security-064.jpg)

![image](assets/runtime-security-065.jpg)

4

الـ Safari Browser Security Module هدفه حماية Safari من:

- Malicious Links.
- Malicious JavaScript Scripts.

اسمه الآخر في الدرس:

**Safari Safeguard**

### تفعيل الحماية
فيه 3 نقاط لازم تفرق بينهم:

1. الـ Administrator يفعل `Enforce use of Safari Security Module` من Management Console.
2. المستخدم لازم يوافق ويفعل Safari Extension محليًا على الجهاز.
3. لازم Agent Version يكون 8.4 أو أعلى.

Important

تفعيل الـ Safari Extension لا يمكن فرضه عن طريق MDM Profile Configuration حسب الدرس؛ لازم المستخدم يفعّله بنفسه على الجهاز.

### Safari Malicious JS Blocking
- Enabled by default.
- بيفحص JavaScript script links.
- بيعمل Queries إلى PAN-DB.
- يحتاج موافقة المستخدم على Safari Extension لكي يعمل.

### URL Filtering Integration
الـ Safari Security Module يقدر يستفيد من Allow List وBlock List الموجودة في URL Filtering Module.

وده اسمه:

**URL Inheritance**

لو URL Filtering متفعل ومتظبط، Safari Security Module يرث القوائم منه.

كمان Safari Safeguard بيستخدم URL Filtering option لعمل PAN-DB API Query بعد تحميل صفحة الويب.

لو اكتشف Malicious URL:

- يتم Block للـ URL.
- يتم إنشاء Issue في تطبيق Cortex وعلى Management Console.

### ترتيب الفحص
بشكل مبسط:

**Safari User Opens Website**

**Safari Extension**

**Manual Allow / Block Lists**

**PAN-DB URL Reputation Check**

**Allow or Block**

## 6. Network and EDR Security Module
ده من أهم أجزاء درس iOS.

الـ Network and EDR Security Module بيستخدم مكون اسمه:

**Network Extension (Network Filter)**

وده بيسمح لـ Cortex بتطبيق Content Filtering على مستوى جميع التطبيقات على الجهاز، مش Safari فقط.

الـ Network Extension بيظهر للمستخدم داخل تطبيق Cortex iOS باسم:

**Network Shield**

### المتطلبات الأساسية
- الجهاز لازم يكون Supervised.
- Network Extension لازم يكون Enabled.
- لازم يتم إعداد الـ Payload Settings المطلوبة.

لاحظ الفرق:

| Safari Security | Network and EDR |
| --- | --- |
| يركز على Safari Browser | يطبق Content Filtering عبر التطبيقات |
| يحتاج Safari Extension approval | يحتاج Network Filter |
| يحتاج Admin enforcement | يحتاج Supervised device وNetwork Extension |

## Granular Control / Advantages / Ease of Use / Content Filtering
النص اللي بعته فيه أسماء Tabs فقط من غير محتوى الشرح الداخلي، فمش هضيف تفاصيل غير موجودة في المصدر. لكن الفكرة الأساسية المعلنة في الدرس هي إن Network Extension بيوفر Content Filtering على مستوى التطبيقات، مع إمكانية التحكم بشكل أدق في الـ Network Traffic.

## 7. Block Network Traffic by Application
الميزة دي بتسمح للـ Administrator بمنع Network Traffic لتطبيقات معينة.

المتطلبات:

- Supervised Device.
- Network Extension Enabled.
- اختيار Applications من Predefined List أو إضافة تطبيقات يدويًا.

الإضافة اليدوية تتم من خلال:

`BLOCKED BUNDLE IDS`

### يعني إيه Bundle ID؟
معرّف فريد للتطبيق على Apple Platforms.

مثال توضيحي: تطبيق معين له Bundle ID، وتقدر تستخدم المعرف ده لتحديد التطبيق الذي تريد منع Network Traffic الخاص به.

**مثال:** الشركة تريد منع تطبيق معين من الاتصال بالإنترنت على أجهزة العمل، فتضيف Bundle ID الخاص به إلى قائمة التطبيقات المحظورة.

## 8. Block Network Traffic by IPs
الميزة دي تسمح بمنع Network Traffic المتجه إلى IP addresses أو IP ranges محددة.

المتطلبات:

- Supervised Device.
- Network Extension Enabled.
- إضافة IP Addresses أو Ranges إلى Block List.

مثال:

لو فريق الـ SOC اكتشف IP ضارًا، يمكن إضافته إلى قائمة الحظر لتقييد الاتصال به على أجهزة iOS التي تطبق عليها السياسة.

**الفرق بين Application Blocking وIP Blocking:**

| Application Blocking | IP Blocking |
| --- | --- |
| يمنع Traffic لتطبيق معين | يمنع Traffic إلى IP معين |
| يعتمد على Bundle ID | يعتمد على IP أو IP Range |

**Exploit Protection**

**ApplicationExploit Prevention**

## What Is an Exploit Technique?
الـ **Exploit Technique** هي طريقة برمجية بيستخدمها المهاجم لاستغلال Software Bug بهدف تقريب الهجوم من تنفيذ كود يتحكم فيه المهاجم.

مهم تفهم الفرق:

- **Vulnerability:** ثغرة أو خطأ في البرنامج.
- **Exploit:** هجوم يستغل الثغرة.
- **Exploit Technique:** الأسلوب المستخدم لاستغلال الثغرة.
- **Payload:** الكود أو المحتوى الضار اللي المهاجم عايز ينفذه.

مثال:

عندنا Adobe Acrobat Reader فيه Vulnerability.

المهاجم يجهز PDF خبيث، ويستخدم مجموعة Exploit Techniques عشان يخلي Acrobat ينفذ Malicious Code.

## ليه Cortex بيركز على Techniques بدل Exploits؟
لأن كل سنة بيظهر آلاف الـ Exploits الجديدة، لكن عدد الـ Exploitation Techniques الجديدة أقل بكتير.

يعني بدل ما نحاول نكتشف كل Exploit لوحده، نمنع التقنيات المشتركة اللي بتستخدمها Exploits مختلفة.

**Traditional Detection**

Exploit A

Exploit B

Exploit C

كل هجوم يحتاج Detection منفصل

**Block Exploitation Technique**

يمنع التقنية المشتركة بين هجمات مختلفة

**Exam Tip:** Cortex focuses on blocking exploitation techniques rather than individual exploits.

## Chain-Like Nature of Exploit Techniques
غالبًا المهاجم مش بيقدر ينفذ الـ Payload مباشرة، لكنه بيحتاج سلسلة من التقنيات، وكل Technique بتجهز المرحلة اللي بعدها.

مثال:

1. المستخدم يفتح PDF.
2. الـ Exploit يستغل Vulnerability في Adobe Reader.
3. المهاجم يحاول التحكم في Memory.
4. يستخدم Techniques لتغيير مسار تنفيذ البرنامج.
5. يحاول تشغيل Shellcode.
6. يتم تنفيذ Malicious Payload لو كل المراحل نجحت.

لو Cortex منع Technique واحدة في السلسلة، ممكن يمنع الهجوم بالكامل.

## 2. Application Exploits vs Kernel Exploits
الـ Exploits ممكن تستهدف Application أو Kernel.

| Application Exploit | Kernel Exploit |
| --- | --- |
| يستهدف برنامج مثل Adobe Reader | يستهدف Operating System Kernel |
| يحاول التحكم في Process | يحاول الوصول إلى Kernel-level execution |
| Cortex يحقن EPMs داخل Processes | Cortex يستخدم Kernel Drivers |

الهدف النهائي لكثير من الـ Exploits هو الوصول إلى الـ **OS Kernel** لتنفيذ عمليات بصلاحيات مرتفعة، مثل System Calls أو APIs.

## 3. Exploitation Techniques and Defense Mechanisms
ده الجزء الأهم لفهم آلية الـ Exploits.

## A. Virtual Address Space
لما تشغل Application، نظام التشغيل بيعمل Process.

كل Process بيكون ليه Virtual Address Space، وده مساحة عناوين افتراضية بيستخدمها البرنامج أثناء التنفيذ.

بتتقسم إلى 4 أجزاء أساسية:

![image](assets/runtime-security-066.jpg)

رسم توضيحي للمكونات، وليس مقياسًا لترتيب العناوين في الذاكرة.

| Component | الوظيفة |
| --- | --- |
| Text | يحتوي على Machine Instructions |
| Data | يحتوي على Global / Static Variables |
| Heap | Dynamic Memory Allocation |
| Stack | Local Variables وFunction Parameters |

### Heap vs Stack
- **Heap:** الذاكرة اللي البرنامج بيطلبها أثناء التشغيل بشكل ديناميكي.
- **Stack:** بيستخدمها الـ Threads لتخزين بيانات الـ Functions أثناء تنفيذها.

مثال:

لما Function تتنفذ، ممكن تحط Local Variables والـ Parameters بتاعتها في Stack.

## B. Buffer Overflow
Important Exploit Technique

الـ Buffer Overflow بيحصل لما البرنامج يستقبل Data أكبر من المساحة المخصصة ليها في الذاكرة، من غير ما يتحقق من حجم الـ Input.

مثال:

برنامج بيخصص Buffer بحجم 20 Bytes لاسم المستخدم.

المهاجم يبعت Input أكبر من المساحة المتاحة ، فيحصل Overwrite لمناطق ذاكرة مجاورة .

لو البيانات المجاورة دي فيها معلومات مهمة للتحكم في Execution Flow ، ممكن المهاجم يغير مسار تنفيذ البرنامج.

### Stack Canaries
دي وسيلة حماية ضد Buffer Overflow .

الفكرة إن البرنامج بيحط قيمة معينة في الذاكرة قبل بيانات التحكم المهمة في Stack.

لو حصل Buffer Overflow وغير القيمة دي، البرنامج يكتشف التغيير ويحدث Exception، وغالبًا يتم إيقاف الـ Process قبل تنفيذ النشاط الضار.

**Normal Execution**

Buffer   →  Stack Canary → Control Data

الـ Canary سليمة، التنفيذ طبيعي.

**Buffer Overflow Detected**

Buffer Overflow → Canary Modified → Exception

Process stopped

المهاجم ممكن يحاول تجاوز الحماية عن طريق استهداف Structured Exception Handler (SEH) area، والدرس بيذكر إن Cortex عنده Exploit Protection Module لحماية المنطقة دي.

## C. NOP Sled
NOP معناها:

**No  Operation**

وهي Instruction لا تنفذ عملية مفيدة، وإنما تنتقل للتعليمات التالية.

الـ NOP Sled عبارة عن سلسلة من NOP Instructions.

المهاجم بيستخدمها في بعض Buffer Overflow Attacks لتسهيل وصول التنفيذ إلى Shellcode.

الفكرة:

- المهاجم يحاول يجعل Execution يبدأ في أي نقطة من الـ NOP Sled.
- التنفيذ يستمر خلال سلسلة NOPs.
- في النهاية يصل إلى  Shellcode.

مش لازم الـ Sled تكون NOP Instructions حرفيًا؛ ممكن تتكون من Instructions أخرى تؤدي نفس الفكرة.

### Heap Spray
دي مرحلة تحضيرية ممكن تحصل قبل Triggering للـ Vulnerability.

المهاجم يحاول يملأ الـ Heap بنسخ متعددة من NOP Sleds وShellcode، عشان يزيد احتمال وصول التنفيذ إلى الـ Shellcode.

**الفرق:**

| NOP Sled | Heap Spray |
| --- | --- |
| سلسلة Instructions تؤدي إلى Shellcode | أسلوب لتحضير Heap بمناطق متكررة من المحتوى |
| تسهّل الوصول إلى Shellcode | تزيد احتمالية الوصول إليه |

## D. Data Execution Prevention (DEP)
الـ DEP بيحمي الذاكرة عن طريق منع CPU من تنفيذ Code من Memory Pages غير المسموح لها بالتنفيذ .

مثال:

الـ Data Segment مش بيكون Executable بشكل افتراضي في السيناريو الموضح .

لو المهاجم حاول يضع Shellcode في Memory Page مخصصة للبيانات وينفذه، DEP يمنع التنفيذ.

المهاجم ممكن يحاول:

- تعطيل DEP.
- تغيير Permissions الخاصة بالـ Memory Page.

وده بيقودنا إلى آلية الحماية التالية.

## E. Return-Oriented Programming (ROP)
Important Exploit Technique

في ROP، المهاجم مش محتاج يكتب Shellcode جديد بالضرورة.

بدل كده بيستخدم أجزاء كود موجودة بالفعل في Libraries أو Modules.

الأجزاء دي اسمها:

**Gadgets**

كل Gadget عبارة عن جزء صغير من Instructions غالبًا بينتهي بتعليمة `RET`.

### إزاي ROP بيشتغل؟
1. المهاجم يجهز Stack يحتوي على عناوين Gadgets.
2. يحصل تحكم في Execution Flow.
3. عند تنفيذ `RET`، المعالج ينتقل إلى العنوان الموجود أعلى الـ Stack.
4. يتم تنفيذ Gadget.
5. تتكرر العملية لتنفيذ سلسلة من Gadgets.

**Attacker-controlled Stack**

Address of Gadget 1

Gadget 1 → RET

Gadget 2 → RET

Gadget 3 → Unintended Execution

**Exam Tip:** ROP = Reusing existing code snippets called Gadgets and chaining them using RET instructions.

## F. Address Space Layout Randomization (ASLR)
الـ ASLR بيحمي من ROP عن طريق تغيير أماكن تحميل مكونات البرنامج والـ Libraries في Virtual Address Space.

بدل ما المهاجم يعتمد على عناوين ثابتة، العناوين بتتغير بشكل عشوائي.

النتيجة: معرفة مكان Gadget معين بتصبح أصعب.

### Windows vs Linux
وفقًا للدرس:

- Windows: إعادة توزيع Process Memory Layout يتم مع Reboot.
- Linux: كل مرة يتم فيها تشغيل Application جديد، يتم إنشاء Randomized Memory Layout جديد.

## 4. Endpoint Protection Modules (EPMs)
## What Is an EPM?
الـ **Endpoint Protection Module** هو مكون داخل Cortex بيستهدف Exploitation Technique معينة ويمنعها.

الفكرة المهمة:

لكل Exploitation Technique توجد EPM مقابلة لها وفقًا للدرس.

### Exploit-EPM Correspondence
احفظ الجدول ده كويس:

| Exploit Technique | Cortex EPM |
| --- | --- |
| Heap Spray | Memory Limit Heap Spray Check |
| JIT Spray | JIT Mitigation |
| ROP | ROP Mitigation |
| Using OS Function | DLL Security |
| DEP Circumvention | UASLR |

**ملحوظة امتحانية:** ما تخلطش بين ASLR وUASLR؛ الدرس يربط DEP Circumvention بـ UASLR.

## Exploit Profiles
الـ Exploit Profile بيحدد:

- مجموعة الـ EPMs المفعلة.
- العمليات أو Processes اللي هتطبق عليها الحماية.

نقطة مهمة جدًا:

**Changes to Exploit Profiles affect newly launched processes only.**

يعني لو عدلت Exploit Profile، الـ Processes اللي شغالة بالفعل مش هتتأثر بالتغييرات الجديدة، وإنما الـ Processes الجديدة هي اللي هتستقبل الإعدادات.

## Selective Vaccinations
الدرس بيشبه EPMs بالتطعيم.

زي ما التطعيم بيحمي من مرض معين، الـ EPM بيحمي Process أو Kernel من Exploitation Technique معينة.

والحماية بتكون Selective، مش بالضرورة كل الـ Processes بنفس المجموعة.

## Protecting Applications vs Kernels
| Application Protection | Kernel Protection |
| --- | --- |
| EPMs يتم حقنها داخل Processes | Kernel Drivers |
| حماية Application Processes | حماية Kernel |

دي نقطة MCQ محتملة جدًا.

## 5. Examples of Endpoint Protection Modules
## APC Protection
APC اختصار:

**Asynchronous Procedure Call**

الـ APC Protection بيمنع الهجمات اللي بتحاول تغيير ترتيب تنفيذ Process عن طريق إعادة توجيه APC إلى Attacker Payload.

بمعنى أبسط:

المهاجم يحاول يغير مسار تنفيذ الـ Process بحيث بدل ما الـ APC تنفذ المهمة الطبيعية، يتم توجيهها إلى كود ضار.

الـ APC Protection يمنع التقنية دي.

## 6. Exploit Prevention Flow
ده من أهم أجزاء الدرس، ركز في ترتيب المراحل.

خلينا نفترض إن المستخدم فتح PDF باستخدام Adobe Reader.

## Stage 1: Injection Into Document-Opening Process
1. المستخدم يفتح PDF.
2. Windows يحدد البرنامج المرتبط بالملف.
3. يبدأ إنشاء Process خاص بـ Adobe Reader.
4. Cortex Agent يحقن EPMs داخل الـ Process في صورة DLLs.

يعني الحماية بتدخل بدري أثناء إنشاء الـ Process.

## Stage 2: Initiation of Cortex Agent Thread
بعد اكتمال إنشاء الـ Process:

- يبدأ Cortex Agent Thread.
- الـ EPMs بتكون Static Traps داخل الـ Process.
- الـ Traps جاهزة لمنع Exploitation Techniques عند استخدامها.

**نقطة مهمة:** Cortex مش بيعمل Continuous Malware Scan لكل خطوة استغلال؛ هو بيجهز Traps داخل الـ Process لمراقبة التقنيات ومنعها عند استخدامها.

وده بيساعد على تقليل استهلاك CPU وMemory.

## Stage 3: Exploits Blocked by EPMs
لو المهاجم حاول تنفيذ Exploit Technique:

1. الـ EPM يكتشف التقنية.
2. يمنعها.
3. ممكن يتم Terminate للـ Process حسب الإجراء المحدد في Exploit Profile.
4. يتم إخطار المستخدم والـ Administrator.
5. Cortex يجمع Detailed Forensics.
6. يتم إرسال المعلومات إلى Cortex Instance.

**Cortex Exploit Prevention Flow**

1. **Process Creation**
   

   User opens document → OS creates application process.
   

2. **EPM Injection**
   

   Cortex injects EPM DLLs into the process.
   

3. **Agent Thread Starts**
   

   Static traps are ready to block exploit techniques.
   

4. **Exploit Attempt**
   

   EPM detects and blocks the exploitation technique.
   

5. **Response and Forensics**
   

   Process may be terminated; notifications and forensic data are generated.
   

## 7. ربط الدرس بشغل SOC Analyst
تخيل إن عندك Alert على جهاز موظف:

- Application: `AcroRd32.exe`
- User opened a suspicious PDF.
- Cortex detected an exploit attempt.
- EPM blocked the technique.
- Process was terminated.

كـ SOC Analyst، ركز في التحقيق على:

1. ما هو الـ Parent Process الذي شغّل Adobe Reader؟
2. ما هو اسم الملف ومساره؟
3. ما الـ Exploit Protection Module الذي منع الهجوم؟
4. هل تم Terminate للـ Process؟
5. هل ظهر Child Process غير طبيعي؟
6. هل تم إنشاء Network Connections؟
7. هل توجد ملفات أو آثار أخرى مرتبطة بالهجوم؟

الفكرة إن Exploit Prevention مش مجرد اكتشاف Malware؛ هو منع Technique قبل وصول الهجوم إلى مرحلة تنفيذ الـ Payload.

**Prevention Profiles**

## 1. Prevention Profiles Overview
## يعني إيه Prevention Profile؟
الـ **Prevention Profile** عبارة عن مجموعة إعدادات بتحدد:

- أي EPMs يتم تفعيلها.
- على أي Processes يتم تطبيق الحماية.
- وعلى أي Kernel components يتم تطبيق الحماية.

الهدف هو منع استغلال الثغرات الأمنية الموجودة في الـ Operating System أو التطبيقات.

Cortex لا يسمح لك بتفعيل EPM منفرد بشكل مباشر من الـ Prevention Profile.

بدلًا من كده، بيجمع الـ EPMs في Sections، وكل Section مسؤولة عن نوع معين من الـ Vulnerable Components.

مثال:

لو عندك Browser زي Chrome، ممكن يكون محمي من خلال أكثر من Section، وكل Section بتوفر مجموعة مختلفة من الـ EPMs.

### لو Process موجود في أكتر من Section؟
لو نفس الـ Process موجود في Section A وSection B، والاتنين بيطبقوا نفس الـ EPM:

- الـ EPM بيتطبق مرة واحدة فقط على الـ Process.
- مش بيتكرر لمجرد إن الـ Process موجود في أكتر من Section.

## Endpoint Vulnerabilities
الـ Endpoint ممكن يحتوي على Vulnerabilities في عدة أماكن:

| Component | المقصود |
| --- | --- |
| Operating System | ثغرات في Windows نفسه |
| Libraries and Loading Mechanisms | المكتبات وآليات تحميلها |
| Well-known Applications | التطبيقات المعروفة |
| Browsers and Browsing Protocols | المتصفحات وبروتوكولات التصفح |
| Custom Applications | التطبيقات المخصصة داخل المؤسسة |

الفكرة إن الحماية مش مقتصرة على Windows فقط؛ التطبيقات والـ Libraries كمان ممكن تكون Targets للاستغلال.

## Profiles Table
الـ Profiles page بتعرض أنواع الـ EPMs، والـ Threat definitions المرتبطة بيها، وأمثلة على التهديدات.

يعني تقدر تعرف كل Section بتحمي من إيه، وإيه نوع الـ Exploit اللي بتتعامل معاه.

## 2. Profiles Agent Settings Page
تقدر توصل للصفحة من المسار:

`Inventory > Endpoints > Policy Management > Prevention > Profiles > Edit Profile`

الصفحة دي بتعرض معلومات الـ Prevention Profile والـ Sections المختلفة.

## UI Features : 
### A. Red Dot Indicator
لو فيه Section ناقصها Required Configuration، هيظهر Red Dot جنب اسم الـ Section في القائمة الجانبية.

ولو فيه Field إجباري، هيظهر جنبه Red Asterisk `*`.

مثال:

لو Section اسمها `Exploit Protection for Additional Processes` ومفيهاش Action Mode متحدد، هيظهر Red Dot.

**الهدف:** تعرف إن فيه إعدادات ناقصة قبل ما تحفظ الـ Profile.

### B. Use Default Checkbox
كل Section فيها Checkbox اسمه `Use Default`.

لو فعلته:

- Cortex يستخدم الـ Platform-defined default Action Mode للـ Section دي.

لو شلته:

- لازم تختار الـ Action Mode بنفسك.

خلي بالك: اختيار Use Default مش معناه إن كل الـ Sections لازم يكون ليها نفس الـ Action Mode؛ كل Section ليها إعدادها.

### C. Action Modes
دي من أهم النقاط اللي لازم تفرق بينها:

| Mode | السلوك |
| --- | --- |
| **Block** | ينهي الـ Process عند اكتشاف Exploit Technique |
| **Report** | يسمح للـ Process بالاستمرار ويسجل النشاط للتحقيق |
| **Disabled** | يعطل الحماية والـ Logging الخاصين بالـ Section |

مثال SOC:

لو Chrome حاول ينفذ Exploit Technique:

- **Block:** Cortex ينهي Chrome process.
- **Report:** Chrome يكمل، ويتم تسجيل النشاط لمراجعته.
- **Disabled:** لا يتم منع النشاط ولا تسجيله من خلال الـ Section دي.

Exam Focus

`Report` لا يساوي `Block`: الأول يسمح باستمرار العملية، والثاني ينهيها.

### D. Predefined Process Lists
كل Exploit Protection Section بتستهدف مجموعة Processes معروفة حددتها Palo Alto Networks باعتبارها معرضة للاستغلال.

القوائم دي Fixed:

- مش ممكن تضيف Process.
- مش ممكن تحذف Process.
- مش ممكن تغير ترتيب Processes.

وده مختلف عن وجود Section مخصصة لـ Additional Processes، لكن ما تفترضش إن القوائم الموجودة داخل كل Section قابلة للتعديل.

### E. Full List of Protected Processes
الـ UI بتعرض قائمة مختصرة من الـ Processes المحمية في كل Section.

لو محتاج القائمة الكاملة، استخدم Documentation link الموجودة في Exploit Profiles page.

## Exploit Profile Page Sections
الـ Profile بيحتوي على Sections مختلفة، وكل واحدة مسؤولة عن نطاق حماية معين:

| Section | وظيفتها |
| --- | --- |
| Browser Exploits Protection | حماية المتصفحات |
| Known Vulnerable Processes Protection | حماية Processes معروفة بقابليتها للاستغلال |
| Operating System Exploit Protection | حماية مرتبطة باستغلال نظام التشغيل |
| Logical Exploits Protection | حماية من Logical Exploits |
| Exploit Protection for Additional Processes | حماية Additional Processes |

### Browser Exploits Protection
بتحمي Well-known platform web browsers مثل:

- `iexplore.exe`
- `opera.exe`

ومن الهجمات اللي بتتعامل معاها Exploit Kit Fingerprinting.

الفكرة إن Exploit Kits ممكن تستخدم تقنيات لتحديد بيئة المتصفح واستهدافها، والـ Browser Exploits Protection بتوفر الحماية المناسبة للمتصفحات المستهدفة.

ملاحظة: الأمثلة المذكورة في المادة هي `iexplore.exe` و`opera.exe`؛ مش معناها إن دول القائمة الكاملة.

## 3. Working with Protected Processes
الجزء ده بيركز على سؤال عملي:

**إزاي أتأكد إن Cortex فعلًا بيطبق EPMs على Process معين؟**

عندك أدوات مهمة:

- Process Explorer
- Cytool
- Windows Task Manager
- `driverquery.exe`

## A. Injected DLLs
كل Protected Process بيتم حقن عدة Cortex DLLs داخله، والـ DLLs دي مسؤولة عن تنفيذ الـ EPMs.

### إمتى بيتم Injection؟
Cortex Agent بيعمل Injection للـ EPMs وقت إنشاء الـ Process بواسطة الـ Operating System.

يعني لو غيرت Exploit Profile، التغيير مش هيظهر على Processes اللي شغالة بالفعل.

لازم الـ Process يتعمله Launch من جديد عشان يستقبل الإعدادات الجديدة.

**مثال عملي**

1. **10:00 — Chrome starts**
   

   Cortex injects the configured EPM DLLs.
   

2. **10:05 — Admin changes Prevention Profile**
   

   Cortex policy configuration is updated.
   

3. **10:06 — Existing Chrome process**
   

   يفضل شغال بالإعدادات اللي استلمها عند إنشائه.
   

4. **10:07 — New Chrome process**
   

   يستقبل إعدادات الـ EPM الجديدة عند إنشائه.
   

احفظها للامتحان

**Exploit Profile changes affect newly launched processes, not currently running processes.**

## B. Process Explorer
[Getting a list of DLLs currently loaded in a process](https://images.openai.com/static-rsc-4/c5wowKLuXeyssnVmE07V_9OM2gj8WFHSgc_ccwQHxlek4UjUDiBzBK88wELMG1yV27X9EDfsX3C8lNsf4iAT3Qid-viL4hK1Kg7Vs5w6Y_IH2Dzg6MuxOOfDfeOCe7mvaL70VvrPq_IPiIpJuQJowAd8lftuSciJSyrvpYi5UFQ?purpose=inline)

**Process Explorer**

أداة من Sysinternals Suite بتعرض الـ DLLs المحملة داخل كل Process.

تقدر تستخدمها علشان تشوف Cortex DLLs اللي تم Inject لها داخل Process مثل:

`chrome.exe`

الخطوات بشكل عام:

1. افتح Process Explorer.
2. اختار الـ Process المطلوب.
3. اعرض الـ DLLs المحملة داخله.
4. ابحث عن Cortex DLLs.

**ملاحظة:** أسماء الـ DLLs ووظائفها ممكن تتغير مع إصدارات Cortex المستقبلية؛ لذلك متعتمدش على اسم DLL ثابت من Screenshot قديم.

## C. Cytool — Enum
تقدر تستخدم Cytool مع `enum` للحصول على قائمة الـ Protected Processes الحالية على Endpoint.

لكن خلي بالك:

- Cytool يعرض الـ PIDs.
- مش بيعرض أسماء التطبيقات مباشرة.
- تستخدم Windows Task Manager عشان تربط PID باسم الـ Process.

مثال توضيحي:

| Cytool PID | Task Manager Process |
| --- | --- |
| 1240 | chrome.exe |
| 2256 | putty.exe |
| 3100 | explorer.exe |

### معرفة الـ Active EPMs
ممكن كمان تستخدم Cytool مع Policy Query Options لمعرفة الـ EPMs المفعلة أو المعطلة على Process معين.

المثال الموجود في الدرس:

| EPM | putty.exe |
| --- | --- |
| DllSec | Enabled |
| DllProt | Disabled |

يعني `DllSec` مفعّل على putty.exe، بينما `DllProt` معطل.

متخلطش بين الأمرين:

- `enum`: قائمة الـ Protected Processes وPIDs.
- Policy Query: حالة الـ EPMs الخاصة بالـ Process.

## 4. Cortex Kernel Drivers
مش كل حماية Cortex بتحصل من خلال DLLs داخل Processes.

فيه حماية بتحتاج Kernel-level components، ودي بتشتغل عن طريق Cortex Kernel Drivers.

## driverquery.exe
[6 Most Useful Windows Command Prompt Commands - Tech Hyme](https://images.openai.com/static-rsc-4/jbtSBRD5FCT2PPpOODdWwnU_Q2pgp9QdscSOtjKHGeARxhEyW-QHwqk-sDTavQyHrWh5VuDt36_mADXbzhrWcNlX-fG4mi6381SHIB6ggkudULxhmaBcFHqvYF8UzEV-_kPd2QFCs1UjRwuyi9BepHgLCzJl2sXUOJga1pjnFqk?purpose=inline)

**driverquery.exe**

أمر Windows بيعرض الـ Drivers الموجودة في النظام.

تقدر تستخدمه لمشاهدة Cortex Kernel Drivers.

الـ Drivers دي مسؤولة عن مهام منخفضة المستوى مثل:

- إدارة Agent Policy Table في Registry.
- Injection and Preventions.
- Service Protection.
- File System Monitoring.

مثال تشغيل:

```txt
driverquery.exe
```

## Cytool Runtime Query
بالإضافة إلى `driverquery.exe`، تقدر تستخدم Cytool مع Runtime Query Options لعمل Quick Status Check لمكونات Cortex.

الفرق الأساسي:

| Tool | الاستخدام |
| --- | --- |
| `driverquery.exe` | عرض Kernel Drivers الموجودة |
| Cytool Runtime Query | فحص سريع لحالة مكونات Cortex Runtime |

أسماء الـ Drivers ووظائفها ممكن تتغير مع إصدارات Cortex، فلا تعتمد على أسماء ثابتة.

## 5. Exceptions and Exclusions
دي من أهم أجزاء الدرس في شغل الـ SOC، لأنك أحيانًا بتواجه تطبيق Business-critical بيتم منعه بسبب EPM، أو بتلاقي Issue متكرر بسبب نشاط معروف إنه Benign.

هنا لازم تفرق بين حاجتين:

- **EPM Exceptions:** بتغير سلوك الحماية نفسه.
- **Issue Exclusions:** بتغير ظهور الـ Issues في الـ Console، لكن مش بتغير سلوك الحماية على الـ Endpoint.

## A. EPM Exceptions
الـ EPM Exception عبارة عن Rule بتعمل Override للـ Default Prevention Behavior، وبتسمح بنشاط شرعي كان ممكن EPM يمنعه.

### إمتى نستخدمها؟
مثلاً عندك تطبيق داخلي خاص بالشركة بيستخدم تقنية معينة، وCortex بيمنعه بسبب False Positive.

بدل ما تعطل الحماية بالكامل، ممكن تعمل Exception محددة للتطبيق أو الـ Path أو الـ Signer.

### إيه اللي ممكن نحدد عليه Exception؟
- Processes
- Files
- Folders
- Signers
- URLs
- Paths

### Configuration
المسار:

`Settings > Exceptions Configuration > Disable Prevention Rules > + Add Rule`

بعد كده بتحدد:

1. Rule Name and Description.
2. Platform، مثل Windows.
3. Properties to Match.
4. الـ EPM Module اللي عايز تعطله.
5. Scope: Global أو Specific Exception Profiles.
6. تأكيد `I understand the risk`.
7. Create Rule.

### Exception Scope and Behavior
الـ Exception ممكن تعمل واحد من الآتي:

- تعطيل Module معين.
- تخطي تقييم الحماية لمسارات معينة.

لما الـ Exception تنطبق، الـ Prevention Action المحدد بيتخطى.

لكن خد بالك: **Issues ممكن تفضل تتولد** حتى مع وجود Exception، إلا لو فيه Issue Exclusion منفصل يمنع ظهورها.

**مثال SOC: Business Application**

**Before Exception**

Cortex detects a technique and blocks the legitimate application.

**After EPM Exception**

The specified EPM prevention action is skipped for matching activity.

الـ Issue ممكن تفضل تظهر في الـ Console حسب إعدادات الـ Issue Exclusions.

**نصيحة SOC:** متعملش Global Exception لمجرد إن Process واحد اتمنع. الأفضل تحدد Scope ضيق وتراجع الـ Process والـ Path والـ Signer قبل السماح.

## B. Issue Exclusions
الـ Issue Exclusion هدفها تقليل الـ Noise في Cortex Console.

يعني لو عندك Issue متكررة ومعروف إنها Benign، تقدر تمنع ظهورها في الـ Console أو Case Workflows.

لكن الفرق الجوهري:

**Issue Exclusion لا تعطل Detection أو Prevention على الـ Endpoint.**

الـ Agent يستمر في اكتشاف الـ Activity محليًا، لكن الـ Issues المطابقة للـ Exclusion لا يتم تخزينها أو عرضها في Management Interface.

### Configuration
تقدر تعمل Issue Exclusion بطريقتين:

- من داخل Case.
- من `Settings > Exception Configuration > Issue Exclusions`.

بعدها:

1. تختار Fields.
2. تحدد Field Values.
3. تختار Comparison Operators.
4. تستخدم Logical Operators.
5. تشوف جدول الـ Issues المطابقة للـ Conditions.
6. تضغط Next ثم Create.

الـ Table بيتغير مع كل Condition تضيفها، بحيث يعرض الـ Issues اللي هتتأثر بالـ Rule.

### Exclusion Scope and Behavior
بعد تطبيق الـ Rule:

- الـ Matching Issues يتم استبعادها من Search Results وCases.
- الـ Historical Issues تظهر باللون الرمادي.
- الـ Cases اللي تحتوي فقط على Excluded Issues يتم إغلاقها تلقائيًا بحالة `Resolved - False Positive`.
- الـ Agent يستمر في رفع الـ Issues محليًا.
- لكنها لا تُخزن ولا تظهر في Management Interface.

**Profiles, Policy Rules, and Optimization**

**Policy Management & Prevention Profiles**

## 1. Policy Management Page
المسار:

![image](assets/runtime-security-067.jpg)

`Inventory > Endpoints > Policy Management`

الصفحة دي فيها 3 أقسام رئيسية:

**Prevention**

إعدادات منع التهديدات مثل Malware وExploits.

**Extensions**

توسيع حماية الـ Endpoint وتقليل Attack Surface، مثل USB Device Control وHost Firewall.

**Settings**

إعدادات الإدارة، ومنها Device Management لإضافة Custom USB-connected Device Class.

### الفرق بينهم 
افترض إنك مسؤول عن Endpoint في الشركة:

- عايز تمنع Malware؟ تروح Prevention.
- عايز تتحكم في USB أو تضبط Host Firewall؟ تروح Extensions.
- عايز تضيف USB Device Class مخصص؟ تروح Settings > Device Management.

**Exam Tip:** USB Device Control وHost Firewall من أمثلة Extensions، بينما Custom USB-connected Device Class يتم إضافته من Settings > Device Management.

## 2. Prevention
المسار:

`Inventory > Endpoints > Policy Management > Prevention`

هنا تقدر تدير 3 عناصر رئيسية:

| Option | الوظيفة |
| --- | --- |
| Policy Rules | إنشاء وإدارة قواعد تطبيق الـ Profiles على Endpoints |
| Profiles | إنشاء وإدارة إعدادات الحماية |
| Global Exceptions | إعداد Exceptions على مستوى Global |

### افهم العلاقة بين الثلاثة
**Prevention Profile**

What protection settings should be used?

**Policy Rule**

Which endpoints should receive these settings?

**Endpoint**

Receives the assigned protection configuration.

مثال:

عندك Malware Profile بيحدد طريقة التعامل مع Malware، وPolicy Rule بتربط الـ Profile بمجموعة Endpoints معينة.

بالتالي:

- Profile = إعدادات الحماية.
- Policy Rule = تطبيق الإعدادات على الأجهزة المستهدفة.

## 3. Default Prevention Profiles
Cortex بيقدم Default Profile جاهز لكل Profile Type، علشان تقدر تبدأ حماية الـ Endpoints مباشرة.

### خصائص الـ Default Profile
- اسمه `Default`.
- لا يمكن تعديل اسمه.
- لا يمكن تحريره أو حذفه.
- يمكن عمل Clone منه.
- يتم تحديثه فقط عن طريق Palo Alto Networks Content Updates.

يعني لو عايز تعمل إعدادات مختلفة عن الـ Default، اعمل Clone وأنشئ Custom Profile.

### Custom Profiles
الـ Custom Profile تقدر تعدله وتحذفه حسب ارتباطه بالـ Policies:

| حالة الـ Custom Profile | Edit | Delete |
| --- | --- | --- |
| غير مرتبط بأي Policy | Yes | Yes |
| مرتبط بـ Policy Rule | Yes | No |

**احفظ النقطة دي:** ارتباط الـ Custom Profile بالـ Policy يمنع حذفه، لكنه لا يمنع تعديله.

## 4. Prevention Profile Types
عندك 5 أنواع أساسية من Prevention Profiles:

**1. Agent Settings**

إعدادات التشغيل العامة للـ Cortex Agent.

**2. Exploit**

إعدادات Exploit Protection Modules (EPMs) لمنع استغلال الثغرات.

**3. Malware**

إعدادات فحص الملفات وتحديد Verdicts والتعامل مع Malware.

**4. Restrictions**

إعدادات تقييد أماكن أو طرق تشغيل الملفات والـ Processes.

**5. Exceptions**

استثناءات تتحكم في سلوك الحماية لبعض الأنشطة أو العناصر المحددة.

مهم للامتحان

مش كل Profile Type متاح على كل Platform.

مثال الدرس: **Exploit Profiles غير متاحة على Android.**

### Agent Settings Profile بالتفصيل
النوع ده مسؤول عن الإعدادات العامة لطريقة تشغيل الـ Cortex Agent.

الأمثلة المذكورة في الدرس:

| Setting | المقصود |
| --- | --- |
| Log Space Limits | تحديد المساحة المخصصة للـ Logs على الـ Endpoint |
| Enhanced Endpoint Data (EED) | التحكم في جمع بيانات Endpoint إضافية |
| Supervisor Password | تعيين Supervisor Password جديد |

**فرق مهم:** Agent Settings مش هو Malware Profile ولا Exploit Profile؛ هو بيتحكم في إعدادات تشغيل الـ Agent نفسه.

## 5. Managing Prevention Profiles
المسار:

`Inventory > Endpoints > Policy Management > Prevention > Profiles`

من الصفحة دي تقدر:

- Add Profile
- Import Profile
- Export Profile

**Device Control and Device Exceptions**** **

## 1. Device Control – الفكرة الأساسية
بشكل افتراضي، Cortex بيسمح باستخدام الأجهزة الخارجية وعمليات الطباعة على أجهزة Windows وmacOS.

من خلال Device Control تقدر تتحكم في:

**Block USB Devices**

تمنع كل أنواع USB-supported devices على Endpoint Group معين.

![image](assets/runtime-security-068.jpg)

**Selectively Block USB Devices**

تمنع أنواع معينة من USB، مع السماح بأجهزة Vendor محددة.

**Temporarily Block Devices**

![image](assets/runtime-security-069.jpg)

تمنع نوع جهاز لفترة مؤقتة بدل ما يكون المنع دائم.

**Limit Printing**

![image](assets/runtime-security-070.jpg)

تتحكم في عمليات الطباعة إلى Local Printers أو Network Printers أو الطباعة إلى ملفات.

**Restrict Bluetooth Connections**

تمنع الاتصال بأجهزة Bluetooth Classic وخدمات Bluetooth Low Energy، وطبقًا للدرس الخاصية دي Windows only.

الصور توضيحية لواجهات وإعدادات Device Control، وقد تختلف عن شكل الـ Console حسب الإصدار.

## الفرق بين Block وSelective Block
خلينا نفترض إن عندك شركة فيها 200 Endpoint.

- **Block USB Devices:** تمنع كل أجهزة USB المدعومة على مجموعة أجهزة معينة.
- **Selective Block:** تمنع USB Storage مثل Flash Drives، لكن تسمح بأجهزة من Vendor محدد.
- **Temporary Block:** تمنع نوع معين مؤقتًا، مثل USB Storage، ثم تسمح باستخدامه مرة أخرى حسب الاستثناء أو السياسة المؤقتة.

.

## 2. Configuring a Device Configuration Profile
هنا بنتكلم عن إعداد Profile للتحكم في Print Jobs.

[Secure Endpoints with Palo Alto Networks - Palo Alto Networks](assets/automation-ext-007.jpg)

[paloaltonetworks.com](https://www.paloaltonetworks.com/cortex/endpoint-protection?utm_source=chatgpt.com)

**المسار داخل Cortex:**

`Inventory > Endpoints > Policy Management > Extensions > Profiles`

وبعد كده:

1. اضغط **Add Profile**.
2. اختار **Create New**.
3. حدد الـ Platform: Windows أو macOS أو Linux.
4. اختار **Device Configuration**.
5. اضغط Next.

### إعداد Print Jobs
الدرس بيطلب منك تعمل الآتي:

- شيل علامة الصح من **Use Default (Allow)**.
- اختار **Custom**.
- حدد أنواع Print Jobs اللي عايز تمنعها.

يعني بدل ما تستخدم الـ Default behavior اللي بيسمح بالطباعة، أنت بتحدد بنفسك إيه المسموح وإيه الممنوع.

**ملحوظة مهمة للامتحان:**

Printing to file غير مدعوم على macOS حسب الدرس.

## 3. Managing Device Control Violations
بعد تطبيق الـ Device Control Policy، لو Endpoint حاول يستخدم جهاز مخالف للسياسة، تقدر تتابع المخالفة من:

`Inventory > Endpoints > Device Control Violations`

[JOB - Cortex XDR query endpoint device control violations \| Cortex XSOAR](https://images.openai.com/static-rsc-4/6YNvLTw3UVS4-blUoXqba23k08BFSZk2TYAXvuyBnvkb0S1R8_NC7frnjOkU8PvEPOD59cn0flzryMu0ay4RqEi2DhGjckFRtrD3-ve_QA4xrVnbIbT3vybawFISRU0Qvs1RrFOxw3wsf_SSbPWWpukhUpLRNTgbXvqMQMIbhrE?purpose=inline)

[xsoar.pan.dev](https://xsoar.pan.dev/docs/reference/playbooks/job---cortex-xdr-query-endpoint-device-control-violations?utm_source=chatgpt.com)

الصفحة دي بتساعدك تتابع محاولات استخدام الأجهزة المخالفة.

### Show More
لما تضغط **Show More**، هتقدر تشوف تفاصيل أكتر عن الـ Violation.

كـ SOC Analyst، المعلومات دي مهمة عشان تعرف:

- أنهي Endpoint حصل عليه الـ Violation؟
- نوع الجهاز المخالف؟
- إيه تفاصيل محاولة الاستخدام؟
- هل الجهاز ده محتاج استثناء معتمد؟

### مثال عملي
موظف حاول يوصل USB Flash Drive على جهاز الشركة، لكن الـ Policy مانعة USB Storage.

Cortex يسجل Device Control Violation، وأنت تراجع المخالفة وتحدد هل المحاولة مخالفة فعلًا ولا الموظف بيستخدم جهاز معتمد محتاج Exception.

## 4. Device Exceptions
دي من أهم نقاط الدرس.

**Device Exception** معناها إنك تعمل استثناء لجهاز معين من القيود العامة الموجودة في Device Control.

يعني عندك Policy بتمنع USB Devices، لكن عندك USB خاص بالـ IT Department لازم يفضل مسموح.

بدل ما تلغي الـ Policy كلها، تعمل Exception للجهاز المسموح.

![image](assets/runtime-security-071.jpg)

## أنواع Device Exceptions
حسب الدرس، تقدر تضيف:

- **Permanent Exception:** استثناء دائم.
- **Temporary Exception:** استثناء مؤقت.
- **Profile Exception:** استثناء مرتبط بـ Profile.

وتقدر تضيف الاستثناء مباشرة من صفحة Device Control Violations عن طريق Right-click على الـ Row الخاص بالجهاز.

## Device Exception Identifiers
الدرس بيشرح 5 حقول مهمة:

| Field | معناه |
| --- | --- |
| Type | نوع الجهاز – Windows only |
| Permission | صلاحيات Disk Drives |
| Vendor | الشركة المصنعة |
| Product | موديل أو منتج الجهاز |
| Serial Number | الرقم التسلسلي للجهاز |

### نفهم كل واحدة بمثال
**1. Type (Windows only)**

بتحدد نوع الجهاز اللي هتضيفه للـ Allow List.

**2. Permission (Disk Drives only)**

بتحدد صلاحيات التعامل مع Disk Drive:

- Read Only: يقدر يقرأ الملفات، لكن مش يكتب عليها.
- Read/Write: يقدر يقرأ ويكتب.

مهم للامتحان

**3. Vendor**

الشركة المصنعة للجهاز، وتقدر تختارها من القائمة أو تدخل Vendor ID بصيغة Hexadecimal.

**4. Product**

تحدد منتج معين من نفس الشركة، وده Optional.

**5. Serial Number**

تحدد جهاز بعينه عن طريق الرقم التسلسلي، وده برضه Optional.

### الفرق بين Vendor وProduct وSerial Number
خلينا نفترض إن عندك USB من شركة معينة:

- Vendor ID: يحدد الشركة المصنعة.
- Product ID: يحدد نوع المنتج.
- Serial Number: يحدد نسخة الجهاز نفسها.

كل ما تحدد Identifier أكثر، تقدر تعمل استثناء أكثر دقة لجهاز معين بدل السماح بأجهزة الشركة كلها.

## 5. Bluetooth Device Control
الجزء ده بيتكلم عن التحكم في أجهزة Bluetooth بدل ما تسمح لكل الأجهزة بالاتصال بالـ Endpoint.

الدرس بيقسم Bluetooth إلى نوعين:

**Bluetooth Classic**

زي السماعات والكيبورد والماوس التقليدي.

**Bluetooth Low Energy (BLE)**

زي بعض الـ Sensors والـ Smart Devices والـ Beacons.

الهدف إنك تتحكم في الأجهزة والخدمات المسموح لها بالاتصال، بدل السماح الافتراضي لكل الأجهزة.

## Bluetooth Control Features
### 1. Granular Control
تقدر تعمل Rules منفصلة لأنواع مختلفة من Bluetooth Devices.

مثال:

- تسمح بالـ Keyboard.
- تمنع Bluetooth File Transfer.
- تمنع أجهزة معينة غير معتمدة.

### 2. Enhanced Security
تقليل احتمالية اتصال أجهزة غير موثوقة بالـ Endpoint، وبالتالي تقليل فرص الوصول غير المصرح به أو تسريب البيانات.

### 3. Customizable Exceptions
حتى لو عامل Block عام لأجهزة Bluetooth، تقدر تعمل Exception لأجهزة أو Services محددة.

## Benefits
| Benefit | الفائدة |
| --- | --- |
| Reduced Vulnerability | تقليل احتمالية استغلال الاتصال بأجهزة غير مصرح بها |
| Data Protection | تقليل مخاطر تسريب البيانات من خلال Bluetooth |

## Core Features
| Feature | الوظيفة |
| --- | --- |
| Granular Block Configuration | منع أنواع محددة من الأجهزة أو الخدمات |
| Violation Reporting | تسجيل محاولات الاتصال المخالفة وعرض تفاصيلها |

## 6. Create a Bluetooth Device Control Profile
المسار اللي ظهر في الجزء المرسل من الدرس:

![image](assets/runtime-security-072.jpg)

`Inventory > Endpoints > Policy Management > Extensions > Profiles`

بعدها:

1. اضغط **+ Add Profile**.
2. اختار **Create New**.

**PolicyRules**

## 1. Policy Rules Overview
## يعني إيه Policy Rule؟
الـ Policy Rule عبارة عن مجموعة إعدادات بتربط Profiles معينة بمجموعة Endpoints.

كل Policy Rule بيتكون من 3 Components:

![image](assets/runtime-security-073.jpg)

### Components of a Policy Rule
| Component | الوظيفة |
| --- | --- |
| Unique Rule Name | اسم مميز للـ Policy Rule |
| Targeted Endpoints | الأجهزة اللي هتطبق عليها الـ Rule |
| Profiles | مجموعة Profiles اللي هتتطبق على الأجهزة |

خلينا نربط ده بالـ Profiles الخمسة اللي اتكلمنا عنهم:

| Profile | مسؤول عن إيه؟ |
| --- | --- |
| Exploit | الحماية من Exploitation Techniques |
| Malware | فحص الملفات واكتشاف Malware |
| Restrictions | تقييد أماكن وطرق تشغيل الملفات |
| Agent Settings | إعدادات الـ Cortex Agent |
| Exceptions | الاستثناءات الخاصة بالحماية |

**مثال عملي:**

عندك شركة فيها:

- 50 جهاز للـ IT.
- 100 جهاز للـ Finance.
- 150 جهاز للـ HR.

ممكن تعمل Policy Rule مختلفة لكل Department، بحيث كل مجموعة أجهزة تاخد Profiles مناسبة لاحتياجاتها.

مثلاً Finance ممكن يحتاج Restrictions أكثر صرامة بسبب حساسية البيانات المالية.

## 2. Rule Order – ترتيب الـ Policy Rules
دي نقطة مهمة جدًا.

لب Cortex بيستخدم ترتيب الـ Policy Rules علشان يحدد الـ Rule اللي هتطبق على الـ Endpoint.

![image](assets/runtime-security-074.jpg)

تخيل عندك Rules بالشكل ده:

![image](assets/runtime-security-075.jpg)

الفكرة إن الـ Default Policy Rule موجودة في آخر القائمة، وبالتالي بتشتغل كـ Catch-all Rule.

لو Endpoint لم يطابق أي Rule مخصصة قبله، هينطبق عليه الـ Default Rule.

## 3. Default Policy Rules
Cortex بيوفر Default Policy Rule تلقائيًا لكل Platform مسجل عليه Endpoints.

أمثلة:

- Windows Default
- macOS Default
- Linux Default

## خصائص Default Policy Rule
1. اسمها بيكون بالشكل: `<Platform> Default`.
2. موجودة في نهاية قائمة الـ Rules الخاصة بالـ Platform.
3. الـ Target بتاعها هو `Any`.
4. لا يمكن إعادة ترتيبها.
5. لا يمكن حذفها.
6. تقدر تعمل منها Clone وتعدل الـ Profiles الموجودة في النسخة.

![image](assets/runtime-security-076.jpg)

### يعني إيه Target = Any؟
يعني أي Endpoint من الـ Platform المحدد يطابق الشرط.

مثلاً:

لو عندك Windows Default وTarget = Any، أي Windows Endpoint مش مطابق لقاعدة سابقة هيقع تحت الـ Default Rule.

**نقطة امتحان مهمة:**

Default Policy Rule تعتبر Catch-all Rule؛ لأن Target = Any، وبتكون في آخر Rule List.

## ليه Cortex مش بيسمح بحذفها؟
لأنها بتضمن وجود Policy لكل Endpoint مسجل، حتى لو الـ Administrator لسه معملش Custom Policy للجهاز ده.

## 4. Creating Policy Rules
دلوقتي هننشئ Policy Rule جديدة.

![image](assets/runtime-security-077.jpg)

**المسار:**

`Inventory > Endpoints > Policy Management > Prevention > Policy Rules`

بعدها:

1. اضغط **+ Add Policy**.
2. اختار **Create New**.
3. هيفتح معاك Wizard مكون من 3 Steps.

الدرس اللي بعته شرح أول Step فقط بالتفصيل، فهنلتزم بالمعلومات الموجودة فيه.

## Step 1: General
![image](assets/runtime-security-078.jpg)

في الـ General هتحدد:

- Policy Name
- Platform
- Profiles لكل Profile Type

### Policy Name
بتحدد اسم واضح ومميز للـ Policy.

مثلاً:

`Finance-Windows-Policy`

### Platform
بتختار الـ Operating System اللي الـ Policy هتطبق عليه:

- Windows
- macOS
- Linux

### Profiles Selection
بعد تحديد الـ Platform، الـ Dialog Box هيعرض الـ Profiles المتاحة للـ Platform المختار فقط.

ودي نقطة مهمة جدًا.

يعني لو اخترت Windows، مش هتظهرلك Profiles الخاصة بمنصات تانية.

### اختيار الخمسة Profiles
لو بتعمل Windows Policy، لازم تختار Profile لكل نوع:

| Profile Type | مثال للاختيار |
| --- | --- |
| Exploit | Windows Exploit Profile |
| Malware | Windows Malware Profile |
| Restrictions | Windows Restrictions Profile |
| Agent Settings | Windows Agent Settings Profile |
| Exceptions | Windows Exceptions Profile |

تقدر تستخدم Default Profile في أي نوع مش عايز تغير إعداداته.

بعد ما تدخل كل البيانات المطلوبة تضغط **Next**.

**مثال عملي:**

أنت عايز تعمل Policy لأجهزة Finance:

- Exploit: Custom Profile بحماية مشددة.
- Malware: Custom Profile.
- Restrictions: Custom Profile يمنع تشغيل ملفات من أماكن غير موثوقة.
- Agent Settings: Default Profile.
- Exceptions: Default Profile.

كده أنت عملت Policy بتجمع Custom وDefault Profiles في نفس القاعدة.

## 5. Endpoint Policy Tuning
## يعني إيه Policy Tuning؟
هو عملية مراجعة وتعديل إعدادات الـ Endpoint Policies علشان تحقق توازن بين:

- Security
- Usability
- Performance
- Operational Requirements

بمعنى إنك مش عايز الحماية تكون ضعيفة، وفي نفس الوقت مش عايزها تمنع شغل الموظفين الطبيعي.

![image](assets/runtime-security-079.jpg)

## Endpoint Policy Tuning Goal
الهدف الأساسي هو إن الـ Policies تتوافق مع:

1. Security Requirements: متطلبات الحماية الخاصة بالشركة.
2. Threat Landscape: التهديدات اللي بتواجه الشركة.
3. Operational Needs: احتياجات التشغيل اليومية.

### مثال SOC عملي
تخيل إن Malware Profile عندك بيعمل Block لبرنامج داخلي خاص بالشركة.

الـ SOC بدأ يستقبل Issues متكررة بسبب البرنامج ده.

هل الحل إننا نوقف Malware Protection بالكامل؟

طبعًا لا.

الخطوات الأفضل:

1. Investigate الـ Issue.
2. تتأكد إن البرنامج Legitimate.
3. تحدد سبب الـ Detection.
4. تراجع الـ Profile Configuration.
5. تعمل Exception محدد لو ثبت إن النشاط آمن.
6. تتابع هل الـ False Positives قلت ولا لأ.

وده اسمه Policy Tuning.

## Endpoint Policy Tuning Importance
| الفائدة | التأثير |
| --- | --- |
| Improve Threat Detection | تحسين دقة اكتشاف التهديدات |
| Reduce False Positives | تقليل التنبيهات الخاطئة |
| Better Case Response | تحسين كفاءة التحقيق والاستجابة |
| Resource Optimization | استخدام موارد الشركة بكفاءة |
| Balance Security & Usability | تحقيق توازن بين الحماية وسهولة الاستخدام |

### الفرق بين Policy Tuning وDisabling Protection
- **Policy Tuning:** تعديل دقيق للسياسة لتحقيق أفضل حماية بأقل تأثير على العمل.
- **Disabling Protection:** إيقاف آلية حماية، وده ممكن يخلق Security Gap.

Agent Settings Profiles

## 1. Agent Settings Profiles Overview
## يعني إيه Agent Settings Profile؟
هو Profile بيحتوي على إعدادات بتتحكم في سلوك الـ Cortex XDR Agent على الـ Endpoint.

الدرس بيسميها **Indirect Security Settings**؛ لأنها بتأثر على تشغيل الـ Agent وطريقة جمع البيانات والاتصال والحماية، مش بالضرورة بتحدد قواعد اكتشاف الـ Malware نفسها.

![image](assets/runtime-security-080.jpg)

### Supported Platforms
الـ Agent Settings Profile متاح على خمس منصات:

- Windows
- macOS
- iOS
- Linux
- Android

لكن مش كل الإعدادات موجودة على كل Platform.

مثال مهم من الدرس:

| Setting | Platform Availability |
| --- | --- |
| Uninstall Password | غير متاح في Linux Agent Settings Profile |
| Upload Using Cellular Data | متاح فقط على Android |

**Exam Tip:** وجود Agent Settings Profile على Platform معين مش معناه إن كل الـ Settings هتكون متاحة عليه.

## 2. Agent Settings for Windows Endpoints
Windows عنده أكبر مجموعة إعدادات في Agent Settings Profile.

خلينا نفهم كل Setting حسب وظيفتها، ونربطها بمواقف ممكن تقابلها في SOC.

## Windows Agent Settings – شرح الإعدادات
![image](assets/runtime-security-081.jpg)

هنقسم الإعدادات لمجموعات علشان يسهل فهمها وحفظها:

### A. Identity, Disk & User Interface
| Setting | وظيفتها |
| --- | --- |
| General Information | إدخال معلومات عامة زي اسم الـ Profile |
| Identity Security Policy Settings | تفعيل خصائص اكتشاف كلمات المرور الضعيفة أو المخترقة |
| Disk Space | تحديد الحد الأقصى لمساحة القرص المستخدمة في Agent Logs |
| User Interface | التحكم في Notifications، وإمكانية الوصول إلى Agent Console، وإظهار أو إخفاء Tray Icon |

**مثال SOC:**

لو عندك أجهزة موظفين عاديين ومش عايزهم يغيروا إعدادات الـ Agent من الواجهة المحلية، تقدر تتحكم في إتاحة الـ Agent Console من User Interface Settings.

وخلي بالك: إخفاء الـ Tray Icon مش معناه إن الـ Agent اتوقف؛ ده تحكم في ظهور الواجهة فقط.

### B. Agent Protection & Uninstallation
| Setting | وظيفتها |
| --- | --- |
| Agent Security | حماية مكونات Cortex Agent من التعديل أو العبث |
| Uninstall Password | تحديد كلمة مرور إزالة الـ Agent، وتُعرف أيضًا باسم Supervisor Password |

الفرق بينهم:

- **Agent Security:** حماية الـ Agent من Tampering.
- **Uninstall Password:** التحكم في إزالة الـ Agent باستخدام كلمة مرور.

### C. Windows Integration & Diagnostic Data
| Setting | وظيفتها |
| --- | --- |
| Windows Security Center Integration | تسجيل Cortex XDR كمنتج Antivirus رسمي داخل Windows Security Center |
| Issues Data | تفعيل الإنشاء التلقائي لملف Issues Data Dump |

**مثال:** لو محتاج تجمع بيانات إضافية لتحليل مشكلة مرتبطة بالـ Agent، إعداد Issues Data بيساعد في إنشاء ملف بيانات خاص بالـ Issues.

### D. Licensing & Cloud
| Setting | وظيفتها |
| --- | --- |
| XDR Pro Endpoints | تفعيل إمكانيات Cortex XDR Pro للـ Endpoints الموجودة في نطاق الـ Profile |
| XDR Cloud | إعداد الـ Agents الموجودة على Hosts تعمل على Cloud Platforms |

هنشرح XDR Pro بالتفصيل بعد شوية لأنه جزء مهم.

### E. Response & Backup
| Setting | وظيفتها |
| --- | --- |
| Response Actions | إعداد Parameters إضافية لعملية Isolate Endpoint |
| Backup Management | تفعيل وإدارة Shadowcopy Backup |

**مثال SOC:**

لما تعمل Isolate Endpoint لجهاز مشتبه فيه، إعدادات Response Actions ممكن تتحكم في Parameters إضافية لعملية العزل.

أما Shadowcopy Backup فمرتبط بإدارة النسخ الاحتياطية باستخدام Shadow Copy.

### F. Content & Agent Upgrade
دي مجموعة مهمة جدًا في إدارة الـ Agents:

| Setting | وظيفتها |
| --- | --- |
| Content Configuration | تحديد طريقة حصول الـ Agent على Content Updates |
| Agent Upgrade | إعداد Auto Upgrade Scheduler وعدد عمليات التحديث المتوازية |
| Download Source | تحديد مصدر تنزيل Agent Upgrades وContent Updates |

#### Content Configuration
بتتحكم في طريقة حصول الـ Agents على الـ Content Updates من Palo Alto Networks.

وفيها خاصية مهمة اسمها **Content Staging**.

معناها إنك تقدر تنزل Staging Content على مجموعة Test Endpoints قبل ما يتم نشره على Production.

مثال:

1. تنزل التحديث على مجموعة أجهزة اختبار.
2. تراقب هل فيه مشاكل أو تأثير على التشغيل.
3. بعد التحقق، يتم تقييم نشر التحديث على بيئة Production.

الفكرة هنا هي تقليل مخاطر نشر تحديث جديد على كل أجهزة الشركة مرة واحدة.

#### Agent Upgrade
بتتحكم في:

- Auto Upgrade Scheduler.
- Number of Parallel Agent Upgrades.

**ليه Number of Parallel Upgrades مهم؟**

تخيل عندك 1000 Endpoint، ولو كل الأجهزة بدأت تعمل Upgrade في نفس الوقت، ده ممكن يسبب ضغط كبير على الشبكة.

لذلك تقدر تتحكم في عدد الأجهزة اللي بتعمل Upgrade بالتوازي للمساعدة في الحفاظ على Bandwidth.

#### Download Source
بتحدد مصدر تحميل:

- Agent Upgrades.
- Content Updates.

خلي بالك من الفرق:

- Content Configuration: طريقة وإدارة تحديثات المحتوى.
- Agent Upgrade: جدولة تحديث برنامج الـ Agent نفسه.
- Download Source: منين الـ Agent هيحمّل التحديثات.

### G. Network & Communication
![image](assets/runtime-security-082.jpg)

| Setting | وظيفتها |
| --- | --- |
| Network Location Configuration | تحديد طريقة معرفة الـ Agent لموقعه داخل الشبكة الداخلية |
| Agent Proxy Settings | تحديد هل الـ Agent يستخدم Proxy للاتصال بـ Cortex Server |
| Agent Certificates | فرض استخدام Root CA Certificate المقدمة من Cortex بدل الاعتماد على الشهادات الموجودة على الجهاز |

#### Network Location Configuration
الهدف منها تفعيل وتحديد الطريقة اللي الـ Agent هيستخدمها لمعرفة هل هو موجود في Internal Network Location.

#### Agent Proxy Settings
بتحدد هل الـ Agent هيتصل بالـ Cortex Server عن طريق Proxy.

تحذير مهم

الدرس بيحذر إن استخدام الخاصية دي ممكن يؤدي إلى فقدان Agent Connectivity لو إعدادات الـ Proxy غير صحيحة.

مثال: لو حددت Proxy Server غير متاح، ممكن الـ Agent يفقد الاتصال بالـ Cortex Server.

#### Agent Certificates
بتزود حماية الاتصال عن طريق فرض استخدام Root Certificate Authority المقدمة من Cortex بدل الاعتماد على الـ Local Machine Certificate Store.

### H. Metrics & Data Collection
| Setting | وظيفتها |
| --- | --- |
| IT Metrics | التحكم في جمع بيانات IT Metrics |
| Data Generation Providers | تعطيل مصادر معينة من مصادر توليد البيانات |

**نقطة أمنية مهمة جدًا:**

الدرس بيحذر إن تعطيل Data Generation Providers ممكن يؤثر على Security Coverage للـ Endpoints.

يعني لو عطلت مصدر بيانات معين، ممكن تقلل المعلومات المتاحة للـ Detection أو Investigation.

متتعاملش مع الإعداد ده على إنه مجرد تقليل Logs؛ لازم تفهم تأثيره على الحماية الأول.

## 3. Agent Security – Tampering Protection
ده من أهم أجزاء الدرس.

**XDR Agent Tampering Protection** وظيفته حماية مكونات Cortex XDR Agent من محاولات التعديل أو الإيقاف أو العبث غير المصرح به.

[Palo Alto Networks Cortex XDR Anti-Tampering Bypass](https://images.openai.com/static-rsc-4/FtmSLjKwP3CEju8bgeJVMjObSo1U4O6IEXjOXMPr9UtUPS2CKbCEqgRtJgXSNWOhQoM7d-sXYi2wBgFs1bJVHAFncABZSN5wPbN3oIryUeZd3e_9_StIW0a_xBtMR9-FiM83lvLFWW2Wc44qSmEKZ1QvaqqaaiuVvMY-t-b65UU?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/palo-alto-networks-cortex-xdr-anti-tampering-bypass-yoav-yehudai-g9oxf?utm_source=chatgpt.com)

## Primary Setting
أول اختيار أساسي هو:

**XDR Agent Tampering Protection**

لو فعلته، تقدر تتحكم في خمس أنواع من الحماية.

لكن لو عطلت الاختيار الأساسي، كل الاختيارات الموجودة تحته هتكون Dimmed، يعني غير قابلة للتعديل.

**XDR Agent Tampering Protection**

Primary Protection

Enabled

**Service Protection**

حماية خدمة Cortex XDR

**Process Protection**

حماية عمليات ومكونات الـ Agent

**File Protection**

حماية ملفات الـ Agent

**Registry Protection**

حماية Registry Keys and Values

**Pipe Protection**

حماية Pipe-based IPC

## الخمس أنواع بالتفصيل
### 1. Service Protection
بيحمي خدمة الـ Agent المسماة:

`Cortex XDR`

من محاولات التعديل أو الإيقاف غير المصرح بها.

### 2. Process Protection
بيحمي عمليات ومكونات الـ Agent، ومنها:

- `Cyserver.exe`
- `Cytray.exe`
- `CyveraConsole.exe`

### 3. File Protection
بيحمي ملفات الـ Agent الموجودة في مسارات التثبيت والبيانات:

```txt
%PROGRAMFILES%\Palo Alto Networks\Traps

%PROGRAMDATA%\Cyvera
```

### 4. Registry Protection
بيحمي Registry Keys and Values الخاصة بالـ Agent في:

```txt
HKLM\SYSTEM\Cyvera
```

### 5. Pipe Protection
بيحمي آلية التواصل بين العمليات باستخدام:

**Pipe-based Inter-Process Communication (IPC)**

بمعنى إنه بيحمي وسيلة التواصل الداخلية بين مكونات الـ Agent من محاولات العبث.

## مثال SOC عملي
افترض إن Malware حاول:

- إيقاف خدمة Cortex XDR.
- تعديل ملفات الـ Agent.
- تغيير Registry Keys الخاصة بالـ Agent.

هنا Agent Tampering Protection بيوفر طبقات حماية للمكونات دي حسب الخيارات المفعلة.

**احفظ الخمسة بالترتيب:**

Service → Process → File → Registry → Pipe.

## 4. XDR Pro Endpoints
الجزء ده مهم لأنه بيربط بين Agent Settings Profile وبين إمكانيات الـ License.

Cortex بيسمح لك تحدد من خلال الـ Agent Settings Profiles أنهي Endpoints تحصل على إمكانيات Pro وأنهي Endpoints تشتغل بإمكانيات Prevent.

[Cortex XDRによる検出&レスポンス - Palo Alto Networks](https://images.openai.com/static-rsc-4/IYQkde4nWymZ4x-JqPnVXEqeoeslaA9UGAoG51G1Y_VblPoV1AhIDZrWYNPUdPy5PLAMfmxaAeQ-rSeKSXIMelxusqilcTSZ6pq6ysorUBiTP51cv7lywXvoCkPZyoJ-FJ94HkjUuNTxmj4YWg2xT0hxwtx8HxIK2yTjWVVCZxE?purpose=inline)

[paloaltonetworks.jp](https://www.paloaltonetworks.jp/cortex/cortex-xdr?utm_source=chatgpt.com)

## XDR Pro Endpoints Capabilities
الاختيار الأساسي اسمه:

**XDR Pro Endpoints Capabilities**

- Disabled by default.
- لما تفعّله، تقدر تحدد إمكانيات Pro الإضافية للـ Endpoints الموجودة في نطاق الـ Profile.

بعد التفعيل، بتظهر اختيارات إضافية، منها:

### 1. Monitor and Collect Enhanced Endpoint Data (EED)
معناه تفعيل مراقبة وجمع Enhanced Endpoint Data.

الـ EED بيوفر بيانات Endpoint إضافية تساعد في الـ Investigation والـ Detection.

وده مهم في شغل SOC لأن جودة وكمية البيانات المتاحة بتأثر على قدرتك في تحليل نشاط الجهاز.

### 2. Enable Host Insight Capabilities
بيفعّل إمكانيات Host Insights.

الهدف منها توفير معلومات إضافية عن الـ Endpoint تساعد في فهم حالته ومكوناته.

**مثال عملي:**

عندك 20 جهاز في فريق Security Operations محتاجين إمكانيات XDR Pro، لكن باقي الأجهزة هتفضل على Prevent.

تقدر تستخدم Agent Settings Profiles لتحديد الـ Endpoints اللي هتكتسب إمكانيات Pro، بشرط توفر الترخيص المناسب.

Exam Tip

السؤال المهم هنا: هل XDR Pro Endpoints Capabilities مفعلة افتراضيًا؟

الإجابة: **No, disabled by default.**

## 5. Global Versus Profile Agent Settings
دي من أهم نقاط الدرس؛ لأن فيه نوعين من Agent Settings.

![image](assets/runtime-security-083.jpg)

## أولًا: Profile Agent Settings
دي الإعدادات اللي بتكون داخل Agent Settings Profile، وبتتطبق على الـ Endpoints المستهدفة من خلال Policy Rule.

يعني تقدر تعمل Profiles مختلفة لأنظمة أو مجموعات Endpoints مختلفة.

مثال:

- Windows Finance Profile.
- Windows IT Profile.
- Linux Servers Profile.

كل واحد ممكن يكون له إعدادات مختلفة حسب احتياجه.

## ثانيًا: Global Agent Settings
المسار:

`Settings > Configurations > General > Agent Configuration`

الـ Global Agent Settings في الدرس بتغطي 3 Areas أساسية:

### 1. Global Uninstall Password
بتحدد Default Uninstall Password لجميع الـ Agents في النظام.

الفرق بينها وبين Uninstall Password داخل Profile:

| Profile Uninstall Password | Global Uninstall Password |
| --- | --- |
| موجودة داخل Agent Settings Profile | موجودة في Global Agent Configuration |
| مرتبطة بالـ Profile | إعداد Global للنظام |
| بتتبع نطاق الـ Policy/Profile | Default Password لجميع الـ Agents حسب وصف الدرس |

### 2. Content Management
بتتحكم في:

- Palo Alto Networks Content Update Cadence.
- Bandwidth Allocation داخل المؤسسة.

يعني تقدر تنظم مواعيد تحديث المحتوى وتوزيع استهلاك الـ Bandwidth على مستوى المؤسسة.

### 3. Agent Upgrade
بتتحكم في:

- Agent Upgrade Scheduler.
- Number of Parallel Agent Upgrades.

**Restrictions and Tuning and Optimization**

## الجزء الأول: Restrictions Profiles
## 1. Restrictions Profile Overview
الـ Restrictions Profile بيقلل الـ Attack Surface عن طريق التحكم في:

- Where files can execute: مكان تشغيل الملفات.
- How files can execute: طريقة تشغيل الملفات.

![image](assets/runtime-security-084.jpg)

### مثال عملي
تخيل إن Malware وصل لجهاز موظف واتحفظ في المسار:

```txt
C:\Users\User\AppData\Local\Temp\malware.exe
```

حتى لو الملف لسه مش معروف إنه Malware، تقدر تستخدم Restrictions Profile لمنع تشغيل الملفات من Windows Temp Folder.

كمان ممكن تمنع تشغيل ملفات من USB Drive، أو تمنع أنواع ملفات معينة من التشغيل من أماكن محددة.

**الهدف:** منع طرق تشغيل شائعة بيستغلها المهاجمون، حتى لو الملف نفسه لم يتم تصنيفه كـ Malware.

## 2. أنواع Restrictions Profile Options
الدرس بيعرض ستة اختيارات:

**1. Executable Files**

![image](assets/runtime-security-085.jpg)

التحكم في تشغيل الملفات من Hard Drives، باستخدام Block List للمسارات والملفات.

**2. Network Location Files**

![image](assets/runtime-security-086.jpg)

التحكم في تشغيل الملفات الموجودة على Network Locations.

**3. Removable Media Files**

التحكم في تشغيل الملفات من Removable Media زي USB Drives.

**4. Optical Drive Files**

التحكم في تشغيل الملفات من Optical Drives زي CD/DVD.

[Using Cortex XDR to Block Software Installations \| Palo Alto Networks](https://images.openai.com/static-rsc-4/IHOIEh_BhqPaC5ubUh2knU6xZuFEwjOLALAhA5dEKAx-PkV3O0DFz4FnW5vMg8JsJh8IgvnSKkdjLuCc6PFwoXt5suaPpgnV8gJNVsy9fOIBjemvFF9onE0U1WoZ_BQukns7s4aElovjB64HTmm06X3N2e7ZDj_3dHJz8vmKxhM?purpose=inline)

**5. Custom Prevention Rules**

![image](assets/runtime-security-087.jpg)

إنشاء قواعد منع مخصصة. متاحة على Windows وmacOS وLinux تحت Pro Type Licenses.

[Using Cortex XDR to Block Software Installations \| Palo Alto Networks](https://images.openai.com/static-rsc-4/IHOIEh_BhqPaC5ubUh2knU6xZuFEwjOLALAhA5dEKAx-PkV3O0DFz4FnW5vMg8JsJh8IgvnSKkdjLuCc6PFwoXt5suaPpgnV8gJNVsy9fOIBjemvFF9onE0U1WoZ_BQukns7s4aElovjB64HTmm06X3N2e7ZDj_3dHJz8vmKxhM?purpose=inline)

**6. Custom Indicator Prevention Rules**

مذكورة ضمن اختيارات الـ Profile في الدرس، لكن المحتوى المرسل لم يشرح تفاصيل إعدادها.

مهم للامتحان

الـ Executable Files وNetwork Location Files وRemovable Media Files وOptical Drive Files متاحة على **Windows فقط**.

أما Custom Prevention Rules فمتاحة على Windows وmacOS وLinux، تحت Pro Type Licenses.

## 3. Restrictions on Executable Files for Hard Drives
هنا بنركز على Executable Files.

الـ Agent يقدر يتحكم في تشغيل الملفات من مسارات محددة على Hard Drives، عن طريق تحديد الملفات أو المجلدات في الـ Block List.

### Action Mode
الـ Action Mode بيحدد Cortex هيتصرف إزاي لما المستخدم يحاول يشغّل ملف من مكان موجود في الـ Block List.

عندنا أربع Modes:

| Action Mode | Execution | User Notification | Report to Cortex |
| --- | --- | --- | --- |
| Block | Block | Yes | Yes |
| Notify | Allow | Yes | Yes |
| Report | Allow | No | Yes |
| Disabled | Allow | No | No |

خلينا نفهم كل واحدة.

### A. Block
Prevention

- يمنع تشغيل الملف.
- يظهر Notification للمستخدم.
- يرسل Report إلى Cortex.

مثال: المستخدم حاول يشغّل EXE من Windows Temp، والـ Policy مضبوطة على Block.

النتيجة: الملف مش هيشتغل، والمستخدم هيتبلغ، والحدث هيوصل للـ Console.

### B. Notify
Allow with Notification

- يسمح بتشغيل الملف.
- يظهر Notification للمستخدم.
- يرسل Report إلى Cortex.

يعني ده مش Blocking؛ ده Monitoring مع تنبيه المستخدم.

مثال: الشركة عايزة تختبر تأثير منع تشغيل ملفات من مجلد معين، لكن لسه مش مستعدة تمنع التشغيل فعليًا.

### C. Report
Silent Monitoring

- يسمح بتشغيل الملف.
- لا يظهر Notification للمستخدم.
- يرسل Report إلى Cortex.

مفيد لو عايز تراقب سلوك المستخدمين بدون ما تعطل شغلهم أو تظهر لهم تنبيهات.

### D. Disabled
Module Disabled

- يسمح بتشغيل الملف.
- لا يظهر Notification.
- لا يرسل Report.
- لا يقوم بتحليل محاولات التشغيل من المواقع المقيدة.

يعني الموديول نفسه مش بيطبق الحماية أو التسجيل في السيناريو ده.

### احفظ الفرق ده
**Action Mode Cheat Sheet**

**Block**

Prevent + Notify + Report

**Notify**

Allow + Notify + Report

**Report**

Allow + Report

**Disabled**

Allow + No Report

**سؤال متوقع:** Which Action Mode allows execution, notifies the user, and reports the event to Cortex?

الإجابة: **Notify**.

## 4. Restrictions on Executable Files for Other Drives
الدرس بينقلنا لثلاثة أنواع تانية:

- Network Location Files
- Removable Media Files
- Optical Drive Files

![image](assets/runtime-security-088.jpg)

الثلاثة دول بيستخدموا نفس مجموعة الإعدادات:

1. Action Mode
2. Use Default
3. Files/Folders in Allow List

### الفرق الأساسي عن Hard Drives
في Executable Files الخاصة بالـ Hard Drives، الدرس بيتكلم عن Block List.

لكن في الثلاثة أنواع دول، مفيش Block List؛ فيه **Allow List فقط**.

يعني القاعدة بتطبق على كل الملفات والمجلدات الموجودة على الـ Drive، باستثناء العناصر الموجودة في الـ Allow List.

### مثال عملي: USB Drive
افترض إن الشركة عايزة تمنع تشغيل أي EXE من USB.

ممكن تستخدم:

- Removable Media Files.
- Action Mode = Block.
- Allow List فيها الملفات أو المجلدات المسموح تشغيلها.

النتيجة:

- الملفات الموجودة على USB بتخضع للمنع.
- العناصر الموجودة في Allow List بتكون مستثناة من المنع.

### فين أعدل Allow List؟
المسار:

`Settings > Exceptions Configuration > Legacy Agent Exceptions`

![image](assets/runtime-security-089.jpg)

خلي بالك إن الـ Allow List هنا بتستثني عناصر من Restrictions؛ مش معناها إنك بتعمل Malware Allow List عامة لكل أنواع الحماية.

### مقارنة Hard Drives وOther Drives
| المقارنة | Hard Drives | Other Drives |
| --- | --- | --- |
| Options | Executable Files | Network / Removable / Optical |
| List Type | Block List | Allow List |
| Action Modes | الأربعة | نفس مجموعة الإعدادات |
| Exceptions | حسب Block List | Allow List |
| Allow List Location | — | Legacy Agent Exceptions |

**نقطة امتحان مهمة جدًا:** Other Drives لا تحتوي على Block List؛ الـ Action بيطبق على كل الملفات والمجلدات ما عدا العناصر الموجودة في Allow List.

## الجزء الثاني: Tuning and Optimization
## 5. What Are Tuning and Optimization?
المصطلحين قريبين من بعض، لكن مش نفس المعنى.

**Tuning**

تعديل إعدادات الحماية لتناسب احتياجات الشركة والتهديدات الفعلية.

**Optimization**

تحسين الأداء والكفاءة واستخدام الموارد في الـ Security Infrastructure.

### Tuning
يعني تراجع وتعدل:

- Security Policies.
- Detection Rules.
- Prevention Settings.
- Configuration Parameters.

الهدف إنك تحقق حماية دقيقة، وتقلل False Positives، ومتمنعش الأنشطة الشرعية.

**مثال SOC:**

Cortex بيعمل Detection متكرر لبرنامج داخلي Legitimate.

تبدأ تعمل Investigation، وتفهم سبب الـ Detection، وبعد التحقق تعدل Policy أو تعمل Exception محدد لو ثبتت الحاجة إليه.

ده اسمه Tuning.

### Optimization
الهدف هو تحسين الأداء العام للـ Security Infrastructure.

زي:

- تحسين كفاءة Detection.
- تسريع Case Response.
- تقليل استهلاك الموارد غير الضروري.
- تحسين استخدام البيانات والـ Integrations.

**مثال:**

عندك آلاف الـ Endpoints وكمية كبيرة من الـ Logs، وعايز تحسن كفاءة البحث والـ Correlation وتقلل الضغط على الموارد.

مراجعة الإعدادات ومصادر البيانات وتحسينها جزء من Optimization.

### الفرق في جملة واحدة
| Tuning | Optimization |
| --- | --- |
| Adjust security settings to fit requirements | Improve overall efficiency and performance |
| التركيز على دقة الحماية | التركيز على الكفاءة والأداء |
| تقليل False Positives | تحسين استخدام الموارد وتسريع العمليات |

## 6. Benefits of Tuning and Optimization
الدرس بيحدد خمس فوائد أساسية:

**1. Enhanced Threat Detection and Prevention**

تحسين دقة اكتشاف ومنع التهديدات عن طريق ضبط السياسات لتناسب طبيعة الشركة والـ Threat Landscape.

**2. Reduction of False Positives**

تقليل التنبيهات الخاطئة، وبالتالي الـ SOC يركز على التهديدات الحقيقية بدل ما يضيع وقته في Noise.

**3. Improved Case Response**

تسهيل ترتيب الأولويات وتقليل الوقت اللازم لاكتشاف التهديدات واحتوائها.

**4. Efficient Resource Allocation**

توجيه الموارد للتهديدات والأنشطة الأكثر أهمية، بدل استهلاكها في أشياء قليلة القيمة.

**5. Unified Searching and Correlation**

تحسين تكامل مصادر البيانات، بحيث تقدر تعمل Unified Search وCorrelation بصورة أدق.

### نفهم Unified Searching and Correlation بمثال
افترض إن عندك:

- Endpoint Logs.
- Firewall Logs.
- Identity Logs.
- Network Events.

لو فيه Misconfiguration أو Visibility Gap، ممكن الـ Analyst يشوف كل مصدر بيانات لوحده وميفهمش العلاقة بين الأحداث.

Tuning وOptimization بيساعدوا في معالجة فجوات الرؤية وتحسين الاستفادة من مصادر البيانات في البحث والـ Correlation.

## 7. Optimizing General Settings
الدرس بيبدأ بعد كده بمجموعة Best Practices داخل:

`Settings > Configurations > General`

وأول إعداد تم شرحه هو Email Contacts.

## Email Contacts
![image](assets/runtime-security-090.jpg)

**المسار:**

`Settings > Configurations > General > Server Settings > Email Contacts`

المطلوب إنك تتأكد إن فيه على الأقل Contact Email واحد متسجل.

### ليه؟
عناوين البريد دي بتُستخدم لإرسال إشعارات متعلقة بـ:

- Product Maintenance.
- Updates.
- New Version Notifications.

**مثال عملي:**

لو Palo Alto Networks عندها Product Maintenance أو إصدار جديد، عناوين البريد المسجلة ممكن تستقبل الإشعارات دي.

نقطة مهمة: Email Contacts هنا خاصة بإشعارات المنتج والصيانة والتحديثات، مش المقصود بيها إعدادات Email Security أو Mailbox Investigation.

## 8. Additional Best Practices and Policies
الدرس بيضيف أربع Best Practices مهمة لتحسين بيئة Cortex.

## A. Analytics Engine
![image](assets/runtime-security-091.jpg)

**المسار:**

`Settings > Configurations > Cortex Analytics`

المطلوب حسب الدرس:

- Enable Cortex Analytics Engine.
- Enable Identity Analytics Features.

### بيعمل إيه Analytics Engine؟
بيحلل Logs وData الموجودة في البيئة عشان يبني:

**Activity Baseline**

يعني بيكوّن تصور عن النشاط الطبيعي للمستخدمين والأجهزة.

بعدها يقدر يتعرف على النشاط غير الطبيعي أو الشاذ.

### مثال SOC
موظف عادةً بيسجل الدخول من جهازه المعتاد، وبيستخدم موارد محددة.

فجأة ظهر نشاط غير معتاد بالنسبة للـ Baseline الخاص به.

الـ Analytics Engine ممكن يساعد في التعرف على الـ Abnormal Activity.

**احفظ:** Analytics Engine = Activity Baseline + Recognition of Abnormal Activity.

## B. Featured Fields
![image](assets/runtime-security-092.jpg)

**المسار:**

`Cases & Issues > Case Configuration > Featured Fields>`

### يعني إيه Featured Fields؟
هي حقول بتحددها باعتبارها مهمة للبيئة، مثل:

- Host
- User
- IP Address

لما قيمة من القيم اللي حددتها تظهر كـ Issue Attribute، بيظهر Flag في عمود **Name** داخل Issues Table.

### مثال
لو حددت IP Address مهم تابع لسيرفر حساس كـ Featured Field، ولقيت نفس الـ IP ظهر في Issue، هتلاقي عليه Flag في Name field.

الفكرة إنك تقدر تميز العناصر المهمة بسرعة أثناء مراجعة الـ Issues.

## C. External Dynamic Lists (EDLs)
![image](assets/runtime-security-093.jpg)

**المسار:**

`Settings > Configurations > Integrations > External Dynamic List Integration`

لو بتستخدم Cortex مع Next-Generation Firewall (NGFW)، الدرس بيوصي بالتأكد من تفعيل:

**Enable External Dynamic List**

### EDL يعني إيه؟
External Dynamic List هي قائمة خارجية ديناميكية ممكن يستخدمها الـ NGFW في السياسات الأمنية.

الدرس هنا بيركز على تفعيل الـ EDL Integration داخل Cortex عند استخدامه مع NGFW.

**مثال عملي:**

عندك Firewall بيستخدم External Dynamic List تحتوي على IPs أو Indicators، وعايز تتأكد إن إعدادات التكامل الخاصة بالـ EDL مفعلة في Cortex.

ملحوظة: الدرس لم يشرح خطوات إنشاء أو تحديث EDL نفسها، لذلك مش هنفترض تفاصيل إضافية.

## D. Network Configuration
[Threat Detection and Analysis](assets/case-management-ext-002.jpg)

[uila.com](https://www.uila.com/solutions/threat-detection-and-analysis?utm_source=chatgpt.com)

**المسار:**

`Inventory > Assets > Network Configuration`

الدرس بيحدد Best Practices اثنين:

1. التأكد إن Custom IP Address Ranges دقيقة ومحدثة.
2. تعريف Internal DNS Suffix واحد على الأقل.

### Custom IP Address Ranges
يعني لازم نطاقات عناوين IP الخاصة بالشركة تكون صحيحة ومحدثة.

مثال:

```txt
10.10.0.0/16
10.20.0.0/16
172.16.10.0/24
```

دي أمثلة توضيحية لنطاقات داخلية، مش إعدادات فعلية خاصة ببيئتك.

لو عندك Network Range قديم أو غير صحيح، ممكن تحصل مشاكل في فهم وتصنيف الشبكة.

### Internal DNS Suffix
ده الجزء اللي بيضاف لاسم الجهاز عشان يتكون الـ Fully Qualified Domain Name (FQDN).

مثال:

```txt
Hostname: DC01
DNS Suffix: company.local

FQDN: DC01.company.local
```

وجود DNS Suffix صحيح بيساعد في تحسين عمليات الشبكة والتعرف على أسماء الأجهزة.

## E. Indicators of Compromise (IOCs)
[LIVEcommunity - How to push Bulk IOC list in file format to Cortex XDR (IP address,Malicious URLS,Malicious Hashes ) via from XSOAR - LIVEcommunity - 590921](https://images.openai.com/static-rsc-4/QGkGtpvrpgm4MX7LUjdy5KzIH8VAYP1rU4DixeKtg-l63cOzT5pMePc1pFt9BJ542xtA7DxuZ_mRhR3u2wOA6dGEolGPZ4YjPHkZ-99BDMMqg318ud1vS_SqmHhi3BhB9RKlH4yuSxJC4YfbuU5rckLf_STFw7Mydn3VgeAx764?purpose=inline)

[live.paloaltonetworks.com](https://live.paloaltonetworks.com/t5/cortex-xsoar-discussions/how-to-push-bulk-ioc-list-in-file-format-to-cortex-xdr-ip/td-p/590921?utm_source=chatgpt.com)

**المسار:**

`Threat Management > Detection Rules > IOC`
