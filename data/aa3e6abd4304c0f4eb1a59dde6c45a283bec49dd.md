# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: expenses/editAdvanceRequest.spec.js >> PIN-432: Org > Expense & Travel > Advances | Edit Request & Manage Items >> Flow 4 (PIN-432-17, PIN-432-19): Manage Items from Detail View (View Details, Link Project, Reject Item)
- Location: tests/expenses/editAdvanceRequest.spec.js:373:5

# Error details

```
Error: Link Project / Cost Center should call PUT API

expect(received).toBeTruthy()

Received: false
```

# Test source

```ts
  299 |         const drawer = editModal.itemDrawer;
  300 | 
  301 |         // PIN-432-10: Receipts attachment guidelines tooltip / accessible description
  302 |         const uploadTrigger = drawer.drawer.getByRole('button', { name: /Receipts \/ Attachments/i }).first();
  303 |         const describedByText = await uploadTrigger.evaluate(el => {
  304 |             const id = el.getAttribute('aria-describedby');
  305 |             return id ? (document.getElementById(id)?.textContent || '') : (el.getAttribute('aria-label') || '');
  306 |         }).catch(() => '');
  307 |         const hasTooltipIcon = await drawer.infoTooltipIcon.isVisible().catch(() => false);
  308 |         expect(describedByText.includes('10 MB') || hasTooltipIcon || await drawer.drawer.textContent().then(t => /0\s*\/\s*10/.test(t))).toBeTruthy();
  309 |         logger.info('PIN-432-10: Verified attachment guidelines metadata & counter');
  310 | 
  311 |         // PIN-432-11 & PIN-432-12: Upload unsupported, oversized, and valid receipt + delete receipt
  312 |         if (fs.existsSync(invalidExePath)) {
  313 |             await drawer.fileInput.setInputFiles(invalidExePath);
  314 |             await page.waitForTimeout(400);
  315 |             const hasExeErr = await drawer.drawer.getByText(/unsupported file format|not supported/i).isVisible().catch(() => false)
  316 |                 || await page.getByText(/unsupported file format|not supported/i).isVisible().catch(() => false);
  317 |             expect(hasExeErr, 'Unsupported .exe format should be rejected').toBeTruthy();
  318 |         }
  319 |         if (fs.existsSync(oversizedPdfPath)) {
  320 |             await drawer.fileInput.setInputFiles(oversizedPdfPath);
  321 |             await page.waitForTimeout(400);
  322 |             const hasSizeErr = await drawer.drawer.getByText(/exceeds the 10 MB limit|10 MB/i).isVisible().catch(() => false)
  323 |                 || await page.getByText(/exceeds the 10 MB limit|10 MB/i).isVisible().catch(() => false);
  324 |             expect(hasSizeErr, 'Oversized > 10 MB file should be blocked').toBeTruthy();
  325 |         }
  326 |         if (fs.existsSync(samplePdfPath)) {
  327 |             await drawer.uploadReceipt([samplePdfPath]);
  328 |             await expect(drawer.drawer).toContainText(/1\s*\/\s*10\s*attachments/i, { timeout: 5000 });
  329 |             await expect(drawer.drawer).toContainText(/sample\.pdf/i);
  330 |             const deleteAttachBtn = drawer.drawer.locator('button:has(svg[data-testid*="Delete"]), button[aria-label*="delete" i]').first();
  331 |             if (await deleteAttachBtn.isVisible({ timeout: 2000 }).catch(() => false)) {
  332 |                 await drawer.deleteAttachment(0);
  333 |                 await expect(drawer.drawer).toContainText(/0\s*\/\s*10\s*attachments/i, { timeout: 5000 });
  334 |             }
  335 |             logger.info('PIN-432-11 & PIN-432-12: Verified attachment upload validations & delete lifecycle');
  336 |         }
  337 | 
  338 |         // PIN-432-13 & PIN-432-14: Save new Cash Advance item & verify table + total update
  339 |         await drawer.selectCategory('Cash');
  340 |         await drawer.fillTitle('PIN432 Added Item');
  341 |         await drawer.fillAmount(750);
  342 |         await drawer.fillNote('Added during PIN-432 test');
  343 |         await drawer.saveItem();
  344 |         await expect(drawer.drawer).toBeHidden({ timeout: 10_000 }).catch(() => {});
  345 | 
  346 |         await expect(editModal.itemRows).toHaveCount(initialRowCount + 1, { timeout: 10_000 });
  347 |         await expect(editModal.itemRows.filter({ hasText: 'PIN432 Added Item' }).first()).toContainText(/750/);
  348 |         logger.info('PIN-432-13 & PIN-432-14: Added new item to Edit modal table and verified row count');
  349 | 
  350 |         // PIN-432-15: Edit the newly added item in-place
  351 |         await editModal.clickEditItem('PIN432 Added Item');
  352 |         await expect(drawer.drawer).toContainText(/Edit Travel\s*\/\s*Advance Request/i);
  353 |         await drawer.fillAmount(900);
  354 |         await drawer.saveItem();
  355 |         await expect(drawer.drawer).toBeHidden({ timeout: 10_000 }).catch(() => {});
  356 |         await expect(editModal.itemRows.filter({ hasText: 'PIN432 Added Item' }).first()).toContainText(/900/);
  357 |         logger.info('PIN-432-15: Updated existing item in-place to 900');
  358 | 
  359 |         // PIN-432-16: Delete item with Confirmation Modal ("Delete Item?" -> Cancel then Yes)
  360 |         await editModal.deleteItem('PIN432 Added Item', false);
  361 |         await expect(editModal.itemRows).toHaveCount(initialRowCount + 1);
  362 | 
  363 |         await editModal.deleteItem('PIN432 Added Item', true);
  364 |         await expect(editModal.itemRows).toHaveCount(initialRowCount, { timeout: 5000 });
  365 |         logger.info('PIN-432-16: Verified Delete Item confirmation modal (Cancel keeps item, Yes removes item)');
  366 | 
  367 |         await editModal.closeWithDiscardGuard('DISCARD');
  368 |     });
  369 | 
  370 |     // =========================================================================
  371 |     // FLOW 4: Managing Items from Advance Request Detail View (PIN-432-17, 19)
  372 |     // =========================================================================
  373 |     test('Flow 4 (PIN-432-17, PIN-432-19): Manage Items from Detail View (View Details, Link Project, Reject Item)', async () => {
  374 |         logger.info('PIN-432 Flow 4: Verifying item management directly from Advance Request Detail View');
  375 | 
  376 |         await openPendingAdvanceDetails();
  377 | 
  378 |         // PIN-432-19 (View Details): Open View Expense Details modal
  379 |         await detailsPage.openViewItemDetails(0);
  380 |         await expect(detailsPage.viewDetailsModal).toContainText(/Expense Category|Request Type|Amount/i);
  381 |         await detailsPage.closeViewItemDetails();
  382 | 
  383 |         // PIN-432-17: Link Project / Cost Center modal (intercept PUT to avoid mutating staging)
  384 |         let linked = false;
  385 |         await page.route('**/hrms/api/expense/advance-requests/**', async (route) => {
  386 |             if (route.request().method() === 'PUT' || route.request().method() === 'PATCH') {
  387 |                 linked = true;
  388 |                 await route.fulfill({
  389 |                     status: 200,
  390 |                     contentType: 'application/json',
  391 |                     body: JSON.stringify({ success: true, message: 'Project/Cost Center linked successfully' })
  392 |                 });
  393 |             } else {
  394 |                 await route.continue();
  395 |             }
  396 |         });
  397 |         await detailsPage.linkProjectToItem(0);
  398 |         await page.unroute('**/hrms/api/expense/advance-requests/**');
> 399 |         expect(linked, 'Link Project / Cost Center should call PUT API').toBeTruthy();
      |                                                                          ^ Error: Link Project / Cost Center should call PUT API
  400 |         logger.info('PIN-432-17: Verified Link Project / Cost Center from Detail View');
  401 | 
  402 |         // PIN-432-19 (Reject Item): Open Reject Item modal & cancel cleanly
  403 |         await detailsPage.openRejectItemModal(0);
  404 |         await expect(detailsPage.rejectItemModal).toContainText(/Are you sure you want to reject/i);
  405 |         await detailsPage.rejectItemCancelButton.click();
  406 |         await expect(detailsPage.rejectItemModal).toBeHidden({ timeout: 5000 });
  407 |         logger.info('PIN-432-19: Verified item management controls on Advance Request Detail View');
  408 |     });
  409 | });
  410 | 
```