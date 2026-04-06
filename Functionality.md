# Functionality

## User Roles

The system implements role-based access control to manage user permissions effectively.

### Admin
- Full control over all system features  
- Can manage users, quizzes, leaderboard data, and content  

**Login Credentials (Testing):**  
Username: varune  
Password: varune  

---

### Player
- Can take quizzes  
- View results and leaderboard rankings  
- Comment on blog posts  
- Submit quiz ideas  

**Login Credentials (Testing):**  
Username: player  
Password: player  

---

### Quiz Master
- Manages quiz content  
- Edits and updates quizzes  
- Reviews and removes flagged comments  

**Login Credentials (Testing):**  
Username: quizmaster_test  
Password: quizmaster  

---

## Quiz System

The quiz system is a core component of the platform and includes:

- Dynamic rendering of quiz questions  
- Multiple-choice answer selection  
- Instant score calculation upon submission  
- Feedback provided immediately after quiz completion  
- Difficulty-based categorization (Easy, Medium, Hard)  

---

## Filtering System

The platform supports dynamic filtering to improve usability:

- Quizzes can be filtered by:
  - Genre  
  - Difficulty level  

- Leaderboards can be filtered by:
  - Specific quiz  

Filtering is implemented using query parameters and structured data retrieval.

---

## Leaderboard System

The leaderboard tracks and displays user performance:

- Stores quiz results dynamically  
- Automatically updates rankings after each attempt  
- Displays top-performing users  
- Supports both global and quiz-specific rankings  

---

## Search and Navigation

- Users can search blog content and quizzes  
- Filtering and sorting options improve content discovery  
- Navigation menus and structured layouts enhance usability  

---

## Custom Implementation

Several custom features were developed to extend WordPress functionality:

### Custom Leaderboard Plugin
- Developed to manage ranking logic  
- Uses **WP_Query** to retrieve leaderboard data  
- Orders results based on performance metrics (e.g., percentage score)  
- Stores data using custom meta fields:
  - User ID  
  - Quiz ID  
  - Score  
  - Percentage  

---

### Filtering with Meta Queries
- Implemented using **GET parameters** and **meta queries**  
- Enables dynamic filtering of leaderboard results  
- Allows users to view rankings globally or per quiz  

---

### Shortcodes
- Used to render dynamic components such as:
  - Leaderboards  
  - Quiz lists  
- Allows reuse of functionality across multiple pages without modifying theme files  

---

### Custom Post Types
The system defines structured content using:

- Quizzes  
- Quiz Ideas  
- Leaderboard Entries  

This ensures clean data organization and scalability.

---

### Custom Taxonomy
- **Quiz Genre** is used to categorize quizzes  
- Supports filtering and structured browsing  

---

### Custom Page Templates
- Templates control how content is displayed  
- Use WordPress loops and conditional logic  
- Enable dynamic rendering of quizzes and blog content  

---

### Role Management
- Implemented using a role management plugin  
- Controls access to features such as:
  - Quiz creation  
  - Dashboard access  
  - Content moderation  

---

## Summary

The platform combines built-in WordPress functionality with custom-developed features to deliver a dynamic and interactive quiz system. It supports real-time feedback, competitive ranking, and user-generated content while maintaining structured data and scalable design.