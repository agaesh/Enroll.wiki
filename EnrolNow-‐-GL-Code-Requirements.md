<HTML><HEAD></HEAD><BODY><!--StartFragment --><p></p>
<hr />
<h2>🧾 Why a Student Enrollment System Requires GL Codes</h2>
<p>Here’s how and why GL codes are applied in your system:</p>
<h3>1. <strong>Pricing Setup</strong></h3>
<p>Each fee (tuition, lab, materials, exam) must be linked to a GL code:</p>
<ul>
<li><strong>Example</strong>: Tuition Fee → GL Code <code>4000</code> (Tuition Revenue)</li>
<li>Stored in <code>ProgramCoursePricings.gl_code</code></li>
</ul>
<p>This ensures that when a student is charged, the system knows <strong>which account</strong> to credit.</p>
<hr />
<h3>2. <strong>Invoice Generation</strong></h3>
<p>When generating invoices or enrollment charges:</p>
<ul>
<li>The system <strong>copies the GL code</strong> from the pricing definition into the invoice line.</li>
<li>This creates a <strong>financial snapshot</strong> of the transaction, including:
<ul>
<li>Base amount</li>
<li>Discounts/scholarships</li>
<li>GL code for accounting</li>
</ul>
</li>
</ul>
<hr />
<h3>3. <strong>Payment Posting</strong></h3>
<p>When a student pays:</p>
<ul>
<li>The system uses the GL code to generate a <strong>journal entry</strong>:
<pre><code>Debit: 1000 (Cash/Bank) – RM1,200  
Credit: 4000 (Tuition Revenue) – RM1,200
</code></pre>
</li>
<li>This entry is either stored internally or <strong>pushed to an external accounting system</strong> (e.g., SAP, QuickBooks).</li>
</ul>
<hr />
<h3>4. <strong>Financial Reporting</strong></h3>
<p>GL codes allow your system to:</p>
<ul>
<li>Generate reports like “Total Tuition Revenue by Semester”</li>
<li>Track income and expenses by department or program</li>
<li>Support audits and compliance with financial regulations</li>
</ul>
<hr />
<h2>✅ Summary</h2>

System Layer | GL Code Usage
-- | --
Pricing Definition | Assigns GL code to each fee type
Invoice/Charge | Snapshots GL code for each transaction
Payment Posting | Posts to correct revenue/expense account
Reporting | Enables categorized financial summaries


<hr />
<p>So yes — <strong>your student enrollment system must include GL codes</strong> if it handles any kind of financial transaction. They are the bridge between your academic system and your accounting system.</p>
<p>Would you like help designing a <code>GLAccounts</code> table and linking it to your pricing and billing models?</p>
<!--EndFragment --></BODY></HTML>