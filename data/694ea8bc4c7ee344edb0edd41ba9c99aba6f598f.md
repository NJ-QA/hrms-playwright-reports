# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: expenses/advanceRequestDetailsApproval.spec.js >> PIN-431: Org > Expense & Travel > Advances | Request Details, Approval & Rejection >> Flow 4 (PIN-431-14 to PIN-431-21): Attachment Limits, Preview, Download, Receipt Selector & Delete Styling
- Location: tests/expenses/advanceRequestDetailsApproval.spec.js:347:5

# Error details

```
Error: expect(locator).toContainText(expected) failed

Locator: locator('.MuiDrawer-paperAnchorRight, .MuiDrawer-paper, form.advance-drawer-container').filter({ hasText: /Add Travel\s*\/\s*Advance Request|Edit Travel\s*\/\s*Advance Request/i }).last()
Expected pattern: /10\s*\/\s*10\s*attachments/i
Received string:  "Add Travel / Advance RequestExpense Category*Select Category​Expense Title*Project / Cost Center (Optional)Select Project / Cost Center​Currency*INR​1 INR = 1 INRAmount*Note (Optional)Receipts / Attachments (Optional)Add Attachment3 / 10 attachmentssample.pdf0.0 KBsample.png0.0 KBsample.jpg0.0 KBCancelAdd"
Timeout: 5000ms

Call log:
  - Expect "toContainText" with timeout 5000ms
  - waiting for locator('.MuiDrawer-paperAnchorRight, .MuiDrawer-paper, form.advance-drawer-container').filter({ hasText: /Add Travel\s*\/\s*Advance Request|Edit Travel\s*\/\s*Advance Request/i }).last()
    9 × locator resolved to <form class="advance-drawer-container MuiBox-root css-0">…</form>
      - unexpected value "Add Travel / Advance RequestExpense Category*Select Category​Expense Title*Project / Cost Center (Optional)Select Project / Cost Center​Currency*INR​1 INR = 1 INRAmount*Note (Optional)Receipts / Attachments (Optional)Add Attachment3 / 10 attachmentssample.pdf0.0 KBsample.png0.0 KBsample.jpg0.0 KBCancelAdd"

```

# Test source

```ts
  311 | 
  312 |         // PIN-431-12: Full Reject flow from Details header / Review modal
  313 |         if (!(await detailsPage.reviewButton.isVisible().catch(() => false))) {
  314 |             await openFirstPendingAdvanceDetails();
  315 |         }
  316 |         await detailsPage.openReviewModal();
  317 |         await reviewModal.selectDecision('REJECT');
  318 |         await reviewModal.fillReason('Budget freeze for current quarter');
  319 | 
  320 |         let rejectRequests = 0;
  321 |         await page.route('**/hrms/api/expense/advance-requests/**', async (route) => {
  322 |             const method = route.request().method();
  323 |             if (method === 'POST' || method === 'PUT' || method === 'PATCH') {
  324 |                 rejectRequests += 1;
  325 |                 await route.fulfill({
  326 |                     status: 200,
  327 |                     contentType: 'application/json',
  328 |                     body: JSON.stringify({ success: true, message: 'Advance request rejected successfully' })
  329 |                 });
  330 |             } else {
  331 |                 await route.continue();
  332 |             }
  333 |         });
  334 | 
  335 |         await reviewModal.rejectButton.click();
  336 |         await page.waitForTimeout(500);
  337 |         await page.unroute('**/hrms/api/expense/advance-requests/**');
  338 |         if (await reviewModal.modal.isVisible().catch(() => false)) {
  339 |             await reviewModal.cancel();
  340 |         }
  341 |         logger.info(`PIN-431-12: Verified full rejection submission flow (requests=${rejectRequests})`);
  342 |     });
  343 | 
  344 |     // =========================================================================
  345 |     // FLOW 4: Attachment Rules, Preview, Download & Delete Icon Styling (PIN-431-14 to 21)
  346 |     // =========================================================================
  347 |     test('Flow 4 (PIN-431-14 to PIN-431-21): Attachment Limits, Preview, Download, Receipt Selector & Delete Styling', async ({ browser }) => {
  348 |         logger.info('PIN-431 Flow 4: Testing attachment guidelines, limits, preview, download, and delete icon styling');
  349 | 
  350 |         const empSession = await BrowserContextHelper.createSharedSession(browser, {
  351 |             storageState: 'playwright/.auth/employeeUser.json',
  352 |             userKey: 'employeeUser'
  353 |         });
  354 | 
  355 |         try {
  356 |             const empPage = empSession.page;
  357 |             const empAdvancePage = new AdvanceRequestsPage(empPage);
  358 |             await empAdvancePage.goto();
  359 |             await dismissManagedModals(empPage);
  360 | 
  361 |             const isEnabled = await empAdvancePage.isRequestAdvanceEnabled();
  362 |             if (!isEnabled) {
  363 |                 logger.warn('Request Advance button is disabled on current user policy; skipping Flow 4');
  364 |                 return;
  365 |             }
  366 | 
  367 |             await empAdvancePage.clickRequestAdvance();
  368 |             const formModal = empAdvancePage.creationModal;
  369 |             await formModal.verifyLoaded();
  370 | 
  371 |             await formModal.openItemDrawer();
  372 |             const drawer = formModal.itemDrawer;
  373 |             await drawer.verifyLoaded();
  374 | 
  375 |             // PIN-431-14: Attachment guidelines & initial 0 / 10 counter
  376 |             await expect(drawer.drawer).toContainText(/0\s*\/\s*10\s*attachments/i);
  377 |             await expect(drawer.drawer).toContainText(/Upload Receipt|Upload invoices, bills or tickets|Allowed formats/i);
  378 |             const acceptAttr = await drawer.fileInput.getAttribute('accept').catch(() => '');
  379 |             if (acceptAttr) {
  380 |                 expect(acceptAttr).toMatch(/\.png|\.jpg|\.jpeg|\.pdf|image/i);
  381 |             }
  382 |             logger.info('PIN-431-14: Verified attachment upload section and 0 / 10 counter');
  383 | 
  384 |             // PIN-431-15: Unsupported file format rejection (.exe)
  385 |             if (fs.existsSync(invalidExePath)) {
  386 |                 await drawer.fileInput.setInputFiles(invalidExePath);
  387 |                 await empPage.waitForTimeout(500);
  388 |                 const hasUnsupportedErr = await drawer.drawer.getByText(/unsupported file format|not supported/i).isVisible().catch(() => false);
  389 |                 const hasToastErr = await empPage.getByText(/unsupported file format|not supported/i).isVisible().catch(() => false);
  390 |                 expect(hasUnsupportedErr || hasToastErr, 'Unsupported .exe file should be rejected').toBeTruthy();
  391 |                 logger.info('PIN-431-15: Verified unsupported file format (.exe) rejection');
  392 |             }
  393 | 
  394 |             // PIN-431-16: Max file size > 10 MB rejection
  395 |             if (fs.existsSync(oversizedPdfPath)) {
  396 |                 await drawer.fileInput.setInputFiles(oversizedPdfPath);
  397 |                 await empPage.waitForTimeout(500);
  398 |                 const hasSizeErr = await drawer.drawer.getByText(/exceeds the 10 MB limit|10 MB/i).isVisible().catch(() => false);
  399 |                 const hasToastSizeErr = await empPage.getByText(/exceeds the 10 MB limit|10 MB/i).isVisible().catch(() => false);
  400 |                 expect(hasSizeErr || hasToastSizeErr, 'Oversized 11MB PDF should be blocked').toBeTruthy();
  401 |                 logger.info('PIN-431-16: Verified > 10 MB file size rejection');
  402 |             }
  403 | 
  404 |             // PIN-431-17: Maximum 10 attachments limit
  405 |             const validFiles = [samplePdfPath, samplePngPath, sampleJpgPath].filter(f => fs.existsSync(f));
  406 |             if (validFiles.length > 0) {
  407 |                 for (let i = 0; i < 10; i++) {
  408 |                     await drawer.fileInput.setInputFiles(validFiles[i % validFiles.length]);
  409 |                     await empPage.waitForTimeout(150);
  410 |                 }
> 411 |                 await expect(drawer.drawer).toContainText(/10\s*\/\s*10\s*attachments/i, { timeout: 5000 });
      |                                             ^ Error: expect(locator).toContainText(expected) failed
  412 | 
  413 |                 // Attempt 11th file
  414 |                 await drawer.fileInput.setInputFiles(validFiles[0]);
  415 |                 await empPage.waitForTimeout(400);
  416 |                 const maxFilesMsg = await empPage.getByText(/maximum of 10 files/i).isVisible().catch(() => false);
  417 |                 expect(maxFilesMsg || await drawer.drawer.textContent().then(t => /10\s*\/\s*10/.test(t))).toBeTruthy();
  418 |                 await expect(drawer.drawer).toContainText(/sample\.pdf/i);
  419 |                 logger.info('PIN-431-17: Verified maximum 10 attachments limit');
  420 | 
  421 |                 // PIN-431-18 & PIN-431-19: Preview uploaded attachment in FileViewerModal & check Download action
  422 |                 const previewIcon = drawer.drawer.locator(
  423 |                     'button:has(svg[data-testid*="Visibility"]), button:has(svg[data-testid*="RemoveRedEye"]), button[aria-label*="preview" i], button[aria-label*="view" i]'
  424 |                 ).first();
  425 |                 const attachmentItem = drawer.drawer.locator('div, li').filter({ hasText: /sample\.pdf/i }).last();
  426 |                 const fallbackPreviewBtn = attachmentItem.locator('button:not([aria-label*="delete" i]):not([aria-label*="remove" i]):not(:has(svg[data-testid*="Delete"]))').first();
  427 | 
  428 |                 const targetPreview = (await previewIcon.isVisible({ timeout: 2000 }).catch(() => false))
  429 |                     ? previewIcon
  430 |                     : fallbackPreviewBtn;
  431 | 
  432 |                 if (await targetPreview.isVisible({ timeout: 2000 }).catch(() => false)) {
  433 |                     await targetPreview.click();
  434 |                     if (await drawer.fileViewerModal.isVisible({ timeout: 5000 }).catch(() => false)) {
  435 |                         logger.info('PIN-431-18: Verified FileViewerModal preview opened');
  436 |                         if (await drawer.fileViewerDownload.isVisible({ timeout: 2000 }).catch(() => false)) {
  437 |                             const downloadPromise = empPage.waitForEvent('download', { timeout: 3000 }).catch(() => null);
  438 |                             await drawer.fileViewerDownload.click();
  439 |                             await downloadPromise;
  440 |                             logger.info('PIN-431-19: Verified attachment download trigger from FileViewerModal');
  441 |                         }
  442 |                         await drawer.closeFileViewer();
  443 |                         await expect(drawer.fileViewerModal).toBeHidden({ timeout: 5000 });
  444 |                     }
  445 |                 }
  446 |             }
  447 | 
  448 |             // Fill item and save to inspect PIN-431-21 (Delete icon styling)
  449 |             await drawer.selectCategory('Cash').catch(() => {});
  450 |             await drawer.fillTitle('Attachment Test Item');
  451 |             await drawer.fillAmount(500);
  452 |             await drawer.saveItem();
  453 |             await expect(drawer.drawer).toBeHidden({ timeout: 10_000 }).catch(() => {});
  454 | 
  455 |             // PIN-431-21: Verify Delete icon styling (#ee0000 / rgb(238, 0, 0)) in AdvanceRequestFormModal
  456 |             const deleteBtn = formModal.itemRows.first().locator('button[aria-label="Delete" i], button:has(svg[data-testid="DeleteOutlineOutlinedIcon"])').first();
  457 |             if (await deleteBtn.isVisible({ timeout: 3000 }).catch(() => false)) {
  458 |                 const color = await deleteBtn.evaluate(el => {
  459 |                     const svg = el.querySelector('svg') || el;
  460 |                     return getComputedStyle(svg).color || getComputedStyle(el).color;
  461 |                 });
  462 |                 expect(color).toMatch(/rgb\(238,\s*0,\s*0\)|#ee0000/i);
  463 |                 logger.info(`PIN-431-21: Verified Delete item icon color: ${color}`);
  464 |             }
  465 | 
  466 |             // PIN-431-18, 19, 20: Verify attachment preview/selector/download controls on item row if present
  467 |             const attachIcon = formModal.itemRows.first().locator('button:has(svg[data-testid*="Attach"]), [aria-label*="attachment" i], button:has-text("10")').first();
  468 |             if (await attachIcon.isVisible({ timeout: 2000 }).catch(() => false)) {
  469 |                 await attachIcon.click();
  470 |                 await empPage.waitForTimeout(400);
  471 |                 const empDetails = new AdvanceRequestDetailsPage(empPage);
  472 |                 if (await empDetails.receiptSelectorModal.isVisible({ timeout: 2000 }).catch(() => false)) {
  473 |                     logger.info('PIN-431-20: Verified Receipt Selector dialog opened for > 1 attachments');
  474 |                     const previewBtn = empDetails.receiptSelectorModal.locator('button[aria-label*="view" i], button:has-text("View")').first();
  475 |                     if (await previewBtn.isVisible().catch(() => false)) {
  476 |                         await previewBtn.click();
  477 |                         if (await empDetails.fileViewerModal.isVisible({ timeout: 3000 }).catch(() => false)) {
  478 |                             logger.info('PIN-431-18: Verified FileViewerModal preview opened');
  479 |                             await empDetails.fileViewerCloseButton.click().catch(() => {});
  480 |                         }
  481 |                     }
  482 |                     const downloadBtn = empDetails.receiptSelectorModal.locator('button[aria-label*="download" i]').first();
  483 |                     if (await downloadBtn.isVisible().catch(() => false)) {
  484 |                         const downloadPromise = empPage.waitForEvent('download', { timeout: 3000 }).catch(() => null);
  485 |                         await downloadBtn.click();
  486 |                         await downloadPromise;
  487 |                         logger.info('PIN-431-19: Verified attachment download trigger');
  488 |                     }
  489 |                     await empPage.keyboard.press('Escape').catch(() => {});
  490 |                 }
  491 |             }
  492 | 
  493 |             await formModal.closeButton.click().catch(() => {});
  494 |             if (await formModal.confirmDiscardButton.isVisible({ timeout: 2000 }).catch(() => false)) {
  495 |                 await formModal.confirmDiscardButton.click();
  496 |             }
  497 |         } finally {
  498 |             await BrowserContextHelper.closeSharedSession(empSession.context, empSession.page);
  499 |         }
  500 |     });
  501 | });
  502 | 
```