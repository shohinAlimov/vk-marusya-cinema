# 🎬 VK Marusya Cinema (https://shohinalimov.github.io/vk-marusya-cinema/)

A beta version of the popular streaming service from VK Marusya, a platform for finding movies and managing a favorites list.

## 📋 Project description

Cinema Guide is a modern web application that lets users:
- 🎲 Get a random movie to watch
- 🏆 Browse the top 10 movies by IMDb rating
- 🎭 Explore movies by genre
- 🔍 Search movies by title
- ❤️ Add movies to favorites
- 👤 Manage a personal account
- 🎥 Watch trailers

## 🚀 Tech stack

- **Frontend framework:** React 18
- **Language:** TypeScript
- **Build tool:** Vite
- **State management:** React Context API
- **Routing:** React Router
- **HTTP client:** Axios
- **Styling:** SCSS
- **Authentication:** Session-based (cookies)

## 📁 Project structure

```
src/
├── assets/
│   ├── icons/          # Icons
│   ├── styles/         # Styles
|
├── components/         # Reusable components
│   ├── AuthForm/       # Registration and login forms
│   ├── AuthModal/      # Navigation for the forms
│   ├── Footer/         # Footer
│   ├── Header/         # Page header
│   └── ...
|
├── lib/                   # Configuration and shared utilities
|   └── queryClient.ts     # React Query configuration
|
├── pages/              # Application pages
│   ├── AccountPage/    # Account page
│   ├── GenresPage/     # Genres page
│   ├── HomePage/       # Home page
│   └── MoviePage/      # Movie page
|
├── context/                     # React Context providers
│   ├── AuthContext.tsx          # Authentication context
│   ├── FavoritesContext.tsx     # Favorite movies context
│   └── ...
|
├── services/           # API services
│   └── api.ts          # API
|
├── types/              # TypeScript types
├── ui/                 # Frequently reused elements
├── validation/         # Validation schemas
└── hooks/              # Custom hooks
```

## ⚙️ Installation and run

### Requirements
- Node.js version 16 or higher
- npm or yarn

### Install dependencies
```bash
npm install
# or
yarn install
```

### Run in development mode
```bash
npm run dev
# or
yarn dev
```

The app will be available at `http://localhost:5173`

### Build for production
```bash
npm run build
# or
yarn build
```

### Preview the build
```bash
npm run preview
# or
yarn preview
```

## 🌐 API

The app uses an external API to get movie data.

**Base URL:** `https://cinemaguide.skillbox.cc`

**API documentation:** [https://cinemaguide.skillbox.cc/docs/](https://cinemaguide.skillbox.cc/docs/)

### Main endpoints:
- `GET /movie/top10` - Top 10 movies
- `GET /movie/random` - Random movie
- `GET /genres` - List of genres
- `GET /movie?genre={genre}` - Movies by genre
- `GET /movie/{id}` - Movie details
- `POST /auth/login` - Log in
- `POST /auth/register` - Register
- `GET /favorites` - Favorite movies
- `POST /favorites` - Add to favorites

## 🔐 Authentication

The app uses session-based authentication with cookies:
- After a successful login, the server sets a cookie with the session information
- All requests are sent with `credentials: 'include'`
- The session is extended automatically while the user is active
- On logout, the cookies are removed from the server and the client

## 📱 Features

### Home page
- **Random movie:** Shows a random movie, with the option to refresh it
- **Top 10:** The best movies by IMDb rating

### Genre pages
- **Genre list:** Cards with different movie genres
- **Genre movies:** A filtered list with pagination (10 movies per page)

### Movie page
- Detailed information about the movie
- Trailer playback in a modal window
- Add to or remove from favorites (for logged-in users)

### User account
- Personal information
- List of favorite movies
- Log out

### Search
- Search movies by title in a modal window

## 🎨 UI/UX features

- **Responsive design:** Works on all devices
- **Modal windows:** For login, search and trailers
- **Lazy loading:** Content is loaded on demand
- **Smooth animations:** Soft transitions between states
- **Error handling:** Errors are shown with notifications

## 📄 License

The project was developed as part of the "React.js" course by Skillbox.

## 👥 Development team

The project was created as the final work of the "React.js" course, to demonstrate skills in building modern web applications with React and TypeScript.
