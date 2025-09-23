# Mali Al-Mohtarif - دليل إعداد المشروع الشامل
# Project Setup Guide for AI Agent-Driven Full-Stack Development

## مقدمة - Introduction

هذا الدليل التنفيذي الشامل مصمم لتوجيه أي AI Agent لتطوير مشروع "Mali Al-Mohtarif" من البداية للنهاية، بالاعتماد على وثيقة المتطلبات الشاملة (PRD) كمرجع نهائي للحقيقة.

This comprehensive executive guide is designed to direct any AI Agent to develop the "Mali Al-Mohtarif" project from start to finish, relying on the comprehensive Product Requirements Document (PRD) as the ultimate source of truth.

## 📋 متطلبات أساسية - Prerequisites

### وثيقة المرجع الأساسية - Primary Reference Document
- **الملف المرجعي**: `docs/PRD-for-System.md`
- **الموقع**: Root المشروع الحالي
- **الأهمية**: المصدر النهائي والشامل **للحقيقة**

### المنصات المدعومة - Supported Platforms
- ✅ **Bolt.new** (Primary Platform)
- ✅ **Hostinger Horizons**
- ✅ **Replit**
- ✅ **Leap AI**
- ✅ **Cursor**

### التقنيات المطلوبة - Required Technologies
- **Frontend**: React 18+ with TypeScript
- **Styling**: Tailwind CSS with Custom CSS Variables
- **Backend**: Supabase (Database + Auth + Edge Functions)
- **State Management**: React Context API
- **Routing**: React Router DOM
- **Icons**: Lucide React
- **Charts**: Recharts
- **PWA**: Vite PWA Plugin

## 🎯 أهداف المشروع - Project Objectives

### الهدف الرئيسي - Primary Goal
تطوير نظام إدارة مالية متكامل للمشاريع المعمارية مع دعم العملات المتعددة والمنطق التجاري الخاص بالخزينة.

Develop an integrated financial management system for architectural projects with multi-currency support and special treasury business logic.

### المتطلبات الأساسية - Core Requirements
1. **إدارة الخزينة**: منطق خاص (الإيداعات فقط تؤثر على الرصيد الفعلي)
2. **دعم العملات المتعددة**: ريال يمني، دولار أمريكي، ريال سعودي
3. **إدارة المقاولين**: تتبع المدفوعات والتقدم
4. **إدارة القروض**: تتبع آلي للحالة
5. **الشؤون المالية الشخصية**: وحدة معزولة تماماً
6. **نظام المصادقة**: أدوار متعددة (Admin, SecurityGuard, Viewer)
7. **PWA**: وظائف غير متصلة
8. **دعم ثنائي اللغة**: عربي/إنجليزي مع RTL

## 📁 هيكل المشروع المقترح - Proposed Project Structure

```
Mali-Al-Mohtarif/
├── 📁 src/
│   ├── 📁 components/
│   │   ├── 📁 Layout/
│   │   ├── 📁 Auth/
│   │   ├── 📁 Dashboard/
│   │   ├── 📁 Transactions/
│   │   ├── 📁 Contractors/
│   │   ├── 📁 Loans/
│   │   ├── 📁 PersonalFinance/
│   │   └── 📁 Common/
│   ├── 📁 contexts/
│   ├── 📁 hooks/
│   ├── 📁 types/
│   ├── 📁 utils/
│   ├── 📁 data/
│   └── 📁 styles/
├── 📁 supabase/
│   ├── 📁 migrations/
│   ├── 📁 functions/
│   └── 📁 seed/
└── 📁 docs/
    ├── PRD-for-System.md (المرجع الأساسي)
    └── Mali-Al-Mohtarif-Executive-Guide/
```

## 🚀 خطة التنفيذ المرحلية - Phased Implementation Plan

### المرحلة 0: الإعداد والتحضير - Phase 0: Setup & Preparation
- قراءة وتحليل وثيقة PRD بدقة
- إعداد البيئة التطويرية
- تكوين المشروع الأساسي

### المرحلة 1: الأسس - Phase 1: Foundation
- إعداد المصادقة ونظام إدارة المستخدمين
- تكوين قاعدة البيانات وجداول Supabase
- إنشاء التصميم الأساسي والتخطيط

### المرحلة 2: الميزات الأساسية - Phase 2: Core Features
- لوحة المعلومات الرئيسية
- إدارة المعاملات المالية
- نظام شجرة الحسابات

### المرحلة 3: المنطق التجاري - Phase 3: Business Logic
- منطق الخزينة الخاص
- قواعد الصرفة اليومية للعمالة
- إدارة العملات المتعددة

### المرحلة 4: الشؤون المالية الشخصية - Phase 4: Personal Finance
- وحدة معزولة للشؤون المالية الشخصية
- لوحة معلومات شخصية
- تقارير وتحليلات شخصية

### المرحلة 5: الميزات المتقدمة - Phase 5: Advanced Features
- إدارة المقاولين المتقدمة
- نظام إدارة القروض
- التقارير والتحليلات المتقدمة

### المرحلة 6: الإنتاج والنشر - Phase 6: Production & Deployment
- تحسين الأداء
- اختبارات شاملة
- نشر وتسليم المشروع

## 📖 كيفية استخدام هذا الدليل - How to Use This Guide

### للمطورين باستخدام AI Agents:

1. **ابدأ بقراءة**: `docs/PRD-for-System.md` كاملة
2. **اتبع المراحل بالترتيب**: من 01 إلى 06
3. **استخدم الأوامر (Prompts)** في كل مرحلة كما هي
4. **ارجع للـ PRD** عند أي غموض أو تساؤل
5. **تحقق من الإنجاز** في نهاية كل مرحلة

### للمنصات AI المختلفة:

#### Bolt.new (Recommended)
```bash
# في كل prompt، ابدأ بهذا:
"Based on the comprehensive PRD document located at `docs/PRD-for-System.md` in the current project root, which serves as the ultimate source of truth for the Mali Al-Mohtarif financial management system..."
```

#### Hostinger Horizons / Replit / Leap AI
```bash
# استخدم نفس النهج مع تحميل PRD أو نسخ محتواها
"According to the Mali Al-Mohtarif PRD specifications..."
```

## 🎨 مواصفات التصميم - Design Specifications

### نظام الألوان - Color System
```css
:root {
  --primary: #0D47A1;         /* Dark Indigo */
  --secondary: #00897B;       /* Deep Teal */
  --success: #2E7D32;         /* Dark Green */
  --warning: #FFB300;         /* Amber */
  --error: #D32F2F;           /* Dark Red */
  --background-dark: #121212; /* Dark Background */
  --surface: #1E1E1E;         /* Surface */
}
```

### الخطوط - Typography
- **العربية**: `'Tajawal', sans-serif`
- **الإنجليزية**: `'Poppins', sans-serif`
- **دعم RTL** للغة العربية

### نقاط التوقف المتجاوبة - Responsive Breakpoints
- **Mobile**: 320px – 599px
- **Tablet**: 600px – 1023px  
- **Desktop**: 1024px+

## 🔒 متطلبات الأمان - Security Requirements

1. **المصادقة**: bcrypt للكلمات السرية
2. **التخويل**: نظام أدوار متعدد المستويات
3. **حماية البيانات**: تشفير في النقل والتخزين
4. **عزل البيانات**: فصل تام بين البيانات الشخصية والمشروع

## 📊 مؤشرات الأداء - Performance Indicators

- **سرعة التحميل**: أقل من 3 ثوانِ
- **وقت الاستجابة**: أقل من ثانيتين للمعاملات
- **دعم الأجهزة**: موبايل أولاً مع دعم كامل للأجهزة اللوحية وأجهزة الكمبيوتر

## 📝 ملاحظات مهمة للـ AI Agent

1. **ارجع دائماً لوثيقة PRD** كمصدر نهائي للحقيقة
2. **اتبع المنطق التجاري بدقة** خاصة منطق الخزينة
3. **حافظ على عزل الوحدات** بين الشؤون المالية الشخصية والمشروع
4. **اختبر كل ميزة** قبل الانتقال للمرحلة التالية
5. **راعِ دعم اللغتين** العربية والإنجليزية في كل مكون

## 🔗 الملفات التالية - Next Files

بعد مراجعة هذا الدليل، انتقل إلى:
1. `01-Phase-1-Foundation-Prompts.md`
2. `02-Phase-2-Core-Features-Prompts.md`
3. وهكذا حسب الترتيب المحدد

---

**تذكير مهم**: هذا الدليل مصمم ليكون مرجعك الشامل لتطوير "Mali Al-Mohtarif" باستخدام AI Agent. استخدم وثيقة PRD كمصدر نهائي للحقيقة في جميع القرارات التطويرية.