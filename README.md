# **SQMS: Student Query Management System**

A web application where students can send queries to university departments. Administrators assign queries to departments and staff members, and department staff respond to students through a clear query-status system.

## **1. Technology Used**

- ASP.NET Core MVC (.NET 8)
- Entity Framework Core 8
- SQL Server LocalDB
- C#
- HTML, CSS and JavaScript
- Razor Views

## **2. Main Features**

### **Student Module**

1. Register, log in and log out.
2. Create queries with:
   - Title
   - Description
   - Category
   - Priority
   - Optional attachment
3. View their own queries.
4. Edit or delete queries while their status is Submitted.
5. Send follow-up messages.
6. Reopen a resolved query once.
7. Close their queries.

### **Staff Module**

1. View queries belonging to their department.
2. See the number of open queries.
3. Filter queries by status and priority.
4. Reply to students.
5. Add internal notes that students cannot see.
6. Change query status.

### **Administrator Module**

1. View an administrative dashboard with counts and charts.
2. Manage users.
3. Manage departments.
4. Manage query categories.
5. Manage FAQs.
6. Assign or reassign queries to departments and staff.
7. View all queries in the system.

## **3. Extra Features**

1. **File Attachments:** Students and staff can attach PDF, PNG, JPG, DOCX or TXT files up to 2 MB.
2. **Notifications:** Notification bell, unread notification count and mark-as-read functionality.
3. **FAQ Suggestions:** Matching FAQs appear while students type their query title.
4. **Dashboard Charts:** Charts showing query statuses, departments, categories and seven-day query activity.

## **4. Query Workflow**

Submitted → Assigned → In Progress → Resolved → Closed

A student can reopen a resolved query once.

## **5. Roles and Permissions**

**Student:**

- Can register.
- Can create and view their own queries.
- Can edit or delete queries only while Submitted.
- Can send follow-up messages.
- Can reopen a resolved query once.
- Can close their own queries.

**Staff:**

- Can view department queries.
- Can reply to students.
- Can add internal notes.
- Can change query status.

**Administrator:**

- Can assign and reassign queries.
- Can manage users, departments, categories and FAQs.
- Can view all queries and the dashboard.

Only students can register themselves. Staff and administrator accounts are created by the administrator.

## **6. Database**

Main database tables:

1. Users
2. Departments
3. QueryCategories
4. Queries
5. QueryResponses
6. QueryAttachments
7. Notifications
8. FaqItems

## **7. Project Structure**

- **Program.cs:** Configures services, authentication, database and routing.
- **appsettings.json:** Stores connection strings and settings.
- **Models:** Contains database entities and constants.
- **Data:** Contains ApplicationDbContext and DbSeeder.
- **ViewModels:** Contains form and page models.
- **Controllers:** Handles application requests.
- **Services:** Handles query management, notifications and file storage.
- **Helpers:** Contains UI helper functions.
- **Views:** Contains Razor pages.
- **wwwroot:** Contains CSS and JavaScript.
- **App_Data/uploads:** Stores uploaded files.

## **8. How to Run the Project**

1. Install Visual Studio 2022.
2. Install the ASP.NET and Web Development workload.
3. Open `Sqms.sln`.
4. Wait for NuGet packages to restore.
5. Press F5 or Ctrl + F5.
6. The application automatically creates the `SqmsDB` database in SQL Server LocalDB and inserts initial data.

## **9. Demo Login Accounts**

**Administrator**

Email: admin\@sqms.edu\
Password: Admin\@123

**Staff – Admissions**

Email: admissions\@sqms.edu\
Password: Staff\@123

**Staff – Fee & Accounts**

Email: fees\@sqms.edu\
Password: Staff\@123

**Staff – Examination Cell**

Email: exams\@sqms.edu\
Password: Staff\@123

**Staff – Hostel**

Email: hostel\@sqms.edu\
Password: Staff\@123

**Staff – IT & Timetable**

Email: it\@sqms.edu\
Password: Staff\@123

**Students**

Email: ayesha\@student.edu\
Password: Student\@123

Email: hamza\@student.edu\
Password: Student\@123

## **10. Security Features**

1. Passwords are stored as salted PBKDF2 hashes.
2. Every POST action uses anti-forgery token validation.
3. Role-based authorization protects controllers.
4. Students can only access their own queries.
5. Parameterized queries prevent SQL injection.
6. Razor encoding helps prevent XSS attacks.
7. Uploaded files are checked for type and size.
8. Uploaded files are stored outside the public wwwroot folder.
9. Users are deactivated instead of deleted to preserve query history.
