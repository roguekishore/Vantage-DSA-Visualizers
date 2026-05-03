# Vantage Frontend & Visualizers

Welcome to the Vantage Frontend repository! This repository contains the React-based frontend application for Vantage, a platform designed to make learning Data Structures and Algorithms engaging through interactive visualizers, gamification, and multiplayer coding battles.

## Objective

The primary objective of this repository is to open-source the Vantage **Algorithm Visualizers** and frontend components. We are inviting the community to contribute new algorithms, improve existing visualizer components, and help us build the most comprehensive and visually stunning educational tool for computer science.

## Application Flow & Architecture

Understanding how the frontend works will help you navigate the codebase and contribute effectively. The frontend follows a **Feature-Based Folder Structure**.

1. **Entry Point (`src/App.jsx` & `index.css`)**: 
   The application initializes here. `App.jsx` provides the global layout (Navbar, Custom Cursor) and lazy-loads all routes. `index.css` sets up our core "Terminal Brutalism" aesthetic using Tailwind CSS.
2. **Routing (`src/pages/`)**: 
   Pages are grouped by feature. 
   - `/` -> `pages/home/HomePage.jsx`
   - `/visualizers` -> `pages/topics/TopicsPage.jsx` (The hub for all categories)
3. **The Visualizer Flow**:
   - A user visits the **Topics Hub** (`/visualizers`) to select a category (e.g., Sorting, Graphs).
   - They navigate to the **Topic Page** (`/<topic-name>`), which lists all interactive cards for algorithms in that category.
   - Upon selecting an algorithm, they land on the **Core Visualizer Engine** (`/<topic-name>/<algo>`). This renders the `VisualizerShell` (providing the back button, title, and layout) and dynamically mounts the specific algorithm component (e.g., `BubbleSort.jsx` from `src/pages/algorithms/`).

## Contributing to Visualizers

We highly encourage community contributions to add new algorithms or enhance existing ones! Here is how you can build and push your visualizer files:

### 1. Setup the Environment
```bash
# Clone this repository
git clone <repository-url>
cd reactapp

# Install dependencies
npm install

# Start the development server
npm run dev
```

### 2. Creating a New Visualizer
1. **Locate the Topic**: Go to `src/pages/algorithms/` and find or create the relevant topic folder (e.g., `/sorting`, `/graphs`).
2. **Create the Component**: Create your algorithm's `.jsx` file (e.g., `InsertionSort.jsx`).
3. **Follow the Design System**: Your visualizer should adhere to the "Terminal Brutalism" design language. 
   - Use absolute darkness (`#09090b` / `bg-zinc-950`).
   - Use sharp acid-yellow accents (`#EDFF66` / `text-vantage-yellow`).
   - Utilize monospace typography for technical data and arrays.
4. **Implement the Logic**: Use a stateless render architecture where the state represents a single "frame" of the algorithm. Ensure compatibility with the `VisualizerShell` controls (Play, Pause, Step, Speed).
5. **Update Configurations**: Add your new algorithm to the relevant configuration files in `src/data/` so it appears in the Topic Hub and Search Catalog.

### 3. Pushing Your Changes
Once your visualizer is ready and tested locally:
1. Create a new branch for your feature: `git checkout -b feature/add-insertion-sort`
2. Commit your changes: `git commit -m "feat: add Insertion Sort visualizer"`
3. Push to your fork: `git push origin feature/add-insertion-sort`
4. Open a **Pull Request** on the main repository.

We review PRs regularly and look forward to seeing your brilliant algorithm visualizers!
