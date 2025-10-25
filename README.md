# Suburbia Skateboard — Next.js Demo

A modern, interactive skateboard brand website built with Next.js, TypeScript, and Prismic CMS. This project showcases a complete e-commerce storefront with 3D skateboard visualization, dynamic content slices, and responsive design.

## Screenshot
![Skateboard](public/SkateBoard.png)
## Features

- 🛹 Interactive 3D skateboard customizer
- 📱 Fully responsive design
- 🎨 Custom Prismic slices for content management
- ⚡ Next.js App Router for optimal performance
- 🎭 Tailwind CSS for modern styling
- 📦 TypeScript for type safety
- 🖼️ Dynamic product grids and team showcases
- 🎥 Embedded video support with lazy loading

## Tech Stack

- **Framework:** [Next.js](https://nextjs.org/) (App Router)
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **CMS:** [Prismic](https://prismic.io/)
- **Content:** Custom slices (Hero, ProductGrid, TeamGrid, TextAndImage, VideoBlock)

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v18.17 or higher recommended)
- **npm** (v9 or higher) or **yarn** (v1.22 or higher)
- **Git** for cloning the repository

Check your versions:

```bash
node --version
npm --version
git --version
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/dev0jha/Suburbia-SkateBoard.git
cd Suburbia-SkateBoard
```

Or clone via SSH:

```bash
git clone git@github.com:dev0jha/Suburbia-SkateBoard.git
cd Suburbia-SkateBoard
```

### 2. Install Dependencies

Using npm:

```bash
npm install
```

Or using yarn:

```bash
yarn install
```

### 3. Set Up Environment Variables (if needed)

If you're connecting to Prismic or other services, create a `.env.local` file in the root directory:

```bash
# .env.local (create this file if it doesn't exist)
# Add your Prismic repository name and access token if required
PRISMIC_REPOSITORY_NAME=your-repo-name
PRISMIC_ACCESS_TOKEN=your-access-token
```

> **Note:** Check if a `.env.example` or `.env.local.example` file exists for reference.

### 4. Run the Development Server

```bash
npm run dev
```

Or with yarn:

```bash
yarn dev
```

The application will start at [http://localhost:3000](http://localhost:3000)

Open your browser and navigate to `http://localhost:3000` to see the site in action! 🎉

## Project Structure

```
suburbia-main/
├── public/                  # Static assets (images, HDR files, textures)
│   ├── SkateBoard.png      # Main screenshot
│   ├── concrete-normal.avif
│   ├── hdr/                # HDR environment maps
│   └── skateboard/         # Skateboard textures and assets
├── src/
│   ├── app/                # Next.js App Router pages
│   │   ├── (with-header)/  # Layout with header
│   │   ├── api/            # API routes (preview, revalidate)
│   │   ├── build/          # Skateboard builder page
│   │   └── globals.css     # Global styles
│   ├── components/         # Reusable React components
│   │   ├── Bounded.tsx
│   │   ├── Header.tsx
│   │   ├── Footer.tsx
│   │   ├── Skateboard.tsx
│   │   └── ...
│   ├── lib/                # Utility functions and hooks
│   ├── slices/             # Prismic slice components
│   │   ├── Hero/
│   │   ├── ProductGrid/
│   │   ├── TeamGrid/
│   │   ├── TextAndImage/
│   │   └── VideoBlock/
│   └── prismicio.ts        # Prismic configuration
├── customtypes/            # Prismic custom type definitions
├── next.config.ts          # Next.js configuration
├── tailwind.config.ts      # Tailwind CSS configuration
├── tsconfig.json           # TypeScript configuration
└── package.json            # Project dependencies and scripts
```

## Available Scripts

In the project directory, you can run:

### `npm run dev`
Starts the development server at [http://localhost:3000](http://localhost:3000)

### `npm run build`
Creates an optimized production build

### `npm start`
Runs the production build locally

### `npm run lint`
Runs ESLint to check for code quality issues

### `npm run slicemachine`
Opens the Prismic Slice Machine for content modeling (if configured)

## Building for Production

### Create a Production Build

```bash
npm run build
```

This command:
- Compiles TypeScript
- Optimizes all assets and images
- Generates static pages where possible
- Creates an optimized bundle in `.next/`

### Test the Production Build Locally

```bash
npm run build
npm start
```

The production build will be available at [http://localhost:3000](http://localhost:3000)

## Support

If you have questions or run into issues:

- Open an [issue](https://github.com/dev0jha/Suburbia-SkateBoard/issues) on GitHub
- Check the [Next.js Documentation](https://nextjs.org/docs)
- Visit the [Prismic Documentation](https://prismic.io/docs)

---

**Happy coding! 🛹✨**
