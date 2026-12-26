# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: expenses/pendingReceiptSubmissions.spec.js >> PIN-330: Organization > Expense & Travel > Advances | Pending Receipt Submissions >> PIN_330_01-03: Navigation, Live UI Structure, Default Toolbar & Column Visibility
- Location: tests/expenses/pendingReceiptSubmissions.spec.js:54:5

# Error details

```
Error: expect(received).toBeFalsy()

Received: true
```

# Test source

```ts
  1   | /**
  2   |  * PIN-330: Org > Expenses & Travel: Pending Receipt Submissions Management
  3   |  * URL: /organization/expenses/advances?tab=pending-receipt-submissions
  4   |  *
  5   |  * Refactored into 5 self-contained Flow tests (no serial skip cascade):
  6   |  *   Flow 1 (PIN_330_01-03): Navigation, Live UI Structure, Default Toolbar & Column Visibility
  7   |  *   Flow 2 (PIN_330_04-06, 14): Search, Payment Mode Filter, Empty State, Overdue & Row Selection
  8   |  *   Flow 3 (PIN_330_07-08): Single & Bulk Send Reminder (Cancel, Confirm & Toast)
  9   |  *   Flow 4 (PIN_330_09-11, 15): Mark as Settled Validations, Cancel Guard, Single & Bulk Settlement
  10  |  *   Flow 5 (PIN_330_12-13, 16): View Details Navigation, Employee Profile Link & RBAC
  11  |  */
  12  | 
  13  | const { test, expect } = require('@playwright/test');
  14  | const logger = require('@utils/logger/logger');
  15  | const BrowserContextHelper = require('@utils/helpers/browserContextHelper');
  16  | const PendingReceiptSubmissionsPage = require('@pages/expenses/pendingReceiptSubmissions.page');
  17  | 
  18  | test.describe('PIN-330: Organization > Expense & Travel > Advances | Pending Receipt Submissions', { tag: '@daily-full' }, () => {
  19  |     /** @type {import('@playwright/test').BrowserContext} */
  20  |     let context;
  21  |     /** @type {import('@playwright/test').Page} */
  22  |     let page;
  23  |     /** @type {PendingReceiptSubmissionsPage} */
  24  |     let pendingReceiptPage;
  25  | 
  26  |     test.beforeAll(async ({ browser }) => {
  27  |         logger.info('Initializing Shared Browser Context for PIN-330 Pending Receipt Submissions Suite');
  28  |         ({ context, page } = await BrowserContextHelper.createSharedSession(browser, {
  29  |             storageState: 'playwright/.auth/approverUser.json',
  30  |             userKey: 'approverUser'
  31  |         }));
  32  |         pendingReceiptPage = new PendingReceiptSubmissionsPage(page);
  33  |     });
  34  | 
  35  |     test.afterAll(async () => {
  36  |         logger.info('Tearing down shared browser context for PIN-330');
  37  |         await BrowserContextHelper.closeSharedSession(context, page);
  38  |     });
  39  | 
  40  |     test.beforeEach(async () => {
  41  |         test.setTimeout(300_000);
  42  |     });
  43  | 
  44  |     test.afterEach(async ({}, testInfo) => {
  45  |         if (testInfo.status !== testInfo.expectedStatus) {
  46  |             const currentUrl = page ? page.url() : 'unknown';
  47  |             logger.error(`STEP FAILED: ${testInfo.title} | URL at failure: ${currentUrl}`);
  48  |             const screenshotPath = testInfo.outputPath(`failure-${testInfo.title.replace(/[^a-zA-Z0-9]/g, '_')}.png`);
  49  |             await page?.screenshot({ path: screenshotPath, fullPage: true }).catch(() => {});
  50  |             logger.info(`Saved failure screenshot: ${screenshotPath}`);
  51  |         }
  52  |     });
  53  | 
  54  |     test('PIN_330_01-03: Navigation, Live UI Structure, Default Toolbar & Column Visibility', async () => {
  55  |         logger.info('Running Flow 1 (PIN_330_01-03): Structure, Defaults & Column Visibility');
  56  |         await pendingReceiptPage.goto();
  57  |         await pendingReceiptPage.verifyPageLoaded();
  58  | 
  59  |         await expect(pendingReceiptPage.sendReminderToolbarButton).toBeDisabled();
  60  |         await expect(pendingReceiptPage.markAsSettledToolbarButton).toBeDisabled();
  61  | 
  62  |         const rowCount = await pendingReceiptPage.getVisibleRowCount();
  63  |         if (rowCount === 0) {
  64  |             await expect(pendingReceiptPage.emptyStateText).toBeVisible();
  65  |             await expect(pendingReceiptPage.totalCountLabel).toContainText(/Total:\s*0/i);
  66  |         }
  67  | 
  68  |         await pendingReceiptPage.ensureRecordsAvailable(1);
  69  |         const headers = await pendingReceiptPage.getTableHeaders();
  70  |         expect(headers.some((h) => /CLAIM NUMBER/i.test(h))).toBeTruthy();
  71  |         expect(headers.some((h) => /ADVANCE REQUEST DETAILS/i.test(h))).toBeTruthy();
  72  |         expect(headers.some((h) => /EMPLOYEE/i.test(h))).toBeTruthy();
  73  |         expect(headers.some((h) => /AMOUNT PAID/i.test(h))).toBeTruthy();
  74  |         expect(headers.some((h) => /PAYMENT MODE/i.test(h))).toBeTruthy();
  75  |         expect(headers.some((h) => /DUE DATE/i.test(h))).toBeTruthy();
  76  |         expect(headers.some((h) => /ACTIONS/i.test(h))).toBeTruthy();
  77  | 
  78  |         await pendingReceiptPage.openColumnVisibilityMenu();
  79  |         const claimItem = pendingReceiptPage.visibilityMenuItems.filter({ hasText: /CLAIM NUMBER/i }).first();
  80  |         const actionsItem = pendingReceiptPage.visibilityMenuItems.filter({ hasText: /ACTIONS/i }).first();
  81  |         await expect(claimItem.locator('input[type="checkbox"]')).toBeChecked();
  82  |         await expect(claimItem.locator('input[type="checkbox"]')).toBeDisabled();
  83  |         await expect(actionsItem.locator('input[type="checkbox"]')).toBeChecked();
  84  |         await expect(actionsItem.locator('input[type="checkbox"]')).toBeDisabled();
  85  |         await page.keyboard.press('Escape');
  86  | 
  87  |         await pendingReceiptPage.toggleColumnVisibility('LOCATION');
  88  |         let updatedHeaders = await pendingReceiptPage.getTableHeaders();
> 89  |         expect(updatedHeaders.some((h) => /^LOCATION$/i.test(h))).toBeFalsy();
      |                                                                   ^ Error: expect(received).toBeFalsy()
  90  | 
  91  |         await pendingReceiptPage.toggleColumnVisibility('LOCATION');
  92  |         updatedHeaders = await pendingReceiptPage.getTableHeaders();
  93  |         expect(updatedHeaders.some((h) => /^LOCATION$/i.test(h))).toBeTruthy();
  94  |     });
  95  | 
  96  |     test('PIN_330_04-06,14: Search, Payment Mode Filter, Empty State, Due Date & Row Selection', async () => {
  97  |         logger.info('Running Flow 2 (PIN_330_04-06, 14): Search, Filters, Empty State & Selection');
  98  |         await pendingReceiptPage.goto();
  99  |         const initialCount = await pendingReceiptPage.ensureRecordsAvailable(3);
  100 | 
  101 |         // Empty state on unmatched search
  102 |         await pendingReceiptPage.search('EXP-999999-NONEXISTENT');
  103 |         await expect(pendingReceiptPage.emptyStateText).toBeVisible({ timeout: 10_000 });
  104 |         await expect(pendingReceiptPage.totalCountLabel).toContainText(/Total:\s*0/i);
  105 |         await pendingReceiptPage.clearSearch();
  106 |         await expect(pendingReceiptPage.dataRows).toHaveCount(initialCount);
  107 | 
  108 |         // Search by live Claim Number
  109 |         const firstClaimNumber = (await pendingReceiptPage.dataRows.first().locator('a, button, td').filter({ hasText: /EXP-/i }).first().innerText()).trim();
  110 |         await pendingReceiptPage.search(firstClaimNumber);
  111 |         await expect(pendingReceiptPage.dataRows).toHaveCount(1);
  112 |         await expect(pendingReceiptPage.dataRows.first()).toContainText(firstClaimNumber);
  113 |         await pendingReceiptPage.clearSearch();
  114 |         await expect(pendingReceiptPage.dataRows).toHaveCount(initialCount);
  115 | 
  116 |         // Payment Mode filter & Clear Filters
  117 |         await pendingReceiptPage.filterByPaymentMode('Payroll');
  118 |         expect(await pendingReceiptPage.getVisibleRowCount()).toBeGreaterThanOrEqual(0);
  119 |         await pendingReceiptPage.clearAllFilters();
  120 |         await expect(pendingReceiptPage.dataRows).toHaveCount(initialCount);
  121 | 
  122 |         // Due date cell populated
  123 |         const firstRowText = await pendingReceiptPage.dataRows.first().innerText();
  124 |         expect(firstRowText.length).toBeGreaterThan(0);
  125 | 
  126 |         // Single & Select All selection
  127 |         await pendingReceiptPage.selectRow(0, true);
  128 |         await expect(pendingReceiptPage.sendReminderToolbarButton).toBeEnabled();
  129 |         await expect(pendingReceiptPage.markAsSettledToolbarButton).toBeEnabled();
  130 | 
  131 |         await pendingReceiptPage.selectRow(0, false);
  132 |         await expect(pendingReceiptPage.sendReminderToolbarButton).toBeDisabled();
  133 |         await expect(pendingReceiptPage.markAsSettledToolbarButton).toBeDisabled();
  134 | 
  135 |         await pendingReceiptPage.toggleSelectAll(true);
  136 |         await expect(pendingReceiptPage.sendReminderToolbarButton).toBeEnabled();
  137 |         await expect(pendingReceiptPage.markAsSettledToolbarButton).toBeEnabled();
  138 | 
  139 |         await pendingReceiptPage.toggleSelectAll(false);
  140 |         await expect(pendingReceiptPage.sendReminderToolbarButton).toBeDisabled();
  141 |         await expect(pendingReceiptPage.markAsSettledToolbarButton).toBeDisabled();
  142 |     });
  143 | 
  144 |     test('PIN_330_07-08: Single & Bulk Send Reminder (Cancel, Confirm & Toast)', async () => {
  145 |         logger.info('Running Flow 3 (PIN_330_07-08): Single & Bulk Send Reminder');
  146 |         await pendingReceiptPage.goto();
  147 |         await pendingReceiptPage.ensureRecordsAvailable(2);
  148 | 
  149 |         // Single Send Reminder (Cancel then Confirm)
  150 |         await pendingReceiptPage.clickRowAction(0, /Send Reminder/i);
  151 |         await pendingReceiptPage.sendReminderModal.verifyLoaded();
  152 |         await pendingReceiptPage.sendReminderModal.cancel();
  153 | 
  154 |         await pendingReceiptPage.clickRowAction(0, /Send Reminder/i);
  155 |         await pendingReceiptPage.sendReminderModal.verifyLoaded();
  156 |         await pendingReceiptPage.sendReminderModal.confirm();
  157 |         await expect(pendingReceiptPage.toastMessage).toContainText(/Reminder.*sent|sent successfully/i, { timeout: 10_000 });
  158 | 
  159 |         // Bulk Send Reminder via toolbar
  160 |         await pendingReceiptPage.selectRow(0, true);
  161 |         await pendingReceiptPage.selectRow(1, true);
  162 |         await pendingReceiptPage.clickToolbarSendReminder();
  163 |         await pendingReceiptPage.sendReminderModal.confirm();
  164 |         await expect(pendingReceiptPage.toastMessage).toContainText(/Reminder.*sent|sent successfully/i, { timeout: 10_000 });
  165 |         await pendingReceiptPage.toggleSelectAll(false);
  166 |     });
  167 | 
  168 |     test('PIN_330_09-11,15: Mark as Settled Validations, Cancel Guard, Single & Bulk Settlement', async () => {
  169 |         logger.info('Running Flow 4 (PIN_330_09-11, 15): Mark as Settled Flows');
  170 |         await pendingReceiptPage.goto();
  171 |         const beforeCount = await pendingReceiptPage.ensureRecordsAvailable(3);
  172 | 
  173 |         // Required remarks validation
  174 |         await pendingReceiptPage.clickRowAction(0, /Mark as Settle/i);
  175 |         await pendingReceiptPage.markAsSettledModal.verifyLoaded();
  176 |         await pendingReceiptPage.markAsSettledModal.clearRemarks();
  177 |         if (await pendingReceiptPage.markAsSettledModal.submitButton.isEnabled().catch(() => false)) {
  178 |             await pendingReceiptPage.markAsSettledModal.clickSubmit();
  179 |         }
  180 |         await expect(pendingReceiptPage.markAsSettledModal.modal).toBeVisible();
  181 |         await pendingReceiptPage.markAsSettledModal.cancel();
  182 | 
  183 |         // Pre-filled Recovered date & Cancel guard
  184 |         await pendingReceiptPage.clickRowAction(0, /Mark as Settle/i);
  185 |         await pendingReceiptPage.markAsSettledModal.verifyLoaded();
  186 |         await expect(pendingReceiptPage.markAsSettledModal.settlementDateInput).toBeAttached();
  187 |         await pendingReceiptPage.markAsSettledModal.enterRemarks('Validation check before cancel');
  188 |         await pendingReceiptPage.markAsSettledModal.cancel();
  189 |         expect(await pendingReceiptPage.getVisibleRowCount()).toBe(beforeCount);
```