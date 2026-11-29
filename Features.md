# Features

User story numbers refer to [User_Stories.md](https://github.com/CobyBurah/GroupD-SOEN341/blob/main/User_Stories.md); each story is a GitHub issue with its tasks and acceptance tests as sub-issues.

## Accounts and profiles

- Register as a job seeker or recruiter, log in, log out, forgot/reset password by email.
- One account can hold both roles and switch between them from the header.
- Seekers edit a professional profile (headline, location, bio); everyone can change name, email and password, or delete their account.

## Resumes

- Upload PDF or DOCX resumes (5 MB max, stored in a private bucket), keep several, replace or delete them, and open them in the browser.
- When a resume is replaced after applying, the recruiter still sees the exact version that was submitted.

## Job search (`/jobs`)

- Lists open postings from recruiters; archived, deleted and past-deadline postings are hidden.
- Search by keyword and location, filter by category, employment type and workplace type (on-site, hybrid, remote), with pagination.
- Job detail page with the full description, deadline and an Apply or Save button.

## Applications (`/applications`)

- Apply with a chosen resume and get a confirmation. Applying to a closed or past-deadline posting is refused by the database.
- Track each application through Applied, Under Review, Interview, Offered, Rejected, with a timeline of every status change.
- Filter the history by status; withdraw an application.
- **Activity analytics:** a chart of applications submitted over time with a selectable range, and a count per status.

## Saved jobs (`/favourites`)

Save jobs to come back to; saved jobs also get deadline reminders.

## Recruiter dashboard (`/recruiter`)

- Create, edit, archive, restore and delete postings, with an application count on each.
- Location autocomplete (Geoapify) and an application deadline that is validated on publish and edit.
- For each posting, view the applications, filter by status and date range, open the submitted resume and update the status.

## Notifications (bell and `/notifications`)

- Recruiters are notified of new applications; seekers are notified of status changes and interview invitations.
- Deadline reminders for saved or applied jobs closing within 3 days.
- Unread count in the header, an Unread filter and mark-as-read.

## AI features

- **AI resume feedback** on the Resumes page.
- **AI job matching** at `/job-matches`.

Details on the [[AI Features]] page.
