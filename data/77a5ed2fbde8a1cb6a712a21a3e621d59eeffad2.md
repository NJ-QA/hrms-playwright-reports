# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: organization/documents/documentGenerationTemplateFinalize.spec.js >> PIN-307: Document Generation Template – Part 3 (Finalize) >> PIN_307_11/13/14: A specific legal entity and folder can be saved successfully
- Location: tests/organization/documents/documentGenerationTemplateFinalize.spec.js:119:5

# Error details

```
TimeoutError: locator.click: Timeout 10000ms exceeded.
Call log:
  - waiting for getByPlaceholder(/select legal entities/i).first().or(locator('[role="combobox"]').last())

```

# Test source

```ts
  96  |                 await checkboxes.nth(i).check();
  97  |             }
  98  |         }
  99  | 
  100 |         const saveBtn = permDialog.getByRole('button', { name: /^Save$/i }).first();
  101 |         await saveBtn.click();
  102 |         await this.page.waitForTimeout(500);
  103 |         return this;
  104 |     }
  105 | 
  106 |     /**
  107 |      * Verify all required implicit roles are available in the Manage Permissions modal of Step 3 Finalize.
  108 |      */
  109 |     async verifyManagePermissionsImplicitRoles() {
  110 |         logger.info('Verifying implicit roles in Manage Permissions modal');
  111 |         await this.editPermission('view');
  112 |         await this.page.waitForTimeout(500);
  113 | 
  114 |         const permDialog = this.page.locator('.MuiDrawer-paper, .MuiDialog-paper, [role="dialog"], .MuiModal-root').filter({
  115 |             hasText: /Manage Permissions|Permissions/i
  116 |         }).or(this.page.locator('.MuiDrawer-paper, .MuiDialog-paper, [role="dialog"]')).last();
  117 | 
  118 |         await expect(permDialog).toBeVisible({ timeout: 10_000 });
  119 | 
  120 |         const expectedRoles = [
  121 |             /Employee\s*[-–—]\s*Self/i,
  122 |             /Reporting\s*Manager/i,
  123 |             /Dotted\s*Line\s*Manager/i,
  124 |             /Business\s*Unit\s*Head/i,
  125 |             /Department\s*Head/i,
  126 |             /L2\s*MANAGER/i
  127 |         ];
  128 | 
  129 |         for (const roleRegex of expectedRoles) {
  130 |             const row = permDialog.locator('tr, [role="row"], div').filter({ hasText: roleRegex }).first();
  131 |             await expect(row).toBeVisible({ timeout: 5_000 });
  132 |         }
  133 | 
  134 |         const cancelBtn = permDialog.getByRole('button', { name: /^Cancel$/i })
  135 |             .or(permDialog.locator('button:has(svg[data-testid="CloseIcon"])'))
  136 |             .first();
  137 |         await cancelBtn.click();
  138 |         await this.page.waitForTimeout(300);
  139 |         return true;
  140 |     }
  141 | 
  142 |     async selectDocumentFolder(folderName) {
  143 |         logger.info(`Selecting document folder: ${folderName}`);
  144 |         await expect(this.documentFolderControl).toBeVisible({ timeout: 10_000 });
  145 |         if (await this.documentFolderControl.evaluate(el => el.tagName === 'SELECT').catch(() => false)) {
  146 |             await this.documentFolderControl.selectOption({ label: folderName });
  147 |             return this;
  148 |         }
  149 |         await this.documentFolderControl.click();
  150 |         await this.page.getByRole('option', { name: new RegExp(folderName, 'i') }).click();
  151 |         return this;
  152 |     }
  153 | 
  154 |     async getDocumentFolderOptions() {
  155 |         await expect(this.documentFolderControl).toBeVisible({ timeout: 10_000 });
  156 |         await expect(this.documentFolderControl).not.toContainText(/Loading\.\.\./i, { timeout: 15_000 });
  157 |         if (await this.documentFolderControl.evaluate(el => el.tagName === 'SELECT').catch(() => false)) {
  158 |             return this.documentFolderControl.locator('option').allTextContents();
  159 |         }
  160 |         await this.documentFolderControl.click();
  161 |         const options = this.page.getByRole('option');
  162 |         await expect(options.first()).toBeVisible({ timeout: 5_000 });
  163 |         const names = await options.allTextContents();
  164 |         await this.previewHeading.click().catch(() => {});
  165 |         await expect(options.first()).toBeHidden({ timeout: 5_000 }).catch(() => {});
  166 |         return names.map(name => name.trim()).filter(Boolean);
  167 |     }
  168 | 
  169 |     async isAllLegalEntitiesSelected() {
  170 |         return this.allLegalEntitiesOption.isChecked();
  171 |     }
  172 | 
  173 |     async getSpecificLegalEntityLabels() {
  174 |         await this.setAllLegalEntities(false);
  175 |         await expect(this.legalEntitySelectControl).toBeVisible({ timeout: 5_000 });
  176 |         await this.legalEntitySelectControl.click();
  177 |         const options = this.page.getByRole('option');
  178 |         await expect(options.first()).toBeVisible({ timeout: 5_000 });
  179 |         const names = await options.allTextContents();
  180 |         await this.page.keyboard.press('Escape');
  181 |         return names.map(value => value.trim()).filter(Boolean);
  182 |     }
  183 | 
  184 |     async setAllLegalEntities(enabled = true) {
  185 |         if ((await this.allLegalEntitiesOption.isChecked()) !== enabled) {
  186 |             await this.allLegalEntitiesOption.setChecked(enabled);
  187 |         }
  188 |         return this;
  189 |     }
  190 | 
  191 |     async selectLegalEntities(entityNames = []) {
  192 |         await this.setAllLegalEntities(false);
  193 |         for (const name of entityNames) {
  194 |             const option = this.page.getByRole('option', { name: new RegExp(name, 'i') });
  195 |             if (!(await option.isVisible().catch(() => false))) {
> 196 |                 await this.legalEntitySelectControl.click();
      |                                                     ^ TimeoutError: locator.click: Timeout 10000ms exceeded.
  197 |             }
  198 |             await option.click();
  199 |         }
  200 |         return this;
  201 |     }
  202 | 
  203 |     async save() {
  204 |         logger.info('Saving document template from Finalize step');
  205 |         await expect(this.saveButton).toBeVisible({ timeout: 10_000 });
  206 |         await this.saveButton.click();
  207 |         await this.dialog.waitFor({ state: 'hidden', timeout: 20_000 }).catch(() => {});
  208 |         await this.page.waitForTimeout(1000);
  209 |         return this;
  210 |     }
  211 | 
  212 |     async clickBack() {
  213 |         await expect(this.backButton).toBeVisible({ timeout: 10_000 });
  214 |         await this.backButton.click();
  215 |         return this;
  216 |     }
  217 | 
  218 |     async clickCancel() {
  219 |         const toastClose = this.page.locator('.Toastify__close-button').first();
  220 |         if (await toastClose.isVisible({ timeout: 500 }).catch(() => false)) {
  221 |             await toastClose.click().catch(() => {});
  222 |         }
  223 |         const btn = this.cancelButton;
  224 |         if (await btn.isVisible({ timeout: 5000 }).catch(() => false)) {
  225 |             await btn.scrollIntoViewIfNeeded().catch(() => {});
  226 |             await btn.click({ force: true });
  227 |         } else if (await this.closeButton.isVisible({ timeout: 3000 }).catch(() => false)) {
  228 |             await this.closeButton.click({ force: true });
  229 |         } else {
  230 |             await this.page.keyboard.press('Escape');
  231 |         }
  232 |         await this.dialog.waitFor({ state: 'hidden', timeout: 10_000 }).catch(() => {});
  233 |         return this;
  234 |     }
  235 | }
  236 | 
  237 | module.exports = DocumentTemplateFinalizeModal;
  238 | 
```