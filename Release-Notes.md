# Release Notes

### v1.7.0 - Initial Rollout

## New Feature: Random Fun Facts or Quotes
- **What Changed:**
  - A new section displaying random fun facts or motivational quotes has been added to the website. These change periodically or upon page load.
  
- **Reason:**
  - This feature was introduced to provide users with interesting and inspiring content, enhancing the overall user experience.
  
- **Impact:**
  - Users will now be greeted with a rotating selection of fun facts or quotes, making the website more engaging and dynamic.
  
- **How It Works:**
  - The content will rotate randomly or refresh each time the page is loaded. New facts or quotes will be added to keep the content fresh.

---

### v1.8.0 - Mid-Level Expansion

## New Feature: Easter Eggs / Hidden Features
- **What Changed:**
  - Hidden features or "Easter eggs" have been embedded throughout the website. These can be discovered by users through interaction, such as clicking specific elements or uncovering hidden links.
  
- **Reason:**
  - Easter eggs are a fun way to surprise and engage users, offering them unique, rewarding experiences on the website.
  
- **Impact:**
  - Users will enjoy exploring the site for these surprises, which can include hidden messages or fun interactions.
  
- **How It Works:**
  - Easter eggs are triggered by specific user actions or events on the site, such as clicking certain buttons or accessing specific hidden pages.

---

### v1.9.0 - User Engagement Expansion

## New Feature: Customizable Widgets
- **What Changed:**
  - Users can now customize certain sections of the website, such as the countdown, social media links, and shoutouts. They can move, resize, or hide widgets according to their preferences.
  
- **Reason:**
  - Customizable widgets allow users to tailor the layout and content to better suit their individual needs and preferences, creating a more personalized browsing experience.
  
- **Impact:**
  - Users will have the flexibility to adjust certain website elements, creating a dynamic and unique layout that suits their style.
  
- **How It Works:**
  - Users can interact with a settings interface to adjust the positioning, size, and visibility of the widgets. Preferences are saved locally, ensuring a consistent experience.

---

### v1.10.0 - Final Features Before Major Update

## New Feature: Randomized Theme Colors
- **What Changed:**
  - The website’s color scheme now features randomized themes that change each time the page is loaded.
  
- **Reason:**
  - This was introduced to add variety and surprise to the website’s appearance, enhancing the aesthetic and keeping the user experience fresh.
  
- **Impact:**
  - Each page visit will provide a new color scheme, preventing the website from feeling monotonous while keeping it visually appealing.
  
- **How It Works:**
  - The page loads with a random color palette selected from a pre-defined set of themes. This feature is automated and does not require user input.
---

Version 1.6.0 (January 6, 2025)
## **Bug Fix:** Dark Mode Default Issue

* **What Changed:** The bug that prevented Dark Mode from being set as the permanent, default theme for all users has been resolved. Previously, some users were still seeing Light Mode due to a coding error that caused the theme to revert sporadically.

* **Reason:** This fix ensures that Dark Mode is the only available theme, removing any issues caused by the unintended reappearance of Light Mode. Dark Mode provides a sleek and modern aesthetic, while reducing eye strain in low-light environments, which was the intended experience.

* **Impact:** All users will now consistently experience the website in Dark Mode. The theme is locked and will not change regardless of browser settings or user actions. This guarantees a unified appearance across all devices, and enhances the overall user experience, particularly in dim settings.

* **How It Works:** The Dark Mode theme has been hardcoded in the website’s core CSS and JavaScript files. The ability to switch to Light Mode has been entirely removed. Every user will now see the website in Dark Mode upon loading, with no option to toggle between themes.

## **New Feature:** Instagram Creator Shoutouts

* **What Changed:** A new section dedicated to Instagram Creator Shoutouts has been added to the website. This feature allows the website owner to manually select and display featured Instagram creators on the site.

* **Reason:** Instagram Creator Shoutouts were introduced to promote creators that the website owner wants to support. By showcasing these creators, the website provides additional exposure for their content and profiles, driving traffic and engagement to their Instagram pages.

* **Impact:** Visitors can now view featured Instagram creators with direct links to their profiles. This section helps boost the visibility of Instagram accounts curated by the website owner. Since shoutouts are added manually through GitHub, users cannot upload their own shoutouts—this ensures that only select, trusted creators are featured.

* **How It Works:** Each Instagram shoutout card includes:

   * **Profile Image:** Displayed prominently at the top.
   * **Username:** The Instagram username is shown below the profile picture, with a verification 
   check mark for verified accounts.
   * **Bio:** A brief description of the creator's bio as seen on Instagram.
   * **Follower Count:** Displays the current number of Instagram followers.
   * **Call-to-Action Button:** A button that links directly to the creator’s Instagram profile. All 
   shoutouts are manually coded by the website owner via GitHub, ensuring full control over which 
   creators are featured. Visitors cannot submit shoutouts themselves.

## **New Feature:** YouTube Creator Shoutouts
* **What Changed:** A YouTube Creator Shoutouts section was introduced, similar to the Instagram feature, which allows the website owner to feature specific YouTube creators and their channels.

* **Reason:** This feature was added to help promote selected YouTube creators by highlighting their content directly on the website. It serves as a way to support the creator community while also driving traffic to YouTube channels that the website owner deems worthy of promotion.

* **Impact:** Users can now discover featured YouTube creators directly from the website, with a seamless way to access their channels. This boosts exposure for creators and provides visitors with curated content recommendations. As with Instagram shoutouts, the website owner retains full control over which YouTube creators are displayed.

* **How It Works:** Each YouTube shoutout card features:

   * **Profile Image:** The YouTube channel profile picture.
   * **Channel Name:** Displayed prominently beneath the profile image.
   * **Channel Description:** A brief description of the channel's content.
   * **Subscriber Count:** Displays the creator’s current subscriber count.
   * **Call-to-Action Button:** A button that links directly to the creator’s YouTube channel. As 
   with Instagram shoutouts, YouTube creators are manually added through GitHub by the website owner, 
   preventing user submissions and ensuring only curated content is featured.

## **New Feature:** "Last Updated" Timestamp for Shoutouts
* **What Changed:** A "Last Updated" timestamp has been added to both the Instagram and YouTube Creator Shoutouts sections. This timestamp reflects when the shoutout details, such as follower or subscriber count, were last updated by the website owner.

* **Reason:** The "Last Updated" timestamp was added to provide transparency for users, indicating when the shoutout data was last refreshed. This ensures that users know when the most recent updates to follower and subscriber counts were made.

* **Impact:** Users can now see the exact date and time the shoutout information was last updated. This adds a layer of credibility and accuracy to the displayed data, assuring users that the information is current and reliable.

* **How It Works:** The "Last Updated" timestamp is displayed below each shoutout, showing the date and time in a 12-hour format (e.g., 03:30 PM). The timestamp adjusts based on the user’s local timezone, ensuring that it reflects the correct time for each visitor. Updates to the timestamp are manually controlled by the website owner, and it only changes when the owner updates shoutout data, such as follower/subscriber counts.

**General Enhancements and Fixes:**
* **CSS & JavaScript Optimizations:** Minor improvements were made to the CSS and JavaScript to optimize page loading times, ensuring a smoother user experience.

* **Security Patches:** Various security vulnerabilities were addressed in this update to enhance overall site security and protect user data.

## Version 1.5.1 (January 2, 2025)
**Dark Mode Permanency:**
* **What Changed:** Dark mode is now permanently enabled across the website. This means the website will always load in dark mode, and users will not be able to toggle to light mode.

* **Reason:** This change was made to create a consistent and modern user experience across all devices. Dark mode has become the default, offering a more aesthetically pleasing and less straining view in low-light conditions.

* **Impact:** Users no longer have the option to change between dark and light mode, as dark mode is now the only theme available. The website will always render in dark mode, making it easier to read and navigate, especially in dim environments.

**Last Updated Timestamp for TikTok Creator Shoutouts:**
* **What Changed:** A new "Last Updated" feature was added directly under the TikTok Creator Shoutouts section. The timestamp reflects when the follower count or relevant data for TikTok creators was last updated by the owner.

* **Reason:** The Last Updated timestamp was added to provide transparency to users. It informs them about the last time the owner updated the follower count or other key information on the site. This feature allows users to know exactly when data was refreshed and reassures them that the information provided is up to date.

* **How It Works:** The timestamp will be displayed in 12-hour format (e.g., 03:30 PM), and it will automatically adjust to the user's local timezone based on the device's timezone settings. The timestamp will not update automatically; it must be manually adjusted by the owner whenever they update the TikTok follower count or other relevant information.

* **Impact:** Users can now see when the data was last updated and know that it was manually refreshed by the owner. This ensures that the information is as accurate as possible without automatically changing every time the page reloads. This update is particularly useful for the TikTok Creator Shoutouts section, as it clarifies the timing of changes and enhances the overall user experience.

## Version 1.5.0 (January 2025)
- Added Wiki feature for better documentation.
- Improved mobile responsiveness for better user experience.
- Updated design for easier navigation.

## Version 1.4.0 (December 2024)
- Fixed issues with broken links on the homepage.
- Improved link preview display.

Stay up-to-date with the latest releases here!

[Back to Home](Home)
