# NBA Dashboard UI

A professional NBA statistics dashboard built with React, Material-UI, and Chart.js. Features interactive data visualization, responsive design, and a modern component-based architecture.

## Features

- 🏀 **NBA Statistics Dashboard** - Display top players, recent games, and conference standings
- 📊 **Interactive Charts** - 5 types of charts (Doughnut, Pie, Bar, Line, Radar) using Chart.js
- 🎨 **Material-UI Styling** - Professional UI with Material-UI components and custom theming
- 📱 **Responsive Design** - Mobile-first approach with breakpoints for all devices
- 🧩 **Reusable Components** - 10+ reusable UI components for consistency
- 🛣️ **React Router** - Multi-page routing with 4 main pages
- ⚡ **Fast Development** - Built with Vite for instant HMR and fast builds

## Tech Stack

- **Frontend Framework**: React 19.2.6
- **UI Library**: Material-UI (MUI) 9.1.0
- **Charting**: Chart.js 4.5.1 + react-chartjs-2 5.3.1
- **Routing**: React Router DOM 7.17.0
- **Styling**: MUI's sx prop with Emotion
- **Build Tool**: Vite 8.0.12
- **Linting**: ESLint

## Project Structure

```
src/
├── components/
│   ├── Common/
│   │   ├── Header.jsx
│   │   ├── Sidebar.jsx
│   │   ├── DashboardHeader.jsx
│   │   ├── Section.jsx
│   │   ├── StatCard.jsx
│   │   ├── Card.jsx
│   │   ├── PlayerCard.jsx
│   │   ├── GameCard.jsx
│   │   ├── StandingsTable.jsx
│   │   └── PageLayout.jsx
│   ├── Charts/
│   │   ├── DoughnutChart.jsx
│   │   ├── PieChart.jsx
│   │   ├── BarChart.jsx
│   │   ├── LineChart.jsx
│   │   └── RadarChart.jsx
│   ├── Dashboard/
│   │   ├── Dashboard.jsx
│   │   └── PortfolioSummary.jsx
│   ├── Insights/
│   ├── Comparison/
│   └── Recommendation/
├── pages/
│   ├── DashboardPage.jsx
│   ├── InsightsPage.jsx
│   ├── ComparisonPage.jsx
│   └── RecommendationPage.jsx
├── services/
│   ├── api.js
│   └── dashboardService.js
├── utils/
│   └── helpers.js
├── mock/
│   └── dashboard.json
├── App.jsx
└── main.jsx
```

## Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/swetakarn/nba-dashboard-ui.git
   cd nba-dashboard-ui
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```
   The app will be available at `http://localhost:5173`

## Available Scripts

- `npm run dev` - Start development server with HMR
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally
- `npm run lint` - Run ESLint

## Key Components

### Charts
- **DoughnutChart** - Circular distribution charts
- **PieChart** - Proportional data visualization
- **BarChart** - Categorical data comparison
- **LineChart** - Time-series or trend data
- **RadarChart** - Multi-variable comparison

### Common Components
- **Section** - Reusable card wrapper with optional "Show all" button
- **StatCard** - Metric display with icon and color coding
- **PlayerCard** - NBA player stats display
- **GameCard** - Game score display
- **StandingsTable** - Conference standings table
- **DashboardHeader** - Header with title and filter dropdowns

## Pages

1. **Dashboard** - Main page with charts, player stats, recent games, and standings
2. **Insights** - Placeholder for analytics and insights
3. **Comparison** - Placeholder for team/player comparison
4. **Recommendation** - Placeholder for recommendations

## Routing

```
/ → DashboardPage
/insights → InsightsPage
/comparison → ComparisonPage
/recommendation → RecommendationPage
```

## Mock Data

Mock NBA data is stored in `src/mock/dashboard.json` with:
- Top players (LeBron James, Giannis, Luka Doncic)
- Recent games (Lakers vs Celtics, Bucks vs Mavericks)
- Conference standings (Eastern & Western)

## Customization

### Theme
Customize the MUI theme in `src/App.jsx`:
```javascript
const theme = createTheme({
  palette: {
    primary: { main: '#1976d2' },
    secondary: { main: '#dc004e' },
    background: { default: '#f5f5f5' },
  },
});
```

### Colors
Update chart colors in individual chart data objects within `Dashboard.jsx`

### Mock Data
Replace or extend `src/mock/dashboard.json` with your own data structure

## API Integration

To integrate with a real NBA API:

1. Update `src/services/api.js` with your API endpoints
2. Replace mock data calls with actual API calls in `src/services/dashboardService.js`
3. Update component data loading in `Dashboard.jsx`

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance

- Chart.js properly registered to prevent canvas reuse errors
- Container and Grid components for optimal responsive layouts
- Lazy loading ready (components can be code-split)
- ESLint for code quality

## Known Issues

- Header and Sidebar components are placeholder implementations
- Filter dropdowns in DashboardHeader are non-functional (placeholder state)

## Future Enhancements

- [ ] Real-time data updates with WebSockets
- [ ] User authentication
- [ ] Data export functionality (CSV, PDF)
- [ ] Advanced filtering and search
- [ ] Dark mode support
- [ ] Historical data tracking
- [ ] Player comparison tool
- [ ] Mobile app version (React Native)

## Contributing

Feel free to fork and submit pull requests for improvements.

## License

MIT License - feel free to use this project for personal or commercial purposes.

## Contact

For questions or suggestions, please reach out through GitHub issues.

---

**Built with ❤️ using React and Material-UI**