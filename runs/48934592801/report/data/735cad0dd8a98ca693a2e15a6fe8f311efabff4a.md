# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: functional-auth.spec.ts >> REG-011 Full name accepts letters only (US-116)
- Location: tests/functional-auth.spec.ts:261:1

# Error details

```
Error: "John123" must be rejected (letters only)

expect(received).not.toBe(expected) // Object.is equality

Expected: not "created"
```

```
Error: "User@Name" must be rejected (letters only)

expect(received).not.toBe(expected) // Object.is equality

Expected: not "created"
```

```
Error: "A1" must be rejected (letters only)

expect(received).not.toBe(expected) // Object.is equality

Expected: not "created"
```

# Page snapshot

```yaml
- generic [ref=f3e2]:
  - generic [ref=f3e3]:
    - complementary [ref=f3e4]:
      - link "QAcart — ShipTest home" [ref=f3e6] [cursor=pointer]:
        - /url: /
        - img "QAcart" [ref=f3e8]
        - generic [ref=f3e10]: ShipTest
      - generic [ref=f3e12]:
        - generic [aria-hidden] [ref=f3e14]: M
        - generic [ref=f3e15]:
          - paragraph [ref=f3e16]: Mary-Jane O'Neil
          - paragraph [ref=f3e17]: reg+17970522116111536@qacart.com
      - navigation "Main" [ref=f3e18]:
        - link "Create Shipment" [ref=f3e19] [cursor=pointer]:
          - /url: /
        - link "My Shipments" [ref=f3e20] [cursor=pointer]:
          - /url: /shipments
      - button "Log Out" [ref=f3e22] [cursor=pointer]
    - main [ref=f3e23]:
      - generic [ref=f3e24]:
        - generic [ref=f3e25]:
          - paragraph [ref=f3e26]: New shipment
          - heading "Create a New Shipment" [level=1] [ref=f3e27]
          - paragraph [ref=f3e28]: Fill in the shipment details below
        - generic [ref=f3e29]:
          - generic [ref=f3e30]:
            - generic [ref=f3e31]:
              - region "Sender Information" [ref=f3e32]:
                - generic [ref=f3e36]:
                  - heading "Sender Information" [level=2] [ref=f3e37]
                  - paragraph [ref=f3e38]: Mary-Jane O'Neil - Saudi Arabia
                - paragraph [ref=f3e39]: Sender details are filled from your account automatically and cannot be edited
              - group "Receiver Information" [ref=f3e40]:
                - generic [ref=f3e44]:
                  - generic [ref=f3e45]:
                    - generic [ref=f3e46]:
                      - text: Full Name *
                      - generic [ref=f3e47]: (required)
                    - textbox "Full Name (required)" [ref=f3e48]:
                      - /placeholder: Enter the receiver's full name
                  - generic [ref=f3e49]:
                    - generic [ref=f3e50]:
                      - text: Phone Number *
                      - generic [ref=f3e51]: (required)
                    - textbox "Phone Number (required)" [ref=f3e52]:
                      - /placeholder: e.g. 0501234567
                  - generic [ref=f3e53]:
                    - generic [ref=f3e54]:
                      - text: Country *
                      - generic [ref=f3e55]: (required)
                    - combobox "Country (required)" [ref=f3e56]:
                      - option "Select a country" [selected]
                      - option "Saudi Arabia"
                      - option "United Arab Emirates"
                      - option "Kuwait"
                      - option "Bahrain"
                      - option "Qatar"
                      - option "Oman"
                      - option "Egypt"
                      - option "Jordan"
                      - option "Lebanon"
                      - option "Iraq"
                  - generic [ref=f3e57]:
                    - generic [ref=f3e58]:
                      - text: City *
                      - generic [ref=f3e59]: (required)
                    - textbox "City (required)" [ref=f3e60]:
                      - /placeholder: Enter the city
                  - generic [ref=f3e61]:
                    - generic [ref=f3e62]: Street Address
                    - textbox "Street Address" [ref=f3e63]:
                      - /placeholder: Enter the street address
                  - generic [ref=f3e64]:
                    - generic [ref=f3e65]:
                      - text: Postal Code *
                      - generic [ref=f3e66]: (required)
                    - textbox "Postal Code (required)" [ref=f3e67]:
                      - /placeholder: Enter the postal code
              - group "Package Details" [ref=f3e68]:
                - paragraph [ref=f3e72]: Complete the previous section to unlock this card
            - generic [ref=f3e73]:
              - group "Service Selection" [ref=f3e74]:
                - paragraph [ref=f3e77]: Complete the previous section to unlock this card
              - group "Additional Options" [ref=f3e78]:
                - paragraph [ref=f3e81]: Complete the previous section to unlock this card
              - region "Rate" [ref=f3e82]:
                - heading "Rate" [level=2] [ref=f3e83]
                - generic [ref=f3e85]:
                  - generic [ref=f3e86]:
                    - generic [ref=f3e87]: Total Price
                    - status "Total Price" [ref=f3e88]: "-"
                  - paragraph [ref=f3e89]: Complete the previous section to unlock this card
          - generic [ref=f3e90]:
            - button "Save as Draft" [ref=f3e91] [cursor=pointer]
            - button "Finalize Shipment" [ref=f3e93] [cursor=pointer]
    - button "Open assistant" [ref=f3e95] [cursor=pointer]
  - generic [ref=f3e97]: Create a New Shipment - My Shipments
```

# Test source

```ts
  166 |   await expect(receiver.getByRole('textbox').first()).toBeEnabled();
  167 |   await snap(page, 'Sender card read-only, receiver unlocked');
  168 | });
  169 | 
  170 | test('REG-004 Mandatory fields – each empty field blocks Sign Up', async ({ page }) => {
  171 |   jira('KAN-185', 'US-001, US-116');
  172 |   const fields: [string, Partial<Profile>][] = [
  173 |     ['Email', { email: '' }], ['Password', { password: '' }], ['Confirm Password', { confirm: '' }],
  174 |     ['Full Name', { fullName: '' }], ['Phone Number', { phone: '' }], ['Country', { country: '' }],
  175 |     ['City', { city: '' }], ['Postal Code', { postalCode: '' }], ['Street', { street: '' }],
  176 |   ];
  177 |   for (const [name, over] of fields) {
  178 |     await test.step(`Empty ${name}`, async () => {
  179 |       const email = uniqueEmail();
  180 |       const r = await register(page, base({ email, ...over }), `Empty ${name}`);
  181 |       expect.soft(r.outcome, `empty ${name} must not create an account (${r.message})`).not.toBe('created');
  182 |       if (name !== 'Email' && name !== 'Password') {
  183 |         expect.soft(await accountExists(page, email), `no account for empty ${name}`).toBe(false);
  184 |       }
  185 |     });
  186 |   }
  187 | });
  188 | 
  189 | test('REG-005 Invalid email formats are rejected', async ({ page }) => {
  190 |   jira('KAN-186', 'US-001, US-116');
  191 |   for (const email of ['abc', 'abc@', 'abc@x', 'a b@x.com']) {
  192 |     await test.step(`Email "${email}"`, async () => {
  193 |       const r = await register(page, base({ email }), `Email ${email}`);
  194 |       expect.soft(r.outcome, `"${email}" must be rejected (${r.message})`).not.toBe('created');
  195 |       if (email === 'abc@x' && r.outcome === 'alert') expect.soft(r.message).toBe('Invalid email format');
  196 |     });
  197 |   }
  198 |   await test.step('Control: valid email', async () => {
  199 |     expect.soft((await register(page, base(), 'Control email')).outcome).toBe('created');
  200 |   });
  201 | });
  202 | 
  203 | test('REG-006 Duplicate email (exact match) is rejected', async ({ page }) => {
  204 |   jira('KAN-187', 'US-001, US-115', 'KAN-35 (wording)');
  205 |   const r = await register(page, base({ email: KSA.email }), 'Duplicate ksa@qacart.com');
  206 |   expect(r).toEqual({ outcome: 'alert', message: 'Email is already registered' });
  207 |   await loginOk(page, KSA.email);
  208 |   await expect(sender(page)).toContainText(`${KSA.name} - ${KSA.country}`);
  209 | });
  210 | 
  211 | test('REG-007 Duplicate email in another letter case is rejected', async ({ page }) => {
  212 |   jira('KAN-188', 'US-001, US-115');
  213 |   for (const email of ['KSA@QACART.COM', 'Ksa@QaCart.com']) {
  214 |     await test.step(email, async () => {
  215 |       expect.soft(await register(page, base({ email }), email)).toEqual({ outcome: 'alert', message: 'Email is already registered' });
  216 |     });
  217 |   }
  218 | });
  219 | 
  220 | test('REG-008 Password length boundary 5 / 6 characters', async ({ page }) => {
  221 |   jira('KAN-189', 'US-001, US-116');
  222 |   await test.step('5 characters Ab123', async () => {
  223 |     expect.soft(await register(page, base({ password: 'Ab123', confirm: 'Ab123' }), 'Password Ab123'))
  224 |       .toEqual({ outcome: 'alert', message: 'Password must be at least 6 characters' });
  225 |   });
  226 |   for (const pw of ['Ab1234', 'abcdef']) {
  227 |     await test.step(`6 characters ${pw}`, async () => {
  228 |       expect.soft((await register(page, base({ password: pw, confirm: pw }), `Password ${pw}`)).outcome).toBe('created');
  229 |     });
  230 |   }
  231 | });
  232 | 
  233 | test('REG-009 Confirm Password mismatch', async ({ page }) => {
  234 |   jira('KAN-190', 'US-001');
  235 |   for (const confirm of ['Test@124', 'test@123']) {
  236 |     await test.step(`Confirm "${confirm}"`, async () => {
  237 |       const email = uniqueEmail();
  238 |       expect.soft(await register(page, base({ email, confirm }), `Confirm ${confirm}`))
  239 |         .toEqual({ outcome: 'alert', message: 'Passwords do not match' });
  240 |       expect.soft(await accountExists(page, email), 'no account created').toBe(false);
  241 |     });
  242 |   }
  243 |   await test.step('Control: matching', async () => {
  244 |     expect.soft((await register(page, base(), 'Matching passwords')).outcome).toBe('created');
  245 |   });
  246 | });
  247 | 
  248 | test('REG-010 Full name boundary 1 / 2 characters and whitespace only', async ({ page }) => {
  249 |   jira('KAN-191', 'US-001, US-116');
  250 |   for (const [name, label] of [['A', '1 character'], ['   ', 'spaces only']]) {
  251 |     await test.step(`Full name ${label}`, async () => {
  252 |       expect.soft(await register(page, base({ fullName: name }), `Name ${label}`))
  253 |         .toEqual({ outcome: 'alert', message: 'Name must be at least 2 characters' });
  254 |     });
  255 |   }
  256 |   await test.step('Full name "Al"', async () => {
  257 |     expect.soft((await register(page, base({ fullName: 'Al' }), 'Name Al')).outcome).toBe('created');
  258 |   });
  259 | });
  260 | 
  261 | test('REG-011 Full name accepts letters only (US-116)', async ({ page }) => {
  262 |   jira('KAN-192', 'US-116, US-001', 'KAN-17');
  263 |   for (const name of ['John123', 'User@Name', 'A1']) {
  264 |     await test.step(`Full name "${name}"`, async () => {
  265 |       const r = await register(page, base({ fullName: name }), `Name ${name}`);
> 266 |       expect.soft(r.outcome, `"${name}" must be rejected (letters only)`).not.toBe('created');
      |                                                                               ^ Error: "A1" must be rejected (letters only)
  267 |     });
  268 |   }
  269 |   await test.step(`Full name "Mary-Jane O'Neil"`, async () => {
  270 |     expect.soft((await register(page, base({ fullName: "Mary-Jane O'Neil" }), 'Name Mary-Jane')).outcome).toBe('created');
  271 |   });
  272 | });
  273 | 
  274 | test('REG-012 Phone number length boundary 9 / 10 / 15 / 16', async ({ page }) => {
  275 |   jira('KAN-193', 'US-001, US-116', 'KAN-35 (wording)');
  276 |   const rows: [string, Outcome | 'created'][] = [
  277 |     ['050123456', { outcome: 'alert', message: 'Phone number must be between 10-15 digits' }],
  278 |     ['0501234567', 'created'],
  279 |     ['050123456789012', 'created'],
  280 |     ['0501234567890123', { outcome: 'alert', message: 'Phone Number must be at most 15 characters' }],
  281 |   ];
  282 |   for (const [phone, exp] of rows) {
  283 |     await test.step(`Phone ${phone} (${phone.length})`, async () => {
  284 |       const r = await register(page, base({ phone }), `Phone ${phone.length} digits`);
  285 |       if (exp === 'created') expect.soft(r.outcome).toBe('created');
  286 |       else expect.soft(r).toEqual(exp);
  287 |     });
  288 |   }
  289 | });
  290 | 
  291 | test('REG-013 Phone minimum counts digits, not separators (US-001)', async ({ page }) => {
  292 |   jira('KAN-194', 'US-001, US-116', 'KAN-15');
  293 |   for (const phone of ['+1-234-567', '050-123-456']) {
  294 |     await test.step(`Phone ${phone} (${phone.replace(/\D/g, '').length} digits)`, async () => {
  295 |       const r = await register(page, base({ phone }), `Phone ${phone}`);
  296 |       expect.soft(r.outcome, `${phone} has fewer than 10 digits and must be rejected`).not.toBe('created');
  297 |     });
  298 |   }
  299 |   await test.step('Phone 050-123-4567 (10 digits)', async () => {
  300 |     expect.soft((await register(page, base({ phone: '050-123-4567' }), 'Phone 050-123-4567')).outcome).toBe('created');
  301 |   });
  302 | });
  303 | 
  304 | test('REG-014 City length boundary 1 / 2', async ({ page }) => {
  305 |   jira('KAN-195', 'US-001, US-116');
  306 |   await test.step('City "R"', async () => {
  307 |     expect.soft(await register(page, base({ city: 'R' }), 'City R')).toEqual({ outcome: 'alert', message: 'City is required' });
  308 |   });
  309 |   await test.step('City "Ri"', async () => {
  310 |     expect.soft((await register(page, base({ city: 'Ri' }), 'City Ri')).outcome).toBe('created');
  311 |   });
  312 | });
  313 | 
  314 | test('REG-015 Street length boundary 4 / 5 for a Gulf country', async ({ page }) => {
  315 |   jira('KAN-196', 'US-001, US-116');
  316 |   await test.step('Street empty', async () => {
  317 |     expect.soft((await register(page, base({ street: '' }), 'Street empty')).outcome).not.toBe('created');
  318 |   });
  319 |   await test.step('Street "Road"', async () => {
  320 |     expect.soft(await register(page, base({ street: 'Road' }), 'Street Road')).toEqual({ outcome: 'alert', message: 'Street address is required' });
  321 |   });
  322 |   await test.step('Street "Road1"', async () => {
  323 |     expect.soft((await register(page, base({ street: 'Road1' }), 'Street Road1')).outcome).toBe('created');
  324 |   });
  325 | });
  326 | 
  327 | test('REG-016 Street is optional for a non-Gulf country (US-001)', async ({ page }) => {
  328 |   jira('KAN-197', 'US-001', 'KAN-16');
  329 |   for (const country of ['Jordan', 'Egypt', 'Iraq', 'Lebanon']) {
  330 |     await test.step(`${country}, Street empty`, async () => {
  331 |       const r = await register(page, base({ country, street: '' }), `${country} without street`);
  332 |       expect.soft(r.outcome, `${country} without street should be accepted (${r.message})`).toBe('created');
  333 |     });
  334 |   }
  335 | });
  336 | 
  337 | test('REG-017 Postal code length boundary 2 / 3 / 10 / 11', async ({ page }) => {
  338 |   jira('KAN-198', 'US-001, US-116', 'KAN-35 (wording)');
  339 |   const rows: [string, Outcome | 'created'][] = [
  340 |     ['12', { outcome: 'alert', message: 'Postal code must be between 3-10 characters' }],
  341 |     ['123', 'created'],
  342 |     ['1234567890', 'created'],
  343 |     ['12345678901', { outcome: 'alert', message: 'Postal Code must be at most 10 characters' }],
  344 |   ];
  345 |   for (const [postalCode, exp] of rows) {
  346 |     await test.step(`Postal code ${postalCode} (${postalCode.length})`, async () => {
  347 |       const r = await register(page, base({ postalCode }), `Postal ${postalCode.length} chars`);
  348 |       if (exp === 'created') expect.soft(r.outcome).toBe('created');
  349 |       else expect.soft(r).toEqual(exp);
  350 |     });
  351 |   }
  352 | });
  353 | 
  354 | test('REG-018 Several invalid fields at once – first error only', async ({ page }) => {
  355 |   jira('KAN-199', 'US-001, US-116');
  356 |   const rows: [string, Partial<Profile>, string, Partial<Profile>, string][] = [
  357 |     ['Password + name + phone', { password: '12345', confirm: '12345', fullName: 'A', phone: '123' },
  358 |       'Password must be at least 6 characters', { password: NEW_PASSWORD, confirm: NEW_PASSWORD, fullName: 'A', phone: '123' },
  359 |       'Name must be at least 2 characters'],
  360 |     ['Name + phone + city', { fullName: 'A', phone: '123', city: 'R' },
  361 |       'Name must be at least 2 characters', { phone: '123', city: 'R' }, 'Phone number must be between 10-15 digits'],
  362 |     ['Phone + postal', { phone: '123', postalCode: '12' },
  363 |       'Phone number must be between 10-15 digits', { postalCode: '12' }, 'Postal code must be between 3-10 characters'],
  364 |   ];
  365 |   for (const [label, first, msg1, fixed, msg2] of rows) {
  366 |     await test.step(label, async () => {
```