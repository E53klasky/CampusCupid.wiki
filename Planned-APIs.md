Planned APIs

### **User Management**
1. **Update User Profile**:
   - Allow users to update their profile information (e.g., bio, interests, photos).
   - `PUT /profile`

2. **Delete User Account**:
   - Allow users to delete their accounts.
   - `DELETE /profile`

3. **Upload Profile Picture**:
   - Allow users to upload or change their profile picture.
   - `POST /profile/picture`

4. **Get User by ID**:
   - Fetch details of a specific user by their ID.
   - `GET /users/:id`

### **Matching and Discovery**
5. **Discover Users**:
   - Fetch a list of potential matches based on filters (e.g., location, interests, age).
   - `GET /discover`

6. **Swipe (Like/Dislike)**:
   - Allow users to like or dislike other profiles.
   - `POST /swipe`

7. **Get Matches**:
   - Fetch a list of users who have mutually liked each other.
   - `GET /matches`

8. **Unmatch**:
   - Allow users to unmatch with another user.
   - `DELETE /matches/:id`

### **Messaging**
9. **Send Message**:
   - Allow users to send messages to their matches.
   - `POST /messages`

10. **Get Messages**:
    - Fetch the conversation history between two users.
    - `GET /messages/:match_id`

11. **Delete Message**:
    - Allow users to delete a specific message.
    - `DELETE /messages/:id`

12. **Mark Message as Read**:
    - Mark a message as read.
    - `PUT /messages/:id/read`

### **Preferences and Settings**
13. **Update Preferences**:
    - Allow users to update their matching preferences (e.g., age range, distance, gender).
    - `PUT /preferences`

14. **Get Preferences**:
    - Fetch the user’s current matching preferences.
    - `GET /preferences`

15. **Block User**:
    - Allow users to block another user.
    - `POST /block`

16. **Report User**:
    - Allow users to report another user for inappropriate behavior.
    - `POST /report`

### **Notifications**
17. **Get Notifications**:
    - Fetch a list of notifications (e.g., new matches, messages).
    - `GET /notifications`

18. **Mark Notification as Read**:
    - Mark a notification as read.
    - `PUT /notifications/:id/read`

19. **Delete Notification**:
    - Allow users to delete a specific notification.
    - `DELETE /notifications/:id`

### **Admin and Moderation**
20. **Get All Users (Admin)**:
    - Fetch a list of all users (for admin purposes).
    - `GET /admin/users`

21. **Ban User (Admin)**:
    - Allow admins to ban a user.
    - `POST /admin/ban`

22. **View Reports (Admin)**:
    - Fetch a list of reported users (for admin review).
    - `GET /admin/reports`

23. **Resolve Report (Admin)**:
    - Mark a report as resolved.
    - `PUT /admin/reports/:id/resolve`

### **Analytics and Insights**
24. **Get User Activity**:
    - Fetch user activity data (e.g., swipes, messages sent).
    - `GET /analytics/activity`

25. **Get Popular Profiles**:
    - Fetch a list of the most-liked profiles.
    - `GET /analytics/popular`

26. **Get Match Success Rate**:
    - Calculate the percentage of successful matches for a user.
    - `GET /analytics/success-rate`

### **Miscellaneous**
27. **Search Users**:
    - Allow users to search for other users by username or interests.
    - `GET /search`

28. **Get Online Users**:
    - Fetch a list of users who are currently online.
    - `GET /online`

29. **Verify Email**:
    - Allow users to verify their email address.
    - `POST /verify-email`

30. **Reset Password**:
    - Allow users to reset their password.
    - `POST /reset-password`

### **Future Enhancements**
- **Gamification**: Add features like badges or rewards for user activity.
- **AI Matching**: Implement AI-based matching algorithms for better recommendations.