# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: expenses/editAdvanceRequest.spec.js >> PIN-432: Org > Expense & Travel > Advances | Edit Request & Manage Items >> Flow 4 (PIN-432-17, PIN-432-19): Manage Items from Detail View (View Details, Link Project, Reject Item)
- Location: tests/expenses/editAdvanceRequest.spec.js:373:5

# Error details

```
Error: At least one valid selectable Project / Cost Center option must exist

expect(locator).toBeVisible() failed

Locator: locator('#menu-projectOrCostCenter, [role="presentation"]:has([role="listbox"])').last().locator('[role="option"], li.MuiMenuItem-root').filter({ hasNotText: /^none$|^select$|data not found/i }).first()
Expected: visible
Timeout: 5000ms
Error: element(s) not found

Call log:
  - At least one valid selectable Project / Cost Center option must exist with timeout 5000ms
  - waiting for locator('#menu-projectOrCostCenter, [role="presentation"]:has([role="listbox"])').last().locator('[role="option"], li.MuiMenuItem-root').filter({ hasNotText: /^none$|^select$|data not found/i }).first()

```

# Test source

```ts
  141 |         const blockingOverlays = this.page.locator('.logout-modal-overlay:visible, .hrms-managed-modal:visible, .MuiBackdrop-root:visible, [id*="menu-projectOrCostCenter"]:visible');
  142 |         if (await blockingOverlays.count() > 0) {
  143 |             logger.info('Dismissing existing overlay/backdrop before opening header menu');
  144 |             const closeBtn = blockingOverlays.locator('.logout-modal-header button, button:has(svg line), button:has(svg)').first();
  145 |             if (await closeBtn.isVisible().catch(() => false)) {
  146 |                 await closeBtn.click().catch(() => {});
  147 |             }
  148 |             await this.page.keyboard.press('Escape').catch(() => {});
  149 |             await this.page.waitForTimeout(300);
  150 |         }
  151 |         await this.headerThreeDotsButton.click();
  152 |         await expect(this.menu, 'Header menu should be visible').toBeVisible({ timeout: 5000 });
  153 |     }
  154 | 
  155 |     /**
  156 |      * Clicks "Edit" in the header 3-dots menu.
  157 |      */
  158 |     async clickEdit() {
  159 |         await this.openHeaderMenu();
  160 |         logger.info('Clicking "Edit" from header menu');
  161 |         await this.editMenuItem.click();
  162 |         await this.page.waitForTimeout(1000);
  163 |     }
  164 | 
  165 |     /**
  166 |      * Clicks "Delete" in the header 3-dots menu with confirmation.
  167 |      * @param {boolean} [confirm=true]
  168 |      */
  169 |     async clickDelete(confirm = true) {
  170 |         await this.openHeaderMenu();
  171 |         logger.info(`Clicking "Delete" from header menu (confirm: ${confirm})`);
  172 |         await this.deleteMenuItem.click();
  173 |         await this.page.waitForTimeout(500);
  174 | 
  175 |         if (await this.deleteRequestModal.isVisible({ timeout: 3000 }).catch(() => false)) {
  176 |             if (confirm) {
  177 |                 logger.info('Confirming request deletion');
  178 |                 await this.confirmDeleteRequestButton.click();
  179 |             } else {
  180 |                 logger.info('Canceling request deletion');
  181 |                 await this.cancelDeleteRequestButton.click();
  182 |             }
  183 |             await this.page.waitForTimeout(1000);
  184 |         }
  185 |     }
  186 | 
  187 |     /**
  188 |      * Opens 3-dots menu on a specific item row in the Advance & Bookings table.
  189 |      * @param {number|string} indexOrTitle
  190 |      */
  191 |     async openItemActionMenu(indexOrTitle = 0) {
  192 |         logger.info(`Opening item action menu for item: ${indexOrTitle}`);
  193 |         const targetRow = typeof indexOrTitle === 'number'
  194 |             ? this.itemRows.nth(indexOrTitle)
  195 |             : this.itemRows.filter({ hasText: indexOrTitle }).first();
  196 | 
  197 |         const btn = targetRow.locator('button:has(svg), .MuiIconButton-root').last();
  198 |         await btn.click();
  199 |         await expect(this.menu, 'Item action menu should be visible').toBeVisible({ timeout: 5000 });
  200 |     }
  201 | 
  202 |     /**
  203 |      * Links project / cost center to an item row.
  204 |      * @param {number|string} indexOrTitle
  205 |      * @param {string} [projectName='Project Solution']
  206 |      */
  207 |     async linkProjectToItem(indexOrTitle = 0, projectName = 'Project Solution') {
  208 |         try {
  209 |             await this.openItemActionMenu(indexOrTitle);
  210 |             logger.info(`Selecting "Link to project/cost center" for item: ${indexOrTitle}`);
  211 |             await this.linkProjectCostCenterItem.click();
  212 |             await expect(this.linkProjectModal, 'Link to project modal should open').toBeVisible({ timeout: 5000 });
  213 | 
  214 |             await expect(this.projectSelect, 'Project / Cost Center select dropdown should be visible').toBeVisible({ timeout: 5000 });
  215 |             await this.projectSelect.click();
  216 |             await this.page.waitForTimeout(400);
  217 | 
  218 |             const menu = this.page.locator('#menu-projectOrCostCenter, [role="presentation"]:has([role="listbox"])').last();
  219 |             const options = menu.locator('[role="option"], li.MuiMenuItem-root');
  220 |             await expect(options.first(), 'Dropdown options should be visible').toBeVisible({ timeout: 5000 });
  221 | 
  222 |             const count = await options.count();
  223 |             const allTexts = await options.allTextContents();
  224 |             logger.info(`Project / Cost Center dropdown options (${count}): ${JSON.stringify(allTexts)}`);
  225 | 
  226 |             const targetPattern = projectName
  227 |                 ? new RegExp(`${projectName}|modulo|costcentertest|Project Solution|Nano Technology|Black Cloud`, 'i')
  228 |                 : /modulo|costcentertest|Project Solution|Nano Technology|Black Cloud/i;
  229 |             const matchingOpt = options.filter({ hasText: targetPattern }).first();
  230 | 
  231 |             let optionSelected = false;
  232 |             if (await matchingOpt.isVisible({ timeout: 2000 }).catch(() => false)) {
  233 |                 logger.info('Clicking matching project/cost center option');
  234 |                 await matchingOpt.click();
  235 |                 optionSelected = true;
  236 |             } else {
  237 |                 const enabledOptions = options.filter({ 
  238 |                     hasNotText: /^none$|^select$|data not found/i 
  239 |                 });
  240 |                 const validOpt = enabledOptions.first();
> 241 |                 await expect(validOpt, 'At least one valid selectable Project / Cost Center option must exist').toBeVisible({ timeout: 5000 });
      |                                                                                                                 ^ Error: At least one valid selectable Project / Cost Center option must exist
  242 |                 logger.info('Clicking first valid enabled project option');
  243 |                 await validOpt.click();
  244 |                 optionSelected = true;
  245 |             }
  246 | 
  247 |             await this.page.waitForTimeout(400);
  248 | 
  249 |             // Confirm and Save
  250 |             await expect(this.saveProjectButton, 'Save button should be enabled after selecting project/cost center').toBeEnabled({ timeout: 5000 });
  251 |             logger.info('Saving linked project/cost center');
  252 |             await this.saveProjectButton.click();
  253 |             await expect(this.linkProjectModal, 'Link project modal should close after save').not.toBeVisible({ timeout: 5000 });
  254 |         } finally {
  255 |             // ALWAYS guarantee that popovers, backdrops, and modal are dismissed
  256 |             await this.page.keyboard.press('Escape').catch(() => {});
  257 |             await this.page.waitForTimeout(200);
  258 | 
  259 |             const popover = this.page.locator('#menu-projectOrCostCenter');
  260 |             if (await popover.isVisible().catch(() => false)) {
  261 |                 logger.info('Dismissing lingering project popover');
  262 |                 await this.page.keyboard.press('Escape').catch(() => {});
  263 |                 await this.page.waitForTimeout(200);
  264 |             }
  265 | 
  266 |             if (await this.linkProjectModal.isVisible().catch(() => false)) {
  267 |                 logger.info('Dismissing remaining link project modal');
  268 |                 if (await this.closeProjectModalButton.isVisible().catch(() => false)) {
  269 |                     await this.closeProjectModalButton.click().catch(() => {});
  270 |                 } else if (await this.cancelProjectButton.isVisible().catch(() => false)) {
  271 |                     await this.cancelProjectButton.click({ force: true }).catch(() => {});
  272 |                 }
  273 |                 await this.page.keyboard.press('Escape').catch(() => {});
  274 |             }
  275 | 
  276 |             const lingeringOverlays = this.page.locator('.logout-modal-overlay:visible, .hrms-managed-modal:visible, .MuiBackdrop-root:visible');
  277 |             if (await lingeringOverlays.count() > 0) {
  278 |                 logger.info('Dismissing lingering modal overlays / backdrops');
  279 |                 const closeBtn = lingeringOverlays.locator('.logout-modal-header button, button:has(svg line), button:has(svg)').first();
  280 |                 if (await closeBtn.isVisible().catch(() => false)) {
  281 |                     await closeBtn.click().catch(() => {});
  282 |                 }
  283 |                 await this.page.keyboard.press('Escape').catch(() => {});
  284 |                 await this.page.waitForTimeout(200);
  285 |             }
  286 |         }
  287 |     }
  288 | 
  289 |     /**
  290 |      * Opens the header "Review" modal (AdvanceReviewModal).
  291 |      */
  292 |     async openReviewModal() {
  293 |         logger.info('Opening Advance Review modal from header');
  294 |         await expect(this.reviewButton, 'Header Review button should be visible').toBeVisible({ timeout: 10_000 });
  295 |         await this.reviewButton.click();
  296 |         await this.reviewModal.verifyLoaded();
  297 |     }
  298 | 
  299 |     /**
  300 |      * Opens "View details" modal for a specific item row.
  301 |      * @param {number|string} indexOrTitle
  302 |      */
  303 |     async openViewItemDetails(indexOrTitle = 0) {
  304 |         await this.openItemActionMenu(indexOrTitle);
  305 |         logger.info(`Clicking "View details" for item: ${indexOrTitle}`);
  306 |         await this.itemViewDetailsItem.click();
  307 |         await expect(this.viewDetailsModal, 'View Expense Details modal should be visible').toBeVisible({ timeout: 5000 });
  308 |     }
  309 | 
  310 |     /**
  311 |      * Closes the "View Expense Details" modal.
  312 |      */
  313 |     async closeViewItemDetails() {
  314 |         if (await this.viewDetailsModal.isVisible().catch(() => false)) {
  315 |             await this.viewDetailsCloseButton.click();
  316 |             await expect(this.viewDetailsModal).toBeHidden({ timeout: 5000 });
  317 |         }
  318 |     }
  319 | 
  320 |     /**
  321 |      * Opens the "Reject item" confirmation modal for a specific item row.
  322 |      * Supports either the direct row Reject icon button or the 3-dots menu item.
  323 |      * @param {number|string} indexOrTitle
  324 |      */
  325 |     async openRejectItemModal(indexOrTitle = 0) {
  326 |         logger.info(`Opening Reject Item modal for item: ${indexOrTitle}`);
  327 |         const targetRow = typeof indexOrTitle === 'number'
  328 |             ? this.itemRows.nth(indexOrTitle)
  329 |             : this.itemRows.filter({ hasText: indexOrTitle }).first();
  330 | 
  331 |         await expect(targetRow, 'Target item row should be visible').toBeVisible({ timeout: 10_000 });
  332 |         const directRejectBtn = targetRow.locator('button[aria-label="Reject item"]').first();
  333 |         if (await directRejectBtn.isVisible({ timeout: 5000 }).catch(() => false)) {
  334 |             await directRejectBtn.scrollIntoViewIfNeeded().catch(() => {});
  335 |             await directRejectBtn.click();
  336 |         } else {
  337 |             await this.openItemActionMenu(indexOrTitle);
  338 |             await this.itemRejectMenuItem.click();
  339 |         }
  340 |         await expect(this.rejectItemModal, 'Reject Item modal should be visible').toBeVisible({ timeout: 5000 });
  341 |     }
```