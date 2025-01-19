# Release Notes
# Version 1.8.0 Release Notes

## New Features and Improvements

### Creator Shoutouts Enhancements

- **RedNote Creator Shoutouts**
  - **What Changed**: Added support for RedNote Creator Shoutouts. Users can now view RedNote creators along with their fan count.
  - **Reason**: To expand creator shoutouts to include RedNote creators.
  - **Impact**: RedNote creators are now featured above Instagram Shoutouts.
  - **How It Works**: The RedNote creator list displays creator names along with their fan count, and a verification checkmark appears next to their username.

- **Verification Checkmark**
  - **What Changed**: Added a custom verification checkmark for RedNote creators, displayed next to their username.
  - **Reason**: To provide a way to distinguish verified RedNote creators.
  - **Impact**: A custom verification checkmark (rednotecheck.png) is now visible next to the usernames of verified RedNote creators.
  - **How It Works**: The verification checkmark is added dynamically next to the username of each verified RedNote creator.

- **Instagram and YouTube Enhancements**
  - **What Changed**: Added follower count for Instagram and subscriber count for YouTube on the Creator Shoutouts page.
  - **Reason**: To display more detailed information about each creator.
  - **Impact**: Instagram follower counts and YouTube subscriber counts are now visible next to each creator's name.
  - **How It Works**: The follower and subscriber counts are fetched dynamically and displayed next to each respective platform's creator.

- **Profile Pictures**
  - **What Changed**: Added profile pictures for Instagram and YouTube creators on the Creator Shoutouts page.
  - **Reason**: To provide more visual appeal and identity for creators.
  - **Impact**: Creators' profile pictures now appear beside their names, adding a personal touch.
  - **How It Works**: Profile pictures are fetched from Instagram and YouTube API or provided by the user.

### General Enhancements

- **Improved Shoutouts Page Layout**
  - **What Changed**: Enhanced the layout of the Creator Shoutouts page to better organize content and display profile information.
  - **Reason**: To make the Creator Shoutouts page more organized and user-friendly.
  - **Impact**: The layout is now cleaner and more intuitive, with clear sections for each platform's shoutouts.
  - **How It Works**: Adjusted CSS and layout structure for improved content grouping and readability.
---
# Version 1.7.0 Release Notes

## New Features and Improvements

### AI-Based Security Enhancements

- **Screenshot Prevention (Blur Effect)**
  - **What Changed**: Implemented a mechanism that detects screenshot attempts and applies a blur effect across the entire page.
  - **Reason**: To prevent users from capturing sensitive or copyrighted content by taking screenshots.
  - **Impact**: Users attempting to take a screenshot will see the page blurred, effectively preventing them from saving an image of the content.
  - **How It Works**: When a screenshot is detected (using PrintScreen or certain touch gestures), the page is blurred for a set duration, preventing clear capture.

- **Prevent Media Saving (Images/Videos)**
  - **What Changed**: Disabled right-click, touch drag actions, and saved image/video behavior across all devices.
  - **Reason**: To stop users from saving images, videos, or any media content from your website.
  - **Impact**: Users will no longer be able to download or right-click on media files (images/videos) to save them.
  - **How It Works**: Disabling right-click interactions, touch gestures (such as long press on touch devices), and disabling drag functionality prevents users from saving or downloading media directly.

- **Text Copying and Selection Disabled**
  - **What Changed**: Disabled text selection, cutting, copying, and pasting functionality across the site.
  - **Reason**: To prevent users from copying and pasting your content elsewhere.
  - **Impact**: Content cannot be copied or selected, preserving its integrity and preventing unauthorized reuse.
  - **How It Works**: CSS and JavaScript prevent text from being selected, copied, or pasted, ensuring that the content remains protected.

- **Prevent Printing**
  - **What Changed**: Disabled the ability to print the page.
  - **Reason**: To prevent users from printing content directly from the website.
  - **Impact**: Users cannot print the page using print functions (Ctrl+P, right-click > Print).
  - **How It Works**: The print functionality is disabled via CSS and JavaScript, ensuring that users are unable to print the website's content.

- **Prevent Screenshot (Using PrintScreen Key)**
  - **What Changed**: Prevents users from using the PrintScreen or similar keys to take screenshots.
  - **Reason**: To ensure content protection even during screenshot attempts using keyboard shortcuts.
  - **Impact**: PrintScreen key presses and similar screenshot functions are disabled, protecting the website’s content.
  - **How It Works**: JavaScript listens for the PrintScreen key press and blocks its functionality.

- **Disable Right-Click Menu**
  - **What Changed**: Completely disabled the right-click menu functionality on the site.
  - **Reason**: To prevent users from accessing context menus and performing actions like saving images or copying content.
  - **Impact**: Right-clicking is disabled, stopping users from interacting with elements through the context menu.
  - **How It Works**: JavaScript intercepts right-click events and prevents the default behavior from occurring.

- **Disable Dragging Images**
  - **What Changed**: Disabled dragging of images to prevent users from saving them by dragging.
  - **Reason**: To ensure media content remains protected and cannot be dragged and dropped for downloading.
  - **Impact**: Users will not be able to drag images, preventing easy saving.
  - **How It Works**: JavaScript disables drag-and-drop functionality for all images across the site.

- **Prevent Media (Images/Videos) from Being Clicked**
  - **What Changed**: Blocked the ability to click on media files (images/videos).
  - **Reason**: To prevent users from interacting with media and downloading them via browser methods.
  - **Impact**: Media cannot be clicked to open in a larger view or saved.
  - **How It Works**: JavaScript disables click events on media files, preventing users from opening them in separate tabs or saving them.

### General Enhancements

- **Improved Mobile Compatibility**  
  - **What Changed**: Fixed scrolling issues on mobile devices.
  - **Reason**: To improve mobile browsing experience.
  - **Impact**: Users can now scroll freely on mobile devices without restrictions.
  - **How It Works**: Adjusted CSS and JavaScript to ensure the page remains scrollable across all mobile platforms.

- **Optimized Performance**  
  - **What Changed**: Enhanced the performance of AI features to ensure smoother interactions.
  - **Reason**: To reduce lag and ensure the security features work efficiently across all devices.
  - **Impact**: The page should load faster, and the AI features should run more seamlessly without noticeable delays.
  - **How It Works**: Optimized the JavaScript code, reducing unnecessary overhead and improving processing time for security features.

### Bug Fixes

- **Fixed Scroll Lock on Mobile**  
  - **What Changed**: Addressed the issue where scrolling was restricted on mobile devices.
  - **Reason**: To resolve scrolling issues that affected mobile users.
  - **Impact**: Users can now scroll through the page on mobile without any issues.
  - **How It Works**: Adjusted event listeners and removed conflicting styles to ensure proper scroll behavior on mobile devices.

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
