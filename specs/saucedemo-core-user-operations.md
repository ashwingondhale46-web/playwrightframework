# SauceDemo Core User Operations Test Plan

## Application

- **Site:** https://www.saucedemo.com
- **Application name:** Swag Labs
- **Scope:** The five core end-user operations: sign in, browse products, manage the cart, complete checkout, and sign out.
- **Test setup:** Use the existing Playwright seed file, `tests/seed.spec.ts`.

The login page lists accepted demo usernames and the shared password. Use `standard_user` with `secret_sauce` for successful user flows.

## Test cases

### 1. Sign in with an accepted standard user account

**Precondition:** The user is signed out.

1. Open the SauceDemo login page.
2. Verify the Username and Password fields and Login button are visible.
3. Enter `standard_user` and `secret_sauce`, then select **Login**.

**Expected results:**

- The user is taken to the Products inventory page.
- The product catalog and product sort control are visible.

### 2. Browse, sort, and inspect product details

**Precondition:** Sign in with `standard_user`.

1. Verify the inventory lists products with names, descriptions, prices, and **Add to cart** buttons.
2. Set **Sort products** to **Price (low to high)**.
3. Verify the products are in ascending price order; **Sauce Labs Onesie** ($7.99) appears before **Sauce Labs Bike Light** ($9.99).
4. Open **Sauce Labs Backpack** product details.

**Expected results:**

- The catalog order reflects ascending prices.
- The detail page shows the backpack name, description, $29.99 price, and **Add to cart** button.

### 3. Add and remove products in the cart

**Precondition:** Sign in with `standard_user`.

1. Add **Sauce Labs Backpack** and **Sauce Labs Bike Light** to the cart.
2. Verify the cart indicator shows 2 items, then open the cart.
3. Verify both products are listed with quantity 1 and their displayed prices.
4. Remove **Sauce Labs Backpack**.

**Expected results:**

- The cart initially contains the backpack and bike light, with a count of 2.
- After removal, the backpack is absent, the bike light remains, and the cart indicator shows 1 item.

### 4. Complete checkout and verify the order confirmation

**Precondition:** Sign in with `standard_user`.

1. Add **Sauce Labs Backpack** to the cart and open the cart.
2. Verify the cart contains one backpack at $29.99, then select **Checkout**.
3. Enter first name `Alex`, last name `Taylor`, and postal code `12345`; select **Continue**.
4. Review the order summary, then select **Finish**.

**Expected results:**

- Checkout overview lists the backpack and shows item total $29.99, tax $2.40, and total $32.39.
- The completion page displays **Thank you for your order!** and the order-dispatch confirmation.
- The cart is empty after order completion.

### 5. Sign out and return to the login page

**Precondition:** Sign in with `standard_user`.

1. Open the navigation menu.
2. Select **Logout**.

**Expected results:**

- The login page is displayed with Username, Password, and Login controls.
- The user is no longer on the Products inventory page.
