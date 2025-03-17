# v1.14.0 Release Notes

## What Changed

### 1. Theme Consistency Updates Across Pages
- **Updated:** Complete visual overhaul of Home, Settings, and Merchandise pages
- **Reason:** To establish a consistent, professional design language across the entire website
- **Impact:** Users will experience a more cohesive and polished interface
- **How it works:**
  - Standardized component styling:
    - Border radius (16px for containers, 8px for elements)
    - Consistent shadow effects (0 8px 20px var(--shadow-color))
    - Left border accents (4px solid var(--accent-color))
    - Hover animations and transitions
  - Typography improvements:
    - Headers: Inter font family
    - Body text: Roboto font family
    - Standardized font sizes and weights
  - Layout standardization:
    - Consistent 15px gap between elements
    - 20px padding for containers
    - Uniform spacing metrics
  - Theme-consistent colors using CSS variables:
    - --content-bg for backgrounds
    - --text-color for text
    - --accent-color for highlights
    - --hover-color for interactions
    - --shadow-color for depth

### 2. DateTime Format Standardization
- **Updated:** Comprehensive datetime display standardization
- **Reason:** To eliminate timezone confusion and ensure consistent time representation
- **Impact:** Users will see uniform datetime information across all pages
- **How it works:**
  - Implemented UTC-based format:
    - YYYY: Four-digit year
    - MM: Two-digit month (01-12)
    - DD: Two-digit day (01-31)
    - HH: 24-hour format (00-23)
    - MM: Minutes (00-59)
    - SS: Seconds (00-59)
  - Added clear format labels
  - Updated display locations:
    - Page headers
    - User profiles
    - Activity logs
    - System information
    - Settings panels
    - Status indicators

### 3. Back to Top Button Enhancement
- **Updated:** Complete redesign and repositioning of the back-to-top button
- **Reason:** To improve accessibility and maintain theme consistency
- **Impact:** Users will have easier access to page navigation
- **How it works:**
  - Positioning:
    - Fixed position on left side
    - 20px from bottom
    - 20px from left edge
  - Visual updates:
    - Changed from circular to square with 8px border radius
    - Added 4px left border accent
    - Implemented theme-matched background colors
    - Added hover state animations
  - Technical improvements:
    - Z-index: 1000 for proper layering
    - Smooth transition effects
    - Enhanced visibility triggers
    - Improved touch targets for mobile
    - Added keyboard accessibility

### 4. Home Page Specific Updates
- **Updated:** Complete restructuring of home page elements
- **Reason:** To improve user experience and content organization
- **Impact:** Users will find information more easily and enjoy a more polished interface
- **How it works:**
  - Navigation improvements:
    - Enhanced header styling
    - Better button placement
    - Clearer section differentiation
  - Content organization:
    - Standardized card layouts
    - Improved spacing between sections
    - Better mobile responsiveness
    - Enhanced content hierarchy

### 5. Settings Page Enhancements
- **Updated:** Comprehensive settings page reorganization
- **Reason:** To improve settings accessibility and user control
- **Impact:** Users will find settings easier to locate and modify
- **How it works:**
  - Layout improvements:
    - New card-based design
    - Better category organization
    - Enhanced section headers
    - Improved form controls
  - Accessibility updates:
    - Better keyboard navigation
    - Enhanced screen reader support
    - Improved focus indicators
    - Clear section labeling

### 6. Merchandise Page Modernization
- **Updated:** Complete overhaul of the merchandise page
- **Reason:** To enhance shopping experience and product presentation
- **Impact:** Users will enjoy a more intuitive and visually appealing shopping interface
- **How it works:**
  - Product grid updates:
    - Enhanced card design
    - Improved image containers
    - Better product information layout
    - Sale and stock status indicators
  - Filter improvements:
    - Enhanced category organization
    - Better search functionality
    - Improved sort controls
    - More intuitive filter toggles

### 7. Cross-Browser and Device Compatibility
- **Updated:** Enhanced support across different platforms
- **Reason:** To ensure consistent experience regardless of device or browser
- **Impact:** Users will experience the same high-quality interface across all devices
- **How it works:**
  - Responsive design improvements:
    - Mobile-first approach
    - Tablet optimization
    - Desktop enhancements
    - Touch-friendly interfaces
  - Browser compatibility:
    - Chrome optimizations
    - Firefox compatibility
    - Safari improvements
    - Edge support

### 8. Performance Optimizations
- **Updated:** Various performance improvements
- **Reason:** To enhance site speed and responsiveness
- **Impact:** Users will experience faster loading times and smoother interactions
- **How it works:**
  - Code optimizations:
    - Reduced CSS complexity
    - Improved selector specificity
    - Enhanced animation performance
    - Better resource loading
  - Technical improvements:
    - Reduced layout shift
    - Optimized render timing
    - Enhanced transition effects
    - Improved memory usage
---

End of Release Notes

---

# Release Notes
# Release Notes for v1.13.1
**Date:** March 16, 2025

## What Changed:
In version v1.13.1, we’ve added the **Business Information** section, which includes the following features:

1. **Business Name:** Displays the name of the business.
2. **Contact Email:** A field showing the business contact email for inquiries.
3. **User’s Timezone:** Automatically detects and displays the user's local timezone.
4. **Business Hours:** The business hours are now displayed according to the user's local timezone, with default hours in **EDT (Eastern Daylight Time)**.
5. **Holiday & Special Hours:** Special hours and holiday settings are now available.
6. **Business Status:** The system shows whether the business is **Open** or **Closed** based on the current time and business hours.

### Reason for Addition:
This feature was added to enhance user experience by providing accurate business details, timezone-specific business hours, and easy access to contact information. It will help users know when the business is open and when it has special hours or holidays, based on their local timezone.

### How It Affects Users:
- **Timezone-based Business Hours:** The display of business hours is now adjusted to the user's local timezone, providing more relevant information without the need for manual conversions.
- **Holiday & Special Hours:** Users will see any special hours or holiday closings that apply to the business. This ensures users are informed of changes to regular operating hours.
- **Status:** Users will always know if the business is currently open or closed based on the system’s time calculation, which uses the user’s local time.

### Detailed Changes:
- The **Business Information** section now dynamically updates the **business hours** based on the user's timezone.
- If a user is in a timezone different from EDT, the displayed business hours will adjust automatically.
- A **status indicator** will show "Open" or "Closed" based on the current time relative to business hours.
- **Holidays and Special Hours** can now be set, and the website will display them accordingly, ensuring users are aware of any changes in business operations for a given day.

## Impact on the System:
- **Time Zone Sensitivity:** The user's time zone is now taken into account when displaying business hours, ensuring that business times are relevant to their location.
- **Dynamic Updates:** The status of the business (Open/Closed) updates in real-time, offering the user the most up-to-date information based on the current time and special hours.

---

End of Release Notes

---

# v1.13.0 Release Notes

## What Changed

### 1. Accessibility Updates: Toggle Button Focus Outline
- **Added:** A new option to toggle the blue focus outline that appears on buttons.
- **Reason:** To provide users with more control over the website's appearance for a cleaner look.
- **Impact:** Users can enable or disable the focus outline based on their preference, enhancing the visual experience.
- **How it works:** A toggle will be added under the Accessibility section of the Settings page, and the preference will be saved in localStorage or cookies to persist across sessions.

### 2. Merch Store Page Update: Modernized Layout & Mobile-Friendly Design
- **Updated:** The Merch Store page with a modern and mobile-responsive design.
- **Reason:** To improve the usability and visual appeal of the merch store, especially on mobile devices.
- **Impact:** Users will experience a cleaner, more organized layout when browsing products on both desktop and mobile.
- **How it works:** The page now features a title on the left with a home button on the right, a categories dropdown, and product containers with sale and stock status ribbons.

### 3. General Maintenance & Performance Updates
- **Improved:** Performance optimizations and minor bug fixes across the website.
- **Reason:** To enhance the overall user experience and ensure smooth operation.
- **Impact:** Users will notice faster loading times and a more stable browsing experience.
- **How it works:** Various backend optimizations and fixes were applied to resolve known issues and improve site performance.
---

End of Release Notes
---

# v1.12.0 Release Notes

## What Changed

### 1. Merch Store Added
- **Added:** A new settings page layout with sections for Appearance, Accessibility, and Danger Zone.
- **Reason:** to let others easily access my products.
- **Impact:** Users can more easily find products on the merch store.
- **How it works:** works with the html, css and js to display products into categories and sections

---

# v1.11.0 Release Notes

## What Changed

### 1. Settings Page Overhaul
- **Added:** A new settings page layout with sections for Appearance, Accessibility, and Danger Zone.
- **Reason:** To improve the organization and usability of the settings page.
- **Impact:** Users can more easily find and adjust settings related to appearance, accessibility.
- **How it works:** Settings are divided into clear sections with a modern design inspired by Apple's aesthetics.

### 2. Dark Mode Improvements
- **Improved:** Dark mode styling across the entire site for better readability and visual consistency.
- **Reason:** To enhance the dark mode experience and ensure consistency across all pages.
- **Impact:** Users will notice a more cohesive and visually appealing dark mode throughout the site.
- **How it works:** Adjustments were made to the color scheme, contrast, and element styling for dark mode.

### 3. Light/Dark Mode Toggle
- **Added:** An option to switch between light and dark modes on the settings page.
- **Reason:** To provide users with the flexibility to choose their preferred theme.
- **Impact:** Users can now toggle between light and dark modes according to their preference.
- **How it works:** The toggle switch allows users to seamlessly switch between light and dark modes.

### 4. Font Size Adjustment
- **Added:** An option to adjust the font size on the settings page under Accessibility.
- **Reason:** To provide users with the ability to customize text size for better readability.
- **Impact:** Users can now increase or decrease the font size according to their preference.
- **How it works:** Font size controls allow users to adjust the text size dynamically on the site.

### 5. Reset to Factory Settings
- **Added:** A Reset to Factory Settings option under the Danger Zone section on the settings page.
- **Reason:** To give users the ability to revert all settings to their default values easily.
- **Impact:** Users can reset their settings with a single click, restoring the default configuration.
- **How it works:** The reset button clears all customized settings and applies the default settings.

### 6. Countdown Timer Enhancements
- **Improved:** The countdown timer with better centering and alignment of numbers and labels.
- **Reason:** To improve the visual appeal and readability of the countdown timer, especially on mobile devices.
- **Impact:** Users will experience a more polished and user-friendly countdown timer.
- **How it works:** Adjustments were made to the CSS for better alignment and responsiveness.

### 7. Theme Consistency Across Sections
- **Changed:** All sections of the website were updated to match the existing theme, ensuring consistency in design elements like colors, buttons, and fonts.
- **Reason:** To create a more cohesive look and feel across the website.
- **Impact:** All sections, including the FAQ, event calendar, and modals, now reflect the unified website theme for a more polished user experience.
- **How it works:** The visual style for buttons, headers, modals, and other UI elements was updated to align with the site's established dark mode and aesthetic.

### 8. Responsive Design Improvements
- **Improved:** The website's design to ensure it fits well on all devices, including mobile, tablet, and desktop.
- **Reason:** To provide a seamless user experience across different screen sizes and devices.
- **Impact:** Users will experience a consistent and responsive design, making the website accessible and user-friendly on all devices.
- **How it works:** Adjustments were made to the CSS and layout to ensure the website is fully responsive.

### 9. Settings Page Access Button
- **Added:** A button in the top profile section to take users to the settings page.
- **Reason:** To provide quick and easy access to the settings page.
- **Impact:** Users can now navigate to the settings page directly from their profile.
- **How it works:** The button is located in the top profile section and redirects users to the settings page when clicked.

## Bugs Encountered

1. **Settings Save Confirmation**
   - **Issue:** There was no confirmation message when users saved their settings.
   - **Fix:** Added a confirmation message to notify users that their settings have been successfully saved.

2. **Dark Mode Toggle Persistence**
   - **Issue:** The dark mode setting was not persisting across sessions.
   - **Fix:** Ensured that the dark mode preference is saved and correctly applied when users return to the site.

3. **Font Size Adjustment on Mobile**
   - **Issue:** Font size adjustments were not applying correctly on mobile devices.
   - **Fix:** Improved the responsiveness of font size adjustments to work seamlessly across all devices.

---
# v1.10.1 Release Notes

## What Changed

### 1. Current Day Highlighting in Calendar
- **Added:** A feature to automatically highlight the current day in the calendar based on the user's local timezone.
- **Reason:** To improve user experience by providing a visual cue of the current date.
- **Impact:** Users can easily identify the current day in the calendar.
- **How it works:** The current day is highlighted with a distinct style, and the calendar updates based on the user’s timezone.

### 2. Enhanced Event Modal
- **Added:** Refined the design and functionality of the event modal for better interaction and presentation.
- **Reason:** To provide users with a cleaner and more accessible way to view event details.
- **Impact:** Users can now view event details in a more streamlined and visually appealing modal.
- **How it works:** The event modal has been styled with improved typography, contrast, and spacing for better readability.

### 3. Calendar Event Indicators
- **Improved:** The event indicators now appear more clearly on the calendar days, making it easier for users to spot dates with events.
- **Reason:** To ensure event indicators are more visible and easier to identify at a glance.
- **Impact:** Event indicators are now more distinct and noticeable, improving navigation.

### 4. Theme Consistency Across Sections
- **Changed:** All sections of the website were updated to match the existing theme, ensuring consistency in design elements like colors, buttons, and fonts.
- **Reason:** To create a more cohesive look and feel across the website.
- **Impact:** All sections, including the FAQ, event calendar, and modals, now reflect the unified website theme for a more polished user experience.
- **How it works:** The visual style for buttons, headers, modals, and other UI elements was updated to align with the site's established dark mode and aesthetic.

## Bugs Encountered

1. **Event Indicator Display Issue**
   - **Issue:** Event indicators were not always appearing on the correct days in the calendar.
   - **Fix:** Fixed the logic for adding event indicators to ensure they are placed correctly on the calendar days.

2. **Calendar Navigation Issue**
   - **Issue:** When navigating between months, the event modal sometimes failed to show events correctly.
   - **Fix:** Ensured that the event modal always displays the correct event when navigating between months.

3. **Mobile Display Issue**
   - **Issue:** The calendar layout wasn't fully responsive on smaller screens, causing misalignment of the day cells.
   - **Fix:** Adjustments were made to ensure the calendar layout is fully responsive across all screen sizes, especially on mobile.

---

# v1.10.0 Release Notes

## What Changed

### 1. FAQ Section
- **Added:** A dedicated FAQ section addressing common questions about the website, content, and technical details.
- **Reason:** To provide visitors with quick answers to frequently asked questions, reducing the need for direct support.
- **Impact:** Visitors can now find solutions to common questions without leaving the site.
- **How it works:** A static page with a list of questions and answers. Each answer expands when a question is clicked.

### 2. Event Calendar for Live Streams and Updates
- **Added:** A dynamic event calendar displaying important dates for live streams, events, and website updates. Includes details such as time, date, and links to the events.
- **Reason:** To keep users informed about upcoming events and ensure they are aware of key dates.
- **Impact:** Users have a clear overview of upcoming events and can plan accordingly.
- **How it works:** A calendar that dynamically loads events with details. Users can click on a date to view event information in a modal pop-up.

## Bugs Encountered

1. **Calendar Display Bug**
   - **Issue:** When the page reloads, users only see the navigation buttons (Previous/Next) and the days of the week, but the actual days and events are not displayed until users click on the Previous or Next buttons.
   - **Fix:** The initial calendar load was corrected so that the full calendar displays upon page load without user interaction.

2. **Mobile Responsiveness**
   - **Issue:** The days of the week were getting cut off on mobile devices.
   - **Fix:** Adjustments were made to ensure the entire calendar, including days of the week and events, fits correctly across all screen sizes.

3. **Text Blending in Event Modal**
   - **Issue:** Event details in the modal pop-up were difficult to read due to the text blending with the background.
   - **Fix:** Enhanced the styling of the event modal to improve readability by adjusting the text color and background contrast.
---
## Version 1.9.0 Release Notes

### Added

#### 1. **Current President Section**
   - **What Changed**: 
     - A new section has been added to the website that displays the current president of the United States. 
     - The section includes the president's name, birthdate, party affiliation (e.g., Republican or Democratic), the president's term in office, the current vice president (JD Vance), the president’s height, and an image.
   - **Reason**: 
     - The goal is to inform users about the current political figurehead in the U.S., providing essential political information directly on the website.
   - **Impact**: 
     - This update ensures users have easy access to key political information. It can be beneficial for users who want to stay up-to-date on the political environment.
   - **How It Works**: 
     - The section is static and manually updated. The content is coded in HTML and is displayed on the website with an image and text about the current president. In the current version, Donald J. Trump is shown, and his details are hardcoded into the website. This will be updated as needed.

#### 2. **Cookies Notification**
   - **What Changed**: 
     - A notification now appears on the bottom of the website informing users that cookies are in use on the site.
   - **Reason**: 
     - This feature was added to comply with international privacy laws and to inform users that cookies are being used to track activity and store data.
   - **Impact**: 
     - Users will now be properly informed about the cookies being used on the site, which is a necessary step for complying with data protection laws.
   - **How It Works**: 
     - The notification appears at the bottom of the page when users first visit the site. Users can click an "Accept" button to dismiss the notification. Once accepted, the message will not reappear unless the user clears their cookies.

#### 3. **Return to Top Button**
   - **What Changed**: 
     - A floating "Return to Top" button has been added to the page, allowing users to quickly scroll back to the top of long pages.
   - **Reason**: 
     - To improve the user experience, especially on pages with a lot of content. It provides a quick and easy way to navigate back to the top of the page.
   - **Impact**: 
     - This feature enhances usability by offering users an easy way to navigate long pages without manually scrolling. It ensures users can quickly move around the page and access any top-of-page content, such as navigation or important information.
   - **How It Works**: 
     - The button appears when the user scrolls down a certain amount of the page. When clicked, the page smoothly scrolls back to the top. The button disappears when the user is at the top of the page and reappears once they scroll down.

#### 4. **Live Weather Based on User's Location**
   - **What Changed**: 
     - The website now shows live weather data based on the user's location (detected via IP address or GPS).
   - **Reason**: 
     - To provide users with real-time, localized weather information directly on the website, ensuring users are informed about their current weather conditions.
   - **Impact**: 
     - Users are presented with weather data that is highly relevant to them, enhancing the website’s usefulness and engagement by providing real-time, localized content.
   - **How It Works**: 
     - The weather is fetched via a third-party weather API. The website detects the user’s location (using IP or GPS) and sends this information to the API, which returns the weather details. These details, such as temperature, humidity, and weather conditions (e.g., sunny, rainy), are displayed on the website.

#### 5. **Page Loading Animation**
   - **What Changed**: 
     - A loading animation was added to the website, which appears whenever a page is loading.
   - **Reason**: 
     - To improve the user experience by giving visual feedback during page loads, reassuring users that the website is actively loading.
   - **Impact**: 
     - The animation keeps users engaged and informed that the page is loading. It reduces the chance of users thinking the website is not responding or frozen.
   - **How It Works**: 
     - When the page starts loading, a spinner or other loading animation is displayed. Once the page content has fully loaded, the animation disappears.

### Removed

#### 1. **RedNote Creator Shoutout Section**
   - **What Changed**: 
     - The RedNote Creator Shoutout section was removed from the website.
   - **Reason**: 
     - This section was removed because it was no longer necessary or relevant to the overall purpose of the website. It was decided to streamline the content and remove features that were not adding significant value to the user experience.
   - **Impact**: 
     - The removal of the section simplifies the layout, reducing clutter and making the website easier to navigate. It helps focus on the most important content.
   - **How It Works**: 
     - The HTML, CSS, and JavaScript related to the RedNote Creator Shoutout section were deleted, effectively removing the section from the website. Any references to it in the code were also removed, ensuring it no longer exists on the site.

### General Enhancements

#### 1. **Smooth Return to Top Button Transition**
   - **What Changed**: 
     - The behavior of the "Return to Top" button was enhanced with smooth scrolling.
   - **Reason**: 
     - To improve the visual experience, a smooth scrolling effect was added when users click the button. This makes the transition less jarring and provides a more polished experience.
   - **Impact**: 
     - This enhancement makes the return-to-top interaction smoother and more visually appealing, improving overall user satisfaction.
   - **How It Works**: 
     - The page scrolls smoothly to the top rather than instantly jumping, thanks to the addition of a CSS transition property. The behavior was tested and tweaked to ensure a smooth user experience.

#### 2. **Smoother Page Refreshes Every Five Minutes**
   - **What Changed**: 
     - The page refresh process was optimized to ensure smoother transitions when the page automatically refreshes every five minutes.
   - **Reason**: 
     - Previous versions had noticeable delays and issues with page reloads. This optimization was done to make the page refresh less disruptive and to improve user experience during automatic refreshes.
   - **Impact**: 
     - Users will experience a more seamless and smooth transition when the page reloads, without the awkward delays or flashing that previously occurred.
   - **How It Works**: 
     - The JavaScript was updated to handle page refreshes more efficiently. The content loads faster, and any elements that are dynamically updated will do so more smoothly.

### Bug Fixes

#### 1. **Screen Flickering on Page Refresh**
   - **What Changed**: 
     - A bug that caused the screen to flicker white whenever the page was refreshed has been fixed.
   - **Reason**: 
     - The flickering issue created a poor user experience, especially for users visiting the site repeatedly or refreshing the page.
   - **Impact**: 
     - The fix ensures that the page refreshes without any noticeable flicker, creating a smoother experience for users.
   - **How It Works**: 
     - I updated the JavaScript to handle the page load in a more efficient manner, preventing any abrupt visual changes such as flickering during page refreshes.

#### 2. **Page Refresh Skipping Numbers**
   - **What Changed**: 
     - A bug where the page would skip numbers during refreshes was fixed, causing content to not display in order.
   - **Reason**: 
     - This bug was negatively affecting the smoothness of the page refresh and was distracting to users interacting with the page's dynamic content.
   - **Impact**: 
     - The page now reloads and displays all elements in the correct order, creating a smoother user experience.
   - **How It Works**: 
     - I optimized the JavaScript to ensure content loads sequentially and that dynamic content is properly ordered. The issue was traced back to the page refresh handling, which was fixed by adjusting the logic responsible for rendering dynamic elements.

---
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
