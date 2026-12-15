CSC211 Fall Semester HCI Final Project

Project Name: Hillside Cooks
Team: Yuting, Sheila, Diego
Role Description: Yuting & Sheila (Main UX designers of the app), Diego (Main App developer)


Description: 
At the University of Rochester, Hillside is one of the most accessible grocery options on campus, but students can’t easily check what items are available without visiting the market in person. Furthermore, Hillside’s small selection can limit meal variety, which can lead students to eat the same things repeatedly. Our goal is to design an app called Hillside Cooks, which aims to help University of Rochester students see what Hillside provides and make cooking with a smaller selection feel easier and more enjoyable. 

Solution:
Through the app, students could search or browse grocery items and quickly see whether something is in stock. They can also receive recipe suggestions based on what is available to them and other personal preferences (e.g., budget, time availability, food taste. Browse, share, review, and save recipes created by students using Hillside ingredients is also an option.

Design Implementation:
Prior to building our final app, we used Figma in order to design a working prototype and use for usability testing. Then we decided to create this application using the same outline from our design.

Coding Implementation:
Using Xcode, iOS integrated IDE, we decided to build our app with the systems available UI kits. Using Xcodes built in intelligence system, 

Technical Breakdown: 

Software/Tools:
- Swift
- SwiftUI
- Xcode
- JSON resources bundled with the app

Project Structure

- MyApp/ContentView.swift — app entry screen; presents RecipeHub
- MyApp/RecipeHub.swift — recipe, store, bookmarks, profile, filtering, and review UI and state
- MyApp/food_data.json — food catalog data
- MyApp/recipe_data.json — recipe metadata and instructions
- MyApp/Assets.xcassets/ — recipe, food, and UI image assets

MyApp launches ContentView, which presents RecipeHub. RecipeHub owns app-level state with SwiftUI @State, including the selected tab, search and filter values, bookmarks, posted recipes, and submitted reviews.

Child screens receive data and callbacks through view properties and @Binding. The app uses a custom bottom navigation bar and presents recipe details and forms as SwiftUI overlays.

Data Loading

The app loads JSON resources from the main bundle using Bundle.main.url(forResource:withExtension:) and decodes them with JSONDecoder.

Food catalog

food_data.json is keyed by item name. Each item includes:

- name
- price
- stock
- quantity
- img
- type

Decoded food records are mapped to StoreProduct models. Image filenames map to image sets in Assets.xcassets. Stock labels are calculated from stock and quantity: zero stock is “Out of Stock,” stock at or below 25% of quantity is “Low Stock,” and higher stock is “In Stock.”

recipe_data.json is keyed by recipe title. Recipe records include ratings, review counts, preparation and cooking times, details, kitchenware, ingredients, and instructions. The app maps recipe titles to internal IDs and asset names, then uses the resulting Recipe values in cards and detail screens.

Main Workflows

- Search and filter: Search and filter state is applied to the in-memory recipe collection before rendering results.
- Recipe details:Selecting a recipe opens its details, including ingredients, timing, kitchenware, steps, and reviews.
- Bookmarks:** Users can save recipes and create named lists during the app session.
- Post a recipe: The profile form accepts recipe fields and an optional image. On submission, a new Recipe is inserted into postedRecipes.
- Submit a review:Users select a rating and enter review details. The review is added to submittedReviews and appears on the recipe page and profile.

The app does not use a running database. Food and recipe data are read-only bundled JSON resources as this app is hypothetical if we were to work with Hillside on specific quantities of items at Hillside. Bookmarks, custom lists, posted recipes, and submitted reviews use SwiftUI state and reset when the app process restarts.

Running The App:

1. Open CSC211_RecipeHub in Xcode.
2. Select iPhone 18 Pro simulator destination
3. Build and run the MyApp scheme.

Our app does not have a profile picture.

All code is in 1 file due to having issues when connecting the states with other files. Next steps would have been to figure out how to successfully integrate a more modern app look such as the home page and connecting different UI screens through different files.

Resources Used:
- Figma's Plug In Design To Code (Inaccuracies with this so I had to manually revise code myself and integrate the states between screens)
- All images were downloaded from google
- Youtube tutorials to implement JSON files & other UI kits
- https://youtu.be/4Tb_7K3fLTA?si=Dt6vgb9EABmTBpVv (How to Parse Local Json Files using Swift (Xcode/2020)
- https://youtu.be/JopxV17YL9M?si=0AZOfdFRayZWb0f9 (How to use Figma's new Design To Code system)
- https://youtu.be/ayn9CdqbI_Y?si=VmSnyzCK_b-KotNm (Getting started with Swift UI with Xcode For Beginners)
- From CSC 214 - Mobile App development (ios) I also referenced ideas  using the Apple Swift Playground Book was also used to figure out what coding commands to integrate!







