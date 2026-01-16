## **Project Architecture**



### **Technology Stack**

- **Frontend:** JavaFX (UI)

- **Backend:** Java (Core Logic)

- **Database:** MySQL/PostgreSQL

- **Compiler Support:** Java, C++, Python

- **Build Tool:** Maven/Gradle



---



## **Core Components**



### **1. User Management Module**



#### Features:

- User Registration & Login

- Role-based access (Admin, Student, Teacher)

- Profile Management

- Password encryption (BCrypt)



#### Database Tables:

```sql

Users Table:

- user_id (PK)

- username

- email

- password_hash

- role (admin/student/teacher)

- registration_date

- total_solved

```



#### JavaFX Scenes:

- Login Screen

- Registration Screen

- Profile Dashboard



---



### **2. Problem Management Module**



#### Features:

- Problem CRUD operations (Admin only)

- Problem categories/tags

- Difficulty levels (Easy/Medium/Hard)

- Test case management

- Problem statement with formatting



#### Database Tables:

```sql

Problems Table:

- problem_id (PK)

- title

- description (text)

- difficulty

- time_limit (seconds)

- memory_limit (MB)

- created_by (FK to Users)

- created_date

- total_submissions

- total_accepted



Test_Cases Table:

- test_id (PK)

- problem_id (FK)

- input_data (text)

- expected_output (text)

- is_sample (boolean)

- points

```



#### JavaFX Scenes:

- Problem List View (TableView)

- Problem Details View

- Problem Creation/Edit Form (Admin)

- Test Case Manager



---



### **3. Code Submission & Judging Module**



#### Features:

- Multi-language code editor

- Syntax highlighting (using RichTextFX library)

- Code compilation

- Test case execution

- Verdict system (AC, WA, TLE, MLE, CE, RE)

- Queue management for submissions



#### Database Tables:

```sql

Submissions Table:

- submission_id (PK)

- user_id (FK)

- problem_id (FK)

- code (text)

- language

- verdict

- execution_time (ms)

- memory_used (KB)

- submission_date

- score

```



#### Judge Logic Flow:

```

1. User submits code

2. Save to database (status: Pending)

3. Add to judgment queue

4. Judge thread picks submission:

   a. Create temporary folder

   b. Write code to file

   c. Compile code

   d. If compilation error → CE verdict

   e. Run against each test case:

      - Set time limit

      - Set memory limit

      - Capture output

      - Compare with expected output

   f. Calculate final verdict

   g. Update database

   h. Clean temporary files

5. Notify user (verdict display)

```



#### JavaFX Scenes:

- Code Editor Screen (TextArea with RichTextFX)

- Submission Status View

- Submission History (TableView)

- Live Judge Queue Monitor



---



### **4. Leaderboard & Statistics Module**



#### Features:

- Global ranking

- Problem-wise ranking

- User statistics dashboard

- Submission graphs

- Category-wise performance



#### Database Tables:

```sql

User_Statistics Table:

- user_id (FK)

- problems_solved

- total_submissions

- acceptance_rate

- rank

- last_updated

```



#### JavaFX Scenes:

- Leaderboard View (TableView)

- User Stats Dashboard (Charts using JavaFX Charts)

- Problem Statistics



---



### **5. Contest Module (Optional but Impressive)**



#### Features:

- Time-bound contests

- Contest registration

- Live scoreboard

- Penalty calculation

- Virtual participation



#### Database Tables:

```sql

Contests Table:

- contest_id (PK)

- title

- start_time

- end_time

- duration

- created_by (FK)



Contest_Problems Table:

- contest_id (FK)

- problem_id (FK)

- points



Contest_Participants Table:

- contest_id (FK)

- user_id (FK)

- score

- penalty

- rank

```



---



## **Detailed Implementation Steps**



### **Phase 1: Setup & Database (Week 1)**

1. Maven/Gradle project setup

2. JavaFX dependencies configuration

3. Database schema design & creation

4. Database connection class (JDBC)

5. DAO (Data Access Object) classes



### **Phase 2: User Management (Week 1-2)**

1. Login/Registration UI design

2. Password hashing implementation

3. Session management

4. Role-based navigation



### **Phase 3: Problem Management (Week 2-3)**

1. Problem list UI

2. Problem CRUD operations

3. Test case management

4. Rich text editor for problem statement



### **Phase 4: Core Judge System (Week 3-5)**

1. Code editor with syntax highlighting

2. Compiler integration:

   ```java

   // Example: Java compilation

   ProcessBuilder pb = new ProcessBuilder(

       "javac", 

       "Solution.java"

   );

   Process p = pb.start();

   p.waitFor(timeLimit, TimeUnit.SECONDS);

   ```

3. Test case execution with time/memory limits

4. Output comparison logic

5. Verdict system implementation

6. Queue management with threading



### **Phase 5: Leaderboard & Stats (Week 5-6)**

1. Ranking algorithm

2. Statistics calculation

3. Charts and graphs

4. Real-time updates



### **Phase 6: Testing & Polish (Week 6-7)**

1. Bug fixing

2. UI/UX improvements

3. Error handling

4. Documentation



---



## **Key JavaFX Components to Use**



### **UI Components:**

- **TableView** - Problem list, submissions, leaderboard

- **TextArea/RichTextFX** - Code editor

- **WebView** - Problem statement display (HTML formatted)

- **Charts** - LineChart, BarChart for statistics

- **TabPane** - Multiple sections

- **SplitPane** - Resizable panels

- **ProgressIndicator** - Loading states



### **Layout:**

- **BorderPane** - Main application layout

- **VBox/HBox** - Form layouts

- **GridPane** - Registration forms

- **StackPane** - Overlays



---



## **Critical Technical Challenges & Solutions**



### **1. Code Execution Security**

**Problem:** Running untrusted code can harm system



**Solution:**

- Use Docker containers (advanced)

- Run in sandboxed environment

- Set strict time/memory limits

- Kill processes that exceed limits

- Use separate user with limited permissions



### **2. Time Limit Enforcement**

```java

Process process = runtime.exec(command);

if (!process.waitFor(timeLimit, TimeUnit.SECONDS)) {

    process.destroy(); // Time Limit Exceeded

    return "TLE";

}

```



### **3. Memory Limit Enforcement**

- Use JVM options: `-Xmx256m` for Java

- Monitor process memory usage

- Use OS-level tools (ulimit on Linux)



### **4. Output Comparison**

```java

String expectedOutput = testCase.getOutput().trim();

String actualOutput = capturedOutput.trim();



if (expectedOutput.equals(actualOutput)) {

    return "AC"; // Accepted

} else {

    return "WA"; // Wrong Answer

}

```



### **5. Queue Management**

```java

// Use BlockingQueue for thread-safe queue

BlockingQueue<Submission> judgeQueue = new LinkedBlockingQueue<>();



// Judge thread continuously processes

while (true) {

    Submission sub = judgeQueue.take();

    String verdict = judgeSubmission(sub);

    updateDatabase(sub.getId(), verdict);

}

```



---



## **Database Connection Example**



```java

public class DatabaseManager {

    private static final String URL = "jdbc:mysql://localhost:3306/online_judge";

    private static final String USER = "root";

    private static final String PASSWORD = "your_password";

    

    public static Connection getConnection() throws SQLException {

        return DriverManager.getConnection(URL, USER, PASSWORD);

    }

}

```



---



## **Project File Structure**



```

online-judge/

├── src/

│   ├── main/

│   │   ├── java/

│   │   │   ├── com.oj/

│   │   │   │   ├── controllers/      # JavaFX Controllers

│   │   │   │   ├── models/           # Data models

│   │   │   │   ├── dao/              # Database access

│   │   │   │   ├── judge/            # Judging logic

│   │   │   │   ├── utils/            # Helper classes

│   │   │   │   └── Main.java         # Entry point

│   │   └── resources/

│   │       ├── fxml/                 # FXML files

│   │       ├── css/                  # Stylesheets

│   │       └── images/               # Icons, logos

├── test_cases/                       # Test case files

├── submissions/                      # Temporary submission files

└── pom.xml / build.gradle           # Dependencies

```



---



## **Maven Dependencies (pom.xml)**



```xml

<dependencies>

    <!-- JavaFX -->

    <dependency>

        <groupId>org.openjfx</groupId>

        <artifactId>javafx-controls</artifactId>

        <version>21</version>

    </dependency>

    

    <!-- MySQL -->

    <dependency>

        <groupId>mysql</groupId>

        <artifactId>mysql-connector-java</artifactId>

        <version>8.0.33</version>

    </dependency>

    

    <!-- RichTextFX for code editor -->

    <dependency>

        <groupId>org.fxmisc.richtext</groupId>

        <artifactId>richtextfx</artifactId>

        <version>0.11.0</version>

    </dependency>

    

    <!-- BCrypt for password hashing -->

    <dependency>

        <groupId>org.mindrot</groupId>

        <artifactId>jbcrypt</artifactId>

        <version>0.4</version>

    </dependency>

</dependencies>

```



---



## **Minimum Viable Product (MVP) Features**



Jodi time kom thake, etuku implement korleo decent project hobe:



1. ✅ User Login/Registration

2. ✅ Problem List View

3. ✅ Problem Details Page

4. ✅ Code Submission (Java only)

5. ✅ Basic Judge (AC/WA/CE)

6. ✅ Submission History

7. ✅ Simple Leaderboard



---



## **Advanced Features (If Time Permits)**



- Multi-language support (C++, Python)

- Real-time contest system

- Discussion forum per problem

- Editorial/hints system

- Code plagiarism detection

- Email notifications

- Dark/Light theme

- Admin dashboard with analytics



---



## **Testing Strategy**



1. **Unit Testing:** Test individual judge components

2. **Integration Testing:** Test database operations

3. **Stress Testing:** Submit multiple codes simultaneously

4. **Security Testing:** Try to break the judge with infinite loops, fork bombs



---



## **Presentation Tips**



- Live demo with pre-loaded problems

- Show different verdicts (AC, WA, TLE, CE)

- Display leaderboard

- Explain the judging algorithm

- Show database schema

- Discuss security measures
