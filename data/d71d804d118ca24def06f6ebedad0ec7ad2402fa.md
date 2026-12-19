# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: organization/onboarding.spec.js >> Organization > Onboarding Module >> PIN_97 Invite a Preboarding candidate to the candidate portal from their profile
- Location: tests/organization/onboarding.spec.js:36:5

# Error details

```
TimeoutError: locator.fill: Timeout 10000ms exceeded.
Call log:
  - waiting for locator('input[name="fullName"]')

```

# Test source

```ts
  87  |         await this.page.waitForLoadState('domcontentloaded');
  88  |         const tasksTab = this.onboardingTasksTab.first();
  89  |         if (await tasksTab.isVisible({ timeout: 5000 }).catch(() => false)) {
  90  |             await tasksTab.click().catch(() => {});
  91  |         }
  92  |         await this.page.waitForTimeout(500);
  93  |     }
  94  | 
  95  |     async selectInProgressSubTab() {
  96  |         const inProgress = this.inProgressSubTab.first();
  97  |         await expect(inProgress).toBeVisible({ timeout: 15_000 });
  98  |         await inProgress.click();
  99  |         await this.page.waitForTimeout(500);
  100 |     }
  101 | 
  102 |     async goToTaskTemplates() {
  103 |         await SessionHelper.gotoAuthenticated(this.page, '/organization/onboarding/task-templates');
  104 |         await this.page.waitForLoadState('domcontentloaded');
  105 |         const tab = this.taskTemplatesTab.first();
  106 |         if (await tab.isVisible({ timeout: 5000 }).catch(() => false)) {
  107 |             await tab.click().catch(() => {});
  108 |         }
  109 |         await this.page.waitForTimeout(500);
  110 |     }
  111 | 
  112 |     getEmployeeRowInTasks(employeeNameOrCode) {
  113 |         return this.tableRows.filter({ hasText: employeeNameOrCode }).first();
  114 |     }
  115 | 
  116 |     async isCandidateAvailableInNewJoiners() {
  117 |         const candidateRow = this.tableRows.filter({ hasNotText: /New Joiners Not Found|No Data/i }).first();
  118 |         return await candidateRow.isVisible({ timeout: 4_000 }).catch(() => false);
  119 |     }
  120 | 
  121 |     async selectReactSelectOption(fieldLabel, value) {
  122 |         const container = this.page.locator('.hrms-form-group, .address-field-visible').filter({ hasText: new RegExp(fieldLabel, 'i') }).first();
  123 |         const input = container.locator('input[id*="react-select"]').or(container.locator('input')).first();
  124 | 
  125 |         if (await input.isVisible({ timeout: 3_000 }).catch(() => false)) {
  126 |             await input.click();
  127 |             await input.fill(value);
  128 |             await this.page.waitForTimeout(500);
  129 | 
  130 |             const option = this.page.locator('[id*="react-select"][id*="option"]').filter({ hasText: new RegExp(`^${value}$`, 'i') })
  131 |                 .or(this.page.locator('div[class*="-option"]').filter({ hasText: new RegExp(`^${value}$`, 'i') }))
  132 |                 .or(this.page.getByText(value, { exact: true })).first();
  133 | 
  134 |             if (await expect(option).toBeVisible({ timeout: 2_000 })
  135 |                 .then(() => true)
  136 |                 .catch(() => false)) {
  137 |                 await option.click();
  138 |             } else {
  139 |                 await this.page.keyboard.press('ArrowDown');
  140 |                 await this.page.keyboard.press('Enter');
  141 |             }
  142 |             await this.page.waitForTimeout(300);
  143 |         }
  144 |     }
  145 | 
  146 |     async fillDatePicker(fieldLabel) {
  147 |         const container = this.page.locator('.hrms-form-group, .MuiFormControl-root').filter({ hasText: new RegExp(fieldLabel, 'i') }).first();
  148 |         const calBtn = container.locator('button[aria-label="Choose date"], button:has(svg)').first();
  149 |         if (await calBtn.isVisible({ timeout: 2_000 }).catch(() => false)) {
  150 |             await calBtn.click();
  151 |             await this.page.waitForTimeout(300);
  152 |             const dayBtn = this.page.locator('button.MuiPickersDay-root:not([disabled]):not(.MuiPickersDay-hiddenDaySpacingFiller)').last();
  153 |             if (await dayBtn.isVisible({ timeout: 2_000 }).catch(() => false)) {
  154 |                 await dayBtn.click();
  155 |                 await this.page.waitForTimeout(300);
  156 |             }
  157 |         }
  158 |     }
  159 | 
  160 |     generateAlphabetName() {
  161 |         const firstNames = ['Aarav', 'Vihaan', 'Aditya', 'Reyansh', 'Ishaan', 'Arjun', 'Kabir', 'Rohan', 'Karan', 'Rahul', 'Nikhil', 'Dev', 'Manav', 'Sameer', 'Pooja', 'Neha', 'Priya', 'Ananya', 'Sneha', 'Riya'];
  162 |         const lastNames = ['Sharma', 'Patel', 'Verma', 'Gupta', 'Mehta', 'Shah', 'Joshi', 'Trivedi', 'Desai', 'Chopra', 'Malhotra', 'Bhatia', 'Saxena', 'Kapoor', 'Singhania'];
  163 |         
  164 |         const randomLetters = (len = 4) => {
  165 |             const chars = 'abcdefghijklmnopqrstuvwxyz';
  166 |             let res = '';
  167 |             for (let i = 0; i < len; i++) {
  168 |                 res += chars.charAt(Math.floor(Math.random() * chars.length));
  169 |             }
  170 |             return res.charAt(0).toUpperCase() + res.slice(1);
  171 |         };
  172 | 
  173 |         const first = firstNames[Math.floor(Math.random() * firstNames.length)];
  174 |         const last = `${lastNames[Math.floor(Math.random() * lastNames.length)]}${randomLetters(3)}`;
  175 |         return `${first} ${last}`;
  176 |     }
  177 | 
  178 |     async addNewCandidate(data = {}) {
  179 |         const fullName = data.fullName || this.generateAlphabetName();
  180 |         const email = data.email || `cand.${Date.now().toString().slice(-6)}@yopmail.com`;
  181 |         const phone = data.phone || `98${Math.floor(10000000 + Math.random() * 90000000)}`;
  182 | 
  183 |         await this.goToPreboarding();
  184 |         await expect(this.addNewCandidateBtn).toBeVisible({ timeout: 10_000 });
  185 |         await this.addNewCandidateBtn.click();
  186 | 
> 187 |         await this.fullNameInput.fill(fullName);
      |                                  ^ TimeoutError: locator.fill: Timeout 10000ms exceeded.
  188 |         await this.personalEmailInput.fill(email);
  189 |         await this.phoneInput.fill(phone);
  190 | 
  191 |         if (await this.genderSelect.isVisible({ timeout: 2_000 }).catch(() => false)) {
  192 |             const genderOption = this.page.getByRole('option', { name: /Male|Female|Other/i }).first();
  193 |             for (let i = 0; i < 3; i++) {
  194 |                 await this.genderSelect.click();
  195 |                 // Locator.isVisible() returns immediately; it doesn't honor a
  196 |                 // timeout. Await the menu option so we don't Escape-close a
  197 |                 // popup that is still opening.
  198 |                 if (await expect(genderOption).toBeVisible({ timeout: 2000 })
  199 |                     .then(() => true)
  200 |                     .catch(() => false)) {
  201 |                     break;
  202 |                 }
  203 |                 await this.page.keyboard.press('Escape');
  204 |                 await this.page.waitForTimeout(500);
  205 |             }
  206 |             await expect(genderOption).toBeVisible({ timeout: 10_000 });
  207 |             await genderOption.click();
  208 |         }
  209 | 
  210 |         await this.addressLine1Input.fill(data.address || 'Test Residency, SG Highway');
  211 | 
  212 |         // Select Country, State, City
  213 |         await this.selectReactSelectOption('Country', 'India');
  214 |         await this.selectReactSelectOption('State', 'Gujarat');
  215 |         await this.selectReactSelectOption('City', 'Surat');
  216 | 
  217 |         await this.postalCodeInput.fill(data.postalCode || '380015');
  218 | 
  219 |         await this.submitCandidateBtn.click();
  220 |         await expect(this.candidateModal, 'Add Candidate modal should close after submit').toBeHidden({ timeout: 30_000 });
  221 |         await this.page.waitForTimeout(1_000);
  222 | 
  223 |         return { fullName, email, phone };
  224 |     }
  225 | 
  226 |     async generateOffer(candidateName) {
  227 |         if (await this.preboardingSearchInput.isVisible({ timeout: 2_000 }).catch(() => false)) {
  228 |             await this.preboardingSearchInput.fill(candidateName);
  229 |             await this.page.waitForTimeout(500);
  230 |         }
  231 | 
  232 |         const candidateRow = this.tableRows.filter({ hasText: candidateName }).first()
  233 |             .or(this.tableRows.first());
  234 |         await expect(candidateRow).toBeVisible({ timeout: 15_000 });
  235 | 
  236 |         const rowActionMenu = candidateRow.locator('button.MuiIconButton-root, button:has(svg)').last();
  237 |         await rowActionMenu.click({ force: true });
  238 | 
  239 |         const generateOfferOption = this.page.getByRole('menuitem', { name: /Generate Offer/i });
  240 |         await expect(generateOfferOption).toBeVisible({ timeout: 5_000 });
  241 |         await generateOfferOption.click();
  242 | 
  243 |         if (await this.legalEntitySelect.isVisible({ timeout: 5_000 }).catch(() => false)) {
  244 |             await this.legalEntitySelect.click();
  245 |             await this.page.getByRole('option').first().click();
  246 |         }
  247 | 
  248 |         if (await this.jobPositionSelect.isVisible({ timeout: 3_000 }).catch(() => false)) {
  249 |             await this.jobPositionSelect.click();
  250 |             await this.page.getByRole('option').first().click();
  251 |         }
  252 | 
  253 |         await this.fillDatePicker('Offer Valid Upto');
  254 |         await this.fillDatePicker('Expected Joining Date');
  255 | 
  256 |         if (await this.basicSalaryInput.isVisible({ timeout: 3_000 }).catch(() => false)) {
  257 |             await this.basicSalaryInput.fill('50000');
  258 |         }
  259 | 
  260 |         // Step 1: Click Next to move to Offer Details / Template step
  261 |         const nextBtn = this.page.getByRole('button', { name: /Next/i });
  262 |         if (await nextBtn.isVisible({ timeout: 3_000 }).catch(() => false)) {
  263 |             await nextBtn.click();
  264 |             await this.page.waitForTimeout(700);
  265 |         }
  266 | 
  267 |         // Step 2: Select Offer Letter Template
  268 |         const templateInput = this.page.locator('input[name="offerLetterTemplateId"]').locator('..').locator('input')
  269 |             .or(this.page.locator('.basic-single').filter({ hasText: /Select|Template/i }).locator('input'))
  270 |             .or(this.page.locator('#react-select-2-input'));
  271 |         if (await templateInput.first().isVisible({ timeout: 3_000 }).catch(() => false)) {
  272 |             await templateInput.first().click();
  273 |             await this.page.waitForTimeout(300);
  274 |             await this.page.keyboard.press('ArrowDown');
  275 |             await this.page.keyboard.press('Enter');
  276 |             await this.page.waitForTimeout(500);
  277 |         }
  278 | 
  279 |         // Step 2: Click Next to move to Review & Release
  280 |         if (await nextBtn.isVisible({ timeout: 3_000 }).catch(() => false)) {
  281 |             await nextBtn.click();
  282 |             await this.page.waitForTimeout(700);
  283 |         }
  284 | 
  285 |         // Step 3: Click Release / Generate Offer button
  286 |         const releaseBtn = this.page.getByRole('button', { name: /Release Offer|Generate Offer|Submit/i })
  287 |             .or(this.page.locator('button').filter({ hasText: /Release|Generate/i })).last();
```