# Social Media Dashboard

A modern React-based social media dashboard application that displays user profiles, posts, albums, and photos. Built with Redux for state management and Material-UI for a clean, responsive interface.

## 🚀 Features

- **User Management**: Browse and view user profiles with detailed information
- **Posts & Comments**: View user posts and their associated comments
- **Albums & Photos**: Explore user photo albums with image galleries
- **Responsive Design**: Material-UI components for a modern, mobile-friendly interface
- **State Management**: Redux with Redux Thunk for efficient data handling
- **Client-Side Routing**: React Router for seamless navigation

## 🛠️ Tech Stack

- **Frontend Framework**: React 16.6.3
- **State Management**: Redux 4.0.1 + Redux Thunk
- **Routing**: React Router DOM 4.3.1
- **UI Library**: Material-UI 3.8.3
- **Build Tool**: Webpack 4
- **Transpiler**: Babel 7
- **Development**: React Hot Loader, Webpack Dev Server
- **Backend Server**: Express 4.16.4 (for production)

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v12 or higher recommended)
- **npm** (v6 or higher) or **yarn**

## 📦 Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd socmed_dashboard
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

## 🏃 Running the Application

### Development Mode

Start the development server with hot-reloading:

```bash
npm run start:dev
```

The application will be available at `http://localhost:8080` (or the port specified by webpack-dev-server).

### Production Build

Build the application for production:

```bash
npm run build:prod
```

This will create an optimized build in the `build/` directory.

### Production Server

After building, start the production server:

```bash
npm start
```

The application will be available at `http://localhost:3000` (or the port specified by the `PORT` environment variable).

## 📁 Project Structure

```
socmed_dashboard/
├── bundler/              # Webpack configuration files
│   ├── webpack.common.js
│   ├── webpack.dev.js
│   └── webpack.prod.js
├── src/
│   ├── index.js          # Application entry point
│   ├── pages/            # React page components
│   │   ├── App.js        # Main app component with routing
│   │   ├── home/         # Home page (users list)
│   │   ├── user/         # User profile pages
│   │   ├── album/        # Album view pages
│   │   └── not_found/    # 404 page
│   ├── redux/            # Redux store and reducers
│   │   ├── store.js
│   │   └── reducers/     # State management reducers
│   ├── static/           # Static assets (images)
│   └── template/         # HTML template and server
├── package.json
└── README.md
```

## 🔌 API Integration

This application uses the [JSONPlaceholder](https://jsonplaceholder.typicode.com) API as a mock backend:

- **Users**: `https://jsonplaceholder.typicode.com/users`
- **Posts**: `https://jsonplaceholder.typicode.com/posts`
- **Albums**: `https://jsonplaceholder.typicode.com/albums`
- **Photos**: `https://jsonplaceholder.typicode.com/photos`
- **Comments**: `https://jsonplaceholder.typicode.com/comments`

## 🌐 Demo

A live version of this application is deployed on Heroku:

**[View Live Demo](https://socmed-dashboard.herokuapp.com/)**

## 📝 Available Scripts

- `npm run start:dev` - Start development server with hot-reloading
- `npm run build:prod` - Build production bundle
- `npm start` - Start production server (requires build first)

## 📄 License

This project is licensed under the MIT License.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

---

**Note**: This application is for demonstration purposes and uses a mock API. For production use, replace the API endpoints with your own backend service.
