# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: timeTracking/workHoursPenalizationPolicy.spec.js >> Work Hours Shortage Penalization Policy (PIN-464) >> Flow 1 (PIN_464_01, PIN_464_02, PIN_464_03, PIN_464_04): Method Availability, Default States & Help Content
- Location: tests/timeTracking/workHoursPenalizationPolicy.spec.js:74:5

# Error details

```
Error: expect(locator).toBeHidden() failed

Locator:  locator('div[role="dialog"]').filter({ hasText: /Add Penalization Policy|Edit Penalization Policy|Policy Name/i }).first()
Expected: hidden
Received: visible
Timeout:  5000ms

Call log:
  - Expect "toBeHidden" with timeout 5000ms
  - waiting for locator('div[role="dialog"]').filter({ hasText: /Add Penalization Policy|Edit Penalization Policy|Policy Name/i }).first()
    9 × locator resolved to <div role="dialog" aria-modal="true" aria-labelledby="«r1n»" class="MuiPaper-root MuiPaper-elevation MuiPaper-rounded MuiPaper-elevation24 MuiDialog-paper MuiDialog-paperScrollPaper MuiDialog-paperWidthLg MuiDialog-paperFullWidth MuiDialog-paperFullScreen full-screen-modal-dialog-paper full-screen-modal-dialog-paper css-1skrczo">…</div>
      - unexpected value "visible"

```

# Page snapshot

```yaml
- generic:
  - generic [ref=e1]:
    - generic [ref=e3]:
      - generic [ref=e4]:
        - link [ref=e5] [cursor=pointer]:
          - /url: /global/setting/general
          - img [ref=e6]
          - heading [level=2] [ref=e7]: xperts
        - button [ref=e8] [cursor=pointer]:
          - img [ref=e9]
      - separator [ref=e11]
      - list [ref=e13]:
        - listitem [ref=e14]:
          - button [ref=e15] [cursor=pointer]:
            - img [ref=e17]
            - generic [ref=e20]: Home
            - img [ref=e21]
        - listitem [ref=e23]:
          - button [ref=e24] [cursor=pointer]:
            - img [ref=e26]
            - generic [ref=e30]: Me
            - img [ref=e31]
        - listitem [ref=e33]:
          - button [ref=e34] [cursor=pointer]:
            - img [ref=e36]
            - generic [ref=e38]:
              - generic [ref=e39]: Messages
              - generic [ref=e40]: "8"
        - listitem [ref=e41]:
          - button [ref=e42] [cursor=pointer]:
            - img [ref=e44]
            - generic [ref=e47]: Organization
            - img [ref=e48]
        - listitem [ref=e50]:
          - button [ref=e51] [cursor=pointer]:
            - img [ref=e53]
            - generic [ref=e56]: Schedule
        - listitem [ref=e57]:
          - button [ref=e58] [cursor=pointer]:
            - img [ref=e60]
            - generic [ref=e63]: Projects
        - separator [ref=e64]
        - listitem [ref=e65]:
          - button [ref=e66] [cursor=pointer]:
            - img [ref=e68]
            - generic [ref=e71]: Attendance
            - img [ref=e72]
        - listitem [ref=e74]:
          - button [ref=e75] [cursor=pointer]:
            - img [ref=e77]
            - generic [ref=e80]: Time Tracking
            - img [ref=e81]
        - listitem [ref=e83]:
          - button [ref=e84] [cursor=pointer]:
            - img [ref=e86]
            - generic [ref=e89]: Hiring
            - img [ref=e90]
        - listitem [ref=e92]:
          - button [ref=e93] [cursor=pointer]:
            - img [ref=e95]
            - generic [ref=e98]: Reports
        - listitem [ref=e99]:
          - button [ref=e100] [cursor=pointer]:
            - img [ref=e102]
            - generic [ref=e105]: Communication
        - listitem [ref=e106]:
          - button [ref=e107] [cursor=pointer]:
            - img [ref=e109]
            - generic [ref=e112]: Benefits
        - listitem [ref=e113]:
          - button [ref=e114] [cursor=pointer]:
            - img [ref=e116]
            - generic [ref=e119]: Recruit
        - listitem [ref=e120]:
          - button [ref=e121] [cursor=pointer]:
            - img [ref=e123]
            - generic [ref=e127]: Candidate
        - listitem [ref=e128]:
          - button [ref=e129] [cursor=pointer]:
            - img [ref=e131]
            - generic [ref=e134]: Payment
        - listitem [ref=e135]:
          - button [ref=e136] [cursor=pointer]:
            - img [ref=e138]
            - generic [ref=e141]: Chats
    - generic [ref=e142]:
      - generic [ref=e144]:
        - generic [ref=e146]: Good Evening Auto !
        - generic [ref=e147]:
          - img [ref=e148]
          - textbox [ref=e150]:
            - /placeholder: Search employee and action (Ex., leave, exit)
        - generic [ref=e151]:
          - button [ref=e153] [cursor=pointer]:
            - img [ref=e154]
          - button [ref=e157] [cursor=pointer]:
            - img [ref=e158]
          - button [ref=e161] [cursor=pointer]:
            - generic [ref=e162]:
              - img [ref=e163]
              - generic [ref=e165]: "20"
          - button [ref=e167] [cursor=pointer]:
            - img [ref=e168]
          - button [ref=e171] [cursor=pointer]:
            - img [ref=e173]
            - generic [ref=e180]: EN
            - img [ref=e181]
          - generic [ref=e184] [cursor=pointer]:
            - img [ref=e186]
            - generic [ref=e187]:
              - generic [ref=e188]: Auto
              - generic [ref=e189]: qa.emp_b072852bd0614cf7@yopmail.com
      - generic [ref=e191]:
        - generic [ref=e192]:
          - tablist [ref=e193]:
            - tab [ref=e194] [cursor=pointer]:
              - generic [ref=e195]: Shifts/Weekly Offs & Holidays
            - tab [selected] [ref=e196] [cursor=pointer]:
              - generic [ref=e197]: Attendance Tracking
            - tab [ref=e198] [cursor=pointer]:
              - generic [ref=e199]: Leave Management
            - tab [ref=e200] [cursor=pointer]:
              - generic [ref=e201]: Settings
          - separator [ref=e202]
        - generic [ref=e204]:
          - tablist [ref=e205]:
            - tab [ref=e206] [cursor=pointer]:
              - generic [ref=e207]: Regularize & Cancel Penalties
            - tab [selected] [ref=e208] [cursor=pointer]:
              - generic [ref=e209]: Penalization Policy
            - tab [ref=e210] [cursor=pointer]:
              - generic [ref=e211]: Penalization Policy Allocation
            - tab [ref=e212] [cursor=pointer]:
              - generic [ref=e213]: Time Tracking Policy
            - tab [ref=e214] [cursor=pointer]:
              - generic [ref=e215]: Time Tracking Policy Allocation
          - tabpanel [ref=e216]:
            - generic [ref=e218]:
              - generic [ref=e219]:
                - generic [ref=e220]:
                  - generic [ref=e221]:
                    - img [ref=e222]
                    - paragraph [ref=e224]: Penalization Policies
                  - button [ref=e226] [cursor=pointer]: + Add Policy
                - generic [ref=e229]:
                  - img [ref=e231]
                  - textbox [ref=e233]:
                    - /placeholder: Search penalization policies
                  - group
                - generic [ref=e235]:
                  - generic [ref=e236]:
                    - generic [ref=e237] [cursor=pointer]:
                      - generic [ref=e238]:
                        - paragraph [ref=e239]: ACTIVE POLICIES
                        - paragraph [ref=e240]: "15"
                      - img [ref=e242]
                    - generic [ref=e244]:
                      - button [ref=e245] [cursor=pointer]:
                        - generic [ref=e246]:
                          - paragraph [ref=e248]: Auto PIN439 104458
                          - generic [ref=e250]: 0 Employees
                        - generic:
                          - img
                      - button [ref=e251] [cursor=pointer]:
                        - generic [ref=e252]:
                          - paragraph [ref=e254]: Auto PIN439 058840
                          - generic [ref=e256]: 0 Employees
                        - generic:
                          - img
                      - button [ref=e257] [cursor=pointer]:
                        - generic [ref=e258]:
                          - paragraph [ref=e260]: Auto PIN439 632405
                          - generic [ref=e262]: 0 Employees
                        - generic:
                          - img
                      - button [ref=e263] [cursor=pointer]:
                        - generic [ref=e264]:
                          - paragraph [ref=e266]: Auto PIN439 582210
                          - generic [ref=e268]: 0 Employees
                        - generic:
                          - img
                      - button [ref=e269] [cursor=pointer]:
                        - generic [ref=e270]:
                          - paragraph [ref=e272]: Auto WorkHrs Ver 023595
                          - generic [ref=e274]: 0 Employees
                        - generic:
                          - img
                      - button [ref=e275] [cursor=pointer]:
                        - generic [ref=e276]:
                          - paragraph [ref=e278]: Auto WorkHrs Multi 863991
                          - generic [ref=e280]: 0 Employees
                        - generic:
                          - img
                      - button [ref=e281] [cursor=pointer]:
                        - generic [ref=e282]:
                          - paragraph [ref=e284]: Auto NoAtt 804685
                          - generic [ref=e286]: 0 Employees
                        - generic:
                          - img
                      - button [ref=e287] [cursor=pointer]:
                        - generic [ref=e288]:
                          - paragraph [ref=e290]: Auto NoAtt 506918
                          - generic [ref=e292]: 0 Employees
                        - generic:
                          - img
                      - button [ref=e293] [cursor=pointer]:
                        - generic [ref=e294]:
                          - paragraph [ref=e296]: Auto NoAtt 864670
                          - generic [ref=e298]: 0 Employees
                        - generic:
                          - img
                      - button [ref=e299] [cursor=pointer]:
                        - generic [ref=e300]:
                          - paragraph [ref=e302]: Ver Policy 89143
                          - generic [ref=e304]: 0 Employees
                        - generic:
                          - img
                      - button [ref=e305] [cursor=pointer]:
                        - generic [ref=e306]:
                          - paragraph [ref=e308]: Auto Paid 360366
                          - generic [ref=e310]: 0 Employees
                        - generic:
                          - img
                      - button [ref=e311] [cursor=pointer]:
                        - generic [ref=e312]:
                          - paragraph [ref=e314]: Auto Ren 360366
                          - generic [ref=e316]: 0 Employees
                        - generic:
                          - img
                      - button [ref=e317] [cursor=pointer]:
                        - generic [ref=e318]:
                          - paragraph [ref=e320]: Auto LOP Policy 179553819...
                          - generic [ref=e322]: 0 Employees
                        - generic:
                          - img
                      - button [ref=e323] [cursor=pointer]:
                        - generic [ref=e324]:
                          - paragraph [ref=e326]: Auto Test Policy 17955371...
                          - generic [ref=e328]: 0 Employees
                        - generic:
                          - img
                      - button [ref=e329] [cursor=pointer]:
                        - generic [ref=e330]:
                          - generic [ref=e332]:
                            - paragraph [ref=e333]: Default Penalizati...
                            - generic:
                              - generic: DEFAULT
                          - generic [ref=e335]: 3011 Employees
                        - generic:
                          - img
                  - generic [ref=e337] [cursor=pointer]:
                    - generic [ref=e338]:
                      - paragraph [ref=e339]: ARCHIVED POLICIES
                      - paragraph [ref=e340]: "12"
                    - img [ref=e342]
              - generic [ref=e345]:
                - generic [ref=e346]:
                  - img
                  - img
                  - generic [ref=e347]:
                    - button [ref=e349] [cursor=pointer]:
                      - img [ref=e350]
                    - button [ref=e352] [cursor=pointer]:
                      - img [ref=e353]
                  - generic [ref=e356]:
                    - heading [level=5] [ref=e358]: Auto PIN439 104458
                    - generic [ref=e359]:
                      - generic [ref=e360]: "Description:"
                      - generic [ref=e361]: Automated Late Arrival and Early Leaving policy
                  - generic [ref=e363]: "Configured On: 05/12/2026"
                - generic [ref=e365]:
                  - tablist [ref=e366]:
                    - tab [selected] [ref=e367] [cursor=pointer]:
                      - generic [ref=e368]: Summary
                    - tab [ref=e369] [cursor=pointer]:
                      - generic [ref=e370]: Employees (0)
                    - tab [ref=e371] [cursor=pointer]:
                      - generic [ref=e372]: Track Penalization Policy Versions
                  - separator [ref=e373]
                  - tabpanel:
                    - generic:
                      - generic:
                        - img
                        - generic:
                          - text: You are viewing the current Penalization Policy version assigned to employees. To view all versions, go to
                          - generic: Track Penalization Policy Versions.
                      - generic:
                        - generic:
                          - paragraph: "Version:"
                          - generic:
                            - generic:
                              - combobox:
                                - generic:
                                  - paragraph: Current - 05/12/2026
                              - textbox: 2026-12-05
                              - img
                              - group
                        - generic:
                          - button:
                            - img
                          - button:
                            - img
                          - generic:
                            - button [disabled]:
                              - img
                      - generic:
                        - generic:
                          - generic:
                            - img
                          - heading [level=6]: Penalty Deduction & Buffer Period
                        - generic:
                          - generic:
                            - generic:
                              - generic: How are penalties deducted ?
                              - paragraph: Loss of pay
                          - generic:
                            - generic:
                              - generic: How many day(s) after the incident, should the penalty be applied ? (Buffer period)
                              - paragraph: 2 day(s)
                      - generic:
                        - generic:
                          - generic:
                            - generic:
                              - img
                            - heading [level=6]: No Attendance
                          - generic:
                            - generic:
                              - generic:
                                - paragraph: No penalization for no attendance day
                        - generic:
                          - generic:
                            - generic:
                              - img
                            - heading [level=6]: Late Arrival
                          - generic:
                            - paragraph: Instance Based
                          - generic:
                            - generic:
                              - generic:
                                - generic: Grace Period
                                - paragraph: 0 mins
                            - generic:
                              - generic:
                                - generic: Instance Allowed
                                - paragraph: 2 late coming/Week
                            - generic:
                              - generic:
                                - generic: Penalization
                                - paragraph: 1 day leave for every 1 instance of late arrival
                          - generic:
                            - generic:
                              - generic: Other Condition
                              - generic:
                                - paragraph: Ignore penalty when desired Gross Hours are completed
                        - generic:
                          - generic:
                            - generic:
                              - img
                            - heading [level=6]: Early Leaving
                          - generic:
                            - paragraph: Instance Based
                          - generic:
                            - generic:
                              - generic:
                                - generic: Grace Period
                                - paragraph: 1 mins
                            - generic:
                              - generic:
                                - generic: Instance Allowed
                                - paragraph: 1 early leaving/Week
                            - generic:
                              - generic:
                                - generic: Penalization
                                - paragraph: 1 day leave for every 1 instance of early leaving
                        - generic:
                          - generic:
                            - generic:
                              - img
                            - heading [level=6]: Work Hours
                          - generic:
                            - generic:
                              - generic:
                                - paragraph: No penalization for work hours shortage
                        - generic:
                          - generic:
                            - generic:
                              - img
                            - heading [level=6]: Missing logs
                          - generic:
                            - generic:
                              - generic:
                                - paragraph: Missing logs penalization is not configured.
    - generic [ref=e374]:
      - generic [ref=e375]:
        - heading [level=6] [ref=e376]: Theme & Style
        - img [ref=e377] [cursor=pointer]
      - generic [ref=e379]:
        - generic [ref=e380]:
          - heading [level=6] [ref=e381]:
            - img [ref=e382]
            - text: Theme Mode
          - generic [ref=e384]:
            - button [ref=e385] [cursor=pointer]:
              - img [ref=e386]
              - text: Light
            - button [ref=e388] [cursor=pointer]:
              - img [ref=e389]
              - text: Dark
            - button [ref=e391] [cursor=pointer]:
              - img [ref=e392]
              - text: Auto
        - heading [level=6] [ref=e395]:
          - img [ref=e396]
          - text: Theme Color
        - generic [ref=e411]:
          - heading [level=6] [ref=e412]: Dashboard Layout
          - generic [ref=e413]:
            - button [ref=e414] [cursor=pointer]:
              - img [ref=e415]
              - text: Default
            - button [ref=e417] [cursor=pointer]:
              - img [ref=e418]
              - text: New Layout
    - generic [ref=e420]:
      - generic [ref=e421]:
        - heading [level=6] [ref=e422]: Change Password
        - img [ref=e423] [cursor=pointer]
      - generic [ref=e425]:
        - generic [ref=e426]:
          - text: "You are currently logged in as:"
          - strong [ref=e427]: qa.emp_b072852bd0614cf7@yopmail.com
          - generic [ref=e428]: Please enter your current password to verify your identity, then create a strong new password to keep your account secure.
        - alert [ref=e429]:
          - img [ref=e431]
          - generic [ref=e434]:
            - strong [ref=e435]: Security Notice
            - generic [ref=e436]: For your safety, you will be automatically logged out after a successful password change.
        - generic [ref=e437]:
          - generic [ref=e439]:
            - generic [ref=e440]:
              - generic [ref=e442]:
                - text: Old Password
                - generic [ref=e443]: "*"
              - textbox [ref=e445]:
                - /placeholder: Enter your current password
            - img [ref=e447] [cursor=pointer]
          - generic [ref=e450]:
            - generic [ref=e451]:
              - generic [ref=e453]:
                - text: New Password
                - generic [ref=e454]: "*"
              - textbox [ref=e456]:
                - /placeholder: Create a strong new password
            - img [ref=e458] [cursor=pointer]
          - generic [ref=e461]:
            - generic [ref=e462]:
              - generic [ref=e464]:
                - text: Confirm Password
                - generic [ref=e465]: "*"
              - textbox [disabled] [ref=e467]:
                - /placeholder: Re-enter your new password
            - img [ref=e469]
          - button [ref=e471] [cursor=pointer]: Update Password
  - dialog "Add Penalization Policy" [ref=e474]:
    - banner [ref=e475]:
      - generic [ref=e476]:
        - generic [ref=e478]: Add Penalization Policy
        - button "Close" [ref=e479] [cursor=pointer]:
          - img [ref=e480]
    - generic [ref=e483]:
      - generic [ref=e484]:
        - generic [ref=e486]:
          - generic [ref=e488]:
            - generic [ref=e490]:
              - text: Policy Name
              - generic [ref=e491]: "*"
            - textbox "e.g. Standard Penalization Policy" [ref=e493]
          - generic [ref=e495]:
            - generic [ref=e497]: Policy Description
            - textbox "Provide a brief description of this policy" [ref=e499]
        - separator [ref=e500]
        - generic [ref=e501]:
          - generic [ref=e503]:
            - list [ref=e504]:
              - listitem [ref=e505]:
                - button "Basic information" [ref=e506] [cursor=pointer]:
                  - img [ref=e508]
                  - paragraph [ref=e512]: Basic information
              - separator [ref=e513]
              - listitem [ref=e514]:
                - button "Work hours shortage" [ref=e515] [cursor=pointer]:
                  - img [ref=e517]
                  - paragraph [ref=e520]: Work hours shortage
            - button "Add penalisation methods" [ref=e522] [cursor=pointer]:
              - img [ref=e523]
              - paragraph [ref=e525]: Add penalisation methods
          - generic [ref=e526]:
            - generic [ref=e529]:
              - generic [ref=e530]:
                - heading "Work hours shortage" [level=6] [ref=e531]
                - paragraph [ref=e532]: Penalise employees for having shortage of work hours
              - switch [ref=e535] [cursor=pointer]
            - generic [ref=e538]:
              - generic "No changes to discard" [ref=e539]:
                - button "Discard Changes" [disabled]
              - button "Save" [ref=e541] [cursor=pointer]
      - generic [ref=e543]:
        - generic [ref=e544]:
          - paragraph [ref=e545]: What is shortage of work hours?
          - paragraph [ref=e546]: This refers to a situation in which the employees have not completed their expected work hours.
        - separator [ref=e547]
        - generic [ref=e548]:
          - paragraph [ref=e549]: Work hours to percentage converter
          - paragraph [ref=e550]: Use this tool to convert your expected hours in percentages for a specific duration
          - generic [ref=e551]:
            - generic [ref=e552]:
              - generic [ref=e554]:
                - textbox [ref=e555]: "30"
                - group
              - paragraph [ref=e556]: hours are expected in a
              - generic [ref=e557]:
                - combobox [ref=e558] [cursor=pointer]: Shift
                - textbox: Shift
                - img
                - group
            - generic [ref=e559]:
              - generic [ref=e560]:
                - generic [ref=e561]: SHIFT HOURS
                - generic [ref=e562]: PERCENTAGE
              - generic [ref=e563]:
                - generic [ref=e564]:
                  - generic [ref=e566]:
                    - textbox [ref=e567]: "60"
                    - group
                  - paragraph [ref=e568]: hours
                - paragraph [ref=e569]: 50.00%
        - separator [ref=e570]
        - generic [ref=e571]:
          - paragraph [ref=e572]: Can I send notifications for work hours shortage without penalising my employees for shortage of hours?
          - paragraph [ref=e573]: Give the deduction value as 0, so the system won't penalise and only sends the irregularity mails.
  - tooltip "No changes to discard" [ref=e574]:
    - generic [ref=e575]: No changes to discard
```

# Test source

```ts
  15  |  */
  16  | 
  17  | const { test, expect } = require('@playwright/test');
  18  | const PenalizationPolicyPage = require('@pages/timeTracking/penalizationPolicy.page');
  19  | const WorkHoursPenalizationSection = require('@pages/timeTracking/modals/workHoursPenalization.section');
  20  | const logger = require('@utils/logger/logger');
  21  | 
  22  | let context;
  23  | let page;
  24  | let penalizationPage;
  25  | let workHoursSection;
  26  | 
  27  | async function dismissOpenPolicyModals() {
  28  |     const changesMadeDialog = page.locator('div[role="dialog"]').filter({ hasText: /Changes made|without saving/i }).first();
  29  |     if (await changesMadeDialog.isVisible({ timeout: 500 }).catch(() => false)) {
  30  |         await changesMadeDialog.locator('button:has-text("Discard Changes"), button:has-text("Discard")').first().click().catch(() => {});
  31  |         await page.waitForTimeout(400);
  32  |     }
  33  |     if (await penalizationPage.versionModal.dialog.isVisible({ timeout: 500 }).catch(() => false)) {
  34  |         await penalizationPage.versionModal.close().catch(() => {});
  35  |         await page.waitForTimeout(400);
  36  |         if (await changesMadeDialog.isVisible({ timeout: 500 }).catch(() => false)) {
  37  |             await changesMadeDialog.locator('button:has-text("Discard Changes"), button:has-text("Discard")').first().click().catch(() => {});
  38  |             await page.waitForTimeout(400);
  39  |         }
  40  |     }
  41  |     if (await penalizationPage.addPolicyModal.dialog.isVisible({ timeout: 500 }).catch(() => false)) {
  42  |         await penalizationPage.addPolicyModal.close().catch(() => {});
  43  |         await page.waitForTimeout(400);
  44  |         if (await changesMadeDialog.isVisible({ timeout: 500 }).catch(() => false)) {
  45  |             await changesMadeDialog.locator('button:has-text("Discard Changes"), button:has-text("Discard")').first().click().catch(() => {});
  46  |             await page.waitForTimeout(400);
  47  |         }
  48  |     }
  49  | }
  50  | 
  51  | test.describe.configure({ mode: 'serial' });
  52  | 
  53  | test.beforeAll(async ({ browser }) => {
  54  |     context = await browser.newContext({
  55  |         storageState: 'playwright/.auth/user.json',
  56  |         baseURL: 'https://app.mbhrms.in'
  57  |     });
  58  |     page = await context.newPage();
  59  |     penalizationPage = new PenalizationPolicyPage(page);
  60  |     workHoursSection = new WorkHoursPenalizationSection(page);
  61  |     await penalizationPage.navigate();
  62  | });
  63  | 
  64  | test.afterAll(async () => {
  65  |     await context?.close();
  66  | });
  67  | 
  68  | test.describe('Work Hours Shortage Penalization Policy (PIN-464)', { tag: '@daily-full' }, () => {
  69  |     test.setTimeout(180_000);
  70  | 
  71  |     /**
  72  |      * Flow 1: Method Availability, Default States, Toggle Activation & Help Panel (PIN_464_01 - PIN_464_04)
  73  |      */
  74  |     test('Flow 1 (PIN_464_01, PIN_464_02, PIN_464_03, PIN_464_04): Method Availability, Default States & Help Content', async () => {
  75  |         logger.info('PIN-464 Flow 1: Verifying Work hours shortage method availability, default states, and help content');
  76  | 
  77  |         // PIN_464_01: Open Add Policy wizard -> verify Work hours shortage card is available
  78  |         await penalizationPage.openAddPolicyWizard();
  79  |         const workHoursCard = penalizationPage.methodsModal.container.locator('.penalization-method-card')
  80  |             .filter({ hasText: /Work hours shortage/i });
  81  |         await expect(workHoursCard).toBeVisible({ timeout: 10_000 });
  82  |         await expect(workHoursCard).toContainText(/Employee doesn't complete required work hours/i);
  83  |         logger.info('PIN_464_01: Work hours shortage method card is visible in methods selection modal');
  84  | 
  85  |         await penalizationPage.methodsModal.selectMethod('Work hours shortage');
  86  |         await penalizationPage.methodsModal.continue();
  87  |         await expect(penalizationPage.addPolicyModal.dialog).toBeVisible({ timeout: 10_000 });
  88  | 
  89  |         await workHoursSection.switchToTab();
  90  |         await expect(workHoursSection.methodTitle).toBeVisible();
  91  |         await expect(workHoursSection.methodSubtitle).toBeVisible();
  92  | 
  93  |         // PIN_464_02: Default toggle state is disabled (unchecked) and configuration fields are hidden
  94  |         expect(await workHoursSection.isToggleChecked(), 'Work hours shortage toggle should be disabled by default').toBeFalsy();
  95  |         await expect(workHoursSection.hoursBasisSelect).toBeHidden();
  96  |         await expect(workHoursSection.rulesTable).toBeHidden();
  97  |         logger.info('PIN_464_02: Verified toggle is disabled by default and fields are hidden');
  98  | 
  99  |         // PIN_464_03: Enable toggle -> defaults to Effective Hours & Shift
  100 |         await workHoursSection.setToggle(true);
  101 |         await expect(workHoursSection.hoursBasisSelect).toContainText(/Effective Hours/i, { timeout: 5000 });
  102 |         await expect(workHoursSection.periodSelect).toContainText(/Shift/i);
  103 |         await expect(workHoursSection.ruleInfoText).toContainText(/average effective hours in a Shift/i);
  104 |         await expect(workHoursSection.rulesTable).toBeVisible();
  105 |         logger.info('PIN_464_03: Verified configuration section expanded with Effective Hours & Shift defaults');
  106 | 
  107 |         // PIN_464_04: Help panel & notification-only disclaimer
  108 |         await expect(workHoursSection.helpPanel).toBeVisible();
  109 |         await expect(workHoursSection.helpPanel).toContainText(/What is shortage of work hours\?/i);
  110 |         await expect(workHoursSection.helpPanel).toContainText(/Work hours to percentage converter/i);
  111 |         await expect(workHoursSection.helpPanel).toContainText(/Give the deduction value as 0/i);
  112 |         logger.info('PIN_464_04: Verified right-side help content and notification disclaimer');
  113 | 
  114 |         await penalizationPage.addPolicyModal.discard();
> 115 |         await expect(penalizationPage.addPolicyModal.dialog).toBeHidden({ timeout: 5000 });
      |                                                              ^ Error: expect(locator).toBeHidden() failed
  116 |     });
  117 | 
  118 |     /**
  119 |      * Flow 2: Dropdowns, Rules Table Guards, Multi-Rule Add/Delete & Boundary Inputs (PIN_464_05 - PIN_464_10)
  120 |      */
  121 |     test('Flow 2 (PIN_464_05, PIN_464_06, PIN_464_07, PIN_464_08, PIN_464_09, PIN_464_10): Dropdowns, Multi-Rule Management & Validations', async () => {
  122 |         logger.info('PIN-464 Flow 2: Testing dropdown options, rule guards, multi-rule add/delete, and input boundaries');
  123 | 
  124 |         await penalizationPage.openAddPolicyWizard();
  125 |         await penalizationPage.methodsModal.selectMethod('Work hours shortage');
  126 |         await penalizationPage.methodsModal.continue();
  127 | 
  128 |         await workHoursSection.switchToTab();
  129 |         await workHoursSection.setToggle(true);
  130 | 
  131 |         // PIN_464_05: Hours basis dropdown (Effective Hours / Gross Hours)
  132 |         await workHoursSection.selectHoursBasis('Gross Hours');
  133 |         await expect(workHoursSection.hoursBasisSelect).toContainText(/Gross Hours/i);
  134 |         await expect(workHoursSection.rulesTable).toContainText(/AVERAGE GROSS HOURS/i);
  135 |         await workHoursSection.selectHoursBasis('Effective Hours');
  136 |         await expect(workHoursSection.rulesTable).toContainText(/AVERAGE EFFECTIVE HOURS/i);
  137 |         logger.info('PIN_464_05: Verified Effective Hours and Gross Hours options & dynamic table header');
  138 | 
  139 |         // PIN_464_06: Period dropdown (Shift / Day / Week / Month)
  140 |         for (const period of ['Day', 'Week', 'Month', 'Shift']) {
  141 |             await workHoursSection.selectPeriod(period);
  142 |             await expect(workHoursSection.periodSelect).toContainText(new RegExp(`^${period}$`, 'i'));
  143 |         }
  144 |         logger.info('PIN_464_06: Verified Shift, Day, Week, Month period options');
  145 | 
  146 |         // PIN_464_07: Single rule minimum & disabled delete button
  147 |         expect(await workHoursSection.ruleRows.count()).toBe(1);
  148 |         await expect(workHoursSection.getDeleteRuleButton(0)).toBeDisabled();
  149 |         logger.info('PIN_464_07: Verified single rule delete button is disabled');
  150 | 
  151 |         // PIN_464_08 & PIN_464_09: Add rule (adds row 2), configure both rules (50% -> 0.5 day, 75% -> 1 day), then delete row 2
  152 |         await workHoursSection.addRuleButton.click();
  153 |         await expect(workHoursSection.ruleRows).toHaveCount(2, { timeout: 5000 });
  154 |         logger.info('PIN_464_08: Verified Add rule adds a 2nd rule row');
  155 | 
  156 |         await workHoursSection.setRule(0, '50', '0.5');
  157 |         await workHoursSection.setRule(1, '75', '1');
  158 |         await expect(workHoursSection.getDeleteRuleButton(1)).toBeEnabled();
  159 | 
  160 |         await workHoursSection.getDeleteRuleButton(1).click();
  161 |         await expect(workHoursSection.ruleRows).toHaveCount(1, { timeout: 5000 });
  162 |         await expect(workHoursSection.getDeleteRuleButton(0)).toBeDisabled();
  163 |         logger.info('PIN_464_09: Verified multi-rule configuration and delete lifecycle');
  164 | 
  165 |         // PIN_464_10: Negative input sanitization
  166 |         const pctInput = workHoursSection.getRulePercentageInput(0);
  167 |         await pctInput.fill('-10');
  168 |         await pctInput.press('Tab');
  169 |         expect(await pctInput.inputValue()).not.toBe('-10');
  170 |         logger.info('PIN_464_10: Verified negative percentage input rejection/sanitization');
  171 | 
  172 |         await penalizationPage.addPolicyModal.discard();
  173 |         await expect(penalizationPage.addPolicyModal.dialog).toBeHidden({ timeout: 5000 });
  174 |     });
  175 | 
  176 |     /**
  177 |      * Flow 3: Percentage Converter, Conflict Checkboxes, Additional Settings & 0-Day Notification (PIN_464_11 - PIN_464_14)
  178 |      */
  179 |     test('Flow 3 (PIN_464_11, PIN_464_12, PIN_464_13, PIN_464_14): Percentage Converter, Overlap & Additional Settings', async () => {
  180 |         logger.info('PIN-464 Flow 3: Testing percentage converter, overlap checkboxes, additional settings, and 0-day rule');
  181 | 
  182 |         await penalizationPage.openAddPolicyWizard();
  183 |         await penalizationPage.methodsModal.selectMethod('Work hours shortage');
  184 |         await penalizationPage.methodsModal.continue();
  185 | 
  186 |         await workHoursSection.switchToTab();
  187 |         await workHoursSection.setToggle(true);
  188 | 
  189 |         // PIN_464_11: Work hours to percentage converter
  190 |         await expect(workHoursSection.converterExpectedHoursInput).toBeVisible();
  191 |         await workHoursSection.converterExpectedHoursInput.fill('4');
  192 |         await workHoursSection.converterShiftHoursInput.fill('8');
  193 |         await workHoursSection.converterShiftHoursInput.press('Tab');
  194 |         await expect(workHoursSection.helpPanel).toContainText(/50\.00%/, { timeout: 5000 });
  195 |         logger.info('PIN_464_11: Verified Work hours to percentage converter recalculates 4 / 8 = 50.00%');
  196 | 
  197 |         // PIN_464_12: Conflict / overlap checkboxes default state & toggle
  198 |         await expect(workHoursSection.applyPenaltyShortageCheckbox).toBeChecked();
  199 |         await expect(workHoursSection.applyPenaltyLateCheckbox).not.toBeChecked();
  200 |         await workHoursSection.setCheckbox(workHoursSection.applyPenaltyLateCheckbox, true);
  201 |         await expect(workHoursSection.applyPenaltyLateCheckbox).toBeChecked();
  202 |         logger.info('PIN_464_12: Verified overlap checkboxes default state and toggle');
  203 | 
  204 |         // PIN_464_13: Additional settings accordion & both unchecked checkboxes
  205 |         await workHoursSection.expandAdditionalSettings();
  206 |         await expect(workHoursSection.ignoreOutsideShiftCheckbox).not.toBeChecked();
  207 |         await expect(workHoursSection.penaliseMissingLogsCheckbox).not.toBeChecked();
  208 |         await workHoursSection.setCheckbox(workHoursSection.ignoreOutsideShiftCheckbox, true);
  209 |         await workHoursSection.setCheckbox(workHoursSection.penaliseMissingLogsCheckbox, true);
  210 |         await expect(workHoursSection.ignoreOutsideShiftCheckbox).toBeChecked();
  211 |         await expect(workHoursSection.penaliseMissingLogsCheckbox).toBeChecked();
  212 |         logger.info('PIN_464_13: Verified Additional settings accordion and checkboxes');
  213 | 
  214 |         // PIN_464_14: 0-day deduction for notification-only
  215 |         await workHoursSection.setRule(0, '50', '0');
```