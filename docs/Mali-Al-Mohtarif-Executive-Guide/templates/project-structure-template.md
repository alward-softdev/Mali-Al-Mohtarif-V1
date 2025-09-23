# Mali Al-Mohtarif - Project Structure Template
# قالب هيكل المشروع

## نظرة عامة - Overview

هذا القالب يوضح الهيكل المثالي لمشروع "Mali Al-Mohtarif" مع تنظيم الملفات والمجلدات بطريقة احترافية ومنطقية.

This template shows the ideal structure for the "Mali Al-Mohtarif" project with professional and logical organization of files and folders.

## 📁 هيكل المشروع الكامل - Complete Project Structure

```
Mali-Al-Mohtarif/
├── 📁 public/
│   ├── 📄 index.html
│   ├── 📄 manifest.json
│   ├── 📄 sw.js (Service Worker)
│   ├── 📁 icons/
│   │   ├── 🖼️ icon-192x192.png
│   │   ├── 🖼️ icon-512x512.png
│   │   └── 🖼️ favicon.ico
│   └── 📁 locales/
│       ├── 📄 ar.json
│       └── 📄 en.json
│
├── 📁 src/
│   ├── 📄 main.tsx
│   ├── 📄 App.tsx
│   ├── 📄 index.css
│   ├── 📄 vite-env.d.ts
│   │
│   ├── 📁 components/
│   │   ├── 📁 Layout/
│   │   │   ├── 📄 Header.tsx
│   │   │   ├── 📄 Sidebar.tsx
│   │   │   ├── 📄 Layout.tsx
│   │   │   └── 📄 MobileNavigation.tsx
│   │   │
│   │   ├── 📁 Auth/
│   │   │   ├── 📄 LoginPage.tsx
│   │   │   ├── 📄 PasswordRecovery.tsx
│   │   │   ├── 📄 TwoFactorAuth.tsx
│   │   │   └── 📄 UserProfile.tsx
│   │   │
│   │   ├── 📁 Dashboard/
│   │   │   ├── 📄 KPICard.tsx
│   │   │   ├── 📄 ExpenseChart.tsx
│   │   │   ├── 📄 CashFlowChart.tsx
│   │   │   ├── 📄 ContractorChart.tsx
│   │   │   └── 📄 RecentTransactions.tsx
│   │   │
│   │   ├── 📁 Transactions/
│   │   │   ├── 📄 TransactionForm.tsx
│   │   │   ├── 📄 TransactionTable.tsx
│   │   │   ├── 📄 TransactionFilters.tsx
│   │   │   ├── 📄 TransactionRow.tsx
│   │   │   └── 📄 BulkTransactionUpload.tsx
│   │   │
│   │   ├── 📁 Contractors/
│   │   │   ├── 📄 ContractorDashboard.tsx
│   │   │   ├── 📄 ContractorTable.tsx
│   │   │   ├── 📄 ContractorForm.tsx
│   │   │   ├── 📄 ContractorProfile.tsx
│   │   │   ├── 📄 ContractorPerformanceChart.tsx
│   │   │   └── 📄 ContractorDocuments.tsx
│   │   │
│   │   ├── 📁 Loans/
│   │   │   ├── 📄 LoanForm.tsx
│   │   │   ├── 📄 LoanTable.tsx
│   │   │   ├── 📄 RepaymentForm.tsx
│   │   │   ├── 📄 LoanAnalytics.tsx
│   │   │   └── 📄 LoanStatusTracker.tsx
│   │   │
│   │   ├── 📁 PersonalFinance/
│   │   │   ├── 📄 PersonalFinanceGuard.tsx
│   │   │   ├── 📄 PersonalFinanceAuth.tsx
│   │   │   ├── 📄 PersonalKPICards.tsx
│   │   │   ├── 📄 PersonalTransactionForm.tsx
│   │   │   ├── 📄 PersonalGoalForm.tsx
│   │   │   ├── 📄 BudgetManager.tsx
│   │   │   └── 📄 ExpenseCategoryChart.tsx
│   │   │
│   │   ├── 📁 Reports/
│   │   │   ├── 📄 ReportBuilder.tsx
│   │   │   ├── 📄 ReportViewer.tsx
│   │   │   ├── 📄 StandardReports.tsx
│   │   │   ├── 📄 ReportScheduler.tsx
│   │   │   └── 📄 ReportExporter.tsx
│   │   │
│   │   ├── 📁 Analytics/
│   │   │   ├── 📄 AdvancedAnalyticsDashboard.tsx
│   │   │   ├── 📄 CashFlowForecastChart.tsx
│   │   │   ├── 📄 ExpenseTrendAnalysis.tsx
│   │   │   ├── 📄 RiskAnalysis.tsx
│   │   │   └── 📄 PredictiveInsights.tsx
│   │   │
│   │   ├── 📁 Accounts/
│   │   │   ├── 📄 AccountTree.tsx
│   │   │   ├── 📄 AccountForm.tsx
│   │   │   ├── 📄 AccountSearch.tsx
│   │   │   └── 📄 AccountImportExport.tsx
│   │   │
│   │   ├── 📁 Treasury/
│   │   │   ├── 📄 TreasuryBalance.tsx
│   │   │   ├── 📄 BankReconciliation.tsx
│   │   │   └── 📄 CurrencyConverter.tsx
│   │   │
│   │   ├── 📁 Currency/
│   │   │   ├── 📄 ExchangeRateManager.tsx
│   │   │   ├── 📄 CurrencyDisplay.tsx
│   │   │   └── 📄 CurrencySelector.tsx
│   │   │
│   │   └── 📁 Common/
│   │       ├── 📄 SearchBar.tsx
│   │       ├── 📄 AdvancedFilters.tsx
│   │       ├── 📄 SavedFilters.tsx
│   │       ├── 📄 VirtualizedTable.tsx
│   │       ├── 📄 LoadingSpinner.tsx
│   │       ├── 📄 ErrorBoundary.tsx
│   │       ├── 📄 ConfirmDialog.tsx
│   │       └── 📄 NotificationToast.tsx
│   │
│   ├── 📁 pages/
│   │   ├── 📄 Dashboard.tsx
│   │   ├── 📄 Transactions.tsx
│   │   ├── 📄 Contractors.tsx
│   │   ├── 📄 ContractorProfile.tsx
│   │   ├── 📄 Loans.tsx
│   │   ├── 📄 ChartOfAccounts.tsx
│   │   ├── 📄 Reports.tsx
│   │   ├── 📄 Analytics.tsx
│   │   └── 📁 PersonalFinance/
│   │       ├── 📄 PersonalDashboard.tsx
│   │       ├── 📄 PersonalTransactions.tsx
│   │       ├── 📄 PersonalGoals.tsx
│   │       └── 📄 PersonalBudgets.tsx
│   │
│   ├── 📁 contexts/
│   │   ├── 📄 AuthContext.tsx
│   │   ├── 📄 LanguageContext.tsx
│   │   ├── 📄 DataContext.tsx
│   │   └── 📄 PersonalFinanceContext.tsx
│   │
│   ├── 📁 hooks/
│   │   ├── 📄 useAuth.ts
│   │   ├── 📄 useTransactions.ts
│   │   ├── 📄 useContractors.ts
│   │   ├── 📄 useLoans.ts
│   │   ├── 📄 useChartOfAccounts.ts
│   │   ├── 📄 useTreasuryBalance.ts
│   │   ├── 📄 useCurrency.ts
│   │   ├── 📄 useSearch.ts
│   │   ├── 📄 useCachedData.ts
│   │   ├── 📄 useSupabaseRealtime.ts
│   │   └── 📄 usePersonalFinance.ts
│   │
│   ├── 📁 services/
│   │   ├── 📄 supabaseClient.ts
│   │   ├── 📄 AuthenticationService.ts
│   │   ├── 📄 EncryptionService.ts
│   │   ├── 📄 PrivacyComplianceService.ts
│   │   └── 📄 NotificationService.ts
│   │
│   ├── 📁 utils/
│   │   ├── 📄 treasuryLogic.ts
│   │   ├── 📄 dailyLaborRules.ts
│   │   ├── 📄 loanCalculations.ts
│   │   ├── 📄 currencyUtils.ts
│   │   ├── 📄 dateUtils.ts
│   │   ├── 📄 formatters.ts
│   │   ├── 📄 validators.ts
│   │   ├── 📄 exportUtils.ts
│   │   ├── 📄 searchUtils.ts
│   │   ├── 📄 analyticsCalculations.ts
│   │   ├── 📄 forecastingAlgorithms.ts
│   │   ├── 📄 reportGeneration.ts
│   │   ├── 📄 performance.ts
│   │   ├── 📄 monitoring.ts
│   │   └── 📄 dataSync.ts
│   │
│   ├── 📁 types/
│   │   ├── 📄 index.ts
│   │   ├── 📄 auth.ts
│   │   ├── 📄 transactions.ts
│   │   ├── 📄 contractors.ts
│   │   ├── 📄 loans.ts
│   │   ├── 📄 accounts.ts
│   │   ├── 📄 reports.ts
│   │   ├── 📄 analytics.ts
│   │   └── 📄 personalFinance.ts
│   │
│   ├── 📁 data/
│   │   ├── 📄 initialData.ts
│   │   ├── 📄 defaultAccounts.ts
│   │   ├── 📄 sampleData.ts
│   │   └── 📄 constants.ts
│   │
│   └── 📁 styles/
│       ├── 📄 globals.css
│       ├── 📄 components.css
│       ├── 📄 utilities.css
│       └── 📄 themes.css
│
├── 📁 supabase/
│   ├── 📁 migrations/
│   │   ├── 📄 001_auth_setup.sql
│   │   ├── 📄 002_chart_of_accounts.sql
│   │   ├── 📄 003_transactions_table.sql
│   │   ├── 📄 004_contractors_table.sql
│   │   ├── 📄 005_loans_table.sql
│   │   ├── 📄 006_personal_finance_tables.sql
│   │   ├── 📄 007_daily_labor_relationships.sql
│   │   ├── 📄 008_loans_system.sql
│   │   ├── 📄 009_exchange_rates.sql
│   │   ├── 📄 010_personal_finance_schema.sql
│   │   ├── 📄 011_personal_goals_budgets.sql
│   │   ├── 📄 012_contractor_enhancements.sql
│   │   ├── 📄 013_production_indexes.sql
│   │   ├── 📄 014_security_enhancements.sql
│   │   └── 📄 015_production_setup.sql
│   │
│   ├── 📁 functions/
│   │   ├── 📄 treasury-calculations.ts
│   │   ├── 📄 process-daily-labor.ts
│   │   ├── 📄 scheduled-reports.ts
│   │   └── 📄 audit-logging.ts
│   │
│   └── 📁 seed/
│       ├── 📄 default_data.sql
│       ├── 📄 sample_transactions.sql
│       └── 📄 test_users.sql
│
├── 📁 tests/
│   ├── 📁 unit/
│   │   ├── 📄 treasuryLogic.test.ts
│   │   ├── 📄 dailyLaborRules.test.ts
│   │   ├── 📄 loanCalculations.test.ts
│   │   └── 📄 currencyUtils.test.ts
│   │
│   ├── 📁 integration/
│   │   ├── 📄 transactionFlow.test.ts
│   │   ├── 📄 contractorManagement.test.ts
│   │   └── 📄 loanManagement.test.ts
│   │
│   ├── 📁 e2e/
│   │   ├── 📄 financial-workflow.cy.ts
│   │   ├── 📄 contractor-management.cy.ts
│   │   ├── 📄 personal-finance.cy.ts
│   │   └── 📄 performance.cy.ts
│   │
│   └── 📁 fixtures/
│       ├── 📄 sampleTransactions.json
│       ├── 📄 sampleContractors.json
│       └── 📄 sampleLoans.json
│
├── 📁 docs/
│   ├── 📄 PRD-for-System.md (المرجع الأساسي)
│   ├── 📄 user-manual.md
│   ├── 📄 admin-guide.md
│   ├── 📄 deployment-guide.md
│   ├── 📄 api-documentation.md
│   └── 📁 Mali-Al-Mohtarif-Executive-Guide/
│       ├── 📄 00-Project-Setup-Guide.md
│       ├── 📄 01-Phase-1-Foundation-Prompts.md
│       ├── 📄 02-Phase-2-Core-Features-Prompts.md
│       ├── 📄 03-Phase-3-Business-Logic-Prompts.md
│       ├── 📄 04-Phase-4-Personal-Finance-Prompts.md
│       ├── 📄 05-Phase-5-Advanced-Features-Prompts.md
│       ├── 📄 06-Phase-6-Production-Prompts.md
│       └── 📁 templates/
│           ├── 📄 project-structure-template.md
│           └── 📄 ai-agent-instructions-template.md
│
├── 📁 scripts/
│   ├── 📄 setup-dev.sh
│   ├── 📄 deploy-production.sh
│   ├── 📄 backup-database.sh
│   └── 📄 run-tests.sh
│
├── 📁 .github/
│   └── 📁 workflows/
│       ├── 📄 ci.yml
│       ├── 📄 deploy.yml
│       └── 📄 security-scan.yml
│
├── 📄 package.json
├── 📄 package-lock.json
├── 📄 tsconfig.json
├── 📄 tsconfig.app.json
├── 📄 tsconfig.node.json
├── 📄 vite.config.ts
├── 📄 vite.config.production.ts
├── 📄 tailwind.config.js
├── 📄 postcss.config.js
├── 📄 eslint.config.js
├── 📄 jest.config.js
├── 📄 cypress.config.ts
├── 📄 .env.example
├── 📄 .env.development
├── 📄 .env.production
├── 📄 .gitignore
├── 📄 README.md
└── 📄 CHANGELOG.md
```

## 📋 وصف المجلدات الرئيسية - Main Folders Description

### 📁 `src/components/`
يحتوي على جميع مكونات React المنظمة حسب الوظيفة:
- **Layout**: مكونات التخطيط الأساسية
- **Auth**: مكونات المصادقة والأمان
- **Dashboard**: مكونات لوحة المعلومات
- **Transactions**: مكونات إدارة المعاملات
- **Contractors**: مكونات إدارة المقاولين
- **Loans**: مكونات إدارة القروض
- **PersonalFinance**: مكونات الشؤون المالية الشخصية
- **Reports**: مكونات التقارير
- **Analytics**: مكونات التحليلات المتقدمة
- **Common**: مكونات مشتركة قابلة لإعادة الاستخدام

### 📁 `src/pages/`
صفحات التطبيق الرئيسية مع التوجيه (Routing)

### 📁 `src/contexts/`
React Contexts لإدارة الحالة العامة للتطبيق

### 📁 `src/hooks/`
Custom React Hooks لمنطق الأعمال والبيانات

### 📁 `src/services/`
خدمات التطبيق والتكامل مع APIs الخارجية

### 📁 `src/utils/`
وظائف مساعدة ومنطق الأعمال المشترك

### 📁 `src/types/`
تعريفات TypeScript للبيانات والواجهات

### 📁 `supabase/`
ملفات قاعدة البيانات والوظائف الخلفية:
- **migrations**: ملفات ترحيل قاعدة البيانات
- **functions**: Edge Functions للمعالجة الخلفية
- **seed**: بيانات أولية للنظام

### 📁 `tests/`
اختبارات شاملة للنظام:
- **unit**: اختبارات الوحدة
- **integration**: اختبارات التكامل
- **e2e**: اختبارات النهاية للنهاية

### 📁 `docs/`
وثائق المشروع والأدلة

## 🎯 مبادئ التنظيم - Organization Principles

### 1. **فصل الاهتمامات (Separation of Concerns)**
كل مجلد له غرض محدد ووظيفة واضحة

### 2. **قابلية إعادة الاستخدام (Reusability)**
المكونات المشتركة في مجلد `Common` منفصل

### 3. **قابلية الصيانة (Maintainability)**
هيكل واضح يسهل العثور على الملفات وتعديلها

### 4. **قابلية التوسع (Scalability)**
هيكل يدعم إضافة ميزات جديدة دون تعقيد

### 5. **اتباع المعايير (Standards Compliance)**
اتباع أفضل الممارسات في تطوير React و TypeScript

## 📝 ملاحظات مهمة - Important Notes

1. **استخدم هذا الهيكل كدليل** عند إنشاء المشروع
2. **حافظ على التنظيم** عند إضافة ملفات جديدة
3. **اتبع نمط التسمية** المحدد في كل مجلد
4. **استخدم TypeScript** لجميع الملفات الجديدة
5. **أضف اختبارات** لكل ميزة جديدة

هذا الهيكل يضمن مشروعاً منظماً وقابلاً للصيانة والتطوير المستقبلي.