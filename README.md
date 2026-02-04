# Restaurant React Native App

A cross-platform restaurant ordering application built with React Native and React for Web, featuring authentication, restaurant browsing, food ordering, and payment processing.

## 📱 Features

### Core Functionality
- **Multi-Platform Support**: Native iOS and Android via React Native, plus responsive web application
- **User Authentication**: Secure login and registration system with Redux state management
- **Restaurant Discovery**: Browse restaurants filtered by cuisine types
- **Food Catalog**: Explore menu items with detailed information
- **Shopping Cart**: Add/remove items with persistent local storage
- **Order Management**: View order history and track orders
- **Payment Processing**: Integrated Stripe payment processing
- **Responsive UI**: Material Design components with smooth animations

### User Features
- User registration and login
- Filter restaurants by cuisine type
- Browse restaurant menus and food items
- Add items to cart and manage quantities
- Checkout with payment processing
- View order history
- Drawer navigation for easy access

## 🏗️ Architecture

### Tech Stack
- **Frontend Framework**: React & React Native 0.55.4
- **State Management**: Redux with Redux-Persist for offline capability
- **Side Effects**: Redux-Saga for asynchronous operations
- **Routing**: React-Native-Router-Flux for navigation
- **UI Components**: Material-UI for web, custom React Native components
- **HTTP Client**: Axios
- **Styling**: Styled-Components for web, StyleSheet for native
- **Payment**: Stripe API integration
- **Form Handling**: React Credit Cards, React Native Credit Card Input

### Project Structure
```
restaurant-react-native/
├── app/                          # React Native app entry point
│   ├── App.js                   # Root component with Redux provider
│   ├── router.js                # Navigation router configuration
│   ├── base_components/         # Reusable UI components
│   ├── components/              # Feature-specific components
│   ├── screens/                 # Screen components
│   └── Checkout/                # Checkout flow
├── web/                         # Web application
│   ├── App.js                   # Web root component
│   ├── routes.js                # Web routing
│   └── base_components/         # Web UI components
├── src/
│   ├── actions/                 # Redux action creators
│   ├── reducers/                # Redux reducers (auth, cart, restaurants, etc.)
│   ├── sagas/                   # Redux-Saga side effect handlers
│   ├── service/                 # API service layer
│   ├── store/                   # Redux store configuration
│   ├── constants/               # App constants (colors, assets, images)
│   └── utils/                   # Utility functions
├── android/                     # Android native project
├── ios/                         # iOS native project
├── webpack/                     # Webpack configuration for web
└── assets/                      # Images and fonts
```

## 🔄 State Management

The app uses Redux with the following structure:

### Reducers
- **authReducer**: User authentication state (login, registration, user info)
- **cart**: Shopping cart items and quantities
- **foodsReducer**: Food items and menu data
- **restaurantReducer**: Restaurant listings
- **ordersReducer**: User order history

### Sagas
- **authSaga**: Handle login/register API calls
- **restaurantSaga**: Fetch restaurant listings
- **restaurantByTypeSaga**: Filter restaurants by cuisine type
- **cuisineTypeSaga**: Fetch available cuisine types
- **orderSaga**: Manage order operations
- **cart**: Shopping cart related operations

### Persistence
- Redux-Persist is configured to persist user data locally
- Blacklisted state: auth, cart, food, restaurant, orders (to ensure fresh data on app restart)

## 🌐 API Integration

The app connects to a backend API with the following endpoints:

### Base URL
```
http://localhost:3000
```

### Endpoints
- `POST /auth/login` - User login
- `POST /auth/register` - User registration
- `GET /restaurant` - Get all restaurants
- `GET /restaurant/filter` - Filter restaurants by cuisine
- `GET /food` - Get food information
- `GET /food/types` - Get available cuisine types
- `GET /orders` - Get user orders

## 📦 Installation

### Prerequisites
- Node.js and npm/yarn
- React Native CLI
- Xcode (for iOS development)
- Android SDK (for Android development)

### Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd restaurant-react-native
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Configure API Base URL**
   Update the API base URL in [src/service/api_constants.js](src/service/api_constants.js):
   ```javascript
   export const API_BASE = 'http://your-api-url:3000';
   ```

## 🚀 Running the Application

### Web Application
```bash
npm run start:web
# or
yarn start:web
```
Opens at `http://localhost:8080` with hot module reloading.

### Build Web for Production
```bash
npm run build:web
```

### React Native - Android
```bash
npm run android
# or
react-native run-android
```

### React Native - iOS
```bash
npm run ios
# or
react-native run-ios
```

### Development Server
```bash
npm start
# or
yarn start
```

## 🧪 Testing

Run tests with:
```bash
npm test
```

The project uses Jest as the testing framework.

## 🔍 Code Quality

### Linting
```bash
npm run lint
```

The project uses ESLint with Airbnb configuration.

## 📁 Key Components

### Base Components (Reusable UI)
- **AppBase**: Root wrapper component
- **FlatButton**: Flat button component
- **RoundButton**: Rounded button component
- **TextButton**: Text-based button
- **TextInput**: Custom text input component
- **LoadingView**: Loading indicator
- **PrimaryText/SecondaryText**: Typography components
- **Section**: Container for grouped content
- **ViewRow**: Row layout component
- **RippleIcon**: Icon with ripple effect

### Feature Components
- **Login/Signup**: Authentication screens
- **RestaurantList**: Display list of restaurants
- **RestaurantItem**: Individual restaurant card
- **CuisineGrid**: Grid of cuisine types
- **FoodItem**: Individual food item display
- **FilterModal**: Modal for filtering options
- **DrawerImage**: Navigation drawer
- **RightHeaderButtons**: Header action buttons
- **Checkout**: Payment processing screen

### Screens
- **HomeScreen**: Main landing page
- **LoginScreen**: User login
- **SignupScreen**: User registration
- **RestaurantInfoScreen**: Restaurant details and menu
- **CuisineRestaurantsScreen**: Restaurants filtered by cuisine
- **CartScreen**: Shopping cart and checkout
- **OrderListScreen**: User order history
- **SideDrawer**: Navigation menu

## 💳 Payment Integration

The app includes Stripe payment integration via:
- `react-credit-cards`: Credit card UI component
- `react-native-credit-card-input`: Native credit card input
- `react-native-stripe-api`: Stripe API integration

Payment flow is handled in the Checkout component.

## 🎨 Styling

### Constants
- **colors.js**: Theme color palette
- **assets.js**: Asset references
- **images.js**: Image paths

### Responsive Design
- Web: Uses CSS Grid and Flexbox with SASS
- Native: Uses React Native StyleSheet with responsive utilities

## 📝 Scripts

| Command | Description |
|---------|------------|
| `npm start` | Start React Native development server |
| `npm run android` | Run on Android device/emulator |
| `npm run ios` | Run on iOS simulator |
| `npm run start:web` | Start web development server |
| `npm run build:web` | Build web for production |
| `npm test` | Run unit tests |
| `npm run lint` | Run ESLint code quality check |

## 🔐 Authentication Flow

1. User registers or logs in
2. Credentials sent to `/auth/register` or `/auth/login`
3. Response stored in Redux auth reducer
4. Redux-Persist saves user data locally
5. Authenticated requests include user token
6. PersistGate ensures data loads before app renders

## 🛠️ Configuration Files

- **package.json**: Dependencies and scripts
- **app.json**: React Native app metadata
- **.eslintrc**: ESLint configuration
- **webpack.config.js**: Web build configuration
- **babel preset**: Transform ES6+ and JSX code

## 🚧 Development Notes

- The app uses controlled components with Redux state
- API calls are managed through Redux-Saga middleware
- Navigation uses React-Navigation patterns via Router-Flux
- Cross-platform code shares business logic, UI is platform-specific

## 📦 Dependencies Highlights

### Core
- react: 16.3.1
- react-native: 0.55.4
- redux, react-redux: State management
- redux-saga: Async operations

### UI
- @material-ui/core: Material Design components
- react-native-vector-icons: Icon library
- react-native-material-ripple: Touch ripple effects
- styled-components: Component styling

### Networking
- axios: HTTP client

### Persistence
- redux-persist: State persistence
- redux-logger: Redux action logging

## 🤝 Contributing

1. Follow ESLint rules
2. Use Redux for state management
3. Create reusable components in base_components
4. Keep components focused and single-responsibility

## 📄 License

[Add your license information here]

---

**Last Updated**: February 4, 2026