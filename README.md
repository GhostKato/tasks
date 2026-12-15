# Individual project: Tasks

## Description:

**Tasks** is a mobile application for personal task management, designed to make planning and organization simple, efficient, and visually clear.  
Users can register, create their own tasks, edit or delete them, bookmark important items, and customize the app’s appearance and behavior to fit their preferences.  
All user tasks are stored securely in `Firebase Firestore`, while global state is managed using `Redux Toolkit`.

![home](./readme-images/main.png)

## Features:

1. **User Interface & Navigation:**
   - Minimalistic and user-friendly design.
   - Intuitive navigation via bottom tab bar (`Home`, `All`, `Marked`) and right-hand Drawer menu.
   - Home screen widgets showing selected task categories (`Status`, `Priority`, `Dates`, `Categories`).

![tabBarScreens](./readme-images/tabBarScreens.png)

2. **Authentication:**
   - User registration and login via `Firebase Authentication` (`Email` & `Password`) with `Formik` and `Yup` validation.
   - Secure storage of user tasks in `Cloud Firestore`.
   - Automatic session recovery after app restart.

![auth](./readme-images/authentication.png)

3. **Task Management & Bookmarks:**
   - Create, edit, and delete tasks (with a confirmation modal) featuring detailed parameters:
     - **Title** & **Description**
     - **Status** (`Undone`, `In progress`, `Done`)
     - **Priority** (`Low`, `Medium`, `High` with color-coded indicators)
     - **Category** (`Work`, `Personal`, `Study`)
     - **Deadline** (native date and time picker)
   - Bookmark important tasks (`Marked`) for quick access on a dedicated tab.

![tasks](./readme-images/add-update-tasks.png)

4. **Task Details, Widgets & Filters:**
   - Dedicated task details screen displaying full task info, status, category, priority, and deadline.
   - Real-time search by task title and an advanced **filter system** (sort by date added, filter by status, priority, date — `Today`, `This week`, `Overdue` — or category).
   - Configurable Home screen widgets in the Drawer menu saved locally across sessions.

![filter](./readme-images/details-filters.png)

5. **Customization:**
   - Light and dark mode themes with smooth animated toggle.
   - Multi-language support (`English`, `Ukrainian`, `Polish`) with automatic device locale detection.
   - All theme, language, and widget preferences are persisted locally using `AsyncStorage`.

![settings](./readme-images/settings.png)

6. **Performance and UX:**
   - Custom animated **running dots loader** to visually indicate loading states.
   - Smooth animations and optimized performance even with large task lists.
   - Responsive interface adapted for various mobile screen sizes.

## Stages of Implementation:

1. **Interface Design:**

   - Creating screen layouts, choosing light/dark color palettes and `Montserrat` typography, building bottom tab navigation and the drawer menu.

2. **Functionality Development:**

   - Implementing task creation, editing, deletion, bookmarking, search, and multi-parameter filtering logic.
   - Integrating `Firebase Authentication` and `Cloud Firestore`.

3. **State Management & Localization:**

   - Setting up `Redux Toolkit` for managing tasks, filters, user sessions, themes, widgets, and `i18next` localization.

4. **Testing:**

   - Conducting tests to ensure app stability and smooth operation on `Android` and `iOS` devices.
   - Verifying persistence of data and settings via `AsyncStorage` after app restart.

5. **Release:**
   - Building a release `APK` and publishing the project on `GitHub`.

## Advantages of Using:

- Organized task management with status, priority, and category tracking.
- Flexible interface customization (Light/Dark themes, 3 languages, and configurable Home widgets).
- Convenient deadline control with `Today`, `This week`, and `Overdue` filters.
- Cloud data synchronization via `Firebase Firestore`.
- Smooth user experience with custom loading indicators and animations.

## Technologies Used:

1. **Languages:**

   - `TypeScript`
   - `JavaScript`

2. **Frameworks & Libraries:**

   - `React Native 0.81` & `React 19`
   - `Redux Toolkit` & `React Redux`
   - `React Navigation v7` (`Native Stack`, `Bottom Tabs`, `Drawer`)
   - `Formik` & `Yup`
   - `i18next` & `react-native-localize`
   - `React Native Reanimated` & `React Native Gesture Handler`
   - `React Native Modal`, `DateTimePicker`, `SVG`

3. **Backend / Database:**

   - `Firebase Authentication`
   - `Cloud Firestore`

4. **Local Storage:**

   - `AsyncStorage`

5. **Version Control:**

   - `Git` & `GitHub`

6. **Design & Responsiveness:**
   - `Flexbox`
   - `React Native StyleSheet`

---

**Tasks App** — a convenient and customizable mobile solution for managing your daily, study, and work-related tasks.  
It helps you stay organized, motivated, and productive every day.
