**Please follow the below instructions to execute/run cases mentioned in the critical flow.**



### Plugin Activation Behaviour – Snapchat for WooCommerce (Dependency on WooCommerce)


Verify that the Snapchat for WooCommerce plugin cannot be activated if WooCommerce is not installed/active, and can be activated successfully when WooCommerce is active.



**Steps to Test:**

**Scenario 1 – WooCommerce Not Installed/Active**

1. Navigate to **Plugins → Add New** in WordPress admin.
2. Install the **Snapchat for WooCommerce** plugin from the WordPress.org repository or plugin zip file(but do not install WooCommerce).
3. Attempt to **Activate** the Snapchat for WooCommerce plugin.

**Scenario 2 – WooCommerce Installed and Active**

1. Install and activate the **WooCommerce** plugin.
2. Install the **Snapchat for WooCommerce** plugin (if not already installed).
3. Activate the Snapchat for WooCommerce plugin.



**Expected Result:**

* **Scenario 1:**

  * Activation should be blocked.
  * An admin notice/message should appear indicating that WooCommerce is required for Snapchat for WooCommerce to function. 

* **Scenario 2:**

  * Plugin should activate successfully without any errors.
  * Snapchat settings/options should appear under Marketing.

<img width="1672" height="311" alt="Screenshot 2025-08-12 at 5 29 56 PM" src="https://github.com/user-attachments/assets/aab69a3d-d0a3-40ee-8486-2913602d97a7" />


***

### Snapchat menu should appear under the Marketing tab. 

**Steps to Test:**

1. Activate the **Snapchat for WooCommerce** plugin.
2. Navigate to **WooCommerce > Marketing** in the left admin menu.

**Expected Result:**
A new menu item labelled **“Snapchat”** appears under **WooCommerce > Marketing**.

----


### Snapchat card should appear in the “Channels” section on the Marketing > Overview page with setup option

**Steps to Test:**


2. Ensure WooCommerce and the Snapchat for WooCommerce plugin are installed and activated.
3. Navigate to **Marketing > Overview** from the left admin menu.
4. Scroll to the **Channels** section.

**Expected Result:**

* The **“Snapchat”** is visible under the **Channels** section.
* The card includes a **button** to begin plugin setup 
* Clicking the button should redirect to the Snapchat for WooCommerce plugin onboarding/setup page screen.


<img width="958" height="347" alt="Screenshot 2025-08-12 at 6 06 51 PM" src="https://github.com/user-attachments/assets/821fa7f8-a612-4d14-8664-cbe4c2623015" />

----


### Clicking on “Snapchat” should open the “Set up your accounts” screen.

**Steps to Test:**

1. Go to **Dashboard > Marketing** in the WordPress admin dashboard.
2. Click on the **“Snapchat”** card under the **Channels** section, or click the **Snapchat** menu item under Marketing.

**Expected Result:**

* The user is redirected to the **“Set up your accounts”** screen.
* This screen provides step-by-step guidance for the merchant to complete the initial configuration, such as connecting a **WordPress.com account** and a **Snapchat** account.

<img width="1236" height="623" alt="Screenshot 2025-08-12 at 6 26 16 PM" src="https://github.com/user-attachments/assets/6ffd27cf-b9fa-4b01-b986-d4f99766764f" />

---



### WordPress.com connection in “Set up your accounts” screen should display a connected status with email after successful connection

**Preconditions:**

* WooCommerce and Snapchat for WooCommerce plugins are installed and activated.
* Snapchat for WooCommerce plugin is not yet fully configured.

**Steps to Test:**

1. Navigate to Marketing in the WordPress admin dashboard.
2. Click on the **Snapchat** tab Marketing.
3. On the **“Set up your accounts”** screen, locate the **WordPress.com** card.
4. Click the **Connect** button on the WordPress.com card.
5. Follow the authentication and authorization process to connect a WordPress.com account.

**Expected Result:**

* After successful connection, the WordPress.com card updates to show:

  * A **green checkmark** indicating the connection status.
  * The **connected WordPress.com account’s email address** displayed within the card.



<img width="1233" height="412" alt="Screenshot 2025-08-12 at 6 38 46 PM" src="https://github.com/user-attachments/assets/d3ea47e2-0559-47a5-92fe-6b4a74005506" />

---




### Snapchat account connection card in the “Set up your accounts” screen should display account details after successful connection

**Preconditions:**

* Snapchat for WooCommerce plugin is not yet fully configured.
* WordPress.com account is already connected.

**Steps to Test:**

1. Navigate to Marketing > Snapchat in the WordPress admin dashboard.
2. Click on the **Snapchat** tab.
3. On the **“Set up your accounts”** screen, locate the **Snapchat** card.
4. Click the **Connect** button on the Snapchat card.
5. Follow the authentication and authorization process to connect your Snapchat Business account.

**Expected Result:**

* After successful connection, the Snapchat Business card updates to show:

  * **Organization Name** linked to the connected Snapchat Business account.
  * **Ads Account** ID/name associated with the connected organization.
  * **Pixel ID** linked to the connected Snapchat Ads account.
  * A **green checkmark** indicating the connection status.


<img width="1158" height="628" alt="Screenshot 2025-08-12 at 6 51 46 PM" src="https://github.com/user-attachments/assets/a91d66b5-e172-4b65-b818-a815221282ff" />

---


### Option “Or, connect to a different Snapchat account” should disconnect the current account and allow connecting a new one.

**Preconditions:**


* WordPress.com account is connected.
* Snapchat Business account is already connected and displaying Organisation Name, Ads Account, and Pixel ID.

**Steps to Test:**


1. On the **“Set up your accounts”** screen, locate the **Snapchat Business** card showing the connected account details.
1. Click the **“Or, connect to a different Snapchat account”** option.
1. Follow the process to connect with a different Snapchat Business account.

**Expected Result:**

* The existing Snapchat Business account connection is **successfully disconnected**.
* The setup flow prompts the merchant to connect a **new Snapchat Business account**.
* Once the new connection is complete, the **Organization Name, Ads Account, and Pixel ID** update to reflect the newly connected account.

---



### Continue button should activate after connecting WordPress.com and Snapchat accounts, leading to success modal


**Steps to Test:**



1. On the **Set up your accounts** screen:

   * Connect the **WordPress.com** account and confirm the **green checkmark** appears with connected email.
   * Connect the **Snapchat Business** account and confirm the **green checkmark** appears with Organization Name, Ads Account, and Pixel ID.
2. Verify that the **Continue** button is now active.
3. Click the **Continue** button.

**Expected Result:**

* The **Continue** button is enabled only after both accounts (WordPress.com and Snapchat Business) show a connected status with green checkmarks.
* Clicking **Continue** navigates to the next screen.
* A modal appears stating **“You’ve successfully set up Snapchat for WooCommerce! 🎉”** confirming completion of the setup.


<img width="950" height="557" alt="Screenshot 2025-08-12 at 7 31 59 PM" src="https://github.com/user-attachments/assets/2d007f9c-4317-495f-9dbb-45f2217b9741" />


---

### Success modal should close when clicking 'X', the 'Close' button, or pressing the Escape key


**Steps to Test:**

1. When the success modal appears, click the **'X'** icon in the top corner of the modal.

   * Verify the modal closes.

2. Or click the **'Close'** button within the modal.

   * Verify the modal closes.

3. Or press the **Escape** key on the keyboard.

   * Verify the modal closes.

**Expected Result:**

* In all three cases (**'X' icon**, **'Close' button**, **Escape key**), the success modal closes and the user is returned to the main screen without breaking layout or losing expected state.

---



### Snapchat Catalog Item checkbox behaviour on Product Create and Edit screens


#### **Checkbox should be checked by default when creating a new product**

**Steps to Test:**

1. Go to **WordPress Admin → Products → Add New**.
2. Scroll to the **Product data > Snapchat**  section.
3. Observe the default state of the checkbox.

**Expected Result:**

* The Snapchat **Catalog Item** checkbox is **visible**.
* The checkbox is **checked by default**.

---

#### **Checkbox should be hidden when Snapchat plugin is disabled**

**Steps to Test:**

1. Go to **Plugins** in WordPress Admin.
2. **Deactivate** the **Snapchat for WooCommerce** plugin.
3. Go to **Products → Add New**.
4. Also check **Products → Edit** for any existing product.

**Expected Result:**

* The **Snapchat Catalog Item** checkbox is **not visible** on both the **Add New Product** and **Edit Product** screens.

---

#### **Merchant can uncheck the checkbox from Edit Product screen**

**Steps to Test:**

1. With Snapchat plugin active, create a new product (checkbox should be checked by default).
2. Save the product.
3. Go to **Products → Edit** for the same product.
4. **Uncheck** the **Snapchat Catalog Item** checkbox.
5. Save/Update the product.


**Expected Result:**

* The **Snapchat Catalog Item** checkbox remains **unchecked** after saving.
* No automatic re-check happens unless manually enabled again.


---





### Verify Catalog CSV generation functionalities. 

#### **Case-1: Trigger CSV export job after onboarding completion**

**Test Steps:**

1. Start the **Snapchat for WooCommerce** onboarding process.
2. Complete all onboarding steps until redirected to the `settings` page.
3. Check if the **Catalog CSV export job** is running.

**Expected Result:**

* On reaching the `settings` page, the **Catalog CSV export job** should start immediately.

---

#### **Case-2: Verify recurring job is scheduled after onboarding**

**Test Steps:**

1. Complete onboarding as in Case-1.
2. Go to **WooCommerce → Status → Scheduled Actions**
3. Search for the Catalog CSV `snapchat_for_woocommerce_recurring_catalog_export` recurring job.

**Expected Result:**

* A **recurring job** for Catalog CSV export should be scheduled with frequency **once daily**.

---

#### **Case-3: Recurring schedule is removed after plugin deactivation**

**Test Steps:**

1. Ensure onboarding is complete and the recurring job is visible in Action Scheduler.
2. Deactivate the **Snapchat for WooCommerce** plugin from **Plugins** page.
3. Check **WooCommerce → Status → Scheduled Actions** again.

**Expected Result:**

* The **recurring Catalog CSV job** `snapchat_for_woocommerce_recurring_catalog_export` should be removed from the schedule.

---

#### **Case-4: Recurring schedule is re-added after plugin reactivation (if onboarding complete)**

**Test Steps:**

1. Complete onboarding and ensure the recurring job is present.
2. Deactivate and then reactivate the **Snapchat for WooCommerce** plugin.
3. Check **WooCommerce → Status → Scheduled Actions**.

**Expected Result:**

* The **recurring Catalog CSV job** should be re-added with **once daily** frequency after activation, **only if** onboarding has already been completed.



---

#### **Case-5: Verify Snackbar Notice when no products exist and Generate CSV is pressed**

**Test Steps:**

1. Ensure there are **no published products** on the WooCommerce site.
2. Go to the **Snapchat for WooCommerce settings** page.
3. Locate and click the **Generate CSV** button.

**Expected Result:**

* A **Snackbar notice** should appear at the bottom of the screen (as shown in the reference image).
* The notice should clearly inform the user that there are **no products available** for CSV generation.
* No CSV generation process should start.

<img width="1419" height="891" alt="Screenshot 2025-08-13 at 4 09 36 PM" src="https://github.com/user-attachments/assets/41267089-177e-40b6-91e1-0a68b456358d" />


---


#### **Case-6: Generate CSV when products are available**

**Test Steps:**

1.  Ensure there is **at least one published product** in the WooCommerce store.
    
2.  Go to the **Snapchat for WooCommerce settings** page.
    
3.  Click the **Generate CSV** button.
    

**Expected Result:**

-   A message appears: **"We’re generating your CSV file… This may take a few seconds."**
    
-   The CSV generation process should start immediately.
    
-   No error or warning messages should be displayed.
    
-   Once completed, it should show a message like "Last exported on _Date_ & _Time_."


-----

#### **Case-7: Verify Product Catalogue sync in Snapchat Business Manager**

**Test Steps:**

1.  Log in to [Snapchat Business Manager](https://business.snapchat.com/) with the connected account.
    
2.  Navigate to **Catalogues** under the **Assets** section.
    
3.  Check the Catalogue name matches with store name.



**Expected Result:**

-   The product catalog should be visible and accessible in 'Your catalogues' list with ID, Status and owner.
    


<img width="1166" height="476" alt="Screenshot 2025-08-13 at 4 38 08 PM" src="https://github.com/user-attachments/assets/3ec98056-f844-456f-aab1-532cb54bf83a" />

<img width="1108" height="799" alt="Screenshot 2025-08-13 at 4 42 30 PM" src="https://github.com/user-attachments/assets/f2968a84-3f79-4846-bbd4-f8b184751ab8" />



---


### Verify Conversion Tracking for PURCHASE Event

**Test Steps:**

1.  **Conversion Tracking** setting is enabled in the plugin.
2.  Ensure a test customer account is available.
3.  Add a product to the cart and complete the checkout process to place an order.
    
4.  In WordPress Admin, go to **WooCommerce → Status → Scheduled Actions**.
    
5.  Search for the hook name: **`snapchat_for_woocommerce_send_conversion_event`**.
    
6.  Locate the action associated with the recent purchase.
    
7.  Inspect the event payload for the following parameters:
    
    -   **event_id**
        
    -   **event_name**
        
    -   **event_time**
        
    -   **action_source**
        
    -   **event_source_url**
        
    -   **user_data**
        
        -   **client_ip_address**
            
        -   **client_user_agent**
            
        -   **sc_cookie1**
            
    -   **custom_data**
        
        -   **currency**
            
        -   **value**
            
        -   **contents** (with **id**, **quantity**, **item_price**)
    
<img width="1469" height="755" alt="Screenshot 2025-08-13 at 6 30 32 PM" src="https://github.com/user-attachments/assets/9cccb53e-9c9f-4a85-a133-247811190148" />        

**Expected Result:**

-   The **`snapchat_for_woocommerce_send_conversion_event`** hook should be present in Action Scheduler logs for the recent purchase.
    
-   The **event_name** should be **`PURCHASE`**.
    
-   All listed parameters must be present and populated with valid values.
    
----------


###  Verify Conversion Tracking for ADD_CART Event

**Test Steps:**

1.  Open the WooCommerce store frontend in a browser.
    
2.  Visit a single product page.
    
3.  Click the **Add to Cart** button for the product.
    
4.  In WordPress Admin, go to **WooCommerce → Status → Scheduled Actions**.
    
5.  Search for the hook name: **`snapchat_for_woocommerce_send_conversion_event`**.
    
6.  Locate the action triggered for the recent **Add to Cart** action.
    
7.  Inspect the event payload for the following parameters:
    
    -   **event_id**
        
    -   **event_name** (should be `ADD_CART`)
        
    -   **event_time**
        
    -   **action_source**
        
    -   **event_source_url**
        
    -   **user_data**
        
        -   **client_ip_address**
            
        -   **client_user_agent**
            
        -   **sc_cookie1**
            
        -   **sc_click_id**
            
    -   **custom_data**
        
        -   **contents** (with **id** and **quantity**)
            

**Expected Result:**

-   The **`snapchat_for_woocommerce_send_conversion_event`** hook should be present in Action Scheduler logs for the recent Add to Cart action.
    
-   The **event_name** should be **`ADD_CART`**.
    
-   All listed parameters must be present and populated with correct values.
    

---


### Conversion events not sent when Conversion Tracking is disabled. 

<img width="1143" height="201" alt="Screenshot 2025-08-13 at 6 29 22 PM" src="https://github.com/user-attachments/assets/57d77571-d670-4c58-8cab-f5c1864f382f" />





**Test Steps:**

1. **Disable Conversion Tracking** in Snapchat for WooCommerce plugin settings.



**Expected Result:**

* No scheduled action with the `snapchat_for_woocommerce_send_conversion_event` hook should exist for the order.

---


### Verify Snapchat Pixel Tracking Events on WooCommerce Store

Step No. | Test Steps | Expected Result
-- | -- | --
1 | Open the store homepage. | Snap Pixel Helper should show PAGE_VIEW event fired.
2 | Navigate to any Single Product Page. | Snap Pixel Helper should show VIEW_CONTENT event fired with parameters:• price (Product price)• currency (Currency code)• item_ids (Product ID/identifier)
3 | Click Add to Cart for the product. | Snap Pixel Helper should show ADD_CART event fired with parameters:• item_ids• number_items• price• client_dedup_id
4 | Proceed to checkout and place an order successfully. | Snap Pixel Helper should show PURCHASE event fired with parameters:• price (Total order amount)• currency• transaction_id (Unique order ID)• item_ids (List of purchased product IDs)• item_category (Category of purchased items)• number_items (Quantity purchased)





