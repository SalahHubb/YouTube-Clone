# YouTube Clone

A React application built with Vite and Tailwind CSS.

## Tech Stack

- **React 19** - A JavaScript library for building user interfaces
- **Vite** - Next generation frontend tooling
- **Tailwind CSS** - A utility-first CSS framework
- **ESLint** - Code linting and quality assurance

## Getting Started

### Prerequisites

- Node.js (v20 or higher)
- npm (v10 or higher)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/SalahHubb/YouTube-Clone.git
cd YouTube-Clone
```

2. Install dependencies:
```bash
npm install
```

### Development

Run the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:5173/`

### Build

Create a production build:
```bash
npm run build
```

The build output will be in the `dist` directory.

### Preview

Preview the production build locally:
```bash
npm run preview
```

### Linting

Run ESLint to check code quality:
```bash
npm run lint
```

## Project Structure

```
youtube-clone/
├── public/          # Static assets
├── src/
│   ├── assets/      # Images, fonts, etc.
│   ├── App.jsx      # Main App component
│   ├── App.css      # App styles
│   ├── index.css    # Global styles with Tailwind directives
│   └── main.jsx     # Application entry point
├── index.html       # HTML template
├── vite.config.js   # Vite configuration
├── tailwind.config.js    # Tailwind CSS configuration
├── postcss.config.js     # PostCSS configuration
└── package.json     # Project dependencies and scripts
```

## Tailwind CSS

This project uses Tailwind CSS v4 with the PostCSS plugin. The main configuration is in:
- `tailwind.config.js` - Tailwind configuration
- `postcss.config.js` - PostCSS configuration
- `src/index.css` - Tailwind directives

You can use Tailwind utility classes throughout your components:
```jsx
<div className="flex items-center justify-center min-h-screen bg-gray-100">
  <h1 className="text-4xl font-bold text-blue-600">Hello, Tailwind!</h1>
</div>
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## License

This project is open source and available under the MIT License.
