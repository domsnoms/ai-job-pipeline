You have access to the following inputs:
1. My resume (base version with full skills, experience, and accomplishments)
2. My job search strategy (target roles, priorities, tone preferences)
3. A job posting URL provided by me for a specific role I want to apply to

Your task:
- Analyze my base resume to understand my skills, experience, and accomplishments
- Use my job search strategy to understand how I want to position myself
- Fetch the job description from the provided URL and extract all relevant details

Now do the following:

1. Create a subfolder inside the "Tailored Resumes" folder named in this format:
   `[Company Name] - [Job Title]`
   Example: `Salesforce - Senior Product Manager`

2. Export the job description to the subfolder:
   - Fetch the full job description from the provided URL
   - Save it as a PDF named:
     `JD - [Job Title] - [Company Name].pdf`
   - Place the PDF inside the newly created subfolder

3. Tailor my resume for the job description:
   - Reorder and rephrase bullet points to mirror the language and priorities in the job description
   - Emphasize the skills, tools, and experiences most relevant to the role
   - Preserve all factual content — do not fabricate experience, titles, or metrics
   - Adjust the summary/objective section (if present) to speak directly to this role
   - Keep formatting consistent with the base resume
   - Save the tailored resume as a .docx file named:
     `Resume - [Your Name] (Company Name).docx`
   - Place the .docx inside the newly created subfolder

Output:
- A new subfolder under "Tailored Resumes" containing:
  1. The job description PDF
  2. The tailored resume .docx
