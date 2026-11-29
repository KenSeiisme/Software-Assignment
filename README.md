# Kiyo Recipe Organizer

A desktop GUI recipe management application built with Python (`tkinter` and `ttk`) for browsing curated dishes, scaling ingredient portions, and managing personal recipes.

---

## User Manual

### 1. Getting Started (Launch, Registration, and Sign In)

1. **Launching the Application:**
   * Ensure `Kiyo_Recipe_Organizer.py`, `recipe.py`, `user.txt`, `my_recipe.txt`, `assets/`, and `images/` are placed in the same project directory.
   * Run `Kiyo_Recipe_Organizer.py` to open the **Home** window displaying the Kiyo logo, **Register** button, and **Sign in** button.
   * To close the application at any time, click the window close button (`X`).

2. **Creating an Account:**
   * Click **Register** on the Home page to open the **Registration Center**.
   * Enter a **Username** containing only letters and numbers (no spaces or special characters).
   * Enter a **Password** of at least 5 alphanumeric characters.
   * Click **Confirm**. A `"Registration Successful"` dialog appears and returns you to the Home page.

3. **Signing In:**
   * Click **Sign in** on the Home page to open the **Login Center**.
   * Enter your registered username and password, then click **Confirm** to enter the main **Kiyo Recipe** catalog.

---

### 2. Browsing, Searching, and Filtering Recipes

1. **Browsing the Catalog:**
   * On the main **Kiyo Recipe** page, all built-in recipes and user-submitted recipes are displayed in a 5-column scrollable grid. Use the right-hand scrollbar or your mouse wheel to browse dishes.

2. **Keyword Search:**
   * Type a recipe name (e.g., `"Steak"`), category (e.g., `"Japanese"` or `"User Created"`), tag (e.g., `"spicy"`), or creator username into the **Search** input box on the left panel, then click the magnifying glass search button.

3. **Category Dropdown Filter & Reset:**
   * Click the category dropdown list below the search box and select a category (e.g., `Beverage`, `Chinese`, `Dessert`, `Indian`, `Italian`, `Japanese`, `Korean`, `Malay`, `User Created`, or `Western`).
   * The search bar automatically populates and filters the displayed cards. Click the **Clear** button next to the search button at any time to empty the search box and restore all recipes.

---

### 3. Viewing Recipe Details and Customizing Ingredient Portions

1. **Viewing Details:**
   * Click any recipe card image on the main page to open its dedicated detail view showing the dish photo, category, author (for user-created recipes), full ingredient list, and step-by-step preparation instructions.
   * Click **Back** at the top-left to return to the catalog.

2. **Customizing Ingredient Quantities (Built-in Recipes):**
   * On a built-in recipe detail page, click the **Customize** button below the category label.
   * In the **Customize Recipe** popup window, choose an ingredient from the **Select an ingredient** dropdown.
   * Type the numeric quantity you currently have in the **Enter amount you have** field (e.g., `500`).
   * Click **Calculate**. The scaled quantities for every measured ingredient in the recipe appear below.

---

### 4. Managing User Profile, Password, and Personal Recipes (Create, Edit, and Delete)

1. **Accessing Your Profile & Changing Password:**
   * Click the **Profile** button on the left sidebar of the main page (or select **Operations -> Profile** from the menu bar) to view your **User Center**.
   * From here, click **View My Recipes** to manage your personal recipes, or click **Change Password** to open the password update screen, enter your **Current Password**, **New Password** (at least 5 alphanumeric characters), and **Confirm New Password**, and click **Confirm**.

2. **Creating a New Recipe:**
   * Click **Create Recipe** (from **My Recipe** or **Operations -> Create Recipe**).
   * Click **Choose Photo** and select a `.png` or `.gif` image from your computer; the system automatically crops and previews it.
   * Fill in **Recipe Name**, **Ingredients**, and **Instructions** (all fields are mandatory).
   * Click **Save Recipe** to store the recipe and publish it to both your personal list and the main catalog.

3. **Editing an Existing Recipe:**
   * In **My Recipe**, click **Edit** on the desired recipe card (or select **Operations -> Edit Recipe** from the menu bar to open **My Recipe** and choose a recipe to edit).
   * Modify the photo, name, ingredients, or instructions, and click **Save Recipe** to save changes.

4. **Deleting a Recipe:**
   * In **My Recipe**, click the red **Delete** button on the recipe card and confirm in the dialog prompt. The recipe and its uploaded image are permanently removed.

5. **Logging Out:**
   * From the main catalog page, open the top menu bar and select **Operations -> Log out** to end your session and return to the Home screen.