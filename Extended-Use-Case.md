[Extended_UseCase.pdf](https://github.com/user-attachments/files/23371870/Extended_UseCase.pdf)


**1. User Registration / Sign Up**

**Actor: User**
**Description:**
A new user registers for an account using email, phone number, or Google Authentication to
access Fast Bus booking services.
**Preconditions:**
 * User has an internet-connected device.
*  User can access the Fast Bus website.
Postconditions:
 * Successful: User account created; user can log in.
*  Unsuccessful: Account creation fails; user sees an error.
**Main Flow:**
1. User opens the Sign Up page.
2. User fills in details or selects “Sign Up with Google.”
3. System validates input and sends confirmation (if required).
4. System stores user data securely.
5. User redirected to dashboard.
**Alternative Flow:**
 * Email or phone already exists → system prompts “Account exists, please sign in.”
**Exceptions:**
 * Google Auth API unavailable.
*  Server/database error.
*  Invalid email or password format.
**2. User Login / Sign In**
**Actor: User**
**Description:**

A registered user logs into the system using email/phone and password or Google Authentication.
**Preconditions:**
* User account exists.
*  Internet connectivity is available.
**Postconditions:**
* Successful: User logged in and redirected to dashboard.
*  Unsuccessful: Incorrect credentials; system prompts retry.
**Main Flow:**
1. User navigates to Login page.
2. Enters credentials or uses Google Auth.
3. System verifies credentials.
4. System grants access and displays dashboard.
**Alternative Flow:**
 User clicks “Forgot Password” → redirected to reset page.
**Exceptions:**
* Server error or timeout.
*  Invalid or missing credentials.
**3. Password Reset**
Actor: User
**Description:**
User resets their password via email or SMS link when forgotten.
**Preconditions:**
 User’s email or phone is registered.
**Postconditions:**
*  Successful: Password updated.
*  Unsuccessful: Reset link expired or invalid.
**Main Flow:**
1. User selects “Forgot Password.”
2. System sends secure reset link/OTP.
3. User enters new password.
4. System updates credentials.
**Alternative Flow:**
 Invalid OTP → system allows limited retries.
**Exceptions:**
*Email delivery failure.*
* Expired reset token.*
**4. Search Bus Routes**
Actor: User
**Description:**
User searches available bus routes by selecting origin, destination, and travel date.
**Preconditions:**
 User logged into the system.
**Postconditions:**
* Successful: Matching routes displayed.
*  Unsuccessful: No routes found or server error.
**Main Flow:**
1. User enters origin, destination, and date.
2. System fetches matching routes.
3. Results shown with bus type, time, and fare.
**Alternative Flow:**
 If no exact match → system suggests nearby stops or alternative times.
**Exceptions:**
 * Database connection error.
 * Invalid date or route input.
**5. Select Seat**
Actor: User
**Description:**
User chooses preferred seats from the available seat layout for a selected bus.
**Preconditions:**
 * User has selected a valid route.
 * Seats are available.
**Postconditions:**
 * Successful: Seats temporarily held for booking.
 * Unsuccessful: Seats already taken.
**Main Flow:**
1. System displays bus seat map.
2. User selects desired seats.
3. System validates seat availability.
4. System holds seats for short duration (e.g., 10 min).
**Alternative Flow:**
 Seat selected by another user during process → prompt to reselect.
** Exceptions:**
 * Server delay in updating seat status.
**6. Book Ticket & Make Payment**
Actor: User
**Description:**
User completes the booking process by providing passenger details and making payment.
**Preconditions:**
 * User logged in and seats are held.
 * Payment gateway available.
**Postconditions:**
 * Successful: Payment confirmed and ticket generated.
 * Unsuccessful: Payment fails or times out.
**Main Flow:**
1. User enters passenger details.
2. User applies promo code (if any).
3. User proceeds to payment gateway.
4. On success, system confirms booking and issues digital ticket.
5. Notification sent (email/SMS/in-app).
**Alternative Flow:**
 Payment declined → allow retry or cancel.
* Exceptions:
 * Payment gateway error.
 * Network failure.
**7. View Dashboard (Booking Management)**
Actor: User
**Description:**
User views list of upcoming and past trips, with options to view ticket details or cancel.
**Preconditions:**
 * User logged in.
**Postconditions:**
 * Successful: Dashboard loads with all bookings.
 * Unsuccessful: Data load failure or no bookings.
**Main Flow:**
1. User opens Dashboard.
2. System retrieves booking history.
3. User views trip details or selects “Cancel.”
**Alternative Flow:**
 No bookings found → show “No Bookings Yet” message.
**Exceptions:**
 Server query timeout.
**8. Cancel Ticket**
Actor: User
**Description:**
User cancels an existing booking, and the system processes refunds according to policy.
**Preconditions:**
 * User has a valid booking.
 * Cancellation allowed as per policy.
**Postconditions:**
 * Successful: Ticket cancelled; refund initiated.
 * Unsuccessful: Cancellation not permitted or payment gateway error.
**Main Flow:**
1. User selects “Cancel Ticket.”
2. System calculates cancellation fee/refund.
3. User confirms cancellation.
4. System updates booking status and issues refund.
**Alternative Flow:**
 Late cancellation → system denies request and displays policy.
**Exceptions:**
 * Payment gateway down.
 * Network timeout.
9. Submit Feedback / Contact Support
Actor: User
**Description:**
User submits feedback, complaints, or queries regarding their travel experience.
**Preconditions:**
 User logged in.
**Postconditions:**
 * Successful: Feedback submitted successfully.
 * Unsuccessful: Server error; retry prompt shown.
**Main Flow:**
1. User fills in feedback form.
2. System validates and stores submission.
3. Acknowledgment message displayed.
**Alternative Flow:**
 Empty message field → validation error.
**Exceptions:**
 Server unresponsive.
**10. Manage Services (Admin)**
Actor: Bus Company Administrator
**Description:**
Admin manages routes, schedules, fares, and promotions for their bus company.
**Preconditions:**
 Admin logged into the system.
**Postconditions:**
 * Successful: Updates saved and reflected in user searches.
 * Unsuccessful: Database error; update fails.
**Main Flow:**
1. Admin logs into dashboard.
2. Adds/updates/deletes routes and schedules.
3. Saves changes; system updates database.
**Alternative Flow:**
 Duplicate route entry → validation error.
**Exceptions:**
 Network/server failure.
**11. Apply Promo Code**
Actor: User
Description:
User applies a valid promo code during checkout to receive fare discount.
* Preconditions:
 Promo code exists and is active.
* Postconditions:
 * Successful: Discount applied and fare updated.
 * Unsuccessful: Invalid or expired promo code.
**Main Flow:**
1. User enters promo code at checkout.
2. System validates code and calculates discount.
3. Total fare updated.
**Alternative Flow:**
 Exceeded usage limit → system shows “Promo not valid.”
Exceptions:
 Database connectivity issues.
**12. Admin View Bookings**
Actor: Bus Company Administrator
**Description:**
Admin views booking lists and generates reports.
Preconditions:
 Admin logged in.
**Postconditions:**
 * Successful: Report generated.
 * Unsuccessful: Data fetch failure.
**Main Flow:**
1. Admin navigates to “Bookings” section.
2. System displays booking list with filters.
3. Admin exports data or views details.
**Alternative Flow:**
 No bookings → show “No Data Found.”
Exceptions:
 Server delay or report generation error.
**13. Manage Users**
Actor: System Administrator
**Description:**
The administrator manages all user accounts, including passengers, bus company admins, and
support staff — ensuring system integrity and user compliance.
**Preconditions:**
 * Admin logged into the system with valid credentials.
 * Admin privileges verified.
**Postconditions:**
 * Successful: User account added, modified, or deactivated.
 * Unsuccessful: Action denied or database update failed.
**Main Flow:**
1. Admin logs into admin dashboard.
2. Navigates to the “User Management” section.
3. Searches for a user by name, ID, or email.
4. Admin can add, edit, suspend, or delete users.
5. System updates the database and confirms the action.
**Alternative Flow:**
 Attempt to delete a protected admin account → system denies action.
**Exceptions:**
 * Database connection error.
 * Unauthorized attempt (session expired or privilege issue).
**14. Manage Bus Companies**
Actor: System Administrator
**Description:**
The administrator oversees bus company registrations, approving new companies and revoking
access for inactive or non-compliant operators.
**Preconditions:**
 * Admin logged in.
 * Bus company submitted registration details.
**Postconditions:**
 * Successful: Bus company account approved, updated, or removed.
 * Unsuccessful: Operation denied due to validation or system error.
**Main Flow:**
1. Admin views list of registered bus companies.
2. Reviews details and documents.
3. Approves, suspends, or deletes company account.
4. System updates the database and sends notifications.
**Alternative Flow:**
 Incomplete company registration → admin requests resubmission.
**Exceptions:**
 * File upload or document verification failure.
 * Server timeout.
**15. Handle Customer Complaints**
Actor: System Administrator
**Description:**
Admin manages user-submitted complaints and assigns them to support or respective bus
companies for resolution.
**Preconditions:**
 * User submitted a complaint.
 * Admin logged in.
**Postconditions:**
 * Successful: Complaint marked as resolved or delegated.
 * Unsuccessful: Action failed or unassigned.
**Main Flow:**
1. Admin opens “Complaints” module.
2. Reviews list of pending complaints.
3. Assigns complaint to appropriate staff or company.
4. Updates status as resolved when completed.
Alternative Flow:
 Complaint reopened by user → system reassigns case.
**Exceptions:**
 * Database update failure.
 * Notification delivery failure.
