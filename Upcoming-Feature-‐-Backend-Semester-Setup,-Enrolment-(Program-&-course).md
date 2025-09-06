Backend Upcoming Feature 

1. **Semester Setup**

   * Create `Semester` model + APIs (`create`, `list`, `activate/deactivate`).
   * Link semester with courses/programs.

Semester table Structure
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


2. **Section Setup**

   * Create `Section` model (e.g., class group under a course/program).
   * Link section → course/program → semester.
   * APIs to assign students into sections.

3. **Enrollment**

   * **Course Enrollment** → student ↔ course ↔ semester (+section if needed).
   * **Program Enrollment** → student ↔ program ↔ semester (+auto-assign courses).
   * APIs for enroll, drop, and track progress.