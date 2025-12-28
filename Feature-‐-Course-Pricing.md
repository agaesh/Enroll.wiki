<html>
<body>
<!--StartFragment--><html><head></head><body>
<hr><h1><strong>Program Courses, Pricing, and Promotions (Simplified Design)</strong></h1><h2><strong>1. Overview</strong></h2><p>This system manages <strong>Programs and Courses</strong>, including their <strong>base price</strong> and <strong>promotions/discounts</strong>, using a <strong>simple, maintainable structure</strong>:</p><ul><li><p><strong>Base price</strong> stored in <code inline="">program_courses</code>.</p></li><li><p><strong>Promotions/discounts</strong> stored in a single <code inline="">promotions</code> table.</p></li><li><p><strong>Final applied fee</strong> calculated via a <strong>stored procedure</strong> at enrollment, after checking <strong>student eligibility</strong>.</p></li></ul><hr><h2><strong>2. Program Courses Table</strong></h2><pre><code class="language-sql">Table program_courses {
  id int [pk, increment]
  parent_id int [ref: &gt; program_courses.id]        -- links course to program
  type varchar(10) [not null]                     -- 'Program' or 'Course'
  code varchar(20) [not null, unique]            -- program/course code
  name varchar(150) [not null]                    -- program/course name
  department_id int [ref: &gt; departments.department_id]
  credit_hours int
  semester int
  level varchar(20)                               -- e.g., Diploma, Degree (only for Program)
  is_active boolean [default: true]
  mode ProgramMode
  price decimal(10,2) [null]                      -- base price of course/program
  created_at datetime [default: `now()`]
  updated_at datetime [default: `now()`]
}
</code></pre><h3><strong>Why Store Base Price Here</strong></h3><ul><li><p>Represents the <strong>default cost</strong> for all students.</p></li><li><p>Serves as the <strong>reference point</strong> for fee calculation.</p></li><li><p>Keeps historical data clean and avoids duplicating pricing information across enrollments.</p></li></ul><hr><h2><strong>3. Promotions Table</strong></h2><pre><code class="language-sql">promotions
----------
id
name                  -- e.g., "Early Bird 10%"
type                  -- 'percentage' or 'fixed'
value                 -- e.g., 10% or $50
start_date
end_date
criteria              -- e.g., enrollment date, GPA, student type
is_active boolean     -- indicates if promotion is active
</code></pre><h3><strong>Promotion Criteria</strong></h3><ul><li><p><strong>Date-based:</strong> Early-bird discounts (enroll before a certain date).</p></li><li><p><strong>Student-based:</strong> Scholarships, GPA requirements, alumni, or other categories.</p></li><li><p><strong>Course-based:</strong> Only certain courses have the promotion.</p></li></ul><hr><h2><strong>4. Fee Calculation Flow</strong></h2><ol><li><p><strong>Student selects a course/program</strong>.</p></li><li><p>System fetches the <strong>base price</strong> from <code inline="">program_courses</code>.</p></li><li><p>System checks <strong>eligible promotions</strong> for the student and course:</p><ul><li><p>Active date range</p></li><li><p>Student criteria (GPA, category, etc.)</p></li></ul></li><li><p><strong>Stored procedure</strong> calculates the <strong>final applied fee</strong>:</p></li></ol><pre><code class="language-text">applied_fee = base_price
if eligible percentage discount:
    applied_fee = applied_fee * (1 - discount_percentage / 100)
if eligible fixed discount:
    applied_fee = applied_fee - discount_amount
add any extra fees if required
</code></pre><ol start="5"><li><p>Store the <strong>applied fee</strong> in the <code inline="">enrollments</code> table.</p></li></ol><hr><h2><strong>5. Benefits of This Simplified Design</strong></h2><ul><li><p>Only <strong>two tables</strong> (<code inline="">program_courses</code> + <code inline="">promotions</code>).</p></li><li><p><strong>Centralized base price</strong> avoids duplication.</p></li><li><p><strong>Stored procedure</strong> handles all complex calculations and eligibility checks.</p></li><li><p>Flexible for future additions: new types of promotions can be added to the <code inline="">promotions</code> table.</p></li><li><p>Maintains <strong>historical accuracy</strong> of fees.</p></li></ul><hr><p>✅ <strong>Summary</strong></p>
Step | Table / Action
-- | --
Base price | program_courses.price
Promotions | promotions table with criteria
Fee calculation | Stored procedure checks eligibility and calculates applied_fee
Applied fee storage | enrollments.applied_fee

<hr><p>This design is <strong>simple, clean, and scalable</strong>, avoiding unnecessary linking tables while keeping full control over discounts, promotions, and final pricing.</p></body></html><!--EndFragment-->
</body>
</html># # 