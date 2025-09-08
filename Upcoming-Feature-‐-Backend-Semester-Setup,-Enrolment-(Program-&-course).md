# Backend Upcoming Features

## 1. Semester Setup

* **Features**:

  * Create `Semester` model + APIs (`create`, `list`, `activate/deactivate`).
  * Link semester with courses/programs.

* **Semester Table Structure**:

```sql
CREATE TABLE Semester (
    id INT PRIMARY KEY AUTO_INCREMENT,
    semester_name VARCHAR(40) NOT NULL,
    seq_no INT NOT NULL,  -- 1, 2, 3 …
    start_date DATETIME,
    end_date DATETIME,
    status VARCHAR(20),
    intake_id INT NOT NULL,
    created_date DATETIME,
    updated_date DATETIME,
    remarks VARCHAR(255),
    CONSTRAINT fk_semester_program FOREIGN KEY (intake_id) REFERENCES program_courses(id),
    CONSTRAINT uq_program_semester UNIQUE (intake_id, seq_no) -- prevent duplicates
);
```

---

## 2. Section Setup

* **Features**:

  * Create `Section` model (e.g., class group under a course/program).
  * Link section → course/program → semester.
  * APIs to assign students into sections.

```sql
CREATE TABLE sections (
    id INT PRIMARY KEY AUTO_INCREMENT,
    section_name VARCHAR(50) NOT NULL, -- e.g., "Section A", "Group 1"
    course_id INT NOT NULL,
    semester_id INT NOT NULL,
    capacity INT, -- optional, how many students max
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    remarks VARCHAR(255),

    CONSTRAINT fk_section_course FOREIGN KEY (course_id) 
        REFERENCES program_courses(id),
    CONSTRAINT fk_section_semester FOREIGN KEY (semester_id) 
        REFERENCES Semester(id),
    CONSTRAINT fk_section_semester FOREIGN KEY (semester_id) 
        REFERENCES Semester(id)


    -- Prevent duplicate section names within the same course & semester
    CONSTRAINT uq_section UNIQUE (course_id, semester_id, section_name)
);
```

---

## 3. Enrollment

* **Course Enrollment**:

  * student ↔ course ↔ semester (+section if needed).
* **Program Enrollment**:

  * student ↔ program ↔ semester (+auto-assign courses).
* **Features**:

  * APIs for enrollment management.
  * Validation to prevent duplicate enrollments.
rop, and track progress.

```sql
CREATE TABLE enrollments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    student_id INT NOT NULL,
    course_id INT NOT NULL,
    semester_id INT NOT NULL,
    section_id INT NULL,
    enrollment_date DATE DEFAULT CURRENT_DATE,
    status ENUM('ACTIVE', 'DISABLE', 'COMPLETE', 'DELETE') DEFAULT 'ACTIVE',
    grade VARCHAR(5),
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    remarks VARCHAR(255),

    CONSTRAINT fk_enrollment_student FOREIGN KEY (student_id) 
        REFERENCES students(student_id),
    CONSTRAINT fk_enrollment_course FOREIGN KEY (course_id) 
        REFERENCES program_courses(id),
    CONSTRAINT fk_enrollment_semester FOREIGN KEY (semester_id) 
        REFERENCES Semester(id),
    CONSTRAINT fk_enrollment_section FOREIGN KEY (section_id) 
        REFERENCES Sections(id)

    -- Composite unique key to avoid duplicate enrollments
    CONSTRAINT uq_enrollment UNIQUE (student_id, course_id, semester_id)
);
```