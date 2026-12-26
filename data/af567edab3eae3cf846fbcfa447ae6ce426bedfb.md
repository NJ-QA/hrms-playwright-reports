# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: expenses/advanceRequestsDashboard.spec.js >> PIN-336: Me > Expense & Travel > Advance Requests Dashboard >> Flow 2 (PIN_336_04, 05): Edit and delete completely unapproved advance request
- Location: tests/expenses/advanceRequestsDashboard.spec.js:113:5

# Error details

```
Error: expect(locator).toContainText(expected) failed

Locator: locator('.MuiDialog-paperFullScreen, .MuiDialog-paper, [role="dialog"]').filter({ hasText: /Travel\s*\/\s*Advance Request/i }).last().locator('table.advance-items-table tbody tr, tbody tr').filter({ hasText: 'Flight Ticket' }).first()
Expected pattern: /5,?500/
Timeout: 9000ms
Error: element(s) not found

Call log:
  - Expect "toContainText" with timeout 9000ms
  - waiting for locator('.MuiDialog-paperFullScreen, .MuiDialog-paper, [role="dialog"]').filter({ hasText: /Travel\s*\/\s*Advance Request/i }).last().locator('table.advance-items-table tbody tr, tbody tr').filter({ hasText: 'Flight Ticket' }).first()

```

# Test source

```ts
  25  |     let page;
  26  |     /** @type {AdvanceRequestsPage} */
  27  |     let advancePage;
  28  | 
  29  |     const timestamp = Date.now();
  30  |     const primaryPurpose = `PIN336 Trip ${timestamp}`;
  31  |     const deletePurpose = `PIN336 Delete ${timestamp}`;
  32  |     const gotoAdvanceRequests = () => advancePage.goto({ dismissCheckIn: false });
  33  | 
  34  |     test.beforeAll(async ({ browser }) => {
  35  |         ({ context, page } = await createVerifiedLoginSession(browser));
  36  |         advancePage = new AdvanceRequestsPage(page);
  37  |         await advancePage.ensureProjectOrCostCenterExists();
  38  |     });
  39  | 
  40  |     test.afterAll(async () => {
  41  |         await BrowserContextHelper.closeSharedSession(context, page);
  42  |     });
  43  | 
  44  |     test('Flow 1 (PIN_336_01, 02, 03, 09): Navigation, multi-item request creation, In-Process listing & details', async () => {
  45  |         await gotoAdvanceRequests();
  46  |         await new CheckInModalComponent(page).checkInIfRequired();
  47  |         await advancePage.verifyPageLoaded();
  48  |         // The current UI renders "Advance Requests"; the PIN-336 story specifies "Travel & Advance Requests".
  49  |         await expect(advancePage.headerTitle).toHaveText(/Advance Requests/i);
  50  |         await expect(advancePage.headerSubtitle).toContainText(/Travel and expense requests are made prior to incurring the expenses/i);
  51  |         await expect(advancePage.settlementInProcessTitle, 'Settlement section should render with the dashboard').toBeVisible();
  52  |         await expect(advancePage.requestAdvanceButton).toBeVisible({ timeout: 10_000 });
  53  |         await expect(advancePage.requestAdvanceButton).toBeEnabled({ timeout: 10_000 });
  54  | 
  55  |         await advancePage.clickRequestAdvance();
  56  |         await advancePage.creationModal.verifyLoaded();
  57  |         await advancePage.creationModal.fillPurpose(primaryPurpose);
  58  |         await advancePage.creationModal.fillApproverNote('PIN-336 automated multi-item advance request');
  59  | 
  60  |         await advancePage.creationModal.openItemDrawer();
  61  |         await advancePage.creationModal.itemDrawer.selectCategory('Cash');
  62  |         await advancePage.creationModal.itemDrawer.fillTitle('Flight Ticket');
  63  |         await advancePage.creationModal.itemDrawer.selectCurrency('INR');
  64  |         await advancePage.creationModal.itemDrawer.fillAmount('5000');
  65  |         await advancePage.creationModal.itemDrawer.fillNote('Flight ticket advance');
  66  |         await advancePage.creationModal.itemDrawer.saveItem();
  67  | 
  68  |         await advancePage.creationModal.openItemDrawer();
  69  |         await advancePage.creationModal.itemDrawer.selectCategory('Cash');
  70  |         await advancePage.creationModal.itemDrawer.fillTitle('Hotel Stay');
  71  |         await advancePage.creationModal.itemDrawer.selectCurrency('INR');
  72  |         await advancePage.creationModal.itemDrawer.fillAmount('3000');
  73  |         await advancePage.creationModal.itemDrawer.fillNote('Hotel stay advance');
  74  |         await advancePage.creationModal.itemDrawer.saveItem();
  75  | 
  76  |         await advancePage.creationModal.clickSubmitRequest();
  77  |         await advancePage.creationModal.confirmSubmit();
  78  |         await gotoAdvanceRequests();
  79  | 
  80  |         const row = advancePage.getInProcessRow(primaryPurpose);
  81  |         await expect(row, `In-Process row for "${primaryPurpose}" should be visible`).toBeVisible({ timeout: 15_000 });
  82  |         await expect(row).toContainText(primaryPurpose);
  83  |         await expect(row).toContainText(/8,?000/);
  84  |         await expect(row).toContainText(/#?EXP-\d+/i);
  85  |         await expect(row.locator('td').nth(4)).toContainText(/^(?:Submitted|Under Review|Approved|Waiting for approval)/i);
  86  | 
  87  |         const rowCellTexts = (await row.locator('td').allInnerTexts()).map((text) => text.trim());
  88  |         expect(rowCellTexts.some((text) => /\b2\b/.test(text)), 'The row should show two expense items').toBeTruthy();
  89  |         expect(
  90  |             rowCellTexts.some((text) => /\b\d{1,2}\s+[A-Za-z]{3}\s+\d{4}\b|\b\d{4}-\d{2}-\d{2}\b|\b\d{1,2}\/\d{1,2}\/\d{4}\b/.test(text)),
  91  |             'The row should show a submitted date'
  92  |         ).toBeTruthy();
  93  | 
  94  |         const claimNumberLink = row.locator('a, button, span[role="button"]').filter({ hasText: /#?EXP-\d+/i }).first();
  95  |         const claimNumber = (await claimNumberLink.innerText()).trim();
  96  | 
  97  |         // PIN_336_09: Open details view from both the title and claim number.
  98  |         await advancePage.openInProcessRequest(primaryPurpose);
  99  |         await advancePage.detailsPage.verifyLoaded();
  100 |         await expect(advancePage.detailsPage.requestTitle).toContainText(primaryPurpose);
  101 |         await expect(advancePage.detailsPage.claimNumberText).toContainText(claimNumber);
  102 |         await expect(advancePage.detailsPage.requestedAmountText).toContainText(/8,?000/);
  103 |         await expect(advancePage.detailsPage.itemRows).toHaveCount(2);
  104 |         await advancePage.detailsPage.goBack();
  105 |         await advancePage.verifyPageLoaded();
  106 | 
  107 |         await advancePage.openInProcessRequest(claimNumber);
  108 |         await expect(advancePage.detailsPage.requestTitle).toContainText(primaryPurpose);
  109 |         await expect(advancePage.detailsPage.claimNumberText).toContainText(claimNumber);
  110 |         await advancePage.detailsPage.goBack();
  111 |     });
  112 | 
  113 |     test('Flow 2 (PIN_336_04, 05): Edit and delete completely unapproved advance request', async () => {
  114 |         // PIN_336_04: Edit unapproved request
  115 |         await gotoAdvanceRequests();
  116 |         await advancePage.openInProcessRequest(primaryPurpose);
  117 |         await advancePage.detailsPage.verifyLoaded();
  118 |         await advancePage.detailsPage.clickEdit();
  119 |         await advancePage.creationModal.verifyLoaded();
  120 |         await advancePage.creationModal.fillPurpose(`${primaryPurpose} Updated`);
  121 |         await advancePage.creationModal.fillApproverNote('Updated note for PIN_336_04');
  122 |         await advancePage.creationModal.clickEditItem('Flight Ticket');
  123 |         await advancePage.creationModal.itemDrawer.fillAmount('5500');
  124 |         await advancePage.creationModal.itemDrawer.saveItem();
> 125 |         await expect(advancePage.creationModal.itemRows.filter({ hasText: 'Flight Ticket' }).first()).toContainText(/5,?500/);
      |                                                                                                       ^ Error: expect(locator).toContainText(expected) failed
  126 | 
  127 |         const updateResponsePromise = page.waitForResponse(response => {
  128 |             const method = response.request().method();
  129 |             return /\/hrms\/api\/expense\/advance-requests\/[^/?]+/i.test(response.url()) &&
  130 |                 (method === 'PUT' || method === 'PATCH');
  131 |         });
  132 |         await advancePage.creationModal.clickUpdateRequest();
  133 |         if (await advancePage.creationModal.submitConfirmationModal.isVisible().catch(() => false)) {
  134 |             await advancePage.creationModal.confirmSubmit();
  135 |         }
  136 |         const updateResponse = await updateResponsePromise;
  137 |         expect(updateResponse.ok(), 'Updating the advance request should succeed').toBeTruthy();
  138 | 
  139 |         // PIN_336_05: Create and delete an unapproved request
  140 |         await gotoAdvanceRequests();
  141 |         await expect(
  142 |             advancePage.getInProcessRow(`${primaryPurpose} Updated`),
  143 |             'The updated purpose should be present after reloading the In-Process table'
  144 |         ).toBeVisible({ timeout: 15_000 });
  145 |         await expect(advancePage.getInProcessRow(`${primaryPurpose} Updated`)).toContainText(/8,?500/);
  146 |         await advancePage.clickRequestAdvance();
  147 |         await advancePage.creationModal.verifyLoaded();
  148 |         await advancePage.creationModal.fillPurpose(deletePurpose);
  149 |         await advancePage.creationModal.fillApproverNote('Temporary request to test delete');
  150 |         await advancePage.creationModal.openItemDrawer();
  151 |         await advancePage.creationModal.itemDrawer.selectCategory('Cash');
  152 |         await advancePage.creationModal.itemDrawer.fillTitle('Cab Fare');
  153 |         await advancePage.creationModal.itemDrawer.selectCurrency('INR');
  154 |         await advancePage.creationModal.itemDrawer.fillAmount('500');
  155 |         await advancePage.creationModal.itemDrawer.fillNote('Cab fare advance');
  156 |         await advancePage.creationModal.itemDrawer.saveItem();
  157 |         await advancePage.creationModal.clickSubmitRequest();
  158 |         await advancePage.creationModal.confirmSubmit();
  159 | 
  160 |         await gotoAdvanceRequests();
  161 |         const delRow = advancePage.getInProcessRow(deletePurpose);
  162 |         await expect(delRow).toBeVisible({ timeout: 15_000 });
  163 |         await advancePage.openInProcessRequest(deletePurpose);
  164 |         await advancePage.detailsPage.verifyLoaded();
  165 |         await advancePage.detailsPage.clickDelete(true);
  166 |         await gotoAdvanceRequests();
  167 |         await expect(advancePage.getInProcessRow(deletePurpose)).toBeHidden({ timeout: 10_000 });
  168 |     });
  169 | 
  170 |     test('Flow 3: Approval queue navigation and request persistence', async () => {
  171 |         const orgAdvances = new OrganizationAdvancesPage(page);
  172 |         await orgAdvances.goto();
  173 |         await expect(page.getByText(/Pending Approvals/i).first()).toBeVisible({ timeout: 15_000 });
  174 | 
  175 |         await gotoAdvanceRequests();
  176 |         await expect(
  177 |             advancePage.getInProcessRow(`${primaryPurpose} Updated`),
  178 |             'The edited request should persist in the employee In-Process table'
  179 |         ).toBeVisible({ timeout: 15_000 });
  180 |     });
  181 | 
  182 |     test('Flow 4: Verify dashboard section visibility', async () => {
  183 |         await gotoAdvanceRequests();
  184 |         const submitReceiptsSection = page.getByText(/Submit Receipts for Advances|Advance Settlement in Process/i).first();
  185 |         if (await submitReceiptsSection.isVisible({ timeout: 5_000 }).catch(() => false)) {
  186 |             await expect(submitReceiptsSection).toBeVisible();
  187 |         }
  188 |         await expect(advancePage.historySectionTitle).toBeVisible({ timeout: 10_000 });
  189 |     });
  190 | 
  191 |     test('Flow 5: Verify unmatched history search and column customization entry point', async () => {
  192 |         await gotoAdvanceRequests();
  193 |         await expect(advancePage.historySectionTitle).toBeVisible({ timeout: 10_000 });
  194 | 
  195 |         // PIN_336_21: Payment Mode filters
  196 |         if (await advancePage.historyPaymentModeSelect.isVisible({ timeout: 5_000 }).catch(() => false)) {
  197 |             await advancePage.selectHistoryPaymentMode('Payroll');
  198 |             await advancePage.selectHistoryPaymentMode('Outside Payroll');
  199 |             await advancePage.selectHistoryPaymentMode('All');
  200 |         }
  201 | 
  202 |         // PIN_336_22 & PIN_336_25: Search unmatched query -> empty state, then Clear Filters
  203 |         if (await advancePage.historySearchInput.isVisible({ timeout: 5_000 }).catch(() => false)) {
  204 |             await advancePage.searchHistory(`NO_SUCH_CLAIM_${timestamp}`);
  205 |             await expect(advancePage.historyEmptyRow.or(page.getByText(/No Advance Requests History|No History Records Found|No records found/i).first())).toBeVisible({ timeout: 10_000 });
  206 |             await advancePage.clearHistoryFilters();
  207 |             await expect(advancePage.historySearchInput).toHaveValue('');
  208 |         }
  209 | 
  210 |         // PIN_336_23: Customise Columns popover (eye icon button next to Total: N)
  211 |         const customiseBtn = page.getByRole('button', { name: /Customi[sz]e Columns|Column/i })
  212 |             .or(advancePage.historyTotalCount.locator('xpath=following::button[1]'))
  213 |             .first();
  214 |         await expect(customiseBtn, 'History column customization should be available').toBeVisible({ timeout: 5_000 });
  215 |         await customiseBtn.click();
  216 |         const columnOptions = page.locator('[role="menu"], [role="dialog"], .MuiPopover-paper, .MuiMenu-paper').last();
  217 |         await expect(columnOptions, 'Column customization options should open').toBeVisible({ timeout: 5_000 });
  218 |         await expect(columnOptions).toContainText(/Claim Number/i);
  219 |         await page.keyboard.press('Escape');
  220 |     });
  221 | });
  222 | 
```