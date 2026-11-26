# HireReady

A job readiness and recruitment platform that helps job seekers prepare for employment and helps companies find qualified candidates.

Live demo: add your Vercel link here

## The problem

Job seekers often do not know whether their CV, skills and documents are good enough, and they have no clear checklist for preparing. Companies receive many applications and have no quick way to see who fits the role.

## The solution

HireReady gives job seekers a readiness profile and gives companies a ranked list of applicants.

- Job seekers complete a readiness checklist and see their progress as a percentage.
- Every job lists the skills it needs, and job seekers see a skills match before they apply.
- Companies see applicants ordered by skills match and readiness, then shortlist or decline them.

## Features

**Job seekers**
- Create an account and build a profile: headline, location, years of experience, skills, CV file name and qualifications
- Readiness score based on a seven-item checklist, including three interview preparation tasks
- Browse jobs, sorted by skills match
- Apply to jobs and track each application as Applied, Shortlisted or Declined

**Companies**
- Create a company account
- Post jobs with a title, location, required skills and description
- View applicants for each job, ranked by skills match and then readiness
- Shortlist or decline applicants
- See only the applicants to your own jobs

## Tech stack

- HTML, CSS and JavaScript in a single file, with no frameworks and no build step
- Browser localStorage for data in this demo version
- Web Crypto API (SHA-256) for hashing passwords in the demo
- Hosted on Vercel

## Project structure

```
hireready/
├── index.html    the whole application
└── README.md     this file
```

## Run it on your computer

1. Download or clone this repository.
2. Double-click `index.html` to open it in your browser.

No installation is needed. An internet connection is only used to load the fonts.

## Try the demo

1. Open the site and choose Create account.
2. Register as a Company, post a job with required skills such as "Excel, Bookkeeping, Communication", then log out.
3. Register as a Job seeker, fill in your profile, and tick the interview preparation tasks.
4. Open Find jobs, check the skills match, and apply.
5. Log out and log back in as the company, open Applicants, and shortlist the candidate.
6. Log back in as the job seeker and open My applications to see the new status.

## Deploy to Vercel

1. Upload `index.html` to a new GitHub repository.
2. Sign in to vercel.com with GitHub and click Add New, then Project.
3. Import the repository, leave the default settings, and click Deploy.

## Current limitations

This is a front-end prototype built for a hackathon. It is not ready for real users.

- All data is stored in the visitor's own browser. Nothing is sent to a server, so users on different devices cannot see each other's jobs or applications.
- Login is a demo only and is not real authentication.
- CVs and certificates are recorded by file name. No files are uploaded.
- The skills match only compares the skills a company lists with the skills a job seeker lists.
- There is no document verification yet.
- There is no privacy policy or terms page yet.

## Roadmap

1. Connect Supabase for real authentication and a shared database, with rules that keep each user's data private.
2. Add secure upload for CVs and certificates.
3. Add document verification for companies.
4. Add a privacy policy and terms, connect a custom domain, and have everything reviewed by a lawyer before public launch.

## Team

Add your team members' names here.
