# Building a FileSure Dashboard (2)

**User:** Anonymous  
**Created:** 12/31/2026 23:16:46  
**Updated:** 12/31/2026 23:31:19  
**Exported:** 12/31/2026 23:35:46  
**Link:** [https://chatgpt.com/c/6b369506-06e0-83ec-826d-bcc9e18ac937](https://chatgpt.com/c/6b369506-06e0-83ec-826d-bcc9e18ac937)  

## Response:
31/12/2026, 11:15:25 pm · gpt-6

Correct\! **B - S1171** ✅

S1171 was filed on 15 December 2022, while S1166 was filed on 27 October 2022. Since both are for FY 2021-22, we select the latest filing, S1171.

## Lesson 2 - Understanding the remaining code

Let's understand three important concepts in `processFilings.js`\.

### 1\. Grouping accounts by financial year

```javascript
const groupedAccounts = {};

accountFilings.forEach((filing) => {
  const year = filing.financial_year;

  if (!groupedAccounts[year]) {
    groupedAccounts[year] = [];
  }

  groupedAccounts[year].push(filing);
});
```

**Simple explanation\:**

- First, we create an empty object.
- Then, we go through every Accounts filing.
- We check its financial year.
- We put that filing inside the matching year's group.

For example\:

```javascript
{
  "2021-22": [S1166, S1171],
  "2022-23": [S1204],
  "2023-24": [S1239]
}
```

Now we can easily compare different filings belonging to the same financial year.

### 2\. Calculating revenue growth

```javascript
growth = ((item.revenue - previousRevenue) / previousRevenue) * 100;
```

This calculates the percentage change in revenue compared with the previous available financial year.

Example\:

- Previous revenue = ₹100 lakh
- Current revenue = ₹150 lakh

Growth\:

$$
\frac{150-100}{100}\times100 = 50\%
$$

So, revenue increased by 50%.

### 3\. Returning processed data

At the end\:

```javascript
return {
  originalCount,
  uniqueCount,
  duplicateIds,
  accountCount,
  financialData,
  missingYears
};
```

This sends all the processed information back to `App.jsx`\.

Think of `processFilings.js` as the **data-processing department** and `App.jsx` as the **department that displays the results**\.

---

## Quick check

**Why do we use `null` for FY 2020-21 instead of `0`?**

A. Because no accounts filing was found for that year.

B. Because the company had zero revenue.

C. Because the data is incorrect.

[Submit answer]

## Prompt:
31/12/2026, 11:16:47 pm

next

## Response:
31/12/2026, 11:16:47 pm · gpt-6

Great\! Let's move to the next file. We've understood how `processFilings.js` cleans and prepares the data.

# Lesson 3 - Understanding `App.jsx`

This is the main file of our React application. It takes the processed data and displays it on the website.

Let's understand it step by step.

## 1\. Importing libraries

At the top of `App.jsx`, you'll see imports similar to these\:

```jsx
import { useEffect, useState, useMemo } from "react";

import {
  Search,
  Building2,
  FileText,
  TrendingUp
} from "lucide-react";

import {
  LineChart,
  Line,
  XAxis,
  YAxis,
  Tooltip,
  ResponsiveContainer
} from "recharts";

import { processFilings } from "./utils/processFilings";
```

What do they do?

| Import | Purpose |
|--------|--------|
| React hooks | Manage data and application behaviour |
| Lucide React | Display icons |
| Recharts | Create financial charts |
| processFilings | Clean and process company data |

## 2\. Loading company data

One important part of our code\:

```jsx
useEffect(() => {
  async function loadData() {
    const response = await fetch("/filings.json");
    const data = await response.json();

    const processed = processFilings(data.filings);

    setDashboardData(processed);
  }

  loadData();
}, []);
```

**In simple words\:**

1. React opens the application.
2. `fetch()` reads our `filings.json` file.
3. The JSON data is converted into JavaScript data.
4. `processFilings()` cleans and processes the records.
5. `setDashboardData()` saves the processed result so React can display it.

The empty array `[]` means this effect runs when the component first loads, rather than after every render.

## 3\. Understanding useState

Example\:

```jsx
const [activeSection, setActiveSection] = useState("Overview");
```

This stores which dashboard section is currently selected.

When someone clicks Financials\:

```jsx
setActiveSection("Financials");
```

React updates the state and displays the Financials section.

That's how our sidebar navigation works without reloading the entire page.

---

## Remember this for your interview

**Question: How does your dashboard load and display company data?**

You can answer\:

"I stored the company filing records in a JSON file. In React, I used fetch to load the data and passed it to a separate processing function. That function handles duplicate records, financial unit conversion and selects the latest accounts filing. Then I used React state to display the processed data in different dashboard sections."

## Quick check

What is the main purpose of `useState()` in our project?

A. To create financial charts

B. To store and update information in the UI

C. To read JSON files

[Submit answer]

Next, we'll understand how the **search, filters, buttons and financial charts** actually work in our dashboard.

## Prompt:
31/12/2026, 11:17:05 pm

B

## Response:
31/12/2026, 11:17:05 pm · gpt-6

(Correct\! 🎉)

**B - To store and update information in the UI.**

For example, when you click **Financials** in the sidebar, `useState()` updates the selected section and React displays the Financials page without refreshing the website.

# Lesson 4 - Search, filters and buttons

Let's understand how our dashboard becomes interactive.

### 1\. Search functionality

Our code uses a state variable\:

```jsx
const [search, setSearch] = useState("");
```

When you type something in the search box, `setSearch()` updates the value.

For example, if you search `S1001`, the dashboard can filter the filing records and show the matching result.

### 2\. Filtering records

We use JavaScript's `.filter()` method.

```jsx
const filteredFilings = filings.filter((filing) => {
  return filing.id.toLowerCase().includes(search.toLowerCase());
});
```

**Simple explanation\:**

- `.filter()` checks every filing.
- `.includes()` checks whether the ID contains your search text.
- Matching records are returned.
- Non-matching records are hidden from the results.

### 3\. Button functionality

For example\:

```jsx
<button onClick={() => setActiveSection("Financials")}>
  Financials
</button>
```

`onClick` detects the click and updates the active section.

### 4\. Financial charts

We use **Recharts** to display revenue and profit visually.

```jsx
<ResponsiveContainer width="100%" height={300}>
  <LineChart data={dashboardData.financialData}>
    <XAxis dataKey="year" />
    <YAxis />
    <Tooltip />
    <Line dataKey="revenue" />
  </LineChart>
</ResponsiveContainer>
```

What each component does\:

| Component | Purpose |
|--------|--------|
| ResponsiveContainer | Adjusts chart size |
| LineChart | Creates a line chart |
| XAxis | Shows financial years |
| YAxis | Shows financial values |
| Tooltip | Shows values on hover |
| Line | Draws the revenue line |

---

## Quick interview check

**Question\:** Why did we use Recharts instead of displaying all financial figures in a simple table?

A. To visually understand financial trends and comparisons.

B. To store company data.

C. To remove duplicate filings.

[Submit answer]

## Prompt:
31/12/2026, 11:17:11 pm

A

## Response:
31/12/2026, 11:17:11 pm · gpt-6

(Correct\! 🎉)

**A — To visually understand financial trends and comparisons.**

A table gives exact numbers, while a chart helps us quickly understand whether revenue and profit are increasing or decreasing.

# Lesson 5 – Understanding the complete project architecture

Now let's connect everything we've learned.

**filings.json**

Original 19 company filing records

**processFilings.js**

Deduplication, unit conversion, latest filing selection and missing-year detection

**Processed data**

Cleaned financial records and quality information

**App.jsx**

React state, navigation, search, filters and charts

**FileSure Company Story Dashboard**

Six interactive sections showing company intelligence

## What we've learned

- `filings.json` – stores the original data.
- `processFilings.js` – processes and cleans the data.
- `App.jsx` – controls the dashboard.
- React – manages the UI and interactions.
- Recharts – visualizes financial information.
- Lucide React – provides icons.
- Tailwind CSS – helps style the interface.

## Final project understanding test

Imagine the company has two accounts filings for the same financial year. One is older and one is newer.

**Which part of our project decides which filing should be displayed?**

A. processFilings.js

B. Tailwind CSS

C. Lucide React

D. Recharts

[Submit answer]

After this, we'll do a **mock FileSure project interview** so you can confidently explain what you built, why you built it and how it works.

## Prompt:
31/12/2026, 11:17:19 pm

A

## Response:
31/12/2026, 11:17:19 pm · gpt-6

(Absolutely correct\! 🎉)

**A — `processFilings.js`**

It handles duplicate IDs, groups accounts by financial year, compares filing dates and selects the latest version.

You're understanding the project architecture well\!

# Final Lesson – FileSure project mock interview

Now let's practise explaining your actual project as if the FileSure interviewer is sitting in front of you.

I'll ask one question at a time. You answer in your own simple English. I'll correct your answer and help you improve it without making it sound memorised.

**Interviewer – FileSure**

**Question 1: Tell me about the project you built.**

Explain\:

- What is FileSure Company Story?
- What problem does it solve?
- What does your dashboard show?

[Textarea placeholder: I built a company intelligence dashboard that\.\.\.] (Current value unavailable.)

[Submit my answer]

Don't worry about grammar or perfect English. I want to see how naturally you can explain what you actually built.

## Prompt:
31/12/2026, 11:17:36 pm

lets deploy this

## Response:
31/12/2026, 11:17:37 pm · gpt-6

Let's deploy your FileSure Company Story dashboard\! 🚀

We'll use **Vercel**\. It's a good option for your React + Vite project because it can build and host the website directly from GitHub.

We'll do it step by step, and make sure the live website works before submitting your assignment.

### Step 1 - Prepare the project

Open your project in VS Code and open the terminal.

Run\:

```powershell
npm run build
```

This checks whether your application is ready for production deployment and creates a `dist` folder.

Expected result

```text
✓ built successfully
dist/index.html
dist/assets/...
```

### Step 2 - Push your project to GitHub

Before deploying through Vercel, we need your latest project code on GitHub.

**Have you already created a GitHub repository and pushed this FileSure project to it?**

If not, we'll do that together first.

## Prompt:
31/12/2026, 11:17:57 pm

okay , done

## Response:
31/12/2026, 11:17:57 pm · gpt-6

Perfect\! Now let's connect your GitHub repository to Vercel.

## Step 3 - Deploy using Vercel
[![Vercel & Formspree | Simple Hosting & Form Solution](https://images.openai.com/static-rsc-4/SmL-uwOCJSfJTj7cnDVsz6RIGFPrrF4ScG3-abdrJGIXLtoHbtE6DmdLJAzvvLPmBTrpSZVNtpechqUdLJq0DrH_GzBG0sufFxBD7PmWOYHfrn30zik9tB3LwhWHRkwrnDAzqPG41d_JaqlHE1z4S6W8PXcupWRCYvs74KFExv1OXHcIxCczxdtQJqPVSRjH?purpose=fullsize)](https://www.traversymedia.com/blog/vercel-formspree)

1. Open [Vercel – New Project](https://vercel.com/new?utm_source=chatgpt.com)\.
2. Sign in using your GitHub account.
3. Find your FileSure project repository.
4. Click **Import**\.

## Step 4 - Configure the project

Check these settings\:

| Setting | Value |
|--------|--------|
| Framework Preset | Vite |
| Root Directory | `./` |
| Build Command | `npm run build` |
| Output Directory | `dist` |
| Install Command | `npm install` |

Keep the other settings as default.

Then click **Deploy**\.

[![Deploy a mobile checkout using Vercel - Paddle Developer](https://images.openai.com/static-rsc-4/D0vAIhBB7CaMrSzff4KVwc-Jj3b3r3EGHRFLmTZ7bIZCLBtuHyq8fh9OIm5igTu3lvhS0AxkLMSBPM90b0kdAczI7uo8XtpcfyoCMilsUUPUlkn8ts2GA9Hlr6iPd_Unx_OVpIAaBgNAQsBF-ePhEMF0in_GYaWY5vYlwPtq2-MbohsTSDb8pAmPNtUPAvT3?purpose=fullsize)](https://developer.paddle.com/build/mobile-apps/nextjs-vercel-mobile-app-starter-kit)

Once deployment finishes, Vercel will give you a live website URL.

**Do this and tell me what you see\:** Is the deployment successful, or is Vercel showing an error?

## Prompt:
31/12/2026, 11:18:19 pm

lets me push in githhub first

## Response:
31/12/2026, 11:18:19 pm · gpt-6

Yes\! Let's push your latest FileSure project to GitHub first. We'll do it using VS Code terminal. 🚀

## Step 1 - Open your project folder

Open PowerShell terminal inside your project folder\:

```powershell
cd C:\Users\shiva\filesure-story
```

## Step 2 - Check Git status

Run\:

```powershell
git status
```

This shows which files have changed and need to be uploaded.

## Step 3 - Add your project files

```powershell
git add .
```

## Step 4 - Commit your changes

```powershell
git commit -m "Complete FileSure company story dashboard"
```

## Step 5 - Push to GitHub

```powershell
git push origin main
```

(Expected result)

Your latest code should now appear in your GitHub repository.

**One thing\:** If Git shows an error such as `src refspec main does not match any`, don't worry. Send me the terminal screenshot and I'll help you fix it.

Let's start with **Step 2**\. Run `git status` and share the output.

## Prompt:
31/12/2026, 11:20:28 pm

give me readme file

## Response:
31/12/2026, 11:20:29 pm · gpt-6

Here's a professional but beginner-friendly README for your FileSure assignment. Create a file named **`README.md`** in your project root (`filesure-story`\) and paste this\:

**document: **

# FileSure - Company Story Dashboard

An interactive company intelligence dashboard that transforms raw company filing records into a clear and understandable business story.

## About the Project

This project was built as part of the FileSure AI Builder Intern take-home assignment.

The dashboard analyses fictional company filing data for **Tarangini Packaging Private Limited** and presents important company information, financial performance, corporate events, and data quality observations in one place.

Instead of making users manually go through multiple filing records, the dashboard helps them understand the company's journey through visualisations and structured insights.

## Features

- **Company Overview:** Displays company profile, incorporation date, latest revenue, latest profit, and filing statistics.
- **Financial Performance:** Visualises yearly revenue and profit using interactive charts.
- **Company Timeline:** Shows important corporate events and changes over time.
- **Company Information:** Displays available director, shareholder, and loan-related information.
- **Data Quality Checks:** Highlights duplicate records, missing filings, unusual financial changes, mixed financial units, and date inconsistencies.
- **Filing Explorer:** Allows users to search, filter, and inspect individual filing records.

## Tech Stack

- React.js - Frontend development
- JavaScript - Application logic and data processing
- Vite - Development and build tool
- Tailwind CSS - Styling
- Recharts - Financial data visualisation
- Lucide React - Icons
- JSON - Company filing data storage

## Project Structure

```text
filesure-story/
├── public/
│   └── filings.json
├── src/
│   ├── utils/
│   │   └── processFilings.js
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js
```

## Data Processing

The application processes the original filing records before displaying them.

The processing logic includes:

1. Identifying duplicate filing IDs.
2. Removing duplicate records for counting and analysis.
3. Converting financial values into a common unit (₹ lakh).
4. Grouping account filings by financial year.
5. Selecting the latest available account filing for each financial year.
6. Identifying financial years with missing account filings.
7. Calculating year-over-year revenue growth.

Missing financial information is represented as unavailable rather than being treated as zero.

## Data Quality

The dashboard highlights potential data quality concerns to help users identify records that may require further review.

These observations are informational and do not automatically establish that a filing is incorrect or fraudulent. Original records should be reviewed before drawing conclusions.

## Getting Started

### Prerequisites

- Node.js
- npm
- Git

### Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Move into the project directory:

```bash
cd filesure-story
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed in your terminal, usually:

```text
http://localhost:5173
```

### Production Build

To create a production build:

```bash
npm run build
```

The generated production files are stored in the `dist` directory.

## Deployment

The project can be deployed using Vercel by connecting the GitHub repository.

- Framework: Vite
- Build command: `npm run build`
- Output directory: `dist`

## Important Note

The company and its filing information used in this project are fictional and provided for the assignment. They do not represent actual company records.

## Author

**Manish Yadav**

GitHub: [Manishyadav0584](https://github.com/Manishyadav0584)

---

Built as part of the FileSure AI Builder Intern take-home assignment.

### Before pushing to GitHub

Replace `YOUR_GITHUB_REPOSITORY_URL` with your actual repository URL.

Also, once deployment is complete, add your live Vercel URL under the Deployment section.

**Next\:** Save `README.md`, then run\:

```powershell
git add README.md
git commit -m "Add project README"
git push origin main
```

## Prompt:
31/12/2026, 11:20:52 pm

done

## Response:
31/12/2026, 11:20:53 pm · gpt-6

Awesome\! 🎉 Your README is ready and pushed to GitHub.

Now let's finish the deployment.

### Step 1 - Open Vercel

[Open Vercel – Import Project](https://vercel.com/new?utm_source=chatgpt.com)

1. Sign in with GitHub.
2. Select your `filesure-story` repository.
3. Click **Import**\.
4. Check the settings\:
   
   - Framework: Vite
   - Build Command: `npm run build`
   - Output Directory: `dist`
5. Click **Deploy**\.

### Step 2 - Verify deployment

Once deployed, open the live URL and check\:

- Overview loads correctly.
- Financial charts display data.
- Sidebar navigation works.
- Search and filters work.
- Data Quality section displays all checks.

**Tell me once you see the Vercel deployment screen.** We'll complete it together\!

## Prompt:
31/12/2026, 11:21:52 pm

its showing this-&#x20;

### New Project

1. cloning from GitHub

   [github**Manishyadav0584/Filesure-story**](https://github.com/Manishyadav0584/Filesure-story)

   [svgmain](https://github.com/Manishyadav0584/Filesure-story)

Create a Git repository to easily update your project after deploying it. Every push to that Git repository will be deployed automatically.

Git Scope

Private Repository Name

svg

A Project name can only contain up to 100 lowercase letters, digits, and the characters '.', '\_', and '-'.

---

Vercel Team

**Hobby**

## Response:
31/12/2026, 11:21:52 pm · gpt-6

Perfect\! You're on the correct Vercel **New Project** page. Your GitHub repository is connected. 🎉

I can see one small thing: Vercel is asking you to enter a valid project name.

### Step 1 - Project settings

Enter these values\:

| Field | Value |
|--------|--------|
| Project Name | `filesure-story` |
| Git Repository | `Manishyadav0584/Filesure-story` |
| Vercel Team | Hobby |

The project name must be lowercase, so use `filesure-story`\.

### Step 2 - Build settings

Scroll down and check\:

- Framework Preset: **Vite**
- Root Directory: `./`
- Build Command: `npm run build`
- Output Directory: `dist`
- Install Command: `npm install`

### Step 3 - Deploy

Click **Deploy**\.

Wait for Vercel to finish building your project.

[![Vercel - Deployment - Web | TurboStarter](https://images.openai.com/static-rsc-4/1_IrhWYt8rExfPeE3mTVFj_zyKDTtluHWrVaEut1ae1KoyGgN2FyHfm0A63mWeoVFMjKsx3RAAbB0hV1W0HXs4Md6jSgXgKZnxW0xPMZN7YxMJPFwUZTYv6Igt9sZ3ugn3tdG2KOnotL6e89LZFu4mtkgPxjnhWWA6Evop2BQwbFlzqeUKydtJLveAHsIsJf?purpose=fullsize)](https://www.turbostarter.dev/docs/web/deployment/vercel)

**Do this first and send me the next screen or deployment result.** We'll verify your live dashboard together.

## Prompt:
31/12/2026, 11:23:11 pm

finallyyyy its live-&#x20;

### New Project

1. cloning from GitHub

   [github**Manishyadav0584/Filesure-story**](https://github.com/Manishyadav0584/Filesure-story)

   [svgmain](https://github.com/Manishyadav0584/Filesure-story)

Create a Git repository to easily update your project after deploying it. Every push to that Git repository will be deployed automatically.

Git Scope

Private Repository Name

svg

A Project name can only contain up to 100 lowercase letters, digits, and the characters '.', '\_', and '-'.

---

Vercel Team

**Hobby**

## Response:
31/12/2026, 11:23:11 pm · gpt-6

MANISHHHH\!\! 🎉🚀 FINALLYYYY\!

Your FileSure Company Story dashboard is LIVE\! That's a big milestone, especially because you built it from scratch and worked through the React, data processing, UI and deployment issues yourself.

**Now let's do three final things before submitting\:**

1. **Open your live website** and copy the actual Vercel URL.
2. **Test the live version** – Overview, Financials, Timeline, Company, Data Quality and Filings. Make sure the data loads and buttons work.
3. **Save your submission details** – GitHub repository, live website URL, and README.

### One last thing\!

Send me your **actual Vercel live URL**\.

I'll help you prepare the final submission for FileSure, including the live link and GitHub link. You've come a long way\! ❤️

## Prompt:
31/12/2026, 11:25:02 pm

[https://filesure-story-dashboard.vercel.app/](https://filesure-story-dashboard.vercel.app/)

## Response:
31/12/2026, 11:25:02 pm · gpt-6

LET'S GOOOOO\!\! 🎉🔥

Your FileSure project is officially deployed\!

**FileSure - Company Story Dashboard**

(Live)

## Tarangini Packaging Private Limited

Your deployed React company intelligence dashboard

[Open Live Website](https://filesure-story-dashboard.vercel.app/)

[Copy Live URL]

### Your project links

- **Live website\:** [filesure-story-dashboard.vercel.app](https://filesure-story-dashboard.vercel.app/?utm_source=chatgpt.com)
- **GitHub repository\:** [github.com](https://github.com/Manishyadav0584/Filesure-story?utm_source=chatgpt.com)

### Final submission checklist

- [x] React application built
- [x] Company filing data integrated
- [x] Data processing implemented
- [x] Interactive dashboard created
- [x] README added
- [x] GitHub repository updated
- [x] Vercel deployment completed
- [ ] Final live website testing
- [ ] Prepare AI conversation links and demo video, if required by the assignment

**My suggestion\:** Before submitting, open the live website in an incognito window and check that all six sections load correctly.

You've gone from knowing very little about React to building and deploying a complete company intelligence dashboard. Be proud of that\! ❤️



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)