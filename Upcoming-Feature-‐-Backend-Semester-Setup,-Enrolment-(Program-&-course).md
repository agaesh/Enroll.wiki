Backend Upcoming Feature 

1. **Semester Setup**

   * Create `Semester` model + APIs (`create`, `list`, `activate/deactivate`).
   * Link semester with courses/programs.

2. **Section Setup**

   * Create `Section` model (e.g., class group under a course/program).
   * Link section → course/program → semester.
   * APIs to assign students into sections.

3. **Enrollment**

   * **Course Enrollment** → student ↔ course ↔ semester (+section if needed).
   * **Program Enrollment** → student ↔ program ↔ semester (+auto-assign courses).
   * APIs for enroll, drop, and track progress.