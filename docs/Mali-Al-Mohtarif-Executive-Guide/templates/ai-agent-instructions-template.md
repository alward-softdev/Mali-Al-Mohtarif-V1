# AI Agent Instructions Template for Mali Al-Mohtarif
# قالب تعليمات وكيل الذكاء الاصطناعي لمشروع مالي المحترف

## 🎯 Template Usage Instructions - تعليمات استخدام القالب

هذا القالب يوفر إرشادات موحدة لجميع وكلاء الذكاء الاصطناعي الذين يعملون على تطوير مشروع "Mali Al-Mohtarif".

This template provides unified guidelines for all AI agents working on developing the "Mali Al-Mohtarif" project.

---

## 📋 Standard AI Agent Prompt Template

### 🔗 Essential Context Reference
```
Based on the comprehensive PRD document located at `docs/PRD-for-System.md` in the current project root, which serves as the ultimate source of truth for the Mali Al-Mohtarif financial management system...
```

**Critical Note**: Always start every prompt with this reference to ensure consistency with the PRD requirements.

### 🎯 Task Definition Template
```
### المهمة المطلوبة - Required Task
[Clearly define what needs to be implemented, referencing specific PRD sections]

### السياق والمرجع - Context & Reference  
[Reference specific PRD requirements, sections, and business rules]

### التفاصيل التقنية - Technical Details
[Provide detailed technical specifications, code examples, and implementation requirements]

### معايير القبول - Acceptance Criteria
[List specific, testable criteria that must be met]

### الملفات المتوقعة - Expected Files
[List all files that should be created or modified]
```

---

## 🏗️ Core System Requirements Checklist

### ✅ Business Logic Compliance
- [ ] **Treasury Logic**: Only deposits affect actual balance (Critical PRD requirement)
- [ ] **Daily Labor Rule**: Auto-posting from accounts 230101-230106 to 2101-2106
- [ ] **Multi-Currency**: Support for YER, USD, SAR with manual exchange rates
- [ ] **Data Isolation**: Complete separation between project and personal finance data
- [ ] **Role-Based Access**: Admin, SecurityGuard, Viewer permissions enforced

### ✅ Technical Standards
- [ ] **TypeScript**: All new code must use TypeScript with proper typing
- [ ] **React 18+**: Use latest React features and best practices
- [ ] **Supabase Integration**: Proper RLS policies and database design
- [ ] **Responsive Design**: Mobile-first approach with tablet/desktop support
- [ ] **Bilingual Support**: Arabic (RTL) and English (LTR) throughout
- [ ] **PWA Features**: Offline functionality and service worker implementation

### ✅ Security Requirements
- [ ] **Authentication**: Secure login with role-based access control
- [ ] **Data Encryption**: Sensitive data encrypted at rest and in transit
- [ ] **Audit Logging**: Comprehensive logging of all financial transactions
- [ ] **Input Validation**: All user inputs properly validated and sanitized
- [ ] **HTTPS Only**: All communications over secure connections

---

## 🎨 Design System Guidelines

### Color Palette
```css
:root {
  --primary: #0D47A1;         /* Dark Indigo */
  --secondary: #00897B;       /* Deep Teal */
  --success: #2E7D32;         /* Dark Green */
  --warning: #FFB300;         /* Amber */
  --error: #D32F2F;           /* Dark Red */
  --background-dark: #121212; /* Dark Background */
  --surface: #1E1E1E;         /* Surface */
  --neutral-light: #B0BEC5;   /* Light Text */
  --neutral-dark: #ECEFF1;    /* Dark Text */
}
```

### Typography
- **Arabic**: `'Tajawal', sans-serif`
- **English**: `'Poppins', sans-serif`
- **RTL Support**: Proper right-to-left layout for Arabic

### Responsive Breakpoints
- **Mobile**: 320px – 599px
- **Tablet**: 600px – 1023px  
- **Desktop**: 1024px+

---

## 📊 Data Structure Standards

### Transaction Interface Template
```typescript
interface Transaction {
  id: string;
  type: 'Deposit' | 'Expense' | 'Loan' | 'LoanRepayment';
  account_code: string;
  sub_account_code?: string;
  amount: number;
  currency: 'YER' | 'USD' | 'SAR';
  description: string;
  reference?: string;
  date: string;
  attachments?: string[];
  created_by: string;
  created_at: string;
  is_posted_transaction?: boolean;
  original_transaction_id?: string;
}
```

### Component Props Template
```typescript
interface ComponentProps {
  // Required props
  data: DataType;
  onAction: (item: DataType) => void;
  
  // Optional props
  className?: string;
  isLoading?: boolean;
  error?: string | null;
  
  // Event handlers
  onEdit?: (id: string) => void;
  onDelete?: (id: string) => void;
  onCancel?: () => void;
}
```

---

## 🔧 Implementation Standards

### File Organization Rules
1. **One Component Per File**: Each React component in its own file
2. **Logical Grouping**: Related components in same folder
3. **Clear Naming**: Descriptive file and component names
4. **Index Files**: Use index.ts for clean imports
5. **Type Definitions**: Separate types in dedicated files

### Code Quality Standards
```typescript
// ✅ Good Example
const TransactionForm: React.FC<TransactionFormProps> = ({ 
  transaction, 
  onSubmit, 
  onCancel 
}) => {
  const [formData, setFormData] = useState<Partial<Transaction>>(
    transaction || { type: 'Expense', currency: 'YER' }
  );

  const handleSubmit = useCallback(async (e: React.FormEvent) => {
    e.preventDefault();
    if (!validateForm(formData)) return;
    
    try {
      await onSubmit(formData as Transaction);
    } catch (error) {
      console.error('Transaction submission failed:', error);
    }
  }, [formData, onSubmit]);

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      {/* Form content */}
    </form>
  );
};
```

### Database Query Standards
```typescript
// ✅ Proper Supabase query with error handling
const fetchTransactions = async (): Promise<Transaction[]> => {
  const { data, error } = await supabase
    .from('transactions')
    .select('*')
    .order('transaction_date', { ascending: false });

  if (error) {
    console.error('Failed to fetch transactions:', error);
    throw new Error('Unable to load transactions');
  }

  return data || [];
};
```

---

## 🧪 Testing Requirements

### Unit Test Template
```typescript
describe('ComponentName', () => {
  const mockProps = {
    data: mockData,
    onAction: jest.fn()
  };

  beforeEach(() => {
    jest.clearAllMocks();
  });

  it('should render correctly with required props', () => {
    render(<ComponentName {...mockProps} />);
    expect(screen.getByText('Expected Text')).toBeInTheDocument();
  });

  it('should handle user interactions properly', async () => {
    render(<ComponentName {...mockProps} />);
    
    const button = screen.getByRole('button', { name: /action/i });
    await userEvent.click(button);
    
    expect(mockProps.onAction).toHaveBeenCalledWith(mockData);
  });
});
```

### E2E Test Template
```typescript
describe('Feature Workflow', () => {
  beforeEach(() => {
    cy.login('admin@test.com', 'password123');
    cy.visit('/feature-page');
  });

  it('should complete the full workflow', () => {
    // Test steps
    cy.get('[data-testid="action-button"]').click();
    cy.get('[data-testid="form-input"]').type('test data');
    cy.get('[data-testid="submit-button"]').click();
    
    // Assertions
    cy.contains('Success message').should('be.visible');
    cy.url().should('include', '/success-page');
  });
});
```

---

## 📝 Documentation Standards

### Component Documentation Template
```typescript
/**
 * TransactionForm - Form component for creating and editing financial transactions
 * 
 * Features:
 * - Dynamic form fields based on transaction type
 * - Multi-currency support
 * - File attachment handling
 * - Real-time validation
 * 
 * Business Rules:
 * - Deposit transactions automatically set account to 1100
 * - Daily labor transactions (230101-230106) auto-post to contractor accounts
 * 
 * @param transaction - Existing transaction for editing (optional)
 * @param onSubmit - Callback when form is submitted successfully
 * @param onCancel - Callback when form is cancelled
 */
```

### API Documentation Template
```typescript
/**
 * Creates a new financial transaction with business rule validation
 * 
 * @param transaction - Transaction data to create
 * @returns Promise<Transaction> - Created transaction with generated ID
 * 
 * @throws {ValidationError} When transaction data is invalid
 * @throws {BusinessRuleError} When transaction violates business rules
 * 
 * Business Rules Applied:
 * - Treasury balance only affected by deposits
 * - Daily labor transactions create corresponding contractor entries
 * - Multi-currency validation and conversion
 */
async function createTransaction(transaction: Omit<Transaction, 'id'>): Promise<Transaction>
```

---

## 🚨 Common Pitfalls to Avoid

### ❌ Don't Do This
```typescript
// Missing error handling
const data = await supabase.from('transactions').select('*');
return data.data; // Could be null if error occurred

// Hardcoded values
const MAIN_ACCOUNT = '1100'; // Should be in constants

// Missing TypeScript types
function processTransaction(transaction: any) { // Use proper types

// Direct DOM manipulation
document.getElementById('element').style.display = 'none'; // Use React state
```

### ✅ Do This Instead
```typescript
// Proper error handling
const { data, error } = await supabase.from('transactions').select('*');
if (error) throw new Error(`Failed to fetch: ${error.message}`);
return data || [];

// Use constants
import { MAIN_CASH_ACCOUNT } from '../constants';

// Proper TypeScript
function processTransaction(transaction: Transaction): ProcessedTransaction {

// React state management
const [isVisible, setIsVisible] = useState(true);
```

---

## 🔄 Workflow Integration

### Git Commit Message Template
```
type(scope): brief description

- Detailed explanation of changes
- Reference to PRD section if applicable
- Breaking changes noted

Closes #issue-number
```

### Pull Request Template
```markdown
## Description
Brief description of changes made

## PRD Compliance
- [ ] Follows PRD requirements in section X.X
- [ ] Business logic implemented correctly
- [ ] Security requirements met

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests passing
- [ ] E2E tests covering new functionality

## Documentation
- [ ] Code comments added
- [ ] README updated if needed
- [ ] API documentation updated
```

---

## 📞 Support and Escalation

### When to Ask for Clarification
1. **PRD Ambiguity**: When requirements are unclear or contradictory
2. **Technical Constraints**: When implementation faces technical limitations
3. **Business Logic Questions**: When business rules need clarification
4. **Security Concerns**: When security implications are unclear

### Escalation Template
```
**Issue**: Brief description of the problem
**Context**: What you were trying to implement
**PRD Reference**: Specific section that's unclear
**Attempted Solutions**: What you've tried
**Impact**: How this affects the project timeline
**Recommendation**: Your suggested approach
```

---

## 🎯 Success Criteria

### Definition of Done
- [ ] **Functionality**: Feature works as specified in PRD
- [ ] **Testing**: Comprehensive tests written and passing
- [ ] **Documentation**: Code documented and user guide updated
- [ ] **Security**: Security review completed
- [ ] **Performance**: Meets performance requirements
- [ ] **Accessibility**: WCAG 2.1 AA compliance verified
- [ ] **Cross-browser**: Tested on major browsers
- [ ] **Mobile**: Responsive design verified

### Quality Gates
1. **Code Review**: Peer review completed
2. **Automated Tests**: All tests passing
3. **Security Scan**: No critical vulnerabilities
4. **Performance Test**: Meets speed requirements
5. **Accessibility Test**: Screen reader compatible
6. **User Acceptance**: Stakeholder approval

---

**Remember**: Always refer back to `docs/PRD-for-System.md` as the ultimate source of truth for all implementation decisions. When in doubt, prioritize PRD requirements over assumptions.