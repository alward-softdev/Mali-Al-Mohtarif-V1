# Mali Al-Mohtarif - AI Agent Implementation Guide for Bolt.new
# دليل تنفيذ وكيل الذكاء الاصطناعي لمنصة Bolt.new

## 🎯 نظرة عامة - Overview

هذا الدليل الشامل مصمم خصيصاً لتوجيه أي AI Agent داخل منصة Bolt.new لتطوير مشروع "Mali Al-Mohtarif" من البداية للنهاية، مع الاعتماد على وثيقة PRD كمرجع نهائي للحقيقة.

This comprehensive guide is specifically designed to direct any AI Agent within the Bolt.new platform to develop the "Mali Al-Mohtarif" project from start to finish, relying on the PRD document as the ultimate source of truth.

---

## 🚀 كيفية استخدام هذا الدليل في Bolt.new

### الخطوة 1: إعداد المرجع الأساسي
```bash
# في كل prompt، ابدأ بهذا النص:
"Based on the comprehensive PRD document located at `docs/PRD-for-System.md` in the current project root, which serves as the ultimate source of truth for the Mali Al-Mohtarif financial management system..."
```

### الخطوة 2: اتباع المراحل بالترتيب
1. **Phase 1**: Foundation (Authentication, Database, UI Foundation)
2. **Phase 2**: Core Features (Dashboard, Transactions, Chart of Accounts)
3. **Phase 3**: Business Logic (Treasury Logic, Daily Labor Rules, Loans)
4. **Phase 4**: Personal Finance (Isolated Module)
5. **Phase 5**: Advanced Features (Contractor Management, Reports, Analytics)
6. **Phase 6**: Production (Optimization, Security, Testing, Deployment)

### الخطوة 3: استخدام الأوامر (Prompts) الجاهزة
كل مرحلة تحتوي على أوامر مفصلة جاهزة للاستخدام المباشر في Bolt.new.

---

## 📋 دليل التنفيذ خطوة بخطوة

### 🔧 Phase 1: Foundation Setup

#### Prompt 1.1: Authentication System
```
Based on the comprehensive PRD document located at `docs/PRD-for-System.md`, implement the complete authentication and user management system according to Requirement 1: Authentication and User Management.

Create a secure authentication system with:
- Email/password login with "Remember Me" functionality
- Account lockout after 5 failed attempts (30-minute lockout)
- Automatic logout after 30 minutes of inactivity
- Role-based access control (Admin, SecurityGuard, Viewer)
- Password recovery with 1-hour time-limited links
- Comprehensive audit trails for all authentication events

Technical Requirements:
- Use Supabase Auth with custom user metadata for roles
- Implement React Context for authentication state
- Create protected route components
- Add session timeout handling
- Include proper TypeScript interfaces for User and AuthContext

Expected Files:
- src/contexts/AuthContext.tsx
- src/components/Auth/LoginPage.tsx
- src/components/Auth/PasswordRecovery.tsx
- supabase/migrations/001_auth_setup.sql

Ensure the system follows the exact specifications in the PRD document.
```

#### Prompt 1.2: Database Schema Setup
```
Following the comprehensive PRD at `docs/PRD-for-System.md`, implement the complete Supabase database schema for the Mali Al-Mohtarif financial management system.

Create the complete database structure including:
1. Chart of Accounts with exact hierarchy from PRD section 3.5.4
2. Transactions table with multi-currency support
3. Contractors table with performance tracking
4. Loans table with automated status management
5. Personal Finance tables (completely isolated)
6. All necessary indexes for production performance
7. Row Level Security (RLS) policies for data protection

Critical Business Rules to Implement:
- Main Cash Account (1100) special logic
- Daily Labor Wages auto-posting rule (accounts 2301 → 2101-2106)
- Multi-currency support (YER, USD, SAR)
- Complete data isolation for personal finance module

Expected Files:
- supabase/migrations/002_chart_of_accounts.sql
- supabase/migrations/003_transactions_table.sql
- supabase/migrations/004_contractors_table.sql
- supabase/migrations/005_loans_table.sql
- supabase/migrations/006_personal_finance_tables.sql
- supabase/seed/default_data.sql

Load all default Chart of Accounts data exactly as specified in PRD section 3.5.4.
```

#### Prompt 1.3: UI Foundation & Design System
```
According to the UI/UX specifications in `docs/PRD-for-System.md`, implement the complete design system and layout foundation for Mali Al-Mohtarif.

Create a modern, professional design system with:
- Dark theme with glassmorphism effects
- Color palette: Primary #0D47A1, Secondary #00897B, Success #2E7D32, Warning #FFB300, Error #D32F2F
- Typography: Arabic (Tajawal), English (Poppins) with RTL support
- Responsive breakpoints: Mobile 320px-599px, Tablet 600px-1023px, Desktop 1024px+
- Layout components: Header, Sidebar, Main Layout with mobile navigation

Design Requirements:
- Mobile-first responsive design
- Touch-friendly interface (44px minimum touch targets)
- Proper RTL layout for Arabic language
- Accessibility compliance (WCAG 2.1 AA)
- Smooth animations and micro-interactions

Expected Files:
- src/components/Layout/Header.tsx
- src/components/Layout/Sidebar.tsx
- src/components/Layout/Layout.tsx
- src/components/Layout/MobileNavigation.tsx
- src/styles/design-system.css

Ensure the design matches the premium, professional aesthetic specified in the PRD.
```

### 💰 Phase 2: Core Features

#### Prompt 2.1: Dashboard Implementation
```
Based on `docs/PRD-for-System.md` Requirement 6: Dashboard and Financial Overview, implement the complete dashboard system with real-time financial insights.

Create a comprehensive dashboard featuring:
- Currency-specific KPI cards (YER, USD, SAR) showing deposits, expenses, and net balance
- Treasury balance calculation using ONLY deposits (critical PRD business logic)
- Expense distribution pie chart by main accounts
- Cash flow trend line chart for last 30 days
- Contractor payment distribution bar chart
- Recent transactions list with filtering
- Real-time alerts for low balances and overdue loans

Critical Business Logic:
- Treasury actual balance = Sum of deposits ONLY
- Virtual balance = Deposits - Expenses - Loans (for information only)
- Multi-currency calculations handled separately
- Role-based data visibility (Admin sees all, SecurityGuard sees limited)

Expected Files:
- src/pages/Dashboard.tsx
- src/components/Dashboard/KPICard.tsx
- src/components/Dashboard/ExpenseChart.tsx
- src/components/Dashboard/CashFlowChart.tsx
- src/components/Dashboard/RecentTransactions.tsx
- src/hooks/useDashboardData.ts

Ensure all calculations follow the exact treasury logic specified in PRD section 3.1.
```

#### Prompt 2.2: Transaction Management System
```
According to `docs/PRD-for-System.md` Requirement 5: Transaction Management and Daily Ledger, implement the complete transaction management system with smart entry form and advanced table.

Create a sophisticated transaction system with:
- Smart entry form with dynamic behavior:
  * Deposit → automatically sets account to 1100 (Main Cash Account)
  * Expense/Loan → allows account selection without affecting main balance
- Multi-currency support (YER, USD, SAR) with exchange rate handling
- Document attachment (JPG, PNG, PDF, 5MB limit, up to 5 per transaction)
- Advanced transaction table with filtering, search, pagination
- Export capabilities (CSV, Excel, PDF)
- Real-time validation and error handling

Business Rules Implementation:
- Only deposits affect treasury actual balance
- Daily labor transactions (230101-230106) auto-post to contractor accounts
- Comprehensive audit trail for all changes
- Role-based transaction visibility and editing permissions

Expected Files:
- src/pages/Transactions.tsx
- src/components/Transactions/TransactionForm.tsx
- src/components/Transactions/TransactionTable.tsx
- src/components/Transactions/TransactionFilters.tsx
- src/hooks/useTransactions.ts
- src/utils/transactionValidation.ts

Implement the exact business logic specified in PRD sections 3.1 and 3.4.
```

### 🏗️ Phase 3: Business Logic Implementation

#### Prompt 3.1: Treasury Business Logic
```
Based on `docs/PRD-for-System.md` Requirement 2: Treasury Management with Special Business Logic, implement the core treasury management system with unique business rules.

Implement the critical treasury logic where:
- ONLY deposits affect the actual balance of Main Cash Account (1100)
- Expenses and loans are recorded for tracking WITHOUT affecting main balance
- Multi-currency balances calculated separately (YER, USD, SAR)
- Bank reconciliation support with actual vs system balance comparison

Core Functions to Implement:
```typescript
const calculateTreasuryBalance = (transactions: Transaction[], currency: Currency): TreasuryBalance => {
  // Only deposits affect actual balance - CRITICAL BUSINESS RULE
  const deposits = transactions.filter(t => t.type === 'Deposit' && t.currency === currency);
  const expenses = transactions.filter(t => t.type === 'Expense' && t.currency === currency);
  const loans = transactions.filter(t => t.type === 'Loan' && t.currency === currency);
  
  return {
    actualBalance: deposits.reduce((sum, t) => sum + t.amount, 0), // ONLY deposits
    totalDeposits: deposits.reduce((sum, t) => sum + t.amount, 0),
    totalExpenses: expenses.reduce((sum, t) => sum + t.amount, 0),
    totalLoans: loans.reduce((sum, t) => sum + t.amount, 0),
    virtualBalance: deposits.reduce((sum, t) => sum + t.amount, 0) - 
                   expenses.reduce((sum, t) => sum + t.amount, 0) - 
                   loans.reduce((sum, t) => sum + t.amount, 0)
  };
};
```

Expected Files:
- src/utils/treasuryLogic.ts
- src/components/Treasury/TreasuryBalance.tsx
- src/components/Treasury/BankReconciliation.tsx
- src/hooks/useTreasuryBalance.ts

This is the CORE business logic - implement exactly as specified in PRD section 3.1.
```

#### Prompt 3.2: Daily Labor Posting Rule
```
Following `docs/PRD-for-System.md` Requirement 4: Special Daily Labor Wages Business Rule, implement the automatic posting system for daily labor expenses.

Implement the special rule where transactions in daily labor sub-accounts (230101-230106) automatically create corresponding transactions in contractor accounts (2101-2106):

Mapping Rules:
- 230101 (Daily wages - Plumbing) → 2101 (Plumbing Contractor)
- 230102 (Daily wages - Electrical) → 2102 (Electrical Contractor)
- 230103 (Daily wages - Gypsum/Decor) → 2103 (Gypsum/Decor Contractor)
- 230104 (Daily wages - Aluminum) → 2104 (Aluminum Contractor)
- 230105 (Daily wages - Tiles) → 2105 (Tiles/Marble Contractor)
- 230106 (Daily wages - Painting) → 2106 (Painting Contractor)

Implementation Requirements:
- Automatic posting when daily labor transaction is created
- Posted transaction marked with "[صرفة يومية]" prefix
- Maintain audit trail linking original and posted transactions
- Update posted transaction when original is modified
- Delete posted transaction when original is deleted
- Contractor reports show both direct payments and posted daily wages

Expected Files:
- src/utils/dailyLaborRules.ts
- src/hooks/useDailyLaborPosting.ts
- supabase/migrations/007_daily_labor_relationships.sql
- supabase/functions/process-daily-labor.ts

This rule is CRITICAL for accurate contractor cost tracking as specified in PRD section 3.5.5.
```

### 👤 Phase 4: Personal Finance Module

#### Prompt 4.1: Personal Finance Isolation
```
According to `docs/PRD-for-System.md` Requirement 9: Personal Finance Module (Isolated), implement the completely isolated personal finance system.

Create a secure, isolated personal finance module with:
- Complete data separation using separate database schema (personal_finance.*)
- Additional authentication layer (Admin users only)
- 15-minute session timeout for personal finance access
- Visual distinction showing personal finance mode
- Separate contexts and hooks for personal data

Security Requirements:
- RLS policies ensuring complete data isolation
- Additional authentication prompt before accessing personal finance
- Separate backup processes for personal vs project data
- Clear visual indicators when in personal finance mode

Personal Finance Features:
- Personal accounts management (Cash, Bank, Investment, Credit)
- Personal transaction recording with custom categories
- Personal budgeting and goal tracking
- Personal financial analytics and reporting

Expected Files:
- src/contexts/PersonalFinanceContext.tsx
- src/components/PersonalFinance/PersonalFinanceGuard.tsx
- src/components/PersonalFinance/PersonalFinanceAuth.tsx
- src/pages/PersonalFinance/PersonalDashboard.tsx
- supabase/migrations/010_personal_finance_schema.sql

CRITICAL: Ensure complete isolation from project data as specified in PRD section 3.7.
```

### 📊 Phase 5: Advanced Features

#### Prompt 5.1: Contractor Management System
```
Based on `docs/PRD-for-System.md` Requirement 7: Contractor Management and Tracking, implement the comprehensive contractor management system.

Create advanced contractor management with:
- Detailed contractor profiles with contact info and contract details
- Payment tracking including direct payments and posted daily labor amounts
- Progress monitoring with completion percentages and milestones
- Performance metrics and analytics
- Document management for contracts and certificates
- Performance scoring and efficiency analysis

Contractor Analytics:
- Payment vs progress correlation analysis
- Budget adherence tracking
- Time performance ratings
- Quality assessments
- Cost efficiency metrics

Integration Requirements:
- Automatic updates from transaction system
- Daily labor posting integration
- Real-time progress tracking
- Performance trend analysis

Expected Files:
- src/pages/ContractorProfile.tsx
- src/components/Contractors/ContractorDashboard.tsx
- src/components/Contractors/ContractorPerformanceChart.tsx
- src/components/Contractors/ContractorTable.tsx
- src/hooks/useContractors.ts
- supabase/migrations/012_contractor_enhancements.sql

Implement comprehensive contractor tracking as specified in PRD section 3.6.
```

#### Prompt 5.2: Reporting System
```
According to `docs/PRD-for-System.md` Requirement 10: Reporting and Analytics, implement the complete reporting system with custom report builder.

Create a comprehensive reporting system featuring:
- Standard reports (Financial Summary, Contractor Payments, Cash Flow Analysis, Loan Status)
- Custom report builder with drag-and-drop column selection
- Advanced filtering and parameter selection
- Multiple export formats (PDF, Excel, CSV)
- Automated report scheduling and email delivery
- Report templates and saved configurations

Standard Reports to Implement:
1. Financial Summary Report (treasury balances, expenses by account)
2. Contractor Payments Report (all payments with progress tracking)
3. Cash Flow Analysis (inflows, outflows, trends)
4. Loan Status Report (all loans with repayment status)

Custom Report Builder Features:
- Field selection from all available data
- Date range and filter configuration
- Grouping and sorting options
- Calculated fields and aggregations
- Report preview and validation

Expected Files:
- src/pages/Reports.tsx
- src/components/Reports/ReportBuilder.tsx
- src/components/Reports/ReportViewer.tsx
- src/components/Reports/StandardReports.tsx
- src/utils/reportGeneration.ts
- src/utils/reportExport.ts

Implement comprehensive reporting as specified in PRD section 3.8.
```

### 🚀 Phase 6: Production Deployment

#### Prompt 6.1: Production Optimization
```
Based on the performance requirements throughout `docs/PRD-for-System.md`, implement comprehensive production optimizations.

Optimize the system for production with:
- Database performance optimization (indexes, query optimization)
- Frontend performance (code splitting, lazy loading, virtual scrolling)
- Caching strategies (service worker, application cache)
- Performance monitoring and alerting
- Core Web Vitals optimization

Performance Targets:
- Page load time under 3 seconds
- Transaction processing under 2 seconds
- Report generation under 10 seconds
- 99.9% uptime during business hours
- Support for 10 concurrent users
- Handle 1,000 transactions per day

Optimization Areas:
- Database indexes for all frequently queried columns
- Virtual scrolling for large transaction lists
- Debounced search inputs (300ms delay)
- Memoized expensive calculations
- Service worker caching for offline functionality

Expected Files:
- src/utils/performance.ts
- src/components/Common/VirtualizedTable.tsx
- src/hooks/useCachedData.ts
- public/sw.js
- supabase/migrations/013_production_indexes.sql

Ensure all performance requirements from the PRD are met.
```

#### Prompt 6.2: Security & Compliance
```
According to `docs/PRD-for-System.md` Requirement 13: Security and Data Protection, implement comprehensive security measures for production.

Implement advanced security features:
- Enhanced authentication with 2FA support
- Data encryption for sensitive information
- Comprehensive audit logging
- GDPR compliance features (data export, anonymization)
- Security monitoring and alerting
- Vulnerability scanning and protection

Security Measures:
- Account lockout after 5 failed attempts (30-minute lockout)
- Session timeout enforcement (30 minutes)
- Password policy enforcement (12+ chars, complexity requirements)
- Data encryption at rest and in transit
- Comprehensive audit trails for all financial transactions
- GDPR "Right to be Forgotten" implementation

Expected Files:
- src/services/AuthenticationService.ts
- src/services/EncryptionService.ts
- src/services/PrivacyComplianceService.ts
- src/components/Auth/TwoFactorAuth.tsx
- supabase/migrations/014_security_enhancements.sql
- supabase/functions/audit-logging.ts

Implement all security requirements specified in PRD section 4.3.
```

---

## 🎯 Bolt.new Specific Implementation Tips

### 1. **استخدام المرجع الأساسي**
```bash
# في بداية كل prompt في Bolt.new:
"Based on the comprehensive PRD document located at `docs/PRD-for-System.md` in the current project root..."
```

### 2. **تقسيم المهام الكبيرة**
- لا تحاول تنفيذ مرحلة كاملة في prompt واحد
- قسم كل مرحلة إلى مهام أصغر (2-3 مكونات في المرة الواحدة)
- تأكد من اكتمال كل مهمة قبل الانتقال للتالية

### 3. **التحقق من التقدم**
```bash
# بعد كل مهمة، استخدم:
"Verify that the implementation follows the PRD requirements exactly. Test the functionality and ensure all business rules are working correctly."
```

### 4. **معالجة الأخطاء**
```bash
# عند مواجهة أخطاء:
"There seems to be an issue with [specific problem]. Please review the PRD requirements in section [X.X] and fix the implementation to match the specifications exactly."
```

### 5. **طلب التوضيح**
```bash
# عند عدم الوضوح:
"I need clarification on the PRD requirement in section [X.X]. Please explain how [specific feature] should work according to the business logic described in the PRD."
```

---

## 📋 Checklist للتحقق من الإنجاز

### ✅ Phase 1 Completion
- [ ] Authentication system working with all roles
- [ ] Database schema created with all tables and relationships
- [ ] UI foundation with responsive design and RTL support
- [ ] Language switching (Arabic/English) functional
- [ ] PWA configuration complete

### ✅ Phase 2 Completion  
- [ ] Dashboard showing correct KPIs and charts
- [ ] Treasury balance calculated correctly (deposits only)
- [ ] Transaction management with smart form working
- [ ] Chart of Accounts loaded with PRD data
- [ ] Multi-currency support functional

### ✅ Phase 3 Completion
- [ ] Treasury business logic implemented exactly per PRD
- [ ] Daily labor posting rule working (230101-230106 → 2101-2106)
- [ ] Loan management with automatic status updates
- [ ] Multi-currency exchange rate management
- [ ] All business rules tested and verified

### ✅ Phase 4 Completion
- [ ] Personal finance module completely isolated
- [ ] Additional authentication for personal finance working
- [ ] Personal dashboard and transaction management functional
- [ ] Personal goals and budgeting features working
- [ ] Data isolation verified through testing

### ✅ Phase 5 Completion
- [ ] Advanced contractor management with performance tracking
- [ ] Comprehensive reporting system with custom builder
- [ ] Advanced analytics with forecasting and trends
- [ ] All export formats working properly
- [ ] Report scheduling functional

### ✅ Phase 6 Completion
- [ ] Production optimizations implemented
- [ ] Security measures fully deployed
- [ ] Comprehensive testing completed
- [ ] Performance requirements met
- [ ] System ready for live deployment

---

## 🆘 استكشاف الأخطاء وحلها

### مشاكل شائعة وحلولها:

#### 1. **خطأ في منطق الخزينة**
```bash
"The treasury balance calculation is incorrect. Please review PRD section 3.1 and ensure that ONLY deposits affect the actual balance. Expenses and loans should be tracked separately without affecting the main account balance."
```

#### 2. **قاعدة الصرفة اليومية لا تعمل**
```bash
"The daily labor posting rule is not working correctly. Please review PRD section 3.5.5 and ensure that transactions in accounts 230101-230106 automatically create corresponding transactions in contractor accounts 2101-2106."
```

#### 3. **عدم عزل البيانات الشخصية**
```bash
"The personal finance data is not properly isolated. Please review PRD section 3.7.1 and ensure complete data separation using separate database schema and additional authentication."
```

#### 4. **مشاكل في التصميم المتجاوب**
```bash
"The responsive design is not working correctly on mobile devices. Please review the UI/UX specifications in the PRD and ensure mobile-first design with proper touch targets and RTL support for Arabic."
```

---

## 🎉 النجاح في التنفيذ

عند اتباع هذا الدليل بدقة، ستحصل على:

1. **نظام مالي متكامل** يلبي جميع متطلبات PRD
2. **منطق تجاري صحيح** مع قواعد الخزينة والصرفة اليومية
3. **أمان متقدم** مع تشفير وسجلات مراجعة
4. **تصميم احترافي** متجاوب ومتعدد اللغات
5. **أداء محسن** يلبي جميع معايير السرعة
6. **نظام جاهز للإنتاج** مع مراقبة وصيانة

**تذكر**: وثيقة PRD في `docs/PRD-for-System.md` هي المرجع النهائي لجميع القرارات التطويرية. عند الشك، ارجع إليها دائماً.

---

**🏆 مبروك! أنت الآن جاهز لتطوير "Mali Al-Mohtarif" باستخدام Bolt.new مع ضمان الجودة والدقة في التنفيذ.**