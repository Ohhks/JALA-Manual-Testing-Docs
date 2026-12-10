# Item 20: Real-World & Object Test Cases (Interview Classic)

Interviewers ask you to write test cases for everyday objects to test **creative thinking, boundary cases, negative scenarios, and non-functional awareness**.

---

## 1. Test Cases for a Pen
1. **Functional:** Verify pen writes smoothly on standard A4 paper without ink skipping.
2. **Functional:** Verify cap/click mechanism engages and retracts the nib smoothly.
3. **Negative:** Verify pen does not leak ink when held upside down or carried in a pocket.
4. **Boundary / Stress:** Verify ink flow consistency across continuous writing until cartridge empties (expected meterage).
5. **Usability / Durability:** Verify grip comfort after 30 minutes of writing and survival after a 1-meter desk drop.

## 2. Test Cases for a Water Bottle
1. **Functional:** Verify bottle holds stated capacity (e.g., 1000 ml) without overflowing.
2. **Negative (Leak Test):** Fill with water, tighten cap, invert and shake for 30 seconds — zero leakage.
3. **Thermal / Boundary:** For insulated bottles, verify hot water stays warm and cold water stays chilled for rated hours; verify bottle does not deform at 0&deg;C or 95&deg;C.
4. **Usability / Safety:** Verify cap opens with comfortable torque, BPA-free material has no plastic odor, and base stands stable on flat surfaces.

## 3. Test Cases for the Moon (Conceptual / Scientific QA Thinking)
1. **Observational / Functional:** Verify lunar phases cycle predictably (~29.5 days: New &rarr; Crescent &rarr; Full &rarr; Waning).
2. **Gravitational / System:** Verify ocean high/low tides align with lunar position and gravitational pull (~1.62 m/s&sup2; surface gravity).
3. **Boundary / Eclipse:** Verify solar and lunar eclipse alignment occurs when Sun, Earth, and Moon cross the orbital nodes.
4. **Negative / Environment:** Verify zero breathable atmosphere and extreme surface temperature swings (-173&deg;C night to +127&deg;C day).

## 4. Test Cases for a Metro Card
1. **Functional (Tap In/Out):** Verify valid card with sufficient balance opens entry/exit gates within 1 second and deducts exact zone fare.
2. **Boundary:** Verify entry when balance equals exact minimum fare vs 1 rupee below minimum fare (entry denied with "Insufficient Balance").
3. **Negative:** Verify expired, damaged, or blacklisted card is rejected at reader; tapping twice at the same gate prevents double deduction.
4. **Integration:** Verify online/kiosk recharge updates card balance accurately before next ride.

## 5. Test Cases for Amazon Payment Gateway
1. **Positive (Card / UPI / NetBanking):** Verify valid Visa/Mastercard/UPI completes order, deducts exact total, and displays Order Confirmation + Transaction ID.
2. **Security / Negative:** Verify expired card, wrong CVV, wrong OTP, or insufficient funds declines transaction cleanly without charging customer.
3. **Boundary:** Verify minimum payable amount (&#8377;1 / &#36;0.01) and maximum transaction limit; verify OTP timeout behavior after expiry.
4. **Interruption / Idempotency:** Verify network drop or pressing browser "Back" / "Refresh" mid-payment never double-charges the user.
5. **Compliance:** Verify card number &amp; CVV are masked in UI and encrypted over HTTPS (PCI-DSS).
