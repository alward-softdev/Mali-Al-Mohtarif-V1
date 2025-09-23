# Mali Al-Mohtarif - Phase 5: Advanced Features Development Prompts  
# المرحلة الخامسة: أوامر تطوير الميزات المتقدمة

## نظرة عامة على المرحلة - Phase Overview

هذه المرحلة تركز على تطوير الميزات المتقدمة والتحليلات المعمقة، بما يشمل إدارة المقاولين المتقدمة، وأنظمة التقارير الشاملة، والتحليلات المالية المتطورة.

This phase focuses on developing advanced features and deep analytics, including advanced contractor management, comprehensive reporting systems, and sophisticated financial analytics.

---

## 👷 Prompt 5.1: Advanced Contractor Management System

### السياق والمرجع - Context & Reference
Based on `docs/PRD-for-System.md` **Requirement 7: Contractor Management and Tracking**, implement the comprehensive contractor management system with performance tracking and analytics.

### المهمة المطلوبة - Required Task
Create the complete contractor management system with detailed profiles, performance tracking, progress monitoring, and financial analytics as specified in the PRD.

### التفاصيل التقنية - Technical Details

**Enhanced Contractor Data Structure:**
```typescript
interface Contractor {
  id: string;
  name: string;
  specialty: string; // Based on account codes 2101-2107
  contact_info: {
    phone?: string;
    email?: string;
    address?: string;
    emergency_contact?: string;
  };
  contract_details: {
    contract_number: string;
    start_date: string;
    expected_end_date?: string;
    actual_end_date?: string;
    total_contract_value: number;
    currency: Currency;
    payment_terms?: string;
    scope_of_work?: string;
  };
  progress: {
    completion_percentage: number;
    milestones: ContractorMilestone[];
    quality_rating?: number; // 1-5 scale
    time_performance_rating?: number; // 1-5 scale
  };
  financial: {
    total_paid: number;
    direct_payments: number;
    daily_labor_payments: number;
    remaining_balance: number;
    last_payment_date?: string;
    payment_frequency?: string;
  };
  performance_metrics: ContractorPerformanceMetrics;
  documents: ContractorDocument[];
  created_at: string;
  created_by: string;
  is_active: boolean;
}

interface ContractorMilestone {
  id: string;
  name: string;
  description?: string;
  target_date: string;
  completion_date?: string;
  payment_amount?: number;
  status: 'pending' | 'in_progress' | 'completed' | 'overdue';
  notes?: string;
}

interface ContractorPerformanceMetrics {
  on_time_completion_rate: number; // Percentage
  budget_adherence_rate: number; // Percentage  
  quality_score: number; // Average rating
  payment_frequency_score: number; // Regularity score
  total_projects_completed?: number;
  average_project_duration?: number; // In days
  cost_overrun_frequency: number; // Percentage
}

interface ContractorDocument {
  id: string;
  name: string;
  type: 'contract' | 'invoice' | 'certificate' | 'permit' | 'photo' | 'other';
  file_url: string;
  upload_date: string;
  uploaded_by: string;
  size: number;
  description?: string;
}
```

**Advanced Contractor Dashboard:**
```typescript
const ContractorDashboard: React.FC = () => {
  const [contractors, setContractors] = useState<Contractor[]>([]);
  const [selectedPeriod, setSelectedPeriod] = useState<'month' | 'quarter' | 'year'>('month');

  const calculateContractorMetrics = (contractor: Contractor) => {
    const allPayments = getContractorTransactions(contractor.id);
    const directPayments = allPayments.filter(t => !t.is_posted_transaction);
    const dailyLaborPayments = allPayments.filter(t => t.is_posted_transaction);

    return {
      totalPaid: allPayments.reduce((sum, t) => sum + t.amount, 0),
      directPayments: directPayments.reduce((sum, t) => sum + t.amount, 0),
      dailyLaborPayments: dailyLaborPayments.reduce((sum, t) => sum + t.amount, 0),
      remainingBalance: contractor.contract_details.total_contract_value - 
                       allPayments.reduce((sum, t) => sum + t.amount, 0),
      completionPercentage: contractor.progress.completion_percentage,
      isOnSchedule: contractor.contract_details.expected_end_date ? 
                   new Date(contractor.contract_details.expected_end_date) >= new Date() : true,
      isWithinBudget: allPayments.reduce((sum, t) => sum + t.amount, 0) <= 
                     contractor.contract_details.total_contract_value,
      averagePaymentAmount: allPayments.length > 0 ? 
                           allPayments.reduce((sum, t) => sum + t.amount, 0) / allPayments.length : 0
    };
  };

  return (
    <div className="space-y-6">
      <div className="flex justify-between items-center">
        <h1 className="heading-1">إدارة المقاولين - Contractor Management</h1>
        <div className="flex gap-4">
          <select
            value={selectedPeriod}
            onChange={(e) => setSelectedPeriod(e.target.value as any)}
            className="input-primary"
          >
            <option value="month">هذا الشهر - This Month</option>
            <option value="quarter">هذا الربع - This Quarter</option>
            <option value="year">هذا العام - This Year</option>
          </select>
          <button className="btn-primary">
            <Plus className="w-4 h-4 mr-2" />
            مقاول جديد - New Contractor
          </button>
        </div>
      </div>

      {/* Contractor Overview Cards */}
      <div className="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-4 gap-6">
        <KPICard
          title="إجمالي المقاولين - Total Contractors"
          value={contractors.filter(c => c.is_active).length}
          icon={Users}
        />
        <KPICard
          title="مشاريع مكتملة - Completed Projects"
          value={contractors.filter(c => c.progress.completion_percentage === 100).length}
          icon={CheckCircle}
        />
        <KPICard
          title="متوسط التقدم - Average Progress"
          value={contractors.reduce((sum, c) => sum + c.progress.completion_percentage, 0) / contractors.length}
          suffix="%"
          icon={TrendingUp}
        />
        <KPICard
          title="إجمالي المدفوعات - Total Payments"
          value={contractors.reduce((sum, c) => sum + calculateContractorMetrics(c).totalPaid, 0)}
          currency="YER"
          icon={DollarSign}
        />
      </div>

      {/* Contractor List with Advanced Filters */}
      <ContractorTable 
        contractors={contractors}
        onContractorSelect={setSelectedContractor}
        filters={{
          specialty: [],
          status: [],
          performance: [],
          dateRange: null
        }}
      />

      {/* Performance Analytics */}
      <div className="grid grid-cols-1 xl:grid-cols-2 gap-6">
        <ContractorPerformanceChart contractors={contractors} />
        <ContractorBudgetAnalysis contractors={contractors} />
      </div>
    </div>
  );
};
```

**Contractor Profile Page:**
```typescript
const ContractorProfile: React.FC<{ contractorId: string }> = ({ contractorId }) => {
  const contractor = useContractor(contractorId);
  const transactions = useContractorTransactions(contractorId);
  const [activeTab, setActiveTab] = useState<'overview' | 'payments' | 'progress' | 'documents'>('overview');

  if (!contractor) return <div>Loading...</div>;

  const metrics = calculateContractorMetrics(contractor);

  return (
    <div className="space-y-6">
      {/* Contractor Header */}
      <div className="card">
        <div className="flex flex-col md:flex-row md:items-center justify-between">
          <div className="flex items-center gap-4">
            <div className="w-16 h-16 bg-primary/20 rounded-full flex items-center justify-center">
              <User className="w-8 h-8 text-primary" />
            </div>
            <div>
              <h1 className="heading-2">{contractor.name}</h1>
              <p className="text-gray-400">{contractor.specialty}</p>
              <div className="flex gap-4 mt-2 text-sm">
                <span className="flex items-center gap-1">
                  <Phone className="w-4 h-4" />
                  {contractor.contact_info.phone}
                </span>
                <span className="flex items-center gap-1">
                  <Mail className="w-4 h-4" />
                  {contractor.contact_info.email}
                </span>
              </div>
            </div>
          </div>
          
          <div className="flex gap-2 mt-4 md:mt-0">
            <button className="btn-secondary">
              <Edit className="w-4 h-4 mr-2" />
              تعديل - Edit
            </button>
            <button className="btn-primary">
              <Plus className="w-4 h-4 mr-2" />
              دفعة جديدة - New Payment
            </button>
          </div>
        </div>
      </div>

      {/* Quick Stats */}
      <div className="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-4 gap-4">
        <div className="bg-success/20 p-4 rounded-lg">
          <div className="text-success font-medium">التقدم المحرز - Progress</div>
          <div className="text-2xl font-bold">{contractor.progress.completion_percentage}%</div>
          <div className="text-sm text-gray-600">من العمل مكتمل</div>
        </div>
        
        <div className="bg-primary/20 p-4 rounded-lg">
          <div className="text-primary font-medium">إجمالي المدفوع - Total Paid</div>
          <div className="text-2xl font-bold">
            <CurrencyDisplay amount={metrics.totalPaid} currency={contractor.contract_details.currency} />
          </div>
          <div className="text-sm text-gray-600">من أصل {contractor.contract_details.total_contract_value.toLocaleString()}</div>
        </div>
        
        <div className="bg-warning/20 p-4 rounded-lg">
          <div className="text-warning font-medium">الرصيد المتبقي - Remaining</div>
          <div className="text-2xl font-bold">
            <CurrencyDisplay amount={metrics.remainingBalance} currency={contractor.contract_details.currency} />
          </div>
          <div className="text-sm text-gray-600">متبقي للدفع</div>
        </div>
        
        <div className="bg-secondary/20 p-4 rounded-lg">
          <div className="text-secondary font-medium">تقييم الأداء - Performance</div>
          <div className="text-2xl font-bold flex items-center">
            {contractor.progress.quality_rating || 0}
            <Star className="w-5 h-5 ml-1" />
          </div>
          <div className="text-sm text-gray-600">من 5 نجوم</div>
        </div>
      </div>

      {/* Tabs */}
      <div className="border-b">
        <nav className="-mb-px flex space-x-8">
          {[
            { key: 'overview', label: 'نظرة عامة - Overview' },
            { key: 'payments', label: 'المدفوعات - Payments' },
            { key: 'progress', label: 'التقدم - Progress' },
            { key: 'documents', label: 'المستندات - Documents' }
          ].map(tab => (
            <button
              key={tab.key}
              onClick={() => setActiveTab(tab.key as any)}
              className={`py-2 px-1 border-b-2 font-medium text-sm ${
                activeTab === tab.key
                  ? 'border-primary text-primary'
                  : 'border-transparent text-gray-500 hover:text-gray-700 hover:border-gray-300'
              }`}
            >
              {tab.label}
            </button>
          ))}
        </nav>
      </div>

      {/* Tab Content */}
      <div className="tab-content">
        {activeTab === 'overview' && <ContractorOverviewTab contractor={contractor} metrics={metrics} />}
        {activeTab === 'payments' && <ContractorPaymentsTab transactions={transactions} />}
        {activeTab === 'progress' && <ContractorProgressTab contractor={contractor} />}
        {activeTab === 'documents' && <ContractorDocumentsTab contractor={contractor} />}
      </div>
    </div>
  );
};
```

**Performance Analytics Components:**
```typescript
const ContractorPerformanceChart: React.FC<{ contractors: Contractor[] }> = ({ contractors }) => {
  const performanceData = contractors.map(contractor => ({
    name: contractor.name.split(' ').slice(0, 2).join(' '), // Shortened name
    qualityScore: contractor.progress.quality_rating || 0,
    timePerformance: contractor.progress.time_performance_rating || 0,
    budgetAdherence: contractor.performance_metrics.budget_adherence_rate || 0,
    completionRate: contractor.progress.completion_percentage
  }));

  return (
    <div className="card">
      <h3 className="heading-3 mb-4">تقييم أداء المقاولين - Contractor Performance</h3>
      <ResponsiveContainer width="100%" height={300}>
        <RadarChart data={performanceData}>
          <PolarGrid />
          <PolarAngleAxis dataKey="name" />
          <PolarRadiusAxis angle={90} domain={[0, 5]} />
          <Radar name="Quality" dataKey="qualityScore" stroke="var(--primary)" fill="var(--primary)" fillOpacity={0.6} />
          <Radar name="Time" dataKey="timePerformance" stroke="var(--secondary)" fill="var(--secondary)" fillOpacity={0.6} />
          <Legend />
        </RadarChart>
      </ResponsiveContainer>
    </div>
  );
};

const ContractorBudgetAnalysis: React.FC<{ contractors: Contractor[] }> = ({ contractors }) => {
  const budgetData = contractors.map(contractor => {
    const metrics = calculateContractorMetrics(contractor);
    return {
      name: contractor.name.split(' ').slice(0, 2).join(' '),
      budgeted: contractor.contract_details.total_contract_value,
      actual: metrics.totalPaid,
      variance: ((metrics.totalPaid - contractor.contract_details.total_contract_value) / contractor.contract_details.total_contract_value) * 100
    };
  });

  return (
    <div className="card">
      <h3 className="heading-3 mb-4">تحليل الميزانية - Budget Analysis</h3>
      <ResponsiveContainer width="100%" height={300}>
        <BarChart data={budgetData}>
          <CartesianGrid strokeDasharray="3 3" />
          <XAxis dataKey="name" />
          <YAxis />
          <Tooltip />
          <Legend />
          <Bar dataKey="budgeted" fill="var(--primary)" name="المخطط - Budgeted" />
          <Bar dataKey="actual" fill="var(--secondary)" name="الفعلي - Actual" />
        </BarChart>
      </ResponsiveContainer>
    </div>
  );
};
```

### معايير القبول - Acceptance Criteria
- ✅ Complete contractor profiles with all required information
- ✅ Payment tracking including direct and posted daily labor amounts
- ✅ Progress tracking with milestones and completion percentages
- ✅ Performance metrics calculation and visualization
- ✅ Document management for contractor-related files
- ✅ Advanced analytics and reporting for contractor performance
- ✅ Integration with transaction system for automatic updates

### الملفات المتوقعة - Expected Files
- `src/pages/Contractors.tsx` (Enhanced)
- `src/pages/ContractorProfile.tsx`
- `src/components/Contractors/ContractorDashboard.tsx`
- `src/components/Contractors/ContractorPerformanceChart.tsx`
- `src/components/Contractors/ContractorTable.tsx`
- `src/components/Contractors/ContractorForm.tsx`
- `src/hooks/useContractors.ts`
- `supabase/migrations/012_contractor_enhancements.sql`

---

## 📊 Prompt 5.2: Comprehensive Reporting System

### السياق والمرجع - Context & Reference
According to `docs/PRD-for-System.md` **Requirement 10: Reporting and Analytics**, implement the complete reporting system with custom report builder and automated report generation.

### المهمة المطلوبة - Required Task
Create a comprehensive reporting system with pre-built reports, custom report builder, automated scheduling, and multiple export formats.

### التفاصيل التقنية - Technical Details

**Report System Architecture:**
```typescript
interface Report {
  id: string;
  name: string;
  description?: string;
  type: 'standard' | 'custom';
  category: 'financial' | 'contractor' | 'project' | 'personal';
  parameters: ReportParameters;
  filters: ReportFilters;
  columns: ReportColumn[];
  grouping?: ReportGrouping[];
  sorting?: ReportSorting[];
  created_by: string;
  created_at: string;
  last_run?: string;
  is_scheduled: boolean;
  schedule?: ReportSchedule;
}

interface ReportParameters {
  date_range: {
    start_date: string;
    end_date: string;
    period_type?: 'custom' | 'last_30_days' | 'last_quarter' | 'last_year';
  };
  currencies?: Currency[];
  accounts?: string[];
  contractors?: string[];
  transaction_types?: string[];
  include_personal?: boolean; // For admin users only
}

interface ReportColumn {
  field: string;
  label: string;
  data_type: 'text' | 'number' | 'currency' | 'date' | 'percentage';
  width?: number;
  alignment?: 'left' | 'center' | 'right';
  format?: string;
  is_visible: boolean;
  calculation?: 'sum' | 'average' | 'count' | 'max' | 'min';
}

interface ReportSchedule {
  frequency: 'daily' | 'weekly' | 'monthly' | 'quarterly';
  time: string; // HH:MM format
  day_of_week?: number; // For weekly
  day_of_month?: number; // For monthly
  recipients: string[]; // Email addresses
  format: 'pdf' | 'excel' | 'csv';
  is_active: boolean;
  next_run: string;
  last_run?: string;
}
```

**Standard Reports:**
```typescript
const STANDARD_REPORTS: Record<string, Partial<Report>> = {
  financial_summary: {
    name: 'التقرير المالي الشامل - Financial Summary Report',
    category: 'financial',
    description: 'تقرير شامل للوضع المالي مع الأرصدة والمعاملات',
    columns: [
      { field: 'account_name', label: 'الحساب', data_type: 'text', is_visible: true },
      { field: 'total_deposits', label: 'إجمالي الإيداعات', data_type: 'currency', is_visible: true },
      { field: 'total_expenses', label: 'إجمالي المصروفات', data_type: 'currency', is_visible: true },
      { field: 'net_balance', label: 'الرصيد الصافي', data_type: 'currency', is_visible: true },
      { field: 'currency', label: 'العملة', data_type: 'text', is_visible: true }
    ]
  },
  
  contractor_payments: {
    name: 'تقرير مدفوعات المقاولين - Contractor Payments Report',
    category: 'contractor',
    description: 'تفصيل جميع المدفوعات للمقاولين مع التقدم المحرز',
    columns: [
      { field: 'contractor_name', label: 'اسم المقاول', data_type: 'text', is_visible: true },
      { field: 'contract_value', label: 'قيمة العقد', data_type: 'currency', is_visible: true },
      { field: 'direct_payments', label: 'المدفوعات المباشرة', data_type: 'currency', is_visible: true },
      { field: 'daily_labor_payments', label: 'صرفات العمالة اليومية', data_type: 'currency', is_visible: true },
      { field: 'total_paid', label: 'إجمالي المدفوع', data_type: 'currency', is_visible: true },
      { field: 'remaining_balance', label: 'الرصيد المتبقي', data_type: 'currency', is_visible: true },
      { field: 'completion_percentage', label: 'نسبة الإنجاز', data_type: 'percentage', is_visible: true }
    ]
  },
  
  cash_flow_analysis: {
    name: 'تقرير التدفق النقدي - Cash Flow Analysis',
    category: 'financial',
    description: 'تحليل التدفقات النقدية الداخلة والخارجة',
    columns: [
      { field: 'date', label: 'التاريخ', data_type: 'date', is_visible: true },
      { field: 'cash_inflow', label: 'التدفق الداخل', data_type: 'currency', is_visible: true },
      { field: 'cash_outflow', label: 'التدفق الخارج', data_type: 'currency', is_visible: true },
      { field: 'net_flow', label: 'التدفق الصافي', data_type: 'currency', is_visible: true },
      { field: 'cumulative_balance', label: 'الرصيد التراكمي', data_type: 'currency', is_visible: true }
    ]
  },
  
  loan_status_report: {
    name: 'تقرير حالة القروض - Loan Status Report',
    category: 'financial',
    description: 'تفصيل جميع القروض وحالات السداد',
    columns: [
      { field: 'borrower_name', label: 'اسم المقترض', data_type: 'text', is_visible: true },
      { field: 'loan_amount', label: 'مبلغ القرض', data_type: 'currency', is_visible: true },
      { field: 'date_issued', label: 'تاريخ الإصدار', data_type: 'date', is_visible: true },
      { field: 'due_date', label: 'تاريخ الاستحقاق', data_type: 'date', is_visible: true },
      { field: 'amount_repaid', label: 'المبلغ المسدد', data_type: 'currency', is_visible: true },
      { field: 'remaining_balance', label: 'الرصيد المتبقي', data_type: 'currency', is_visible: true },
      { field: 'status', label: 'الحالة', data_type: 'text', is_visible: true },
      { field: 'days_overdue', label: 'أيام التأخير', data_type: 'number', is_visible: true }
    ]
  }
};
```

**Custom Report Builder:**
```typescript
const ReportBuilder: React.FC = () => {
  const [report, setReport] = useState<Partial<Report>>({
    name: '',
    type: 'custom',
    category: 'financial',
    parameters: {
      date_range: {
        start_date: '',
        end_date: '',
        period_type: 'custom'
      }
    },
    columns: [],
    filters: {}
  });
  
  const [availableFields] = useState([
    { field: 'transaction_date', label: 'تاريخ المعاملة', data_type: 'date', table: 'transactions' },
    { field: 'transaction_type', label: 'نوع المعاملة', data_type: 'text', table: 'transactions' },
    { field: 'amount', label: 'المبلغ', data_type: 'currency', table: 'transactions' },
    { field: 'currency', label: 'العملة', data_type: 'text', table: 'transactions' },
    { field: 'account_name', label: 'الحساب', data_type: 'text', table: 'chart_of_accounts' },
    { field: 'contractor_name', label: 'المقاول', data_type: 'text', table: 'contractors' },
    { field: 'description', label: 'الوصف', data_type: 'text', table: 'transactions' }
  ]);

  const addColumn = (field: any) => {
    const newColumn: ReportColumn = {
      ...field,
      is_visible: true,
      width: 120,
      alignment: field.data_type === 'number' || field.data_type === 'currency' ? 'right' : 'left'
    };
    
    setReport(prev => ({
      ...prev,
      columns: [...(prev.columns || []), newColumn]
    }));
  };

  const removeColumn = (index: number) => {
    setReport(prev => ({
      ...prev,
      columns: prev.columns?.filter((_, i) => i !== index) || []
    }));
  };

  const updateColumn = (index: number, updates: Partial<ReportColumn>) => {
    setReport(prev => ({
      ...prev,
      columns: prev.columns?.map((col, i) => i === index ? { ...col, ...updates } : col) || []
    }));
  };

  return (
    <div className="max-w-6xl mx-auto space-y-8">
      <div className="card">
        <h2 className="heading-2 mb-6">منشئ التقارير المخصصة - Custom Report Builder</h2>
        
        {/* Basic Information */}
        <div className="grid grid-cols-1 md:grid-cols-2 gap-6 mb-8">
          <div>
            <label className="block text-sm font-medium mb-2">اسم التقرير - Report Name</label>
            <input
              type="text"
              value={report.name}
              onChange={(e) => setReport(prev => ({ ...prev, name: e.target.value }))}
              className="input-primary w-full"
              placeholder="أدخل اسم التقرير..."
            />
          </div>
          
          <div>
            <label className="block text-sm font-medium mb-2">فئة التقرير - Report Category</label>
            <select
              value={report.category}
              onChange={(e) => setReport(prev => ({ ...prev, category: e.target.value as any }))}
              className="input-primary w-full"
            >
              <option value="financial">مالي - Financial</option>
              <option value="contractor">مقاولين - Contractor</option>
              <option value="project">مشروع - Project</option>
            </select>
          </div>
        </div>

        {/* Date Range */}
        <div className="mb-8">
          <h3 className="heading-4 mb-4">نطاق التاريخ - Date Range</h3>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div>
              <label className="block text-sm font-medium mb-2">من - From</label>
              <input
                type="date"
                value={report.parameters?.date_range.start_date}
                onChange={(e) => setReport(prev => ({
                  ...prev,
                  parameters: {
                    ...prev.parameters,
                    date_range: {
                      ...prev.parameters?.date_range,
                      start_date: e.target.value
                    }
                  }
                }))}
                className="input-primary w-full"
              />
            </div>
            
            <div>
              <label className="block text-sm font-medium mb-2">إلى - To</label>
              <input
                type="date"
                value={report.parameters?.date_range.end_date}
                onChange={(e) => setReport(prev => ({
                  ...prev,
                  parameters: {
                    ...prev.parameters,
                    date_range: {
                      ...prev.parameters?.date_range,
                      end_date: e.target.value
                    }
                  }
                }))}
                className="input-primary w-full"
              />
            </div>
            
            <div>
              <label className="block text-sm font-medium mb-2">فترة محددة مسبقاً - Preset Period</label>
              <select
                value={report.parameters?.date_range.period_type}
                onChange={(e) => setReport(prev => ({
                  ...prev,
                  parameters: {
                    ...prev.parameters,
                    date_range: {
                      ...prev.parameters?.date_range,
                      period_type: e.target.value as any
                    }
                  }
                }))}
                className="input-primary w-full"
              >
                <option value="custom">مخصص - Custom</option>
                <option value="last_30_days">آخر 30 يوم - Last 30 Days</option>
                <option value="last_quarter">الربع الماضي - Last Quarter</option>
                <option value="last_year">السنة الماضية - Last Year</option>
              </select>
            </div>
          </div>
        </div>

        {/* Column Selection */}
        <div className="mb-8">
          <h3 className="heading-4 mb-4">اختيار الأعمدة - Column Selection</h3>
          
          {/* Available Fields */}
          <div className="mb-4">
            <h4 className="text-sm font-medium mb-2">الحقول المتاحة - Available Fields</h4>
            <div className="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2">
              {availableFields.map(field => (
                <button
                  key={field.field}
                  onClick={() => addColumn(field)}
                  className="text-left p-2 border rounded hover:bg-gray-50 text-sm"
                  disabled={report.columns?.some(col => col.field === field.field)}
                >
                  {field.label}
                </button>
              ))}
            </div>
          </div>

          {/* Selected Columns */}
          <div>
            <h4 className="text-sm font-medium mb-2">الأعمدة المحددة - Selected Columns</h4>
            {report.columns && report.columns.length > 0 ? (
              <div className="space-y-2">
                {report.columns.map((column, index) => (
                  <div key={index} className="flex items-center gap-4 p-3 border rounded">
                    <div className="flex-1">
                      <span className="font-medium">{column.label}</span>
                      <span className="ml-2 text-sm text-gray-500">({column.data_type})</span>
                    </div>
                    
                    <div className="flex items-center gap-2">
                      <input
                        type="number"
                        placeholder="Width"
                        value={column.width || ''}
                        onChange={(e) => updateColumn(index, { width: parseInt(e.target.value) || undefined })}
                        className="w-20 px-2 py-1 border rounded text-sm"
                      />
                      
                      <select
                        value={column.alignment}
                        onChange={(e) => updateColumn(index, { alignment: e.target.value as any })}
                        className="px-2 py-1 border rounded text-sm"
                      >
                        <option value="left">يسار</option>
                        <option value="center">وسط</option>
                        <option value="right">يمين</option>
                      </select>
                      
                      <button
                        onClick={() => removeColumn(index)}
                        className="p-1 text-error hover:bg-error/10 rounded"
                      >
                        <X className="w-4 h-4" />
                      </button>
                    </div>
                  </div>
                ))}
              </div>
            ) : (
              <p className="text-gray-500 text-sm">لم يتم اختيار أعمدة بعد - No columns selected yet</p>
            )}
          </div>
        </div>

        {/* Actions */}
        <div className="flex gap-4">
          <button
            onClick={() => generateReport(report)}
            disabled={!report.name || !report.columns?.length}
            className="btn-primary"
          >
            <Play className="w-4 h-4 mr-2" />
            معاينة التقرير - Preview Report
          </button>
          
          <button
            onClick={() => saveReport(report)}
            disabled={!report.name || !report.columns?.length}
            className="btn-secondary"
          >
            <Save className="w-4 h-4 mr-2" />
            حفظ التقرير - Save Report
          </button>
        </div>
      </div>
    </div>
  );
};
```

**Report Viewer & Export:**
```typescript
const ReportViewer: React.FC<{ report: Report; data: any[] }> = ({ report, data }) => {
  const [exportFormat, setExportFormat] = useState<'pdf' | 'excel' | 'csv'>('pdf');
  const [isExporting, setIsExporting] = useState(false);

  const exportReport = async (format: 'pdf' | 'excel' | 'csv') => {
    setIsExporting(true);
    try {
      switch (format) {
        case 'pdf':
          await exportToPDF(report, data);
          break;
        case 'excel':
          await exportToExcel(report, data);
          break;
        case 'csv':
          await exportToCSV(report, data);
          break;
      }
    } catch (error) {
      console.error('Export failed:', error);
    } finally {
      setIsExporting(false);
    }
  };

  return (
    <div className="space-y-6">
      {/* Report Header */}
      <div className="flex justify-between items-center">
        <div>
          <h2 className="heading-2">{report.name}</h2>
          <p className="text-gray-600">
            {report.parameters.date_range.start_date} - {report.parameters.date_range.end_date}
          </p>
        </div>
        
        <div className="flex gap-2">
          <select
            value={exportFormat}
            onChange={(e) => setExportFormat(e.target.value as any)}
            className="input-primary"
          >
            <option value="pdf">PDF</option>
            <option value="excel">Excel</option>
            <option value="csv">CSV</option>
          </select>
          
          <button
            onClick={() => exportReport(exportFormat)}
            disabled={isExporting}
            className="btn-primary"
          >
            {isExporting ? (
              <div className="animate-spin w-4 h-4 mr-2 border-2 border-white border-t-transparent rounded-full" />
            ) : (
              <Download className="w-4 h-4 mr-2" />
            )}
            تصدير - Export
          </button>
        </div>
      </div>

      {/* Report Table */}
      <div className="card overflow-x-auto">
        <table className="w-full">
          <thead>
            <tr className="border-b">
              {report.columns.filter(col => col.is_visible).map(column => (
                <th
                  key={column.field}
                  className={`p-3 text-sm font-medium ${
                    column.alignment === 'right' ? 'text-right' : 
                    column.alignment === 'center' ? 'text-center' : 'text-left'
                  }`}
                  style={{ width: column.width ? `${column.width}px` : 'auto' }}
                >
                  {column.label}
                </th>
              ))}
            </tr>
          </thead>
          <tbody>
            {data.map((row, index) => (
              <tr key={index} className={index % 2 === 0 ? 'bg-gray-50' : ''}>
                {report.columns.filter(col => col.is_visible).map(column => (
                  <td
                    key={column.field}
                    className={`p-3 text-sm ${
                      column.alignment === 'right' ? 'text-right' : 
                      column.alignment === 'center' ? 'text-center' : 'text-left'
                    }`}
                  >
                    {formatCellValue(row[column.field], column)}
                  </td>
                ))}
              </tr>
            ))}
          </tbody>
        </table>
      </div>

      {/* Summary Statistics */}
      <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
        <div className="bg-primary/20 p-4 rounded-lg">
          <div className="text-primary font-medium">إجمالي السзаписات - Total Records</div>
          <div className="text-2xl font-bold">{data.length.toLocaleString()}</div>
        </div>
        
        {/* Add more summary stats based on report type */}
      </div>
    </div>
  );
};
```

### معايير القبول - Acceptance Criteria
- ✅ Standard reports working with all specified columns and calculations
- ✅ Custom report builder functional with drag-and-drop column selection
- ✅ Report parameters and filters working properly
- ✅ Multiple export formats (PDF, Excel, CSV) functional
- ✅ Report scheduling and automation implemented
- ✅ Email delivery of scheduled reports working
- ✅ Report performance optimized for large datasets

### الملفات المتوقعة - Expected Files
- `src/pages/Reports.tsx`
- `src/components/Reports/ReportBuilder.tsx`
- `src/components/Reports/ReportViewer.tsx`
- `src/components/Reports/StandardReports.tsx`
- `src/utils/reportGeneration.ts`
- `src/utils/reportExport.ts`
- `supabase/functions/scheduled-reports.ts`

---

## 📈 Prompt 5.3: Advanced Analytics & Business Intelligence

### السياق والمرجع - Context & Reference
Based on predictive analytics and business intelligence requirements implied throughout `docs/PRD-for-System.md`, implement advanced analytics features for financial forecasting and trend analysis.

### المهمة المطلوبة - Required Task
Create advanced analytics capabilities including financial forecasting, trend analysis, variance analysis, and predictive insights for better financial decision making.

### التفاصيل التقنية - Technical Details

**Analytics Dashboard Structure:**
```typescript
interface AnalyticsData {
  // Financial Forecasting
  cashFlowForecast: CashFlowForecast[];
  expenseTrends: ExpenseTrend[];
  budgetVarianceAnalysis: BudgetVariance[];
  
  // Contractor Analytics
  contractorPerformanceTrends: ContractorPerformanceTrend[];
  contractorCostAnalysis: ContractorCostAnalysis[];
  
  // Project Analytics
  projectHealthIndicators: ProjectHealthIndicator[];
  completionPredictions: CompletionPrediction[];
  
  // Risk Analysis
  financialRiskIndicators: FinancialRiskIndicator[];
  cashFlowRiskAnalysis: CashFlowRisk[];
}

interface CashFlowForecast {
  date: string;
  predictedInflow: number;
  predictedOutflow: number;
  predictedBalance: number;
  confidence_level: number;
  currency: Currency;
}

interface ExpenseTrend {
  category: string;
  historical_average: number;
  current_trend: 'increasing' | 'decreasing' | 'stable';
  predicted_next_month: number;
  variance_percentage: number;
}
```

**Advanced Analytics Components:**
```typescript
const AdvancedAnalyticsDashboard: React.FC = () => {
  const [analyticsData, setAnalyticsData] = useState<AnalyticsData | null>(null);
  const [selectedPeriod, setSelectedPeriod] = useState<'3months' | '6months' | '1year'>('6months');
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    loadAdvancedAnalytics(selectedPeriod).then(setAnalyticsData);
  }, [selectedPeriod]);

  if (isLoading || !analyticsData) {
    return <div className="flex justify-center items-center h-96">Loading analytics...</div>;
  }

  return (
    <div className="space-y-8">
      <div className="flex justify-between items-center">
        <h1 className="heading-1">التحليلات المتقدمة - Advanced Analytics</h1>
        <select
          value={selectedPeriod}
          onChange={(e) => setSelectedPeriod(e.target.value as any)}
          className="input-primary"
        >
          <option value="3months">3 أشهر - 3 Months</option>
          <option value="6months">6 أشهر - 6 Months</option>
          <option value="1year">سنة - 1 Year</option>
        </select>
      </div>

      {/* Key Performance Indicators */}
      <div className="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-4 gap-6">
        <AnalyticsKPICard
          title="مؤشر الصحة المالية"
          subtitle="Financial Health Index"
          value={calculateFinancialHealthScore(analyticsData)}
          max={100}
          trend="up"
          icon={TrendingUp}
          color="success"
        />
        
        <AnalyticsKPICard
          title="توقع التدفق النقدي"
          subtitle="Cash Flow Prediction"
          value={analyticsData.cashFlowForecast[0]?.predictedBalance || 0}
          currency="YER"
          confidence={analyticsData.cashFlowForecast[0]?.confidence_level}
          icon={DollarSign}
          color="primary"
        />
        
        <AnalyticsKPICard
          title="مخاطر السيولة"
          subtitle="Liquidity Risk"
          value={calculateLiquidityRisk(analyticsData)}
          max={100}
          trend="down"
          icon={AlertTriangle}
          color={calculateLiquidityRisk(analyticsData) > 70 ? "error" : "warning"}
        />
        
        <AnalyticsKPICard
          title="كفاءة المقاولين"
          subtitle="Contractor Efficiency"
          value={calculateContractorEfficiency(analyticsData)}
          max={100}
          trend="stable"
          icon={Users}
          color="secondary"
        />
      </div>

      {/* Financial Forecasting */}
      <div className="grid grid-cols-1 xl:grid-cols-2 gap-6">
        <CashFlowForecastChart 
          data={analyticsData.cashFlowForecast}
          title="توقعات التدفق النقدي - Cash Flow Forecast"
        />
        
        <ExpenseTrendAnalysis
          data={analyticsData.expenseTrends}
          title="تحليل اتجاهات المصروفات - Expense Trend Analysis"
        />
      </div>

      {/* Contractor Performance Analytics */}
      <div className="grid grid-cols-1 xl:grid-cols-2 gap-6">
        <ContractorPerformanceAnalytics 
          data={analyticsData.contractorPerformanceTrends}
        />
        
        <ContractorCostEfficiencyChart
          data={analyticsData.contractorCostAnalysis}
        />
      </div>

      {/* Risk Analysis */}
      <div className="card">
        <h3 className="heading-3 mb-6">تحليل المخاطر المالية - Financial Risk Analysis</h3>
        <FinancialRiskAnalysisComponent 
          riskIndicators={analyticsData.financialRiskIndicators}
          cashFlowRisks={analyticsData.cashFlowRiskAnalysis}
        />
      </div>

      {/* Predictive Insights */}
      <div className="card">
        <h3 className="heading-3 mb-6">الرؤى التنبؤية - Predictive Insights</h3>
        <PredictiveInsightsComponent 
          completionPredictions={analyticsData.completionPredictions}
          healthIndicators={analyticsData.projectHealthIndicators}
        />
      </div>
    </div>
  );
};
```

**Cash Flow Forecasting:**
```typescript
const CashFlowForecastChart: React.FC<{ 
  data: CashFlowForecast[]; 
  title: string; 
}> = ({ data, title }) => {
  const chartData = data.map(item => ({
    date: new Date(item.date).toLocaleDateString('ar'),
    inflow: item.predictedInflow,
    outflow: item.predictedOutflow,
    balance: item.predictedBalance,
    confidence: item.confidence_level
  }));

  return (
    <div className="card">
      <h3 className="heading-3 mb-4">{title}</h3>
      
      <div className="mb-4 flex items-center gap-4">
        <div className="flex items-center gap-2">
          <div className="w-3 h-3 bg-success rounded-full"></div>
          <span className="text-sm">التدفق الداخل - Inflow</span>
        </div>
        <div className="flex items-center gap-2">
          <div className="w-3 h-3 bg-error rounded-full"></div>
          <span className="text-sm">التدفق الخارج - Outflow</span>
        </div>
        <div className="flex items-center gap-2">
          <div className="w-3 h-3 bg-primary rounded-full"></div>
          <span className="text-sm">الرصيد المتوقع - Predicted Balance</span>
        </div>
      </div>

      <ResponsiveContainer width="100%" height={300}>
        <ComposedChart data={chartData}>
          <CartesianGrid strokeDasharray="3 3" />
          <XAxis dataKey="date" />
          <YAxis yAxisId="left" />
          <YAxis yAxisId="right" orientation="right" />
          <Tooltip />
          <Legend />
          
          <Bar yAxisId="left" dataKey="inflow" fill="var(--success)" name="التدفق الداخل" />
          <Bar yAxisId="left" dataKey="outflow" fill="var(--error)" name="التدفق الخارج" />
          <Line 
            yAxisId="right" 
            type="monotone" 
            dataKey="balance" 
            stroke="var(--primary)" 
            strokeWidth={3}
            name="الرصيد المتوقع"
          />
          <Line 
            yAxisId="right" 
            type="monotone" 
            dataKey="confidence" 
            stroke="var(--warning)" 
            strokeWidth={2}
            strokeDasharray="5 5"
            name="مستوى الثقة %"
          />
        </ComposedChart>
      </ResponsiveContainer>

      {/* Confidence Indicators */}
      <div className="mt-4 grid grid-cols-1 md:grid-cols-3 gap-4">
        {data.slice(0, 3).map((forecast, index) => (
          <div key={index} className="bg-gray-50 p-3 rounded-lg">
            <div className="text-sm text-gray-600">
              {new Date(forecast.date).toLocaleDateString('ar')}
            </div>
            <div className="font-semibold">
              <CurrencyDisplay amount={forecast.predictedBalance} currency={forecast.currency} />
            </div>
            <div className="text-xs text-gray-500">
              ثقة {forecast.confidence_level}% - Confidence {forecast.confidence_level}%
            </div>
          </div>
        ))}
      </div>
    </div>
  );
};
```

**Expense Trend Analysis:**
```typescript
const ExpenseTrendAnalysis: React.FC<{ 
  data: ExpenseTrend[]; 
  title: string; 
}> = ({ data, title }) => {
  const getTrendIcon = (trend: ExpenseTrend['current_trend']) => {
    switch (trend) {
      case 'increasing': return <TrendingUp className="w-4 h-4 text-error" />;
      case 'decreasing': return <TrendingDown className="w-4 h-4 text-success" />;
      default: return <Minus className="w-4 h-4 text-gray-500" />;
    }
  };

  const getTrendColor = (trend: ExpenseTrend['current_trend']) => {
    switch (trend) {
      case 'increasing': return 'text-error';
      case 'decreasing': return 'text-success';
      default: return 'text-gray-600';
    }
  };

  return (
    <div className="card">
      <h3 className="heading-3 mb-4">{title}</h3>
      
      <div className="space-y-4">
        {data.map((trend, index) => (
          <div key={index} className="flex items-center justify-between p-3 border rounded-lg">
            <div className="flex items-center gap-3">
              {getTrendIcon(trend.current_trend)}
              <div>
                <div className="font-medium">{trend.category}</div>
                <div className="text-sm text-gray-500">
                  متوسط تاريخي: {trend.historical_average.toLocaleString()} ريال
                </div>
              </div>
            </div>
            
            <div className="text-right">
              <div className="font-semibold">
                {trend.predicted_next_month.toLocaleString()} ريال
              </div>
              <div className={`text-sm ${getTrendColor(trend.current_trend)}`}>
                {trend.variance_percentage > 0 ? '+' : ''}{trend.variance_percentage.toFixed(1)}%
              </div>
            </div>
          </div>
        ))}
      </div>

      {/* Trend Summary */}
      <div className="mt-6 grid grid-cols-3 gap-4">
        <div className="text-center">
          <div className="text-2xl font-bold text-error">
            {data.filter(t => t.current_trend === 'increasing').length}
          </div>
          <div className="text-sm text-gray-600">في ارتفاع</div>
        </div>
        
        <div className="text-center">
          <div className="text-2xl font-bold text-success">
            {data.filter(t => t.current_trend === 'decreasing').length}
          </div>
          <div className="text-sm text-gray-600">في انخفاض</div>
        </div>
        
        <div className="text-center">
          <div className="text-2xl font-bold text-gray-600">
            {data.filter(t => t.current_trend === 'stable').length}
          </div>
          <div className="text-sm text-gray-600">مستقر</div>
        </div>
      </div>
    </div>
  );
};
```

**Risk Analysis Component:**
```typescript
const FinancialRiskAnalysisComponent: React.FC<{
  riskIndicators: FinancialRiskIndicator[];
  cashFlowRisks: CashFlowRisk[];
}> = ({ riskIndicators, cashFlowRisks }) => {
  const overallRiskLevel = calculateOverallRisk(riskIndicators, cashFlowRisks);
  
  const getRiskColor = (level: number) => {
    if (level < 30) return 'text-success';
    if (level < 70) return 'text-warning';
    return 'text-error';
  };

  return (
    <div className="space-y-6">
      {/* Overall Risk Score */}
      <div className="text-center p-6 border rounded-lg">
        <h4 className="heading-4 mb-2">مؤشر المخاطر الإجمالي - Overall Risk Score</h4>
        <div className={`text-6xl font-bold ${getRiskColor(overallRiskLevel)}`}>
          {overallRiskLevel}
        </div>
        <div className="text-sm text-gray-600 mt-2">
          {overallRiskLevel < 30 ? 'منخفض - Low Risk' :
           overallRiskLevel < 70 ? 'متوسط - Medium Risk' : 'عالي - High Risk'}
        </div>
      </div>

      {/* Risk Indicators */}
      <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
        {riskIndicators.map((indicator, index) => (
          <div key={index} className="p-4 border rounded-lg">
            <div className="flex justify-between items-center mb-2">
              <span className="font-medium">{indicator.name}</span>
              <span className={`font-bold ${getRiskColor(indicator.risk_level)}`}>
                {indicator.risk_level}%
              </span>
            </div>
            
            <div className="w-full bg-gray-200 rounded-full h-2">
              <div 
                className={`h-2 rounded-full ${
                  indicator.risk_level < 30 ? 'bg-success' :
                  indicator.risk_level < 70 ? 'bg-warning' : 'bg-error'
                }`}
                style={{ width: `${indicator.risk_level}%` }}
              ></div>
            </div>
            
            <div className="text-sm text-gray-600 mt-2">
              {indicator.description}
            </div>
          </div>
        ))}
      </div>

      {/* Risk Mitigation Recommendations */}
      <div className="bg-yellow-50 border border-yellow-200 rounded-lg p-4">
        <h5 className="font-semibold mb-3 flex items-center gap-2">
          <AlertTriangle className="w-5 h-5 text-yellow-600" />
          توصيات تخفيف المخاطر - Risk Mitigation Recommendations
        </h5>
        <ul className="space-y-2 text-sm">
          {generateRiskRecommendations(overallRiskLevel, riskIndicators).map((recommendation, index) => (
            <li key={index} className="flex items-start gap-2">
              <div className="w-1.5 h-1.5 bg-yellow-600 rounded-full mt-2 flex-shrink-0"></div>
              <span>{recommendation}</span>
            </li>
          ))}
        </ul>
      </div>
    </div>
  );
};
```

### معايير القبول - Acceptance Criteria
- ✅ Cash flow forecasting with confidence levels implemented
- ✅ Expense trend analysis with variance calculations working
- ✅ Financial health scoring system functional
- ✅ Risk analysis with indicators and recommendations
- ✅ Contractor performance predictions implemented
- ✅ Project completion predictions with accuracy tracking
- ✅ Interactive analytics dashboard with filtering options

### الملفات المتوقعة - Expected Files
- `src/pages/Analytics.tsx`
- `src/components/Analytics/AdvancedAnalyticsDashboard.tsx`
- `src/components/Analytics/CashFlowForecastChart.tsx`
- `src/components/Analytics/ExpenseTrendAnalysis.tsx`
- `src/components/Analytics/RiskAnalysis.tsx`
- `src/utils/analyticsCalculations.ts`
- `src/utils/forecastingAlgorithms.ts`

---

## 🔗 Phase 5 Completion Checklist

### تحقق من الإنجاز - Completion Verification

قبل الانتقال للمرحلة التالية، تأكد من:

- [ ] **Advanced Contractor Management**: Complete profiles, performance tracking, and analytics
- [ ] **Comprehensive Reporting**: Standard reports, custom builder, and automated scheduling  
- [ ] **Advanced Analytics**: Forecasting, trend analysis, and risk assessment
- [ ] **Business Intelligence**: KPIs, dashboards, and predictive insights
- [ ] **Export Capabilities**: Multiple formats working properly
- [ ] **Performance Optimization**: Large dataset handling efficient
- [ ] **Integration**: All features integrated with existing system

### اختبارات المطلوبة - Required Tests

1. **Contractor Analytics**:
   - Test performance calculations with various contractor data
   - Verify progress tracking accuracy
   - Test document management functionality

2. **Reporting System**:
   - Test all standard reports with real data
   - Verify custom report builder functionality
   - Test export in all formats (PDF, Excel, CSV)
   - Test scheduled report delivery

3. **Advanced Analytics**:
   - Test forecasting algorithms with historical data
   - Verify trend analysis accuracy
   - Test risk calculations and recommendations

4. **Performance Testing**:
   - Test with large datasets (1000+ transactions)
   - Verify report generation speed
   - Test analytics calculation performance

### الميزات المطلوبة للاختبار - Features to Test

- Contractor performance scoring algorithm
- Financial forecasting accuracy over time
- Report customization and filtering
- Risk indicator calculations
- Export functionality across all formats
- Dashboard real-time updates
- Mobile responsiveness of analytics pages

### الخطوة التالية - Next Step

بعد التأكد من اكتمال جميع متطلبات المرحلة الخامسة، انتقل إلى:
**`06-Phase-6-Production-Prompts.md`**

---

**ملاحظة تقنية**: تأكد من أن جميع الحسابات والتوقعات تعتمد على البيانات الفعلية وتتبع المنطق التجاري الصحيح المحدد في وثيقة PRD.