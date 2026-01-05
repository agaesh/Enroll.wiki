# 📘 Exam Requirements

This page outlines the requirements and schema design for storing **exam information** within the `ProgramCourse` table. It is intended for beginner developers who are enhancing the database to support exams alongside programs and courses.

---

## 🎯 Overview
The `ProgramCourse` table currently supports two types:  
- `PROGRAM`  
- `COURSE`  

To support exams, we extend the `type` ENUM to include:  
- `EXAM`

Exams are always linked to a **course** via `parent_id`.

---

## 🏗 Schema Enhancements

### Existing Fields (Reused)
- **parent_id** → references the course ID.  
- **type** → add `'EXAM'` to ENUM.  
- **code** → exam code (unique per course + level).  
- **name** → exam name (e.g., "Midterm Exam").  
- **department_id** → optional, usually inherited from the parent course.  
- **is_active** → indicates if the exam is valid/active.  
- **mode** → inherited from the parent course (avoid manual changes to prevent inconsistency).  

### Exam-Specific Fields (New)
- **exam_type** → ENUM (`MIDTERM`, `FINAL`, `QUIZ`, `PRACTICAL`).  
- **exam_date** → scheduled date/time of the exam.  
- **effective_date** → when the exam record becomes valid.  
- **total_marks** → maximum score for the exam.  
- **duration_minutes** → how long the exam lasts.  
- **location** → where the exam is held (hall, lab, online).  

---

## 🔒 Constraints
- **Unique Constraint:** `(parent_id, code, level)`  
  - Ensures exam codes cannot be duplicated for the same course and level.  
- **Mode Consistency:** Exams must inherit the mode from their parent course.  
- **Semester:** Not stored for exams (inherited from parent course).  

---

## 📊 Example Migration
```js
await queryInterface.createTable('ProgramCourses', {
  id: { type: Sequelize.INTEGER, autoIncrement: true, primaryKey: true },
  parent_id: { type: Sequelize.INTEGER }, // course id
  type: { type: Sequelize.ENUM('PROGRAM','COURSE','EXAM'), allowNull: false },
  code: { type: Sequelize.STRING },       // exam code
  name: { type: Sequelize.STRING },       // exam name
  department_id: { type: Sequelize.INTEGER },
  credit_hours: { type: Sequelize.INTEGER }, // null for exams
  semester: { type: Sequelize.INTEGER },     // null for exams
  level: { type: Sequelize.ENUM('DIPLOMA','DEGREE','MASTER','DOCTORATE'), allowNull: false },
  is_active: { type: Sequelize.BOOLEAN },
  mode: { type: Sequelize.ENUM('FULLTIME','PARTTIME','ONLINE','HYBRID','DISTANCE'), allowNull: false },

  // Exam-specific fields
  exam_type: { type: Sequelize.ENUM('MIDTERM','FINAL','QUIZ','PRACTICAL') },
  exam_date: { type: Sequelize.DATE },
  effective_date: { type: Sequelize.DATE },
  total_marks: { type: Sequelize.INTEGER },
  duration_minutes: { type: Sequelize.INTEGER },
  location: { type: Sequelize.STRING },
});

// Composite unique constraint
await queryInterface.addConstraint('ProgramCourses', {
  fields: ['parent_id', 'code', 'level'],
  type: 'unique',
  name: 'unique_parent_code_level'
});
```

---

## 🧩 Example Insert
```js
await queryInterface.bulkInsert('ProgramCourses', [
  {
    parent_id: cppCourse.id,       // C++ Programming course
    type: 'EXAM',
    code: 'CS_CPP_EX1',
    name: 'Midterm Exam',
    department_id: departmentId,
    level: 'DIPLOMA',
    is_active: true,
    mode: 'FULLTIME',              // inherited from course
    exam_type: 'MIDTERM',
    exam_date: new Date('2026-03-15'),
    effective_date: new Date('2026-02-01'),
    total_marks: 100,
    duration_minutes: 120,
    location: 'Main Hall A'
  }
]);
```

---

## ✅ Best Practices
- Always set `parent_id` → exams must belong to a course.  
- Do not duplicate `semester` or `mode` → exams inherit from course.  
- Use `is_active` to manage exam lifecycle.  
- Enforce uniqueness with `(parent_id, code, level)`.  

---

Would you like me to also draft a **GitHub Wiki navigation sidebar** (like “Programs | Courses | Exams | Labs | Resources”) so your documentation feels complete and interconnected?
