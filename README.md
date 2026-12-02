# Syllabuddy
 
Upload your course syllabi (PDF). Gemini extracts the assignments, dates, attendance policy and professor/TA/office-hour info, and Syllabuddy turns that into:
 
- **Assignment tracker** – due dates, times, class, type, a "completed" checkbox, and a review step for anything Gemini extracted (yellow rows) so a wrong date doesn't slip through
- **Calendar tab** – month view, `.ics` export for Google Calendar, optional Google Calendar embed
- **Attendance tracker** – a counter per course, compared against the syllabus's attendance policy
- **Course info pop-ups** – hover a course name to see professor, email, TA, room, office hours
- **Weekly Sunday email** – what's due this week, a "did any dates change?" check, a flashcards prompt for exams/quizzes that week, and a way to mute it
- **Flashcards** – paste class notes for an exam/quiz and Gemini writes study cards
## Requirements
 
- Python 3.10 or newer (check with `python --version`)
- A Gemini API key (it has to be a Google Gemini key, not OpenAI or Anthropic)
- A terminal

### Getting a Gemini API key
 
1. Go to [Google AI Studio](https://aistudio.google.com/apikey) and sign in with a Google account.
2. Open the **API keys** page and click **Create API key**. If it asks you to pick a project, choose the default one or create a new one.
3. Copy the key and save it somewhere safe. You'll paste it into `.env` during setup.
Don't share your key or commit it to GitHub. `.env` is already in `.gitignore`, so it stays on your computer.
 

## Setup
 
Run these from inside the `syllabuddy` folder (the one that contains `pyproject.toml`).
 
**1. Install the dependencies**
 
```bash
python -m pip install -e ".[dev]"
```
 
 
**2. Create your `.env` file**
 
```bash
cp .env.example .env
```
 
Only do this once. Running it again overwrites `.env` and erases your API key.
 
**3. Add your API key**
 
```bash
open -e .env
```
 
This opens the file in TextEdit on a Mac. Any text editor works. Set these lines:
 
```
GEMINI_API_KEY=your-key-here
GEMINI_MODEL=gemini-3.5-flash-lite
APP_URL=http://localhost:5001
```
 
**4. Run the app**
 
```bash
PORT=5001 python -m syllabuddy.app
```
 
Then go to **http://localhost:5001** in your browser.

 
We use port 5001 because on newer Macs, AirPlay Receiver already uses port 5000, and you'll get a blank page or a 403 error. On Windows and Linux, port 5000 should work, so you can run `python -m syllabuddy.app` and go to http://localhost:5000.

 
## Try the parser alone
 
To see what Gemini extracts from a syllabus without opening the web app:
 
```bash
python scripts/parse_cli.py path/to/your_syllabus.pdf --year 2026 --no-save
```
 
`--no-save` prints the results without writing to the database. You can pass more than one PDF.
 
## Weekly email
 
Fill in the `SMTP_` lines in `.env` first. For Gmail, use `smtp.gmail.com`, port `587`, and an App Password (not your regular password).

### Making a Gmail App Password
 
1. Turn on 2-Step Verification for your Google account if it isn't already on (Google Account > Security > 2-Step Verification). App passwords don't show up without it.
2. Go to [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords) and sign in if asked.
3. Type a name you'll recognize, like `Syllabuddy`, and click **Create**.
4. Google shows a 16-character password. Copy it now, because you can't view it again later. Paste it into `.env` as `SMTP_PASSWORD`, without the spaces.
Set `SMTP_USER` to your Gmail address, and `SMTP_FROM` to something like `Syllabuddy <you@gmail.com>`.
 
If the App passwords page isn't available, it's usually because the account is a school or work account, or because 2-Step Verification is set up with only security keys. Use a personal Gmail account instead. Changing your Google password also deletes your app passwords, so you'd need to make a new one.
 
```bash
python scripts/send_weekly.py --dry-run     # print it
python scripts/send_weekly.py               # send it
```
 
The Weekly email page in the app also has a "Send test email" button. The student's address and the on/off switch are on that page too.
 
To send it every Sunday morning, schedule it with cron:
 
```
0 8 * * 0 cd /path/to/syllabuddy && python scripts/send_weekly.py
```
 
## Layout
 
| File | What it does |
|---|---|
| `syllabuddy/schemas.py` | Defines the structure Gemini's response has to follow, and checks and cleans up the extracted data before it is saved. |
| `syllabuddy/gemini_client.py` | Sends syllabi and notes to Gemini to get back extracted course info and flashcards, and retries if a request fails. |
| `syllabuddy/db.py` | Stores the courses, assignments, attendance counts and settings in a local SQLite database. |
| `syllabuddy/attendance.py` | Compares the classes a student has missed against each syllabus's attendance policy to show how it affects their grade. |
| `syllabuddy/ics.py` | Builds the `.ics` calendar file that can be imported into Google Calendar. |
| `syllabuddy/emailer.py` | Writes the weekly email with the week's deadlines and sends it through SMTP. |
| `syllabuddy/app.py` | Runs the Flask server that connects the front end to everything else. |
| `syllabuddy/templates/index.html` | Contains the whole front end, including the Overview, Assignments, Calendar, My classes, Attendance and Weekly email pages. Colors and fonts are CSS variables at the top of the file. |
| `scripts/parse_cli.py` | Runs the syllabus parser from the terminal on one or more PDFs, without opening the web app. |
| `scripts/send_weekly.py` | Sends the weekly email from the terminal, so it can be scheduled with cron. |
| `tests/` | Holds the automated tests, which run offline with a fake Gemini backend (`pytest`). |
 
## Known limitations and possible future improvements
 
- Syllabuddy is a single user per database (no logins). To support multiple students, we would need to host the app, add accounts and logins, and add a `user_id` column.
- Class meeting times use floating times (no timezones), so they land at the same clock time in any calendar.
- Syllabus dates that only list a week number and no date are left blank for the student to fill in.
- The weekly email needs something to run the script on a schedule while your computer is on.
- As is, if you export your assignment tracker into your Google Calendar using an `.ics` calendar file, any changes will not by synchronized across platforms (e.g. changes in the Syllabuddy assignment tracker will change the Syllabuddy calendar tab but not the Google Calendar events)
 
