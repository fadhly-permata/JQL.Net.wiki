Ready to flex your SQL muscles on JSON data? You're in the right place! In this guide, we'll walk through everything from simple picks to complex filtering and sorting. Let's turn that messy JSON into gold! 💎

---

### 📄 Our Playground Data
Before we start querying, let's look at the data structure. We've got some global properties at the root and a list of members for our examples.

```json
{
  "Organization": "Tech Core Global",
  "TotalBudget": 50000,
  "Currency": "USD",
  "Members": [
    { "Id": 101, "FullName": "Fadhly Permata", "Role": "Lead Architect", "Department": "Core Engine", "Salary": 9500, "Active": true },
    { "Id": 102, "FullName": "Budi Santoso", "Role": "Senior Developer", "Department": "Core Engine", "Salary": 7500, "Active": true },
    { "Id": 103, "FullName": "Sari Wijaya", "Role": "UI Designer", "Department": "Frontend", "Salary": 6000, "Active": false },
    { "Id": 104, "FullName": "Andi Pratama", "Role": "DevOps Engineer", "Department": "Infrastructure", "Salary": 8000, "Active": true },
    { "Id": 105, "FullName": "Rina Gunawan", "Role": "QA Engineer", "Department": "Infrastructure", "Salary": 5500, "Active": true }
  ]
}
```

---

### 🚀 Query Examples (From Simple to Pro)

Here are 13 hand-picked examples to get you comfortable with the syntax. We use **$** to point to the root of our data! 🎯

#### 1. Accessing Root Properties
Need a single value from the top level?
```sql
SELECT $.Organization, $.Currency FROM $
```
**Expected Output:**
```json
{
  "Organization": "Tech Core Global",
  "Currency": "USD"
}
```

#### 2. The Basic "Pick Everything" from Array
Just want to see every member in the list?
```sql
SELECT * FROM $.Members
```
**Expected Output:**
```json
[
  { "Id": 101, "FullName": "Fadhly Permata", "Role": "Lead Architect", "Department": "Core Engine", "Salary": 9500, "Active": true },
  { "Id": 102, "FullName": "Budi Santoso", "Role": "Senior Developer", "Department": "Core Engine", "Salary": 7500, "Active": true },
  ...
]
```

#### 3. Selecting Specific Fields
Keep it clean! Just get the names and roles.
```sql
SELECT $.Members.FullName, $.Members.Role FROM $.Members
```
**Expected Output:**
```json
[
  { "FullName": "Fadhly Permata", "Role": "Lead Architect" },
  { "FullName": "Budi Santoso", "Role": "Senior Developer" },
  ...
]
```

#### 4. Using Aliases (Make it Pretty)
Rename your fields on the fly for better reporting! ✨
```sql
SELECT $.Members.FullName AS NamaKaryawan, $.Members.Salary AS Gaji FROM $.Members
```
**Expected Output:**
```json
[
  { "NamaKaryawan": "Fadhly Permata", "Gaji": 9500 },
  { "NamaKaryawan": "Budi Santoso", "Gaji": 7500 },
  ...
]
```

#### 5. Simple Filtering (WHERE)
Let's filter members based on their salary.
```sql
SELECT $.Members.FullName FROM $.Members WHERE $.Members.Salary > 7000
```
**Expected Output:**
```json
[
  { "FullName": "Fadhly Permata" },
  { "FullName": "Budi Santoso" },
  { "FullName": "Andi Pratama" }
]
```

#### 6. Filtering with Multiple Conditions (AND)
Find active members within a specific department.
```sql
SELECT * FROM $.Members WHERE $.Members.Department == 'Core Engine' AND $.Members.Active == true
```
**Expected Output:**
```json
[
  { "Id": 101, "FullName": "Fadhly Permata", "Role": "Lead Architect", "Department": "Core Engine", "Salary": 9500, "Active": true },
  { "Id": 102, "FullName": "Budi Santoso", "Role": "Senior Developer", "Department": "Core Engine", "Salary": 7500, "Active": true }
]
```

#### 7. Complex Logic (OR + Grouping)
Filtering by multiple roles in one go.
```sql
SELECT $.Members.FullName FROM $.Members WHERE $.Members.Role == 'Lead Architect' OR $.Members.Role == 'DevOps Engineer'
```
**Expected Output:**
```json
[
  { "FullName": "Fadhly Permata" },
  { "FullName": "Andi Pratama" }
]
```

#### 8. Basic Sorting (ORDER BY)
Sort the team by their full names alphabetically.
```sql
SELECT $.Members.FullName FROM $.Members ORDER BY $.Members.FullName ASC
```
**Expected Output:**
```json
[
  { "FullName": "Andi Pratama" },
  { "FullName": "Budi Santoso" },
  { "FullName": "Fadhly Permata" },
  { "FullName": "Rina Gunawan" },
  { "FullName": "Sari Wijaya" }
]
```

#### 9. Descending Sort by Salary
Who has the highest salary in the list? 💸
```sql
SELECT $.Members.FullName, $.Members.Salary FROM $.Members ORDER BY $.Members.Salary DESC
```
**Expected Output:**
```json
[
  { "FullName": "Fadhly Permata", "Salary": 9500 },
  { "FullName": "Andi Pratama", "Salary": 8000 },
  { "FullName": "Budi Santoso", "Salary": 7500 },
  ...
]
```

#### 10. Counting Your Data (Aggregate: COUNT)
How many members are in the collection?
```sql
SELECT COUNT($.Members.Id) AS MemberCount FROM $.Members
```
**Expected Output:**
```json
{
  "MemberCount": 5
}
```

#### 11. Calculating Totals (Aggregate: SUM)
What is the total monthly salary budget?
```sql
SELECT SUM($.Members.Salary) AS TotalSalary FROM $.Members
```
**Expected Output:**
```json
{
  "TotalSalary": 36500
}
```

#### 12. Finding Averages (Aggregate: AVG)
What is the average salary across the board?
```sql
SELECT AVG($.Members.Salary) AS AverageSalary FROM $.Members
```
**Expected Output:**
```json
{
  "AverageSalary": 7300
}
```

#### 13. Combined Power: Filter, Sort, and Alias
The ultimate combo for a professional data extract! 🏆
```sql
SELECT $.Members.FullName AS StaffName, $.Members.Salary AS Pay 
FROM $.Members 
WHERE $.Members.Active == true 
ORDER BY $.Members.Salary DESC
```
**Expected Output:**
```json
[
  { "StaffName": "Fadhly Permata", "Pay": 9500 },
  { "StaffName": "Andi Pratama", "Pay": 8000 },
  { "StaffName": "Budi Santoso", "Pay": 7500 },
  { "StaffName": "Rina Gunawan", "Pay": 5500 }
]
```

---

### 🧭 What's Next?
You've mastered the basics! You can now navigate JSON data like a pro. But wait, there's more! What if you need to combine data from two different JSON sources?

👉 **Jump into [[Query with Join]] and see how JQL.Net handles relationships!**

---
*Questions? Feedback? [Open an Issue](https://github.com/fadhly-permata/JQL.Net/issues) and let's chat!*