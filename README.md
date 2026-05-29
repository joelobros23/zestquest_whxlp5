# ZestQuest - WM3Y01S: Your Ultimate Culinary Journey Companion

## Table of Contents

*   [1. About the Project](#1-about-the-project)
    *   [1.1. Project Vision](#11-project-vision)
    *   [1.2. Why ZestQuest?](#12-why-zestquest)
    *   [1.3. The Story Behind WM3Y01S](#13-the-story-behind-wm3y01s)
*   [2. Key Features](#2-key-features)
    *   [2.1. Core Recipe Management](#21-core-recipe-management)
    *   [2.2. Intelligent Meal Planning](#22-intelligent-meal-planning)
    *   [2.3. Smart Pantry & Inventory Tracking](#23-smart-pantry--inventory-tracking)
    *   [2.4. Dynamic Shopping List Generation](#24-dynamic-shopping-list-generation)
    *   [2.5. Culinary Community & Social Sharing](#25-culinary-community--social-sharing)
    *   [2.6. Dietary & Allergy Filtration](#26-dietary--allergy-filtration)
    *   [2.7. Personalized Recommendations (AI-Powered)](#27-personalized-recommendations-ai-powered)
    *   [2.8. Robust User Experience](#28-robust-user-experience)
*   [3. Technology Stack](#3-technology-stack)
*   [4. Getting Started](#4-getting-started)
    *   [4.1. Prerequisites](#41-prerequisites)
    *   [4.2. Local Development Setup](#42-local-development-setup)
        *   [4.2.1. Clone the Repository](#421-clone-the-repository)
        *   [4.2.2. Install Ruby Dependencies](#422-install-ruby-dependencies)
        *   [4.2.3. Database Setup](#423-database-setup)
        *   [4.2.4. Environment Variables](#424-environment-variables)
        *   [4.2.5. Install JavaScript Dependencies](#425-install-javascript-dependencies)
        *   [4.2.6. Run the Application](#426-run-the-application)
    *   [4.3. Docker Development Setup (Recommended)](#43-docker-development-setup-recommended)
        *   [4.3.1. Install Docker & Docker Compose](#431-install-docker--docker-compose)
        *   [4.3.2. Build and Run Containers](#432-build-and-run-containers)
        *   [4.3.3. Initial Setup Commands](#433-initial-setup-commands)
        *   [4.3.4. Accessing Services](#434-accessing-services)
*   [5. Usage Guide](#5-usage-guide)
    *   [5.1. First-Time User Experience](#51-first-time-user-experience)
    *   [5.2. Exploring Recipes](#52-exploring-recipes)
    *   [5.3. Crafting Meal Plans](#53-crafting-meal-plans)
    *   [5.4. Managing Your Pantry](#54-managing-your-pantry)
*   [6. Running Tests](#6-running-tests)
*   [7. Project Structure](#7-project-structure)
*   [8. Database Schema Overview](#8-database-schema-overview)
*   [9. Deployment](#9-deployment)
*   [10. Contributing](#10-contributing)
    *   [10.1. How to Contribute](#101-how-to-contribute)
    *   [10.2. Contribution Guidelines](#102-contribution-guidelines)
    *   [10.3. Code of Conduct](#103-code-of-conduct)
*   [11. Future Enhancements & Roadmap](#11-future-enhancements--roadmap)
*   [12. License](#12-license)
*   [13. Contact & Support](#13-contact--support)
*   [14. Acknowledgements](#14-acknowledgements)

---

## 1. About the Project

Welcome to **ZestQuest - WM3Y01S**! This project is a comprehensive Ruby on Rails web application designed to revolutionize the way you manage recipes, plan meals, track ingredients, and connect with a passionate culinary community. ZestQuest aims to be your one-stop digital kitchen assistant, empowering you to explore new flavors, reduce food waste, and organize your cooking life with unprecedented ease and intelligence.

### 1.1. Project Vision

Our vision for ZestQuest is to cultivate a vibrant ecosystem where culinary enthusiasts of all skill levels can thrive. We envision a world where meal planning is no longer a chore but an inspiring journey, where forgotten ingredients are a relic of the past, and where sharing a delicious creation is as simple as a click. ZestQuest strives to foster creativity, promote healthy eating habits, and build a supportive community around the universal love for food.

### 1.2. Why ZestQuest?

In today's fast-paced world, managing a household's meals can be overwhelming. From countless recipes scattered across books, websites, and sticky notes, to the challenge of planning diverse and nutritious meals, and the constant struggle to keep track of pantry items – it's a lot to juggle. ZestQuest tackles these challenges head-on by providing:

*   **Centralized Recipe Management:** Bring all your recipes, personal creations, and favorites into one beautifully organized place.
*   **Intuitive Meal Planning:** Drag-and-drop interface for weekly or monthly meal schedules that adapt to your lifestyle.
*   **Smart Ingredient Tracking:** Know exactly what you have on hand and what you need, minimizing food waste and last-minute grocery runs.
*   **Community-Driven Inspiration:** Discover new recipes, connect with fellow foodies, and share your culinary triumphs.
*   **Personalized Experience:** Tailored recommendations based on your preferences, dietary needs, and cooking history.

### 1.3. The Story Behind WM3Y01S

"WM3Y01S" isn't just a random alphanumeric string; it's a playful nod to our project's core identity.
*   **W**orld **M**eals: Representing the global culinary reach and diverse recipes available.
*   **3 Y**ears: Signifying the potential for long-term growth and evolution of the platform.
*   **01S**: Standing for "One Solution" or "Our First Iteration" – a reminder that this is the beginning of a grand culinary adventure, providing a single, comprehensive solution to cooking challenges.

It's a unique identifier that gives our ZestQuest its distinct digital fingerprint!

## 2. Key Features

ZestQuest is packed with powerful features designed to make your culinary life simpler, smarter, and more enjoyable.

### 2.1. Core Recipe Management

*   **Create, Edit & Organize:** Effortlessly add your own recipes with detailed ingredients, step-by-step instructions, prep/cook times, and serving sizes. Edit existing ones with a user-friendly interface.
*   **Rich Media Support:** Upload multiple high-resolution images or even embed video links for your recipes.
*   **Tagging & Categorization:** Assign custom tags (e.g., "quick dinner," "vegetarian," "dessert," "holiday feast") and categories to easily filter and find recipes later.
*   **Private vs. Public Recipes:** Choose whether to keep your culinary masterpieces private or share them with the ZestQuest community.
*   **Version Control (Planned):** For personal recipes, track changes over time as you perfect your dishes.
*   **Recipe Import (URL Parsing):** Paste a URL from popular cooking sites, and ZestQuest will intelligently attempt to parse and import the recipe details, saving you time.
*   **Rating & Reviews:** Users can rate and review public recipes, helping others discover top-quality dishes and providing feedback to creators.

### 2.2. Intelligent Meal Planning

*   **Interactive Calendar View:** A beautiful and intuitive drag-and-drop calendar allows you to schedule meals for days, weeks, or even months in advance.
*   **Flexible Meal Slots:** Plan for breakfast, lunch, dinner, snacks, or custom meal types.
*   **Batch Planning:** Easily add the same recipe to multiple days or copy entire weeks of meals.
*   **Leftover Management:** Mark meals as having leftovers and automatically factor them into future plans to reduce waste.
*   **Dietary Goal Integration:** Set weekly dietary goals (e.g., "more veggies," "less red meat") and visualize your progress.

### 2.3. Smart Pantry & Inventory Tracking

*   **Ingredient Inventory:** Keep a detailed log of all ingredients you have on hand, including quantities, units, and expiration dates.
*   **Automatic Consumption:** When a recipe is cooked and marked complete in your meal plan, ZestQuest can automatically deduct the used ingredients from your pantry.
*   **Low Stock Alerts:** Receive notifications when an ingredient is running low, prompting you to add it to your shopping list.
*   **Expiration Reminders:** Get alerts for ingredients nearing their expiration date, helping you use them up before they spoil.
*   **Recipe Ingredient Matching:** See which recipes you can make with the ingredients currently in your pantry.

### 2.4. Dynamic Shopping List Generation

*   **Automated Lists:** Generate shopping lists based on your planned meals and current pantry inventory with a single click.
*   **Consolidated Ingredients:** ZestQuest intelligently combines duplicate ingredients and provides total quantities (e.g., if two recipes need 1 cup of milk each, the list will show "2 cups milk").
*   **Categorized Lists:** Organize shopping lists by grocery store aisles (produce, dairy, meat, dry goods, etc.) for efficient shopping.
*   **Manual Additions:** Easily add extra items not related to recipes (e.g., paper towels, cleaning supplies).
*   **Printable & Shareable:** Print your lists or share them digitally with family members or friends.

### 2.5. Culinary Community & Social Sharing

*   **User Profiles:** Create personalized profiles, showcase your public recipes, and share your culinary journey.
*   **Follow & Be Followed:** Connect with other ZestQuest users, follow your favorite cooks, and get updates on their new creations.
*   **Comments & Likes:** Engage with recipes through comments, questions, and appreciation (likes).
*   **Discussion Forums (Planned):** Dedicated spaces for culinary discussions, tips, tricks, and troubleshooting.
*   **Share to Social Media:** Easily share your ZestQuest recipes to external social platforms.

### 2.6. Dietary & Allergy Filtration

*   **Extensive Dietary Options:** Filter recipes by common dietary preferences such as Vegan, Vegetarian, Pescatarian, Keto, Paleo, Gluten-Free, Dairy-Free, Nut-Free, etc.
*   **Allergen Avoidance:** Mark your specific allergens, and ZestQuest will highlight or filter out recipes containing those ingredients.
*   **Custom Dietary Tags:** Create your own specific dietary tags for hyper-personalized filtering.

### 2.7. Personalized Recommendations (AI-Powered)

*   **Smart Recipe Discovery:** Leveraging machine learning, ZestQuest suggests new recipes based on your past cooking history, liked recipes, dietary preferences, and even what's currently in season.
*   **Ingredient-Based Suggestions:** Enter ingredients you want to use up, and ZestQuest will suggest relevant recipes.
*   **"Cook This Now" Feature:** Get instant suggestions for meals you can prepare right away using only ingredients currently available in your pantry.

### 2.8. Robust User Experience

*   **Responsive Design:** ZestQuest is optimized for seamless use across all devices – desktop, tablet, and mobile.
*   **Secure Authentication:** Secure user registration, login, and password management powered by industry best practices.
*   **Notifications:** Stay updated with notifications for new comments, followers, expiring ingredients, and upcoming meal prep reminders.
*   **Accessibility Features:** Designed with accessibility in mind, adhering to WCAG guidelines for a broad user base.

## 3. Technology Stack

ZestQuest is built on a modern, robust, and scalable technology stack, leveraging the power and flexibility of Ruby on Rails.

*   **Backend Framework:** [Ruby on Rails](https://rubyonrails.org/) (version 7.x)
    *   **Why Rails?** Rapid development, convention over configuration, vast ecosystem of gems, and strong community support enable us to build powerful features quickly and maintainably.
*   **Programming Language:** [Ruby](https://www.ruby-lang.org/en/) (version 3.x)
    *   **Why Ruby?** Its elegant syntax and focus on developer happiness make it a joy to work with.
*   **Database:** [PostgreSQL](https://www.postgresql.org/)
    *   **Why PostgreSQL?** A powerful, open-source object-relational database system known for its reliability, feature robustness, and performance.
*   **Caching & Background Jobs:** [Redis](https://redis.io/)
    *   **Why Redis?** An in-memory data structure store, used for efficient caching of frequently accessed data and as a message broker for background job processing.
*   **Background Processing:** [Sidekiq](https://sidekiq.org/)
    *   **Why Sidekiq?** Seamless integration with Rails and Redis for handling long-running tasks asynchronously (e.g., image processing, email notifications, complex recipe parsing) without blocking the user interface.
*   **Frontend Interactivity:** [Hotwire (Stimulus & Turbo)](https://hotwire.dev/)
    *   **Why Hotwire?** Allows us to build fast, reactive web applications with minimal JavaScript by sending HTML over the wire, keeping the Rails backend as the primary source of truth.
*   **Styling:** [Tailwind CSS](https://tailwindcss.com/)
    *   **Why Tailwind?** A utility-first CSS framework that enables rapid UI development with highly customizable and consistent designs directly within our HTML.
*   **Asset Management:** [Vite](https://vitejs.dev/)
    *   **Why Vite?** A next-generation frontend tooling that provides an incredibly fast development server and optimized build processes for JavaScript and CSS assets.
*   **Testing Framework:** [RSpec](https://rspec.info/) & [Factory Bot](https://github.com/thoughtbot/factory_bot)
    *   **Why RSpec?** A behavior-driven development (BDD) framework for Ruby that provides a clean, expressive syntax for writing tests. Factory Bot helps create test data effortlessly.
*   **Version Control:** [Git](https://git-scm.com/) & [GitHub](https://github.com/)
    *   **Why Git/GitHub?** Industry standard for collaborative development, enabling efficient code management, branching, and merging.
*   **Containerization (Optional):** [Docker](https://www.docker.com/) & [Docker Compose](https://docs.docker.com/compose/)
    *   **Why Docker?** Provides a consistent and isolated development environment, making setup easier and eliminating "it works on my machine" issues.

## 4. Getting Started

Follow these instructions to get a copy of ZestQuest up and running on your local machine for development and testing purposes.

### 4.1. Prerequisites

Before you begin, ensure you have the following installed on your system:

*   **Ruby:** Version 3.1.2 or newer (recommended to use a version manager like `rbenv` or `RVM`)
*   **Bundler:** `gem install bundler`
*   **PostgreSQL:** Version 14 or newer
*   **Node.js:** Version 16.x or newer (required by Vite for JavaScript bundling)
*   **Yarn:** `npm install --global yarn` (or use `npm` directly if preferred)
*   **Git:** For cloning the repository
*   **(Optional for Docker setup):** [Docker Desktop](https://www.docker.com/products/docker-desktop/)

### 4.2. Local Development Setup

This section outlines setting up the project directly on your machine. If you prefer a containerized environment, skip to [4.3. Docker Development Setup](#43-docker-development-setup-recommended).

#### 4.2.1. Clone the Repository

First, clone the ZestQuest repository to your local machine:

```bash
git clone https://github.com/your-username/zestquest-wm3y01s.git
cd zestquest-wm3y01s
```

#### 4.2.2. Install Ruby Dependencies

Install the required Ruby gems using Bundler:

```bash
bundle install
```

#### 4.2.3. Database Setup

Set up your PostgreSQL database. Make sure your PostgreSQL server is running.
Edit `config/database.yml` if your PostgreSQL user/password differs from the defaults.

```bash
rails db:create
rails db:migrate
rails db:seed # Optional: Populate with initial dummy data
```

#### 4.2.4. Environment Variables

Create a `.env` file in the project root based on `.env.example`. This file will hold sensitive configuration variables.

```bash
cp .env.example .env
```

Open `.env` and fill in necessary values. For local development, some values might be straightforward (e.g., `RAILS_MAX_THREADS=5`). You may need to generate a `SECRET_KEY_BASE` for Rails:

```bash
rake secret # Copy the output and paste it into .env
```

#### 4.2.5. Install JavaScript Dependencies

Install frontend dependencies using Yarn:

```bash
yarn install
```

#### 4.2.6. Run the Application

Start the Rails server and the Vite development server concurrently. You'll need two separate terminal windows for this.

**Terminal 1 (Rails Server):**

```bash
rails s
```

**Terminal 2 (Vite Development Server):**

```bash
bin/vite dev
```

Once both servers are running, open your web browser and navigate to `http://localhost:3000`. You should see the ZestQuest homepage!

### 4.3. Docker Development Setup (Recommended)

Using Docker provides a consistent, isolated development environment.

#### 4.3.1. Install Docker & Docker Compose

Ensure you have [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running on your system. Docker Compose is usually included with Docker Desktop.

#### 4.3.2. Build and Run Containers

From the project root, build the Docker images and start the services defined in `docker-compose.yml`:

```bash
docker compose build
docker compose up
```

The `docker compose up` command will start the Rails application server, PostgreSQL database, and Redis. It might take a few minutes the first time as it downloads base images and installs dependencies.

#### 4.3.3. Initial Setup Commands

Once the containers are running (you'll see logs scrolling), you'll need to run some initial setup commands inside the Rails container. Open a new terminal and execute:

```bash
# Create and migrate the database
docker compose exec web rails db:create
docker compose exec web rails db:migrate

# Optional: Seed the database with initial data
docker compose exec web rails db:seed

# Optional: Generate a SECRET_KEY_BASE and update .env
# You can generate it by running `docker compose exec web rails secret`
# Then update your local `.env` file (which is mounted into the container).
```

#### 4.3.4. Accessing Services

*   **ZestQuest Application:** Navigate to `http://localhost:3000` in your web browser.
*   **PostgreSQL:** Accessible on `localhost:5432` (if mapped in `docker-compose.yml`).
*   **Redis:** Accessible on `localhost:6379` (if mapped).

To stop the Docker containers:

```bash
docker compose down
```

To stop and remove all volumes (useful for a clean slate, but will delete database data):

```bash
docker compose down -v
```

## 5. Usage Guide

Once ZestQuest is running, here's a quick guide to help you get started on your culinary adventure.

### 5.1. First-Time User Experience

1.  **Register:** Click on "Sign Up" or "Register" and create a new account with your email and a secure password.
2.  **Login:** Use your credentials to log in.
3.  **Profile Setup:** Optionally, update your profile with a display name, avatar, and any dietary preferences or allergies you may have. This helps ZestQuest provide more personalized recommendations.

### 5.2. Exploring Recipes

1.  **Discover:** Navigate to the "Recipes" section to browse public recipes shared by the ZestQuest community.
2.  **Search & Filter:** Use the search bar to find recipes by name or ingredient. Apply filters for categories, tags, dietary preferences, cook time, and more.
3.  **View Recipe Details:** Click on any recipe to see full ingredients, step-by-step instructions, nutritional info (if available), and user reviews.
4.  **Add Your Own:** Click "Create New Recipe" to upload your personal culinary creations. Don't forget to add beautiful photos!
5.  **Save Favorites:** Found a recipe you love? Click the "Save" or "Favorite" button to add it to your personal collection.

### 5.3. Crafting Meal Plans

1.  **Access Planner:** Go to the "Meal Planner" section.
2.  **Drag & Drop:** Drag recipes from your saved collection or the public library directly onto the calendar for specific meal slots (breakfast, lunch, dinner).
3.  **Customize:** Adjust serving sizes for planned meals.
4.  **Generate Shopping List:** Once your week or month is planned, click "Generate Shopping List" to automatically create a consolidated list based on your pantry and planned meals.

### 5.4. Managing Your Pantry

1.  **Pantry View:** Visit the "My Pantry" section to see your current ingredient inventory.
2.  **Add Ingredients:** Manually add ingredients with quantities, units, and expiration dates.
3.  **Update Quantities:** Easily adjust quantities as you use ingredients.
4.  **Expiration Alerts:** Pay attention to alerts for ingredients that are about to expire to minimize waste.

## 6. Running Tests

ZestQuest comes with a comprehensive test suite to ensure reliability and maintainability. It utilizes RSpec for all forms of testing.

To run all tests:

```bash
bundle exec rspec
```

If you are using Docker, run:

```bash
docker compose exec web bundle exec rspec
```

We strive for high test coverage, including unit tests for models, request/feature tests for user interactions, and integration tests for complex workflows.

## 7. Project Structure

The ZestQuest project follows a standard Ruby on Rails directory structure, with a few additions for modern frontend tooling.

```
zestquest-wm3y01s/
├── app/                      # Application code (models, views, controllers, channels, jobs, etc.)
│   ├── assets/               # Frontend assets (images, stylesheets)
│   ├── channels/             # Action Cable channels
│   ├── controllers/          # Request handlers
│   ├── javascript/           # JavaScript files (Stimulus controllers, custom JS)
│   ├── jobs/                 # Active Job background tasks (Sidekiq workers)
│   ├── models/               # Database models and business logic
│   ├── views/                # ERB templates for rendering HTML
│   └── ...
├── bin/                      # Executable scripts (rails, rake, vite)
├── config/                   # Configuration files (routes, database, environment, initializers)
├── db/                       # Database schema, migrations, seeds
├── lib/                      # Custom libraries and modules
├── log/                      # Application logs
├── public/                   # Publicly accessible static files
├── spec/                     # RSpec test files
├── storage/                  # Active Storage files (uploads)
├── tmp/                      # Temporary files
├── vendor/                   # Third-party code (e.g., gems if vendored)
├── .env.example              # Example environment variables
├── Dockerfile                # Docker build instructions
├── docker-compose.yml        # Docker Compose configuration
├── Gemfile                   # Ruby gem dependencies
├── package.json              # Node.js/Yarn package dependencies
├── README.md                 # This file
├── vite.config.js            # Vite configuration
└── ...
```

## 8. Database Schema Overview

ZestQuest's database schema is designed for scalability and efficient retrieval of culinary data. Here's a high-level overview of key models and their relationships:

*   **`User`**: Manages user authentication, profiles, dietary preferences, and ownership of content.
    *   `has_many :recipes, :meal_plans, :pantries, :shopping_lists, :ratings, :comments`
*   **`Recipe`**: Stores all recipe details (name, instructions, prep time, images, tags).
    *   `belongs_to :user` (creator)
    *   `has_many :ingredients_recipes` (join table for recipe ingredients), `:ratings, :comments, :meal_plan_recipes`
*   **`Ingredient`**: Centralized list of all known ingredients.
    *   `has_many :ingredients_recipes, :pantry_items`
*   **`IngredientsRecipe`**: Join table linking `Recipe` and `Ingredient` with quantity and unit.
*   **`MealPlan`**: Represents a user's collection of planned meals for a period.
    *   `belongs_to :user`
    *   `has_many :meal_plan_recipes` (linking to specific recipes on specific days)
*   **`MealPlanRecipe`**: Join table linking `MealPlan` and `Recipe` for a specific date and meal type.
*   **`Pantry`**: A user's personal inventory of ingredients.
    *   `belongs_to :user`
    *   `has_many :pantry_items`
*   **`PantryItem`**: Represents a single ingredient item in a user's pantry (e.g., "3 cups of milk, expires 2024-12-31").
    *   `belongs_to :pantry, :ingredient`
*   **`ShoppingList`**: A user's generated or custom shopping list.
    *   `belongs_to :user`
    *   `has_many :shopping_list_items`
*   **`ShoppingListItem`**: Individual items on a shopping list.
    *   `belongs_to :shopping_list, :ingredient`
*   **`Tag`**: Categorizes recipes (e.g., "vegan", "quick", "dessert").
    *   `has_and_belongs_to_many :recipes`
*   **`Rating`**: User ratings for recipes.
    *   `belongs_to :user, :recipe`
*   **`Comment`**: User comments on recipes.
    *   `belongs_to :user, :recipe`

## 9. Deployment

ZestQuest is designed to be easily deployable to various cloud platforms that support Ruby on Rails applications. While specific instructions are beyond the scope of this README, common deployment targets include:

*   **Heroku:** A popular platform-as-a-service (PaaS) for quick and easy Rails deployments.
*   **DigitalOcean:** Offers flexible virtual private servers (Droplets) for more control.
*   **AWS (Amazon Web Services):** Utilize services like EC2, RDS (PostgreSQL), and Elastic Beanstalk for scalable enterprise-level deployments.
*   **Render:** A modern cloud platform offering similar ease of use to Heroku but often with more advanced features and competitive pricing.

Key considerations for deployment include:
*   **Environment Variables:** Ensuring all necessary environment variables are securely configured.
*   **Database:** Setting up a production-ready PostgreSQL instance.
*   **Asset Precompilation:** Running `RAILS_ENV=production bundle exec rails assets:precompile`.
*   **Background Jobs:** Configuring Sidekiq to run as a separate process or worker.
*   **SSL/TLS:** Enabling HTTPS for secure communication.

## 10. Contributing

We warmly welcome contributions to ZestQuest - WM3Y01S! Whether it's reporting bugs, suggesting new features, improving documentation, or submitting code, your input helps make ZestQuest better for everyone.

### 10.1. How to Contribute

1.  **Fork the Repository:** Start by forking the [ZestQuest repository](https://github.com/your-username/zestquest-wm3y01s) on GitHub to your personal account.
2.  **Create a Feature Branch:** Choose a descriptive name for your branch (e.g., `feature/add-recipe-import`, `fix/login-bug`).
    ```bash
    git checkout -b feature/your-feature-name
    ```
3.  **Make Your Changes:** Implement your feature or bug fix. Ensure your code adheres to the project's coding style and conventions.
4.  **Write Tests:** For any new features or bug fixes, write corresponding tests using RSpec to ensure functionality and prevent regressions.
5.  **Run Tests:** Make sure all existing tests (and your new ones) pass.
    ```bash
    bundle exec rspec
    ```
6.  **Update Documentation:** If your changes affect existing features or add new ones, update the relevant documentation (e.g., this `README.md` or any internal guides).
7.  **Commit Your Changes:** Write clear, concise, and descriptive commit messages.
    ```bash
    git commit -m "feat: Add recipe import from URL parser"
    ```
    (We recommend conventional commit messages if possible.)
8.  **Push to Your Fork:** Push your branch to your forked repository on GitHub.
    ```bash
    git push origin feature/your-feature-name
    ```
9.  **Open a Pull Request (PR):**
    *   Go to the original ZestQuest repository on GitHub.
    *   You should see a prompt to create a new pull request from your recently pushed branch.
    *   Provide a detailed description of your changes, why they are necessary, and any potential impacts.
    *   Reference any related issues (e.g., `Closes #123`, `Fixes #456`).

### 10.2. Contribution Guidelines

*   **Code Style:** Adhere to the [Ruby Style Guide](https://rubystyle.guide/) and any existing project-specific ESLint/Prettier configurations for JavaScript/CSS.
*   **Test Coverage:** Aim for good test coverage for new features and bug fixes.
*   **Branch Naming:** Use `feature/`, `fix/`, `docs/`, `chore/` prefixes for branches.
*   **Issue Tracking:** If you're working on an existing issue, please comment on it to indicate you're taking it on.
*   **Keep it Small:** Try to break down large features into smaller, manageable pull requests.

### 10.3. Code of Conduct

ZestQuest - WM3Y01S is committed to fostering an open and welcoming environment. We expect all contributors to adhere to our [Code of Conduct](CODE_OF_CONDUCT.md) (or a standard one like the [Contributor Covenant](https://www.contributor-covenant.org/)). Please treat everyone with respect and professionalism.

## 11. Future Enhancements & Roadmap

The journey of ZestQuest is just beginning! We have an exciting roadmap of features and improvements planned to continually enhance your culinary experience.

**Short-Term Goals (Next 3-6 months):**

*   **Advanced Recipe Import:** Improve URL parsing for a wider range of websites and allow importing from PDF/text files.
*   **Voice Command Integration:** Enable hands-free navigation and interaction with recipes during cooking.
*   **Nutritional Analysis:** Integrate with a nutritional database to provide detailed nutritional information for recipes.
*   **Printer-Friendly Views:** Optimized layouts for printing recipes and shopping lists.
*   **User Analytics & Insights:** Provide users with insights into their cooking habits, popular recipes, and dietary trends.
*   **Enhanced Search:** Implement fuzzy search and more intelligent search capabilities.

**Mid-Term Goals (Next 6-18 months):**

*   **Mobile App Development:** Native iOS and Android applications for a seamless mobile experience.
*   **Integration with Smart Kitchen Appliances:** API integrations with smart scales, ovens, or other kitchen gadgets.
*   **Advanced AI Meal Planning:** More sophisticated AI to suggest meals based on dietary goals, budget, available time, and even local sales.
*   **Grocery Delivery Integration:** Directly add items from your shopping list to popular online grocery delivery services.
*   **Cooking Mode:** A distraction-free, step-by-step cooking interface with timers and progress tracking.
*   **Recipe Collections/Cookbooks:** Allow users to compile and share themed recipe collections.

**Long-Term Vision (18+ months):**

*   **Multi-User Household Accounts:** Share pantries, meal plans, and shopping lists within a family account.
*   **Localized Content:** Support for multiple languages, regional ingredients, and culinary traditions.
*   **Ingredient Substitution Engine:** Intelligent suggestions for ingredient substitutions based on dietary needs or availability.
*   **Video Recipe Support:** Fully integrated video uploading and playback for recipes.
*   **Community Challenges & Events:** Foster engagement through cooking challenges and virtual culinary events.

## 12. License

ZestQuest - WM3Y01S is released under the [MIT License](LICENSE.md).

Feel free to use, modify, and distribute the software, provided you include the original copyright and license notice in any copy of the software.

## 13. Contact & Support

We'd love to hear from you! If you have any questions, feedback, or need support, please reach out.

*   **Report Bugs / Feature Requests:** Please open an issue on our [GitHub Issue Tracker](https://github.com/your-username/zestquest-wm3y01s/issues).
*   **General Inquiries:** Email us at [support@zestquest.com](mailto:support@zestquest.com).
*   **Follow Us:** Stay updated on development and new features by following our (hypothetical) social media channels:
    *   Twitter: [@ZestQuestApp](https://twitter.com/ZestQuestApp)
    *   Instagram: [@zestquestofficial](https://instagram.com/zestquestofficial)

## 14. Acknowledgements

We extend our sincere gratitude to the open-source community and the creators of the incredible tools and libraries that made ZestQuest - WM3Y01S possible:

*   The entire Ruby on Rails core team and community.
*   The developers of PostgreSQL, Redis, Sidekiq, Hotwire, Tailwind CSS, Vite, and RSpec.
*   Countless gem developers whose contributions power various functionalities.
*   Our early testers and contributors for their invaluable feedback.

Thank you for embarking on this ZestQuest with us! Happy Cooking!