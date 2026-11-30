# Fast Food Rewards Optimizer

A web application that uses **integer linear programming** to find optimal combinations of fast-food items based on nutritional goals and rewards-point constraints.

Users can select a restaurant, choose an optimization objective (such as maximizing protein or minimizing calories), and configure nutritional constraints to generate optimized meal recommendations.

## Features

- **Multiple Optimization Objectives:** Minimize or maximize nutritional attributes and rewards points, including calories, protein, and other available nutrients.
- **Custom Nutritional Constraints:** Set minimum and maximum thresholds for nutritional attributes to define meal requirements.
- **Constraint Presets:** Quickly apply predefined configurations such as High Protein, Low Calorie, and Fiber Focus.
- **Integer-Based Recommendations:** Receive whole-item quantities rather than fractional food portions.
- **Nutritional Summaries:** View the combined nutritional information and total rewards points for recommended food combinations.
- **Dynamic Restaurant Data:** Supports multiple restaurant menus with dynamically determined nutritional attributes.
- **Optimization Result Handling:** Identifies infeasible and unbounded optimization problems and provides feedback to users.
- 
<!--
## Demo

**[Live Application](YOUR_NETLIFY_URL)** | **[GitHub Repository](YOUR_GITHUB_URL)**

 Add application screenshots here
![Application Screenshot](screenshots/app.png) -->

## How It Works

The application uses [integer linear programming (ILP)](https://en.wikipedia.org/wiki/Integer_programming) to determine optimal quantities of food items.

Each food item is represented by an integer decision variable indicating how many servings should be included in the recommended meal.

The optimization model is dynamically constructed from the user's selections:

1. **Select a restaurant:** Choose from the supported restaurant menus.
2. **Choose an objective:** Select a nutritional attribute or rewards points to minimize or maximize.
3. **Configure constraints:** Define minimum and/or maximum nutritional thresholds.
4. **Solve the model:** The application constructs an optimization model and passes it to `javascript-lp-solver`.
5. **Display recommendations:** The solver's output is translated into food selections, quantities, and aggregate nutritional information.

### Mathematical Formulation

Let:

- \(x_i\) represent the quantity of food item \(i\).
- \(c_i\) represent the value of the selected optimization attribute for food item \(i\).
- \(a_{ij}\) represent the value of nutritional attribute \(j\) for food item \(i\).

The objective is to minimize or maximize:

\[
\sum_{i=1}^{n} c_i x_i
\]

Subject to user-defined nutritional constraints:

\[
L_j \leq \sum_{i=1}^{n} a_{ij}x_i \leq U_j
\]

And integer, nonnegative food quantities:

\[
x_i \in \mathbb{Z}_{\geq 0}
\]

Here, \(L_j\) and \(U_j\) represent the optional minimum and maximum thresholds for nutritional attribute \(j\).

The model is generated dynamically based on the selected restaurant, optimization objective, and user-defined constraints.

## Tech Stack

| Technology | Purpose |
|---|---|
| React | Component-based user interface |
| JavaScript | Application logic and optimization model construction |
| Vite | Development server and build tooling |
| javascript-lp-solver | Linear and integer programming optimization |
| CSS | Application styling |
| Netlify | Application deployment |

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/)
- npm

### Installation

1. Clone the repository:

   ```bash
   git clone YOUR_GITHUB_URL
   ```

2. Navigate to the project directory:

   ```bash
   cd YOUR_PROJECT_DIRECTORY
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL provided by Vite in your browser.

### Production Build

To create a production build:

```bash
npm run build
```

To preview the production build locally:

```bash
npm run preview
```

## Project Structure

```text
.
├── src/
│   ├── components/
│   │   ├── Constraints.jsx
│   │   ├── DisplayOnHover.jsx
│   │   ├── FoodInfoCard.jsx
│   │   ├── Results.jsx
│   │   ├── Sidebar.jsx
│   │   └── constraintPresets.js
│   ├── scripts/
│   │   └── units.js
│   ├── App.css
│   ├── App.jsx
│   └── main.jsx
├── rewardsData.json
├── index.html
├── package.json
└── vite.config.js
```

## Current Coverage

- **Restaurants:** 2
- **Food items:** 53
- **Optimization:** Integer linear programming
- **Decision variables:** Nonnegative integer food quantities

## Development

Developed as a two-person team project for the **OCCHacks 2026 Hackathon**.

## Acknowledgments

- [javascript-lp-solver](https://github.com/JWally/jsLPSolver) for providing the optimization engine.
- Restaurant nutrition and rewards information used to populate the application.
