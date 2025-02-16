## **Sprint 2: User Profile & Basic Matchmaking**  
**Objective:** Implement user profiles, matchmaking logic, and essential filtering features to prepare for user interactions.  

### **1. User Profile Implementation**  
#### **1.1 Database Schema Update (Backend)**  
- Create a `users` table (if not already done) with fields:  
  - `id` (UUID or auto-incremented)  
  - `name` (String)  
  - `age` (Integer - calculated from `dob`)  
  - `dob` (Date)  
  - `gender` (Enum: Male, Female, Non-binary, etc.)  
  - `profile_picture` (URL to stored image)  
  - `bio` (Text, limited to 250-500 characters)  
  - `interests` (Array or JSON field storing user-selected interests)  
  - `created_at` / `updated_at` (Timestamps)  

#### **1.2 Profile Setup (Frontend & API Integration)**  
- **Profile Creation Flow:**  
  - After login/signup, guide users through setting up their profile.  
  - Allow users to upload a profile picture (use AWS S3, Firebase Storage, or Cloudinary).  
  - Interests selection (use predefined categories or free text).  

- **Profile Editing:**  
  - Implement an editable profile page.  
  - Allow users to update bio, profile picture, and interests.  

#### **1.3 Dummy Data for Testing**  
- Populate the database with **dummy men and women profiles** for testing.  
- Generate test data using scripts or tools like Faker.js (for Node.js) or Faker (for Python).  

---

### **2. User Matchmaking System (Basic Algorithm)**  
#### **2.1 Matching Criteria & Logic**  
- Implement a **basic matchmaking algorithm** considering:  
  - **Gender preference** (e.g., Male looking for Female, etc.)  
  - **Age range preference**  
  - **Common interests** (bonus ranking factor)  
  - **Location-based filtering** (optional for now, can be enhanced later with geolocation)  

- Use a **SQL query or NoSQL aggregation** to retrieve potential matches efficiently.  
- Implement **randomized ordering** to provide diverse matches.  

#### **2.2 Backend API for Matching**  
- Create an endpoint:  
  ```
  GET /matches?user_id=123&age_range=20-30&gender=female
  ```  
  - Returns a list of user profiles matching criteria.  

- Store matched users in a **cache or database** to prevent showing duplicates.  

#### **2.3 Frontend: Matching UI**  
- Display **swipe-based UI (Tinder-like)** or a simple **list/grid view**.  
- Implement **like/pass actions** (store interactions).  
- Save **liked users** in a database for future reference.  

---

### **3. Filters & Sorting**  
#### **3.1 Filtering Options**  
- **Basic Filters:**  
  - Age range slider  
  - Gender filter  
  - Interests filter (Show users with at least one common interest)  
  - Distance filter (optional if location is implemented)  

- **Backend Filtering Query:**  
  ```
  SELECT * FROM users 
  WHERE gender = 'female' 
  AND age BETWEEN 22 AND 30 
  AND interests @> ARRAY['Music', 'Travel'];
  ```  

#### **3.2 Sorting Options**  
- **Sort by:**  
  - Newest users  
  - Closest matches (if using location)  
  - Most common interests  

---

### **4. Basic Chat & Messaging (Preparation for Sprint 3)**  
- **Setup Database Schema for Chats** (if needed for future sprint).  
- **Design UI for chat screen** (without real-time messaging yet).  
- **Integrate chat button on matched profiles.**  

---

## **Technical Stack Suggestions**  
**Frontend:** React Native (Mobile) / React.js (Web)  
**Backend:** Node.js (Express) / Python (Django, Flask)  
**Database:** PostgreSQL / MongoDB  
**Storage:** Firebase Storage / AWS S3 (for profile pictures)  
**Authentication:** Firebase Auth / JWT  

---

## **Next Steps (Post Sprint 2)**  
- Move to **Sprint 3: Real-time Chat & Advanced Matching**.  
- Add **user engagement features** (e.g., Boost profiles, Premium features).  


P.S: user location will be auto detected