# 💼 JobHunt — Job Portal UI

A modern Job Portal built with React, Redux Toolkit, React Router, and Tailwind CSS as a Capstone Project.

## 🚀 Features

- 🔍 **Debounced Search** — Search by job title, company, skill, or location
- 🎛️ **Filter & Sort** — Filter by job type (Full-time, Part-time, Contract) + Sort
- ❤️ **Save Jobs** — Bookmark jobs to your profile
- ✅ **Apply to Jobs** — Apply and track application status
- 📊 **Application Tracker** — See status of all applied jobs with progress bar
- 🌙 **Dark Mode Toggle** — Full dark mode support
- ⚡ **Lazy Loading** — Pages load lazily using React.lazy + Suspense
- 📱 **Responsive Design** — Works on all screen sizes
- 🔄 **Redux State Management** — All state managed with Redux Toolkit
- 🛣️ **React Router** — Multi-page navigation (Home, Job Detail, Profile, Applied)

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| React 18 (Vite) | Frontend framework |
| Redux Toolkit | State management |
| React Router v6 | Client-side routing |
| Tailwind CSS | Styling |
| Axios | HTTP client (ready for real API) |
| React.lazy + Suspense | Lazy loading / performance |

## 📁 Project Structure

```
src/
├── app/
│   └── store.js              # Redux store
├── features/
│   └── jobs/
│       └── jobsSlice.js      # Redux slice (state, actions, async thunk)
├── components/
│   ├── Navbar.jsx            # Navigation + dark mode toggle
│   ├── JobCard.jsx           # Reusable job card
│   ├── SearchBar.jsx         # Debounced search input
│   └── Filters.jsx           # Type filter + sort dropdown
├── pages/
│   ├── Home.jsx              # Job listing page
│   ├── JobDetail.jsx         # Single job detail + apply
│   ├── Profile.jsx           # User profile + saved jobs
│   └── Applied.jsx           # Application tracker
├── App.jsx                   # Routes setup
├── main.jsx                  # Entry point
└── index.css                 # Tailwind imports
```

## ⚙️ Setup & Run

### 1. Install dependencies
```bash
npm install
```

### 2. Start development server
```bash
npm run dev
```

### 3. Build for production
```bash
npm run build
```

### 4. Deploy to Vercel
- Push to GitHub
- Go to [vercel.com](https://vercel.com)
- Import your repo → Deploy ✅

## 🌐 Connect Real API

To use a real jobs API (e.g., JSearch on RapidAPI):

1. Get your API key from [RapidAPI](https://rapidapi.com/letscrape-6bRBa3QguO5/api/jsearch)
2. In `jobsSlice.js`, replace the mock fetch with:

```js
export const fetchJobs = createAsyncThunk('jobs/fetchJobs', async () => {
  const response = await axios.get('https://jsearch.p.rapidapi.com/search', {
    params: { query: 'developer jobs in India', num_pages: '1' },
    headers: {
      'X-RapidAPI-Key': 'YOUR_API_KEY',
      'X-RapidAPI-Host': 'jsearch.p.rapidapi.com'
    }
  })
  return response.data.data
})
```

## ✅ Capstone Requirements Covered

| Requirement | Status |
|---|---|
| React (Vite) + ES6+ | ✅ |
| Redux Toolkit | ✅ |
| React Router v6 | ✅ |
| API / Async Data | ✅ (Mock + real API ready) |
| Search + Filter + Sort | ✅ |
| CRUD Operations | ✅ (Save / Apply / Remove) |
| Dark Mode | ✅ |
| Lazy Loading | ✅ (React.lazy) |
| Error Handling | ✅ (loading/failed states) |
| Deployment | ✅ (Vercel/Netlify ready) |

## 👨‍💻 Made By

**Arjun Sharma** — Capstone Project, Frontend Development
