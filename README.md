\# 🎬 MovieCloud — Cinema Management Database System 

[![Database]([suspicious link removed])](https://www.oracle.com/database/sqldeveloper/) 
[![Architecture]([suspicious link removed])](#-database-architecture--schema) 
[![Course]([suspicious link removed])](https://www.nwu.ac.za/) 
[![License]([suspicious link removed])](#-project-contributors) 

\*\*MovieCloud\*\* is an enterprise-grade relational database and analytics platform designed to centralize and automate multi-screen cinema complex operations [1, 2]. Developed as an agile team database engineering project at \*\*North-West University (NWU)\*\*, the system manages the complete transactional lifecycle of cinema operations—including screen capabilities, scheduled showtimes, customer profiles, seat allocations, ticket reservations, and concession sales [18–29, 84]. 

---
\## 👥 Project Contributors (Group 14) This project was engineered and implemented collaboratively by \*\*Group 14\*\* for the \*\*CMPG311 (Advanced Databases)\*\* course at North-West University [2, 3]: \* \*\*Theko Motlogi\*\* ([@thekomotlogi05-maker](https://github.com/thekomotlogi05-maker)) — \*BSc Computer Science &amp; Mathematics
\* \* \*\*Githa\*\*
\* \*\*Malo\*\* \* 
\*\*Siya\*\* \* 
\*\*Tumelo\*\*
---

\## 🌟 Key Features &amp; Capabilities 
\* \*\*3NF Normalized Relational Schema\*\*: Modeled across \*\*14 distinct entities\*\* to eliminate data redundancy, enforce referential integrity, and handle complex many-to-many business relationships [13–30, 84]. 
\* \*\*Real-Time Seat Availability Engine\*\*: Implemented the \`v\_available\_seats\` database view combining showtime, theater, and ticket allocation data to dynamically evaluate available vs. booked seats per hall [4, 5]. 
\* \*\*Specialized Hall Inheritance\*\*: Modeled physical theater halls into specialized sub-types (\`STANDARD\` featuring 3D &amp; Dolby Surround, and \`IMAX\` featuring custom screen dimensions) using one-to-one relational mapping [19–21]. 
\* \*\*Unified Point-of-Sale Transactions\*\*: Built bridge tables (\`TICKETS\` and \`CONCESSIONITEMS\`) allowing single checkout transactions to bundle multiple movie seats and concession orders simultaneously [25–28]. 
\* \*\*High-Performance Query Indexing\*\*: Deployed B-Tree indexes (\`idx\_customer\_email\`, \`idx\_Movie\_Title\`, \`idx\_showtime\_movie\`) to optimize high-frequency retrieval and search performance [5, 6]. 
\* \*\*Automated Data Integrity\*\*: Enforced domain rules via sequences, \`NOT NULL\`, \`UNIQUE\`, \`CHECK\` constraints (ratings between 0–10, non-negative prices), and \`ON DELETE CASCADE\` foreign key behaviors [16–30]. 
---
## 📐 Database Architecture &amp; Schema 
The relational model links 14 tables to support physical theater complex operations [14–30]:

```
                 ┌──────────────┐
                 │    CINEMA    │
                 └──────┬───────┘
                        │ (1,N)
                 ┌──────┴───────┐
                 │   THEATRE    │
                 └───┬──────┬───┘
       (1,1) ┌───────┘      └───────┐ (1,1)
             ▼                      ▼
      ┌──────────────┐       ┌──────────────┐
      │   STANDARD   │       │     IMAX     │
      └──────────────┘       └──────────────┘
             │                      │
             ├──────────────────────┘
             │ (1,N)
      ┌──────┴───────┐              ┌──────────────┐
      │   SHOWTIME   │◄────────────┤    MOVIE     │
      └──────┬───────┘ (1,N)  (1,1) └──────┬───────┘
             │                             │ (1,N)
             │ (1,N)                ┌──────┴───────┐
      ┌──────┴───────┐              │ MOVIEGENRES  │
      │    TICKETS   │              └──────┬───────┘
      └──────┬───────┘                     │ (N,1)
             │ (N,1)                ┌──────┴───────┐
      ┌──────┴───────┐              │    GENRE     │
      │ TRANSACTION  │              └──────────────┘
      └──────┬───┬───┘
       (1,N) │   │ (1,N)

```

┌──────────────┘ └──────────────┐ ▼ ▼ ┌──────────────┐ ┌──────────────────┐ │ CUSTOMER │ │ CONCESSIONITEMS │ └──────────────┘ └────────┬─────────┘ │ (N,1) ┌────────┴─────────┐ │ CONCESSION │ └──────────────────┘

\### Entity Structure Summary [15–30] 

| Table Name | Entity Purpose | Key Attributes | Constraints &amp; Keys | 
| :--- | :--- | :--- | :--- | 
| \*\*\`CINEMA\`\*\* | Parent cinema complex profile | \`Cinema\_ID\`, \`Cinema\_Name\`, \`City\`, \`Phone\_No\`, \`Email\` | PK: \`Cinema\_ID\`, UNIQUE: \`Email\` | | \*\*\`THEATRE\`\*\* | Individual auditorium hall 
| \`Theatre\_ID\`, \`Cinema\_ID\`, \`Theatre\_Name\`, \`Seating\_Capacity\` | PK: \`Theatre\_ID\`, FK: \`Cinema\_ID\` | 
| \*\*\`STANDARD\`\*\* | Standard 2D/3D hall details | \`Theatre\_ID\`, \`Has\_3D\_Support\`, \`Has\_Dolby\_Surround\` | PK/FK: \`Theatre\_ID\`, CHECK ('Y','N') | 
| \*\*\`IMAX\`\*\* | Premium IMAX screen metrics | \`Theatre\_ID\`, \`Screen\_Width\`, \`Screen\_Height\` | PK/FK: \`Theatre\_ID\` | 
| \*\*\`MOVIE\`\*\* | Master movie catalog | \`Movie\_ID\`, \`Title\`, \`Release\_Date\`, \`Synopsis\`, \`Rating\`, \`Runtime\` | PK: \`Movie\_ID\`, CHECK (Rating 0-10) | 
| \*\*\`GENRE\`\*\* | Movie category reference | \`Genre\_ID\`, \`Genre\_Name\` | PK: \`Genre\_ID\`, UNIQUE: \`Genre\_Name\` | 
| \*\*\`MOVIEGENRES\`\*\* | Movie-to-Genre bridge table | \`Movie\_ID\`, \`Genre\_ID\` | Composite PK, CASCADE Deletes | 
| \*\*\`SHOWTIME\`\*\* | Scheduled movie screenings | \`Showtime\_ID\`, \`Movie\_ID\`, \`Theatre\_ID\`, \`Show\_Date\`, \`Show\_Time\`, \`Price\` | PK: \`Showtime\_ID\`, UNIQUE (\`Theatre\_ID\`, \`Show\_Date\`, \`Show\_Time\`) | | \*\*\`SEAT\`\*\* | Physical seat coordinates 
| \`Seat\_ID\`, \`Theatre\_ID\`, \`Row\_No\`, \`Seat\_Letter\` | PK: \`Seat\_ID\`, UNIQUE (\`Theatre\_ID\`, \`Row\_No\`, \`Seat\_Letter\`) | 
| \*\*\`CUSTOMER\`\*\* | Registered customer profiles | \`Customer\_ID\`, \`First\_Name\`, \`Last\_Name\`, \`Email\`, \`Phone\_No\` | PK: \`Customer\_ID\`, UNIQUE: \`Email\` | 
| \*\*\`TRANSACTION\`\*\* | Billing &amp; sales invoice log | \`Transaction\_ID\`, \`Customer\_ID\`, \`Transaction\_Date\`, \`Total\_Price\` | PK: \`Transaction\_ID\`, FK: \`Customer\_ID\` | 
| \*\*\`TICKETS\`\*\* | Transaction-to-Seat bridge | \`Transaction\_ID\`, \`Showtime\_ID\`, \`Seat\_ID\` | Composite PK: (\`Transaction\_ID\`, \`Seat\_ID\`) | | \*\*\`CONCESSION\`\*\* | Snack &amp; beverage menu items 
| \`Concession\_ID\`, \`Name\`, \`Price\`, \`Category\` | PK: \`Concession\_ID\`, CHECK (Price &gt; 0) | 
| \*\*\`CONCESSIONITEMS\`\*\* | Snack sales bridge table | \`Transaction\_ID\`, \`Concession\_ID\`, \`Quantity\` | Composite PK: (\`Transaction\_ID\`, \`Concession\_ID\`) |

--- 

## 🛠️ Database Implementation &amp; SQL Objects 

### 1\. Automated Primary Key Sequences [16–24] 
\`\`\`sql 
CREATE SEQUENCE Cinema\_Seq START WITH 1 INCREMENT BY 1; 
CREATE SEQUENCE Customer\_Seq START WITH 1 INCREMENT BY 1; 
CREATE SEQUENCE Concession\_Seq START WITH 1 INCREMENT BY 1;
CREATE SEQUENCE Movie\_Seq START WITH 1 INCREMENT BY 1;
CREATE SEQUENCE Genre\_Seq START WITH 1 INCREMENT BY 1;

### 2\. Business Intelligence Views [32–36]

* **v\_available\_seats**: Dynamically checks whether seats are `'Available'` or `'Booked'` across scheduled showtimes[.

CREATE OR REPLACE VIEW v\_available\_seats AS 
SELECT s.Showtime\_ID, m.Title AS movie\_title, th.Theatre\_Name, s.Show\_Date, s.Show\_Time, sh.Row\_No, sh.Seat\_Letter, CASE WHEN t.Seat\_ID IS NULL THEN 'Available' ELSE 'Booked' END AS seat\_status 
FROM Showtime s 
JOIN Movie m ON s.Movie\_ID = m.Movie\_ID 
JOIN Theatre th ON s.Theatre\_ID = th.Theatre\_ID 
JOIN Seat sh ON th.Theatre\_ID = sh.Theatre\_ID 
LEFT JOIN TICKETS t ON s.Showtime\_ID = t.Showtime\_ID AND sh.Seat\_ID = t.Seat\_ID;

* **PopularMovies**: Filters top-rated movies (Rating &gt; 6/10) sorted by customer popularity[3].
* **VIEW\_IMAX\_THEATRES**: Joins `THEATRE` and `IMAX` tables to display screen width and height specifications[3][4].
* **TransactionSummary**: Merges financial transaction logs with customer details for administrative revenue reporting.

### 3\. Performance Indexes

```
CREATE INDEX idx_customer_email ON CUSTOMER(Email);
CREATE INDEX idx_Movie_Title ON Movie(Title);
CREATE INDEX idx_showtime_movie ON Showtime(Movie_ID);
```

## 📊 Analytical SQL Queries Included [38–47]

The repository includes a suite of complex analytical queries utilizing multi-table `JOIN`s, subqueries, group aggregations (`GROUP BY`, `HAVING`), date functions, and string formatting[6]:

1. **High-Value Customer Spending**: Identifies customers spending &gt; R250 or completing &gt; 3 transactions[7].
2. **Real-Time Ticket &amp; Ticket Label Generation**: Combines seat letters, hall names, show dates, and titles for ticket printing[8].
3. **Upcoming Showtime Agenda**: Filters the top 5 upcoming movie screenings from current system date[9].
4. **Theater Seating Capacity Analysis**: Aggregates total screen halls and extracts peak seating capacities[9][10].

---

## 🚀 How to Run (Oracle SQL Developer)

### Step 1: Clone Repository

```
git clone [suspicious link removed]
cd MovieCloud

```

### Step 2: Order of Execution

Due to foreign key constraints, database objects must be created in order of parent-to-child dependencies (and dropped in reverse order)[11]:

1. **Drop Scripts** (`01_drop_schema.sql`): Drops child tables before parent tables to prevent dependency violations[11].
2. **Schema Creation** (`02_create_tables.sql`): Creates tables, sequences, and foreign key rules [15–30].
3. **Data Population** (`03_insert_data.sql`): Populates initial records using `INSERT INTO` and `TO_DATE()` / `TO_TIMESTAMP()` functions[12][13].
4. **Views &amp; Indexes** (`04_views_and_indexes.sql`): Compiles analytical views and B-Tree indexes [32–37].

---

## 🏫 Academic Context

* **Course**: CMPG311 — Advanced Databases
* **Institution**: North-West University (NWU), Potchefstroom Campus, South Africa[14]
* **Project Milestone**: Phase 1 (Database Initial Study) • Phase 2 (Logical Design &amp; ERD) • Phase 3 (Physical Implementation &amp; SQL Analytics)[17]

```

---

🍿 I can also help you draft an architecture presentation or write sample test cases for the database script if you'd like!
```
