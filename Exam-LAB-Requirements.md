📘 **Exam & Lab Requirements**

This page outlines the requirements and schema design for storing **exam and lab information** within the `ProgramCourse` table. It is intended for beginner developers who are enhancing the database to support exams and labs alongside programs and courses.

---

## 🎯 Overview
The `ProgramCourse` table currently supports two types:  
- `PROGRAM`  
- `COURSE`  

To support additional activities, we extend the `type` ENUM to include:  
- `EXAM`  
- `LAB`  

- **Exams** are always linked to a **course** via `parent_id`.  
- **Labs** are also linked to a **course** via `parent_id`.  

---

## 🏗 Schema Enhancements

### Existing Fields (Reused)
- **parent_id** → references the course ID.  
- **type** → add `'EXAM'` and `'LAB'` to ENUM.  
- **code** → activity code (unique per course + level).  
- **name** → activity name (e.g., "Midterm Exam", "Physics Lab").  
- **department_id** → optional, usually inherited from the parent course.  
- **is_active** → indicates if the activity is valid/active.  
- **mode** → inherited from the parent course (avoid manual changes to prevent inconsistency).  

### Exam-Specific Fields (New)
- **exam_type** → ENUM (`MIDTERM`, `FINAL`, `QUIZ`, `PRACTICAL`).  
- **exam_date** → scheduled date/time of the exam.  
- **effective_date** → when the exam record becomes valid.  
- **total_marks** → maximum score for the exam.  
- **duration_minutes** → how long the exam lasts.  
- **location** → where the exam is held (hall, lab, online).  

### Lab-Specific Fields (New)
- **lab_type** → ENUM (`PROJECT`, `WORKSHOP`, `PRACTICAL_LAB`).  
- **lab_date** → scheduled date/time of the lab session.  
- **effective_date** → when the lab record becomes valid.  
- **duration_minutes** → how long the lab session lasts.  
- **location** → where the lab is conducted (lab room, workshop, online).  
- **remarks** → optional notes about the lab.  

---

## 🔒 Constraints
- **Unique Constraint:** `(parent_id, code, level)`  
  - Ensures activity codes cannot be duplicated for the same course and level.  
- **Mode Consistency:** Exams and labs must inherit the mode from their parent course.  
- **Semester:** Not stored for exams/labs (inherited from parent course).  

---

## 📊 Example Migration
```js
await queryInterface.createTable('ProgramCourses', {
  id: { type: Sequelize.INTEGER, autoIncrement: true, primaryKey: true },
  parent_id: { type: Sequelize.INTEGER }, // course id
  type: { type: Sequelize.ENUM('PROGRAM','COURSE','EXAM','LAB'), allowNull: false },
  code: { type: Sequelize.STRING },       // activity code
  name: { type: Sequelize.STRING },       // activity name
  department_id: { type: Sequelize.INTEGER },
  credit_hours: { type: Sequelize.INTEGER }, // null for exams/labs
  semester: { type: Sequelize.INTEGER },     // null for exams/labs
  level: { type: Sequelize.ENUM('DIPLOMA','DEGREE','MASTER','DOCTORATE'), allowNull: false },
  is_active: { type: Sequelize.BOOLEAN },
  mode: { type: Sequelize.ENUM('FULLTIME','PARTTIME','ONLINE','HYBRID','DISTANCE'), allowNull: false },

  // Exam/Lab specific fields
  activity_type: { type: Sequelize.ENUM('MIDTERM','FINAL','QUIZ','PRACTICAL','ORAL','PROJECT','WORKSHOP','PRACTICAL_LAB') },
  exam_date: { type: Sequelize.DATE },
  lab_date: { type: Sequelize.DATE },
  effective_date: { type: Sequelize.DATE },
  total_marks: { type: Sequelize.INTEGER }, // exams only
  duration_minutes: { type: Sequelize.INTEGER },
  location: { type: Sequelize.STRING },
  remarks: { type: Sequelize.TEXT },
});

// Composite unique constraint
await queryInterface.addConstraint('ProgramCourses', {
  fields: ['parent_id', 'code', 'level'],
  type: 'unique',
  name: 'unique_parent_code_level'
});
```

---

## 🧩 Example Inserts

### Exam Insert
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

### Lab Insert
```js
await queryInterface.bulkInsert('ProgramCourses', [
  {
    parent_id: physicsCourse.id,   // Physics course
    type: 'LAB',
    code: 'PHYS_LAB1',
    name: 'Mechanics Lab',
    department_id: departmentId,
    level: 'DEGREE',
    is_active: true,
    mode: 'FULLTIME',              // inherited from course
    lab_type: 'PRACTICAL_LAB',
    lab_date: new Date('2026-04-10'),
    effective_date: new Date('2026-03-01'),
    duration_minutes: 180,
    location: 'Physics Lab Room 2',
    remarks: 'Bring lab coat and safety goggles'
  }
]);
```

---

## ✅ Best Practices
- Always set `parent_id` → exams and labs must belong to a course.  
- Do not duplicate `semester` or `mode` → inherit from course.  
- Use `is_active` to manage lifecycle.  
- Enforce uniqueness with `(parent_id, code, level)`.  
- Keep exam and lab fields minimal and specific to avoid schema bloat.  

---