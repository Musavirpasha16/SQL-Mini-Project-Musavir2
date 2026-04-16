# 🎓 Student Course Enrollment System – SQL Mini Project

## 📌 Project Description

This project is based on managing a student-course enrollment system using SQL. It includes students, courses, enrollments, exams, and results to perform real-world data analysis.

---

## 🗂️ Tables Used

* **students** – Stores student details (name, age, gender)
* **courses** – Contains course information and credits
* **enrollment** – Tracks which student enrolled in which course
* **exams** – Stores exam details for students
* **results** – Contains marks and grades of students

---

## ⚙️ Tasks Performed

* Listed students and courses
* Managed student enrollments
* Performed JOIN operations across tables
* Calculated total students per course
* Analyzed exam results and marks
* Identified top-performing students
* Applied grading logic using CASE statements
* Performed date-based filtering (month-wise analysis)

---

## 📊 Sample Query

```sql
SELECT c.course_name, AVG(r.marks) AS avg_marks
FROM results r
JOIN exams e ON r.exam_id = e.exam_id
JOIN courses c ON e.course_id = c.course_id
GROUP BY c.course_name;
```

---

## 📖 Explanation

The above query calculates the average marks obtained by students in each course by joining results, exams, and courses tables.

---

## 🚀 Conclusion

This project demonstrates SQL concepts such as joins, aggregation, filtering, and real-world database design. It helps in understanding how relational databases are used in student management systems.

---

## 👨‍💻 Author

Musavir Pasha
