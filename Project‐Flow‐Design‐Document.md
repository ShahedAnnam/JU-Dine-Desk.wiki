# JU-Dine-Desk: Project Flow Design Document

---

## 1. Team and Title Details

**Project Title:** JU-Dine-Desk  
**Team Members:**
- [Emon Hossain Pallas] – 378
- [Shahed Annam] – 381
- [Mursalin Sarkar Nayeem] –  388
- [Sourav Ahmed] – 389

---

## 2. Overview of the Project

**Description:**  
JU-Dine-Desk is a smart digital dining assistant designed for Jahangirnagar University (JU) that allows students, staff, and faculty to view dining menus, reserve meals, submit feedback, and receive notifications through a clean and accessible interface.
[[Assets/Image/university_canteen.jpg]]
ok
welcome
**Target Platform:**  
- Web Application  
- Android Mobile Application

**Visual Style:**  
- Minimalist and modern UI  
- University color palette (green, white, yellow)  
- Custom icons and food illustrations

**Audio Style:**  
- Light notification sounds  
- Button clicks and feedback tones  
- Optional calming background music on home screen

---

## 3. Project Flow Screens and Flow
**Flow Example:**  
`Splash → Main Menu → Login → Dashboard → (navigate to any feature screen) → Logout`
 
 [[Assets/Image/flowscreen.jpg]]

 
## 4. User Interface

### Splash Screen
- **Visuals:** JU logo animation  
- **Sound:** Short intro music  

### Main Menu
- **Buttons:** Start Game, Continue, Options, Exit  
- **Sound:** Button click sound  

### Dashboard
- **Widgets:** Budget, Student Count, Food Stock, Today's Menu  
- **Visuals:** Animated background of JU dining area  

### Meal Planning Screen
- **UI Elements:** Meal slots, drag-and-drop ingredients, cost calculator  
- **Sound:** Success ding when meal is set  

### Student Feedback
- **UI:** Pie chart and ratings  
- **Sound:** Notification tone for new feedback  
 
 [[Assets/Image/UserInterface.jpg]]


---

## 5. Usage

### Login
- **Mechanic:** Authenticates player via Google or local storage  
- **Event:** Loads saved data; shows dashboard  

### Meal Planning
- **Flow:** Select meals → Check budget → Confirm → Update stock  
- **Rule:** Cannot exceed daily budget or use unavailable ingredients  

### Checkout (Game Cycle End of Day)
- **Mechanic:** Calculates student satisfaction and expenses  
- **Event:** Updates performance stats and unlocks upgrades  

### Staff Management
- **Flow:** View staff → Hire/fire → Assign tasks  
- **Rule:** Each task requires specific skills and shifts  

---

## 6. Assets

### Images:
- JU Campus background  
- Dining Hall interior  
- Food icons (rice, chicken, dal, vegetables, etc.)  
- Staff avatars (chef, cleaner, manager)  
- UI elements (buttons, sliders, charts)  
- Notification icons  

### Sounds:
- Background cafeteria music  
- Button click sound  
- Notification ping  
- Chopping/cooking sounds  
- Student chatter ambience  
- Game Over / Victory jingle  