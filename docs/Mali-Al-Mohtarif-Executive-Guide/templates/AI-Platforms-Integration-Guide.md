# دليل دمج القوالب والأدلة في منصات AI المختلفة
# AI Platforms Integration Guide for Mali Al-Mohtarif Templates

## 🎯 نظرة عامة - Overview

هذا الدليل يوضح كيفية استخدام القوالب والأدلة المساعدة لمشروع "Mali Al-Mohtarif" في منصات AI المختلفة، وكيفية جعل AI Agent يستخدمها كقواعد إرشادية لضمان التطوير المنظم والمتسق.

This guide explains how to use Mali Al-Mohtarif templates and guides across different AI platforms, ensuring AI Agents follow them as instructional rules for organized and consistent development.

---

## 🗂️ هيكل الملفات المطلوب - Required File Structure

عند بدء أي مشروع جديد على أي منصة AI، يجب إنشاء هذا الهيكل أولاً:

```
Mali-Al-Mohtarif/
├── 📁 docs/
│   ├── 📄 PRD-for-System.md (المرجع الأساسي - الأهم)
│   └── 📁 Mali-Al-Mohtarif-Executive-Guide/
│       ├── 📄 00-Project-Setup-Guide.md (نقطة البداية)
│       ├── 📄 01-Phase-1-Foundation-Prompts.md
│       ├── 📄 02-Phase-2-Core-Features-Prompts.md
│       ├── 📄 03-Phase-3-Business-Logic-Prompts.md
│       ├── 📄 04-Phase-4-Personal-Finance-Prompts.md
│       ├── 📄 05-Phase-5-Advanced-Features-Prompts.md
│       ├── 📄 06-Phase-6-Production-Prompts.md
│       ├── 📁 templates/
│       │   ├── 📄 project-structure-template.md
│       │   └── 📄 ai-agent-instructions-template.md
│       └── 📄 AI-Agent-Bolt-Implementation-Guide.md
├── 📄 README.md (دليل المشروع العام)
└── 📄 .ai-project-config.md (تكوين خاص بمنصات AI)
```

---

## 🏭 التكامل مع المنصات المختلفة - Platform Integration

### 🔷 **1. Bolt.new - التكامل المتقدم**

#### **خطوات الإعداد الأولي:**

```markdown
## الأمر الأول - إنشاء هيكل المشروع الأساسي:

Based on the comprehensive PRD document that will be provided, I need to set up the foundational structure for the Mali Al-Mohtarif financial management system. 

First, create the complete documentation structure that will serve as the ultimate source of truth and guidance system for this project development.

Please create the following essential files:

1. `docs/PRD-for-System.md` - The comprehensive PRD document (will be provided separately)
2. `docs/Mali-Al-Mohtarif-Executive-Guide/00-Project-Setup-Guide.md` - Project setup guide
3. `docs/Mali-Al-Mohtarif-Executive-Guide/templates/project-structure-template.md` - Project structure template
4. `docs/Mali-Al-Mohtarif-Executive-Guide/AI-Agent-Bolt-Implementation-Guide.md` - Bolt.new specific guide
5. `.ai-project-config.md` - AI Agent configuration file

These files will serve as the foundational guidance system for developing the complete Mali Al-Mohtarif system according to PRD specifications.
```

#### **استخدام الأدلة في Bolt.new:**

```markdown
## كيفية الرجوع للأدلة في كل أمر:

Based on the comprehensive PRD document located at `docs/PRD-for-System.md` in the current project root, which serves as the ultimate source of truth for the Mali Al-Mohtarif financial management system...

Following the guidance in `docs/Mali-Al-Mohtarif-Executive-Guide/00-Project-Setup-Guide.md`, implement [specific requirement]...

According to the project structure template in `docs/Mali-Al-Mohtarif-Executive-Guide/templates/project-structure-template.md`, organize the files as follows...
```

#### **ملف التكوين الخاص بـ Bolt.new:**

```markdown
# .ai-project-config.md - Bolt.new Configuration

## Project Context
- **Name**: Mali Al-Mohtarif Financial Management System
- **Type**: Progressive Web App (PWA) - Full-Stack
- **Framework**: React 18+ with TypeScript, Supabase Backend
- **Primary Reference**: `docs/PRD-for-System.md` (ULTIMATE SOURCE OF TRUTH)

## AI Agent Instructions
1. **Always** refer to `docs/PRD-for-System.md` as the primary reference
2. **Follow** the phase-based approach in `docs/Mali-Al-Mohtarif-Executive-Guide/`
3. **Use** templates in `docs/Mali-Al-Mohtarif-Executive-Guide/templates/`
4. **Implement** exact business logic specified in PRD (Treasury, Daily Labor Rules, etc.)

## Critical Business Rules
- Treasury actual balance = Deposits ONLY
- Daily labor posting: 230101-230106 → 2101-2106
- Personal finance completely isolated
- Multi-currency support: YER, USD, SAR

## Development Phases
1. Foundation (Auth, DB, UI)
2. Core Features (Dashboard, Transactions) 
3. Business Logic (Treasury, Daily Labor)
4. Personal Finance (Isolated)
5. Advanced Features (Reports, Analytics)
6. Production (Optimization, Deployment)
```

### 🔶 **2. Hostinger Horizons - التكامل والإعداد**

#### **طريقة رفع الملفات:**
```bash
# في Hostinger Horizons، ارفع الملفات عبر File Manager أو Git
# أو استخدم هذا الأمر لإنشاء الهيكل:

mkdir -p docs/Mali-Al-Mohtarif-Executive-Guide/templates
echo "# Mali Al-Mohtarif Project Configuration" > .ai-project-config.md
echo "# This project follows the comprehensive PRD located at docs/PRD-for-System.md" >> .ai-project-config.md
```

#### **أمر البداية في Hostinger Horizons:**
```markdown
I'm starting a new project called "Mali Al-Mohtarif" - a comprehensive financial management system for architectural finishing projects. 

The project documentation and guidance files are already uploaded to this environment. Please refer to:
- `docs/PRD-for-System.md` as the ultimate source of truth
- `docs/Mali-Al-Mohtarif-Executive-Guide/00-Project-Setup-Guide.md` for initial setup
- `.ai-project-config.md` for project configuration

Please read these files first, then proceed with Phase 1 foundation setup according to the guidelines.
```

### 🔶 **3. Replit - الإعداد والتكوين**

#### **إنشاء Repl جديد:**
```markdown
## خطوات الإعداد في Replit:

1. إنشاء Repl جديد (React TypeScript template)
2. رفع ملفات التوجيه في النيت الجانبي
3. إنشاء ملف .replit للتكوين

```

#### **ملف .replit للتكوين:**
```toml
# .replit
language = "nodejs"
run = "npm run dev"

[packager]
language = "nodejs"
[packager.features]
packageSearch = true
guessImports = true

[languages.javascript]
pattern = "**/*.{js,ts,jsx,tsx}"
syntax = "javascript"

[gitHubImport]
requiredFiles = [
  "docs/PRD-for-System.md",
  "docs/Mali-Al-Mohtarif-Executive-Guide/00-Project-Setup-Guide.md",
  ".ai-project-config.md"
]

[ai]
instructions = """
This is the Mali Al-Mohtarif financial management system project.

CRITICAL INSTRUCTIONS:
1. Always refer to docs/PRD-for-System.md as the ultimate source of truth
2. Follow the phase-based development approach in docs/Mali-Al-Mohtarif-Executive-Guide/
3. Implement exact business logic: Treasury (deposits only), Daily labor rules, Personal finance isolation
4. Use templates in docs/Mali-Al-Mohtarif-Executive-Guide/templates/ for consistency

Start with 00-Project-Setup-Guide.md for project initialization.
"""
```

#### **أمر البداية في Replit:**
```markdown
Welcome to Mali Al-Mohtarif project in Replit!

This project follows a comprehensive PRD and development guide system. Please:

1. First, read the `.replit` configuration file to understand project structure
2. Review `docs/PRD-for-System.md` - this is our ultimate source of truth
3. Follow `docs/Mali-Al-Mohtarif-Executive-Guide/00-Project-Setup-Guide.md` for setup

Begin with Phase 1: Foundation setup as outlined in the guide.
```

### 🔶 **4. Leap AI - التكامل المخصص**

#### **إعداد المشروع:**
```markdown
## في Leap AI، استخدم هذا الأمر الأولي:

Create a new full-stack project for "Mali Al-Mohtarif" financial management system.

Project Guidelines:
- Reference Document: docs/PRD-for-System.md (upload separately)
- Development Guide: docs/Mali-Al-Mohtarif-Executive-Guide/ (complete folder)
- Template Files: docs/Mali-Al-Mohtarif-Executive-Guide/templates/

This system requires:
- React 18+ with TypeScript
- Supabase for backend
- Special business logic (treasury deposits-only rule)
- Multi-currency support (YER, USD, SAR)
- Bilingual support (Arabic/English)

Please set up the project structure according to the uploaded guides.
```

### 🔶 **5. Cursor - VS Code Integration**

#### **إعداد Workspace:**
```json
// .vscode/settings.json
{
  "ai.instructions": [
    "This is the Mali Al-Mohtarif financial management system project",
    "Primary reference: docs/PRD-for-System.md (ULTIMATE SOURCE OF TRUTH)",
    "Follow phase-based development in docs/Mali-Al-Mohtarif-Executive-Guide/",
    "Use templates in docs/Mali-Al-Mohtarif-Executive-Guide/templates/",
    "Implement exact business rules: Treasury logic, Daily labor posting, Personal finance isolation"
  ],
  "ai.context.files": [
    "docs/PRD-for-System.md",
    "docs/Mali-Al-Mohtarif-Executive-Guide/00-Project-Setup-Guide.md",
    ".ai-project-config.md"
  ]
}
```

#### **أمر البداية في Cursor:**
```markdown
@workspace I'm starting development of Mali Al-Mohtarif financial management system.

Please review the project documentation:
- docs/PRD-for-System.md (primary reference)
- docs/Mali-Al-Mohtarif-Executive-Guide/00-Project-Setup-Guide.md (setup guide)

Begin with Phase 1 foundation setup according to the comprehensive guide.
```

---

## 📋 استخدام 00-Project-Setup-Guide.md - Using the Main Setup Guide

### **🚀 الأمر الأول - إنشاء الهيكل الأساسي**

```markdown
Based on the comprehensive PRD document and following the setup guide at `docs/Mali-Al-Mohtarif-Executive-Guide/00-Project-Setup-Guide.md`, initialize the Mali Al-Mohtarif project with:

1. **Project Foundation Setup**:
   - React 18+ with TypeScript
   - Vite for development
   - Tailwind CSS for styling
   - Supabase for backend

2. **Essential Directory Structure**:
   - src/ (application source)
   - docs/ (documentation - already exists)
   - supabase/ (database and functions)
   - public/ (static assets)

3. **Core Configuration Files**:
   - package.json with dependencies
   - tsconfig.json for TypeScript
   - tailwind.config.js for styling
   - vite.config.ts for build

4. **Initial Files Creation**:
   - src/main.tsx (entry point)
   - src/App.tsx (root component)
   - src/index.css (global styles)

Please create this foundation structure according to the specifications in the PRD and setup guide.
```

### **📖 كيفية استخدام الدليل كمرجع مستمر**

```markdown
## في كل مرحلة، استخدم هذا النمط:

According to Phase [X] in `docs/Mali-Al-Mohtarif-Executive-Guide/0[X]-Phase-[X]-[Name]-Prompts.md`, implement [specific requirement].

Following the PRD specifications in section [Y.Z], the business logic requires [specific implementation].

Refer to the project structure template at `docs/Mali-Al-Mohtarif-Executive-Guide/templates/project-structure-template.md` for file organization.
```

---

## 🔄 سير العمل الموصى به - Recommended Workflow

### **المرحلة الأولى - الإعداد الأولي:**

1. **إنشاء/رفع الملفات الإرشادية:**
   ```bash
   # في أي منصة، تأكد من وجود:
   docs/PRD-for-System.md
   docs/Mali-Al-Mohtarif-Executive-Guide/00-Project-Setup-Guide.md
   .ai-project-config.md
   ```

2. **قراءة الأدلة:**
   ```markdown
   Please read and analyze the following files to understand the project requirements:
   1. docs/PRD-for-System.md (complete requirements)
   2. docs/Mali-Al-Mohtarif-Executive-Guide/00-Project-Setup-Guide.md (setup instructions)
   3. .ai-project-config.md (project configuration)
   ```

3. **تنفيذ المرحلة الأولى:**
   ```markdown
   Based on the comprehensive analysis of the PRD and setup guide, proceed with Phase 1: Foundation setup as outlined in `docs/Mali-Al-Mohtarif-Executive-Guide/01-Phase-1-Foundation-Prompts.md`.
   ```

### **المراحل التالية - Subsequent Phases:**

```markdown
## قالب الأمر لكل مرحلة:

Following the completion of Phase [X-1], proceed with Phase [X] as detailed in `docs/Mali-Al-Mohtarif-Executive-Guide/0[X]-Phase-[X]-[Name]-Prompts.md`.

Ensure all requirements from the PRD document are implemented according to the specifications in section [relevant section].

Use the templates in `docs/Mali-Al-Mohtarif-Executive-Guide/templates/` for consistent implementation.
```

---

## 🎯 نصائح للنجاح في كل منصة - Success Tips for Each Platform

### **🔷 Bolt.new - النصائح:**
- ✅ ابدأ دائماً بالمرجع للـ PRD في كل أمر
- ✅ قسم المهام الكبيرة لمهام أصغر
- ✅ استخدم التحقق من الإنجاز بعد كل مرحلة
- ⚠️ تجنب محاولة تنفيذ مرحلة كاملة في أمر واحد

### **🔶 Hostinger Horizons - النصائح:**
- ✅ ارفع جميع ملفات التوجيه قبل البدء
- ✅ استخدم File Manager لتنظيم الملفات
- ✅ تأكد من صحة المسارات في الأوامر
- ⚠️ راقب حدود الموارد أثناء التطوير

### **🔶 Replit - النصائح:**
- ✅ استخدم ملف .replit للتكوين المتقدم
- ✅ فعل Auto-save للحفاظ على التقدم
- ✅ استخدم Shell للأوامر المطلوبة
- ⚠️ انتبه لحدود الذاكرة في البيئة المجانية

### **🔶 Leap AI - النصائح:**
- ✅ ارفع المراجع كملفات منفصلة
- ✅ استخدم الأوصاف التفصيلية في الأوامر
- ✅ تحقق من التوافق مع المتطلبات
- ⚠️ اختبر الميزات المعقدة تدريجياً

### **🔶 Cursor - النصائح:**
- ✅ استخدم @workspace للسياق الكامل
- ✅ فعل AI context files للمراجع
- ✅ استخدم VS Code extensions المناسبة
- ⚠️ تأكد من تحديث الفهرسة بعد التغييرات

---

## 🔗 أمثلة عملية للأوامر - Practical Command Examples

### **مثال 1: بدء مشروع جديد في Bolt.new**

```markdown
Based on the comprehensive PRD document that will be located at `docs/PRD-for-System.md`, I need to create the Mali Al-Mohtarif financial management system.

First, please set up the foundational documentation structure that will guide the entire development process:

1. Create `docs/` folder with the complete Mali-Al-Mohtarif-Executive-Guide structure
2. Set up the project according to `00-Project-Setup-Guide.md` specifications  
3. Initialize the React TypeScript project with Supabase integration
4. Configure the development environment as specified in the templates

This is a comprehensive financial management PWA with special business logic for architectural finishing projects.
```

### **مثال 2: تنفيذ مرحلة محددة**

```markdown
According to `docs/Mali-Al-Mohtarif-Executive-Guide/01-Phase-1-Foundation-Prompts.md`, implement Prompt 1.1: Authentication System & User Management Setup.

Following the PRD specifications in `docs/PRD-for-System.md` Requirement 1: Authentication and User Management, create:

1. Secure authentication system with email/password
2. Role-based access control (Admin, SecurityGuard, Viewer)  
3. Account lockout after 5 failed attempts
4. 30-minute automatic logout
5. Password recovery with 1-hour validity

Use the templates in `docs/Mali-Al-Mohtarif-Executive-Guide/templates/` for consistent implementation.
```

### **مثال 3: التحقق من الإنجاز**

```markdown
Please verify that Phase 1 has been completed according to the checklist in `docs/Mali-Al-Mohtarif-Executive-Guide/01-Phase-1-Foundation-Prompts.md`:

- [ ] Authentication system working with all user roles
- [ ] Database schema created with proper relationships
- [ ] UI foundation with responsive design and RTL support
- [ ] Language switching (Arabic/English) functional
- [ ] PWA configuration complete

Before proceeding to Phase 2, ensure all acceptance criteria from the PRD are met.
```

---

## 🏆 الخلاصة والتوصيات النهائية - Summary and Final Recommendations

### **✅ القواعد الذهبية:**

1. **دائماً ابدأ** بالمرجع لوثيقة PRD كمصدر نهائي للحقيقة
2. **اتبع المراحل بالترتيب** من 00 إلى 06 دون تخطي
3. **استخدم القوالب** المحددة لضمان الاتساق
4. **تحقق من الإنجاز** بعد كل مرحلة قبل المتابعة
5. **ارجع للأدلة** عند أي غموض أو تساؤل

### **📁 الملفات الأساسية المطلوبة في كل منصة:**

```
📁 docs/
├── 📄 PRD-for-System.md ⭐ (الأهم - المرجع النهائي)
├── 📁 Mali-Al-Mohtarif-Executive-Guide/
│   ├── 📄 00-Project-Setup-Guide.md ⭐ (نقطة البداية)
│   ├── 📄 01-Phase-1-Foundation-Prompts.md
│   ├── 📄 02-Phase-2-Core-Features-Prompts.md
│   ├── 📄 03-Phase-3-Business-Logic-Prompts.md
│   ├── 📄 04-Phase-4-Personal-Finance-Prompts.md
│   ├── 📄 05-Phase-5-Advanced-Features-Prompts.md
│   ├── 📄 06-Phase-6-Production-Prompts.md
│   ├── 📁 templates/
│   │   ├── 📄 project-structure-template.md
│   │   └── 📄 ai-agent-instructions-template.md
│   └── 📄 AI-Agent-Bolt-Implementation-Guide.md
└── 📄 .ai-project-config.md
```

### **🎯 النتيجة المتوقعة:**

باتباع هذا الدليل، ستضمن:
- **تطوير منظم ومتسق** عبر جميع منصات AI
- **التزام كامل** بمتطلبات وثيقة PRD
- **جودة عالية** في التنفيذ والتصميم
- **سهولة الصيانة** والتطوير المستقبلي
- **نظام مالي متكامل** جاهز للإنتاج

**🚀 ابدأ الآن بتطبيق هذا الدليل في المنصة التي تختارها وستحصل على نتائج احترافية مضمونة!**

---

**💡 ملاحظة مهمة:** هذا الدليل يضمن تجربة متسقة عبر جميع منصات AI مع الحفاظ على التفرد والمتطلبات الخاصة لكل منصة.