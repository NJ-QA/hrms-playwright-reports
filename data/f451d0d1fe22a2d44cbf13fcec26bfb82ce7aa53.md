# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: employee/employeeProfileSectionEditing.spec.js >> Employee Profile Section-Wise Editing Flows >> Flow 3: Professional Information Section Editing, Job Details, Probation Rules & Contingent Contract
- Location: tests/employee/employeeProfileSectionEditing.spec.js:278:5

# Error details

```
Error: expect(locator).toContainText(expected) failed

Locator: locator('div.MuiPaper-root').filter({ has: getByText('Professional Information', { exact: true }) }).locator('.grid-item').filter({ has: locator('.field-label').filter({ hasText: /^Date of Joining$/i }) }).locator('.field-value')
Expected substring: "01/01/2027"
Received string:    "01/12/2027"
Timeout: 30000ms

Call log:
  - Expect "toContainText" with timeout 30000ms
  - waiting for locator('div.MuiPaper-root').filter({ has: getByText('Professional Information', { exact: true }) }).locator('.grid-item').filter({ has: locator('.field-label').filter({ hasText: /^Date of Joining$/i }) }).locator('.field-value')
    33 × locator resolved to <div class="field-value">01/12/2027</div>
       - unexpected value "01/12/2027"

```

# Test source

```ts
  37  |             : text.split(/\r?\n/)[0].trim();
  38  |         const unavailable = /^data not found$/i.test(text);
  39  |         const disabled = await option.isDisabled();
  40  |         const isSelected = (await option.getAttribute('aria-selected')) === 'true';
  41  |         const isAddNew = /^add new\b/i.test(selected);
  42  |         const isSame = selected.toLowerCase() === currentPrimary.toLowerCase() || text.toLowerCase() === current.toLowerCase();
  43  | 
  44  |         // If targetValue is provided, select that specific option; otherwise select any valid different option
  45  |         const isEligible = targetValue
  46  |             ? selected.toLowerCase() === targetValue.toLowerCase() || text.toLowerCase() === targetValue.toLowerCase()
  47  |             : (!isSelected && !isSame);
  48  | 
  49  |         if (
  50  |             selected &&
  51  |             !unavailable &&
  52  |             !disabled &&
  53  |             !isAddNew &&
  54  |             isEligible
  55  |         ) {
  56  |             await option.click();
  57  |             await expect(listbox).toBeHidden();
  58  |             await expect(dropdown).toContainText(selected);
  59  |             return selected;
  60  |         }
  61  |     }
  62  | 
  63  |     await page.keyboard.press('Escape');
  64  |     await expect(listbox).toBeHidden();
  65  |     return null;
  66  | }
  67  | 
  68  | const CalendarActions = require('@utils/actions/CalendarActions');
  69  | 
  70  | async function selectDate(section, input, value, label) {
  71  |     const root = input.locator(
  72  |         'xpath=ancestor::div[contains(@class,"MuiPickersInputBase-root") or contains(@class,"InputBase-root") or contains(@class,"FormControl-root")]'
  73  |     ).first();
  74  | 
  75  |     const pickerBtn = root.getByRole('button', { name: /Choose date/i }).first();
  76  |     if (await pickerBtn.isVisible().catch(() => false)) {
  77  |         const calendar = new CalendarActions(section.page);
  78  |         await calendar.selectDate(root, value, label || 'Date');
  79  |         return;
  80  |     }
  81  | 
  82  |     const [d, m, y] = value.split('/');
  83  | 
  84  |     const dayInput = root.getByRole('spinbutton', { name: /day/i }).first();
  85  |     const monthInput = root.getByRole('spinbutton', { name: /month/i }).first();
  86  |     const yearInput = root.getByRole('spinbutton', { name: /year/i }).first();
  87  | 
  88  |     if (await dayInput.isVisible().catch(() => false) && await monthInput.isVisible().catch(() => false)) {
  89  |         await dayInput.click();
  90  |         await dayInput.press('Backspace');
  91  |         await section.page.keyboard.type(d, { delay: 50 });
  92  |         await monthInput.click();
  93  |         await monthInput.press('Backspace');
  94  |         await section.page.keyboard.type(m, { delay: 50 });
  95  |         if (await yearInput.isVisible().catch(() => false)) {
  96  |             await yearInput.click();
  97  |             await yearInput.press('Backspace');
  98  |             await section.page.keyboard.type(y, { delay: 50 });
  99  |         }
  100 |         return;
  101 |     }
  102 | 
  103 |     const spinbuttons = root.getByRole('spinbutton');
  104 |     const spinCount = await spinbuttons.count().catch(() => 0);
  105 |     if (spinCount >= 3) {
  106 |         const firstLabel = await spinbuttons.nth(0).getAttribute('aria-label').catch(() => '') || '';
  107 |         if (/month/i.test(firstLabel)) {
  108 |             await spinbuttons.nth(0).click();
  109 |             await section.page.keyboard.type(m, { delay: 50 });
  110 |             await spinbuttons.nth(1).click();
  111 |             await section.page.keyboard.type(d, { delay: 50 });
  112 |         } else {
  113 |             await spinbuttons.nth(0).click();
  114 |             await section.page.keyboard.type(d, { delay: 50 });
  115 |             await spinbuttons.nth(1).click();
  116 |             await section.page.keyboard.type(m, { delay: 50 });
  117 |         }
  118 |         await spinbuttons.nth(2).click();
  119 |         await section.page.keyboard.type(y, { delay: 50 });
  120 |         return;
  121 |     }
  122 | 
  123 |     await input.fill(value).catch(() => {});
  124 | }
  125 | 
  126 | async function clearDate(page, input) {
  127 |     const root = input.locator(
  128 |         'xpath=ancestor::div[contains(@class,"MuiPickersInputBase-root")]'
  129 |     );
  130 |     await root.getByRole('spinbutton').first().click();
  131 |     await page.keyboard.press('Control+A');
  132 |     await page.keyboard.press('Backspace');
  133 | }
  134 | 
  135 | async function verifyAfterRefresh(page, section, label, value) {
  136 |     await expect(section.section).toBeVisible({ timeout: 30_000 });
> 137 |     await expect(section.getFieldLocator(label)).toContainText(value, {
      |                                                  ^ Error: expect(locator).toContainText(expected) failed
  138 |         timeout: 30_000
  139 |     });
  140 |     await page.reload({ waitUntil: 'domcontentloaded' });
  141 |     await page.waitForTimeout(1500);
  142 |     const SessionHelper = require('@utils/helpers/sessionHelper');
  143 |     await SessionHelper.dismissBlockingModals(page).catch(() => {});
  144 |     await expect(section.section).toBeVisible({ timeout: 30_000 });
  145 |     await expect(section.getFieldLocator(label)).toContainText(value, {
  146 |         timeout: 30_000
  147 |     });
  148 | }
  149 | 
  150 | async function openEmployeeByCode(employeePage, employeeCode) {
  151 |     let lastError;
  152 | 
  153 |     for (let attempt = 0; attempt < 3; attempt += 1) {
  154 |         await employeePage.searchEmployee(employeeCode);
  155 |         const card = employeePage.management.getEmployeeCardLocator(employeeCode);
  156 | 
  157 |         try {
  158 |             await expect(card).toBeVisible({ timeout: 15_000 });
  159 |             return employeePage.openEmployee(employeeCode);
  160 |         } catch (error) {
  161 |             lastError = error;
  162 |         }
  163 |     }
  164 | 
  165 |     throw lastError;
  166 | }
  167 | 
  168 | function futureDate() {
  169 |     return `01/01/${new Date().getFullYear() + 1}`;
  170 | }
  171 | 
  172 | function todayDate() {
  173 |     const today = new Date();
  174 |     return [
  175 |         String(today.getDate()).padStart(2, '0'),
  176 |         String(today.getMonth() + 1).padStart(2, '0'),
  177 |         today.getFullYear()
  178 |     ].join('/');
  179 | }
  180 | 
  181 | function uniqueLetters() {
  182 |     return Date.now().toString(36).replace(/\d/g, '').toUpperCase() || 'PROFILE';
  183 | }
  184 | 
  185 | function uniquePhone() {
  186 |     return `6${String(Date.now()).slice(-9)}`;
  187 | }
  188 | 
  189 | module.exports = {
  190 |     clearDate,
  191 |     futureDate,
  192 |     openEmployeeByCode,
  193 |     selectDate,
  194 |     selectDifferentOption,
  195 |     todayDate,
  196 |     uniqueLetters,
  197 |     uniquePhone,
  198 |     verifyAfterRefresh
  199 | };
  200 | 
```