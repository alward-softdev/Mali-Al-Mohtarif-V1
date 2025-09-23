# Mali Al-Mohtarif - Phase 1: Foundation Development Prompts
# المرحلة الأولى: أوامر تطوير الأسس

## نظرة عامة على المرحلة - Phase Overview

هذه المرحلة تركز على بناء الأسس التقنية للمشروع، بما يشمل نظام المصادقة وإدارة المستخدمين، وتكوين قاعدة البيانات، والتصميم الأساسي للواجهة.

This phase focuses on building the technical foundations of the project, including authentication system, user management, database configuration, and basic UI layout.

---

## 🔐 Prompt 1.1: Authentication System & User Management Setup

### السياق والمرجع - Context & Reference
Based on the comprehensive PRD document located at `docs/PRD-for-System.md` in the current project root, which serves as the ultimate source of truth for the Mali Al-Mohtarif financial management system.

### المهمة المطلوبة - Required Task
Implement the complete authentication and user management system according to **Requirement 1: Authentication and User Management** specifications in the PRD.

### التفاصيل التقنية - Technical Details

**نظام المصادقة المطلوب:**
1. Email and password authentication with "Remember Me" functionality
2. Account lockout after 5 consecutive failed attempts
3. Automatic logout after 30 minutes of inactivity
4. Time-limited password recovery (1 hour validity)
5. Role-based access control (Admin, SecurityGuard, Viewer)
6. Comprehensive audit trails

**المطلوب تنفيذه:**

```typescript
// User roles as defined in PRD
type UserRole = 'Admin' | 'SecurityGuard' | 'Viewer';

// User interface matching PRD specifications
interface User {
  id: string;
  email: string;
  name: string;
  role: UserRole;
  created_at: string;
  last_login?: string;
  is_active: boolean;
}
```

**Supabase Configuration Required:**
1. Set up authentication tables
2. Implement Row Level Security (RLS)
3. Create user management policies
4. Configure session management

**React Context Implementation:**
1. AuthContext with all required methods
2. Role-based route protection
3. Session timeout handling
4. Password recovery flow

### معايير القبول - Acceptance Criteria
- ✅ Login with email/password and "Remember Me"
- ✅ Account lockout after 5 failed attempts
- ✅ 30-minute automatic logout
- ✅ Password recovery with 1-hour time limit
- ✅ Role-based access control working
- ✅ Audit trail for all authentication events

### الملفات المتوقعة - Expected Files
- `src/contexts/AuthContext.tsx`
- `src/components/Auth/LoginPage.tsx`
- `src/components/Auth/PasswordRecovery.tsx`
- `supabase/migrations/001_auth_setup.sql`

---

## 🗄️ Prompt 1.2: Database Schema & Supabase Configuration

### السياق والمرجع - Context & Reference
Following the comprehensive PRD at `docs/PRD-for-System.md`, implement the complete database schema for the Mali Al-Mohtarif financial management system.

### المهمة المطلوبة - Required Task
Create the complete Supabase database schema according to the PRD specifications, including all tables, relationships, and business rules.

### التفاصيل التقنية - Technical Details

**الجداول المطلوبة حسب PRD:**

1. **Users Table**: Authentication and user management
2. **Chart of Accounts**: Hierarchical account structure as defined in PRD section 3.5.4
3. **Transactions**: Main financial transactions table
4. **Contractors**: Contractor information and management
5. **Loans**: Loan tracking and management
6. **Personal Finance**: Isolated personal financial data (Admin only)

**Schema Requirements from PRD:**

```sql
-- Chart of Accounts as specified in PRD section 3.5.4
-- Must include all accounts from 1000-3999 with proper hierarchy
-- Special attention to accounts 2301 (Daily Labor) and its sub-accounts

-- Treasury Logic Implementation
-- Main Cash Account (1100) with special business rules
-- Support for multiple currencies (YER, USD, SAR)

-- Daily Labor Wages Business Rule (Account 2301)
-- Automatic posting from daily labor sub-accounts to contractor accounts
```

**RLS Policies Required:**
- User-specific data access
- Role-based table access
- Personal finance complete isolation
- Audit trail protection

### معايير القبول - Acceptance Criteria
- ✅ All tables created with proper relationships
- ✅ Chart of Accounts populated with PRD data
- ✅ RLS policies implemented and tested
- ✅ Multi-currency support configured
- ✅ Personal finance isolation verified
- ✅ Seed data loaded successfully

### الملفات المتوقعة - Expected Files
- `supabase/migrations/002_chart_of_accounts.sql`
- `supabase/migrations/003_transactions_table.sql`
- `supabase/migrations/004_contractors_table.sql`
- `supabase/migrations/005_loans_table.sql`
- `supabase/migrations/006_personal_finance_tables.sql`
- `supabase/seed/default_data.sql`

---

## 🎨 Prompt 1.3: UI/UX Foundation & Layout System

### السياق والمرجع - Context & Reference
According to the UI/UX specifications in `docs/PRD-for-System.md`, implement the complete design system and layout foundation for Mali Al-Mohtarif.

### المهمة المطلوبة - Required Task
Create the complete UI foundation including design system, layout components, and responsive structure following the PRD design specifications.

### التفاصيل التقنية - Technical Details

**Design System from PRD:**
```css
/* Color palette as specified in PRD */
:root {
  --primary: #0D47A1;
  --secondary: #00897B;
  --success: #2E7D32;
  --warning: #FFB300;
  --error: #D32F2F;
  --background-dark: #121212;
  --surface: #1E1E1E;
  --neutral-light: #B0BEC5;
  --neutral-dark: #ECEFF1;
}
```

**Typography Requirements:**
- Arabic: 'Tajawal', sans-serif
- English: 'Poppins', sans-serif
- RTL support for Arabic
- Responsive font scaling

**Layout Components Required:**
1. **Header Component**: Logo, search, notifications, profile
2. **Sidebar Component**: Navigation with role-based menu items
3. **Layout Component**: Main wrapper with responsive behavior
4. **Mobile Navigation**: Bottom navigation for mobile devices

**Responsive Breakpoints from PRD:**
- Mobile: 320px – 599px
- Tablet: 600px – 1023px
- Desktop: 1024px+

### معايير القبول - Acceptance Criteria
- ✅ Complete design system implemented
- ✅ RTL support working for Arabic
- ✅ Responsive layout across all breakpoints
- ✅ Dark theme with glassmorphism effects
- ✅ Navigation working with role-based visibility
- ✅ Mobile-first responsive design

### الملفات المتوقعة - Expected Files
- `src/components/Layout/Header.tsx`
- `src/components/Layout/Sidebar.tsx`
- `src/components/Layout/Layout.tsx`
- `src/components/Layout/MobileNavigation.tsx`
- `src/styles/design-system.css`

---

## 🌐 Prompt 1.4: Language & Internationalization Setup

### السياق والمرجع - Context & Reference
Based on the bilingual requirements specified in `docs/PRD-for-System.md`, implement complete Arabic/English language support with proper RTL handling.

### المهمة المطلوبة - Required Task
Implement the complete internationalization system supporting Arabic (RTL) and English (LTR) languages as specified in the PRD.

### التفاصيل التقنية - Technical Details

**Language Support Requirements:**
1. Arabic as default language with RTL support
2. English as secondary language with LTR
3. Dynamic language switching
4. Persistent language preference
5. RTL-aware CSS layouts
6. Localized date and number formats

**Implementation Requirements:**

```typescript
// Language context as required by PRD
interface LanguageContextType {
  currentLanguage: 'ar' | 'en';
  switchLanguage: (lang: 'ar' | 'en') => void;
  t: (key: string) => string;
  dir: 'rtl' | 'ltr';
}
```

**Translation Keys Structure:**
- Authentication related strings
- Navigation and menu items
- Financial terminology (Arabic/English)
- Error messages and notifications
- Chart of Accounts names in both languages

### معايير القبول - Acceptance Criteria
- ✅ Arabic RTL layout working properly
- ✅ English LTR layout working properly
- ✅ Dynamic language switching functional
- ✅ All UI text properly translated
- ✅ Financial terms accurately translated
- ✅ Date/number formatting localized

### الملفات المتوقعة - Expected Files
- `src/contexts/LanguageContext.tsx`
- `src/utils/translations.ts`
- `src/locales/ar.json`
- `src/locales/en.json`

---

## 📱 Prompt 1.5: PWA Configuration & Offline Support

### السياق والمرجع - Context & Reference
According to the PWA requirements in `docs/PRD-for-System.md`, implement Progressive Web App functionality with offline capabilities.

### المهمة المطلوبة - Required Task
Configure the complete PWA setup including offline functionality, service workers, and caching strategies as specified in the PRD.

### التفاصيل التقنية - Technical Details

**PWA Requirements from PRD:**
1. Installable on mobile and desktop devices
2. Offline transaction recording capability
3. Automatic synchronization when connectivity returns
4. App-like experience without browser UI
5. Push notifications support
6. Optimized loading performance

**Service Worker Implementation:**
- Cache critical app shell
- Store transactions offline
- Sync when online
- Handle background updates

**Manifest Configuration:**
```json
{
  "name": "Mali Al-Mohtarif",
  "short_name": "Mali",
  "description": "Financial Management System",
  "theme_color": "#0D47A1",
  "background_color": "#121212",
  "display": "standalone",
  "orientation": "portrait-primary"
}
```

### معايير القبول - Acceptance Criteria
- ✅ App installable on devices
- ✅ Offline functionality working
- ✅ Service worker caching implemented
- ✅ Sync working when online
- ✅ Performance optimized
- ✅ Manifest file configured properly

### الملفات المتوقعة - Expected Files
- `public/manifest.json`
- `src/sw.ts`
- `src/utils/offline.ts`
- `vite.config.ts` (PWA plugin configuration)

---

## 🔗 Phase 1 Completion Checklist

### تحقق من الإنجاز - Completion Verification

قبل الانتقال للمرحلة التالية، تأكد من:

- [ ] **Authentication System**: Login, logout, role management working
- [ ] **Database Schema**: All tables created and configured properly
- [ ] **UI Foundation**: Layout, design system, responsive design working
- [ ] **Internationalization**: Arabic/English support with RTL working
- [ ] **PWA Configuration**: Offline functionality and installation working
- [ ] **Supabase Integration**: Database connection and queries working
- [ ] **Role-Based Access**: Different user roles have appropriate permissions

### اختبارات المطلوبة - Required Tests

1. **Login/Logout Flow**: Test with different user roles
2. **Language Switching**: Verify RTL/LTR layouts
3. **Responsive Design**: Test on mobile, tablet, desktop
4. **Offline Functionality**: Test app behavior without internet
5. **Database Queries**: Verify all CRUD operations
6. **Role Permissions**: Ensure proper access restrictions

### الخطوة التالية - Next Step

بعد التأكد من اكتمال جميع متطلبات المرحلة الأولى، انتقل إلى:
**`02-Phase-2-Core-Features-Prompts.md`**

---

**ملاحظة مهمة**: استخدم وثيقة PRD الموجودة في `docs/PRD-for-System.md` كمرجع نهائي عند أي غموض أو تساؤل في التنفيذ.