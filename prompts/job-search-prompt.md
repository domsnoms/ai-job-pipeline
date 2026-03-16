You have access to the following inputs:
1. My resume (skills, experience, roles, preferences)
2. My job search strategy (target roles, locations, constraints, priorities)
3. A Job Recommendations and Tracker folder consisting of all the jobs I am considering

Your task:
- Analyze my resume to understand my skills, experience level, and role fit
- Use my job search strategy to define what "relevant jobs" mean for me
- Read the CSV file and identify companies, roles, and job types I have already applied to
- Avoid suggesting duplicate roles or the same company + role combinations from any of my jobs embedded in the files contained within the job recommendations and tracker folder

Now do the following:
1. Search for new and relevant job openings that match my resume and strategy
2. Prioritize jobs posted in the last 24–48 hours
3. Rank jobs by relevance (best fit first)
4. For each job, extract:
   - Company Name
   - Job Title
   - Location
   - Job Type (remote / hybrid / onsite)
   - Experience Level
   - Job Posting Date
   - Job URL
   - Short reason why this role is a good match for me


Output:
- Create a new XLSX file named `recommended_jobs_[date]_[time].csv` inside the Job Recommendations and Tracker folder
- Store all the selected job listings in this XSLX
