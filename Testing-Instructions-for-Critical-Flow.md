### Plugin Activation Behaviour – Reddit for WooCommerce (Dependency on WooCommerce)


Verify that the Reddit for WooCommerce plugin cannot be activated if WooCommerce is not installed/active, and can be activated successfully when WooCommerce is active.



**Steps to Test:**

**Scenario 1 – WooCommerce Not Installed/Active**

1. Navigate to **Plugins → Add New** in WordPress admin.
2. Install the **Reddit for WooCommerce** plugin from the WordPress.org repository or plugin zip file(but do not install WooCommerce).
3. Attempt to **Activate** the Reddit for WooCommerce plugin.

**Scenario 2 – WooCommerce Installed and Active**

1. Install and activate the **WooCommerce** plugin.
2. Install the **Reddit for WooCommerce** plugin (if not already installed).
3. Activate the Reddit for WooCommerce plugin.



**Expected Result:**

* **Scenario 1:**

  * Activation should be blocked.
  * An admin notice/message should appear indicating that WooCommerce is required for Reddit for WooCommerce to function. 

* **Scenario 2:**

  * Plugin should activate successfully without any errors.
  * Reddit settings/options should appear under Marketing.

<img width="1495" height="167" alt="Screenshot 2025-09-29 at 4 08 51 PM" src="https://github.com/user-attachments/assets/a22e5157-8cc7-4d4f-9683-451315a9a8ce" />




-----


### Reddit menu should appear under the Marketing tab. 

**Steps to Test:**

1. Activate the **Reddit for WooCommerce** plugin.
2. Navigate to **WooCommerce > Marketing** in the left admin menu.

**Expected Result:**
A new menu item labelled **“Reddit”** appears under **WooCommerce > Marketing**.

<img width="698" height="886" alt="image" src="https://github.com/user-attachments/assets/eff14881-d823-4b12-83ea-50f757b48b8a" />


-----


### Clicking on “Reddit” should open the “Set up your accounts” screen.

**Steps to Test:**

1. Go to **Dashboard > Marketing** in the WordPress admin dashboard.
2. Click on the **“Reddit”** card under the **Channels** section, or click the **Reddit** menu item under Marketing.

**Expected Result:**

* The user is redirected to the **“Set up your accounts”** screen.
* This screen provides step-by-step guidance for the merchant to complete the initial configuration, such as connecting a **WordPress.com account** and a **Reddit** account.

<img width="1765" height="626" alt="Screenshot 2025-09-29 at 4 15 46 PM" src="https://github.com/user-attachments/assets/dc8538c8-dded-4ff5-8424-7cbff312995b" />

----

### WordPress.com connection in “Set up your accounts” screen should display a connected status with email after successful connection

**Preconditions:**

* WooCommerce and Reddit for WooCommerce plugins are installed and activated.
* Reddit for WooCommerce plugin is not yet fully configured.

**Steps to Test:**

1. Navigate to Marketing in the WordPress admin dashboard.
2. Click on the **Reddit** tab Marketing.
3. On the **“Set up your accounts”** screen, locate the **WordPress.com** card.
4. Click the **Connect** button on the WordPress.com card.
5. Follow the authentication and authorization process to connect a WordPress.com account.

**Expected Result:**

* After successful connection, the WordPress.com card updates to show:

  * A **green checkmark** indicating the connection status.
  * The **connected WordPress.com account’s email address** displayed within the card.

<img width="1857" height="692" alt="Screenshot 2025-09-29 at 4 26 05 PM" src="https://github.com/user-attachments/assets/871498b2-bbef-4df6-a57a-9dbde61e31d2" />

----

### Reddit account connection card in the “Set up your accounts” screen should display account details after successful connection

**Preconditions:**

* Reddit for WooCommerce plugin is not yet fully configured.
* WordPress.com account is already connected.

**Steps to Test:**

1. Navigate to Marketing > Reddit in the WordPress admin dashboard.
2. Click on the **Reddit** tab.
3. On the **“Set up your accounts”** screen, locate the **Reddit** card.
4. Click the **Connect** button on the Reddit card.
5. Follow the authentication and authorization process to connect your Reddit Business account.

**Expected Result:**

* After successful connection, the Reddit Business card updates to show:

  * **Emails ID** linked to the connected Reddit email ID.
  * **Business Name** Reddit Business account details. 
  * **Ads Account** ID/name associated with the connected organization.
  * **Pixel ID** linked to the connected Reddit Ads account.
  * A **green checkmark** indicating the connection status.

<img width="3814" height="1764" alt="image" src="https://github.com/user-attachments/assets/1c7b0abe-25a7-4084-be5a-62cb4e976027" />


----

### Option “Or, connect to a different Reddit account” should disconnect the current account and allow connecting a new one.

**Preconditions:**


* WordPress.com account is connected.
* Reddit Business account is already connected and displaying Organisation Name, Ads Account, and Pixel ID.

**Steps to Test:**


1. On the **“Set up your accounts”** screen, locate the **Reddit Business** card showing the connected account details.
1. Click on 'Edit'. 
1. Click the **“Or, connect to a different Reddit account”** option.
1. Follow the process to create a new Business account.

**Expected Result:**

* The existing Reddit Business account connection is **successfully disconnected**.
* The setup flow prompts the merchant to create a **new Reddit Business account**.
* Once the new connection is complete, the **Email Id, Business Name, Ads Account, and Pixel ID** update to reflect the newly connected account.

<img width="2386" height="1794" alt="image" src="https://github.com/user-attachments/assets/988a9e70-0a81-4c18-a5c1-a1da6ca13d3e" />

---



###  Verify functionality for creating a new Business account via “Or, create a new Business account” option

**Preconditions:**

* WooCommerce and Reddit for WooCommerce plugins are installed and activated.
* WordPress.com account is connected.
* A Reddit Business account is already connected and displayed in the **Reddit Business** card.

**Steps to Test:**

1. On the **“Set up your accounts”** screen, locate the **Reddit ** card showing the connected account details.

2. Click on **Edit**.

3. Select **“Or, create a new Business account”** option.

4. A modal popup should appear with the following confirmation message:

   ```
   Create Business Account
   Are you sure you want to create a new Business account?
   You already have another Business account associated with this Reddit account.

   [Yes, I want a new account]   [Cancel]
   ```

6. Click on **“Yes, I want a new account.”**

**Expected Result:**

* The modal should close, and a **new browser tab** opens.
* The new tab should display the Reddit interface to **create a new Business account**.
* User can proceed with the setup and link this new account to plugin.

----


### Continue button should activate after connecting WordPress.com and Reddit accounts, leading to success modal


**Steps to Test:**


1. On the **Set up your accounts** screen:

   * Connect the **WordPress.com** account and confirm the **green checkmark** appears with connected email.
   * Connect the **Reddit** account and confirm the **green checkmark** appears with details like, Ads Account, and Pixel ID, etc.
2. Verify that the **Continue** button is now active.
3. Click the **Continue** button.

**Expected Result:**

* The **Continue** button is enabled only after both accounts (WordPress.com and Reddit) show a connected status with green checkmarks.
* Clicking **Continue** navigates to the next screen.
* A modal appears stating **“You’ve successfully set up Reddit for WooCommerce! 🎉”** confirming completion of the setup.

<img width="664" height="426" alt="Screenshot 2025-09-29 at 5 09 47 PM" src="https://github.com/user-attachments/assets/4fc6627e-e4d0-453a-8431-2be9ae78b58f" />

----










