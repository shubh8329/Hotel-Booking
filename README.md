# 🏨 Luxe Stay - Premium Hotel Booking Application

A production-level hotel booking web application built with React, Redux Toolkit, Firebase, and modern UI/UX design principles.

## ✨ Features

### Core Functionality
- 🔐 **Authentication**: Firebase-based login/signup with email and password
- 🏨 **Hotel Listings**: Browse curated luxury hotels with detailed information
- ❤️ **Favorites**: Save favorite hotels for quick access
- 🔍 **Advanced Search**: Filter hotels by destination, dates, and guests
- 📅 **Date Picker**: Interactive calendar for booking dates
- 🎤 **Voice Assistant**: Speech-to-text and text-to-speech functionality
- 📱 **Responsive Design**: Optimized for mobile, tablet, and desktop
- 🌓 **Dark/Light Theme**: Toggle between elegant themes
- ✅ **Booking Confirmation**: Modal with complete booking details

### Technical Features
- **State Management**: Redux Toolkit for predictable state management
- **API Integration**: Ready for real hotel API (Booking.com via RapidAPI)
- **Modern UI**: Framer Motion animations, custom fonts (Cormorant Garamond, Montserrat)
- **Form Handling**: React DatePicker for date selection
- **Toast Notifications**: React Hot Toast for user feedback
- **Icons**: Lucide React for beautiful, consistent icons
- **Firebase Services**: Authentication and Firestore ready

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- Firebase account (for authentication)
- RapidAPI account (optional, for real hotel data)

### Installation

1. **Clone or download the project**
```bash
cd hotel-booking-app
```

2. **Install dependencies**
```bash
npm install
```

3. **Configure Firebase**
   - Create a Firebase project at [Firebase Console](https://console.firebase.google.com/)
   - Enable Email/Password authentication
   - Copy your Firebase config
   - Update `src/services/firebase.js` with your credentials:
   ```javascript
   const firebaseConfig = {
     apiKey: "YOUR_API_KEY",
     authDomain: "YOUR_AUTH_DOMAIN",
     projectId: "YOUR_PROJECT_ID",
     storageBucket: "YOUR_STORAGE_BUCKET",
     messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
     appId: "YOUR_APP_ID"
   };
   ```

4. **Configure Hotel API (Optional)**
   - Sign up at [RapidAPI](https://rapidapi.com/)
   - Subscribe to [Booking.com API](https://rapidapi.com/DataCrawler/api/booking-com15)
   - Update `src/services/hotelAPI.js` with your API key:
   ```javascript
   const API_KEY = 'YOUR_RAPIDAPI_KEY';
   ```

5. **Run the development server**
```bash
npm run dev
```

6. **Open your browser**
   - Navigate to `http://localhost:5173`
   - Use "Demo Login" button for quick testing

## 📁 Project Structure

```
hotel-booking-app/
├── index.html                 # HTML entry point
├── package.json              # Dependencies and scripts
├── vite.config.js           # Vite configuration
├── src/
│   ├── main.jsx             # React entry point
│   ├── App.jsx              # Main app component with routing
│   ├── components/          # Reusable components
│   │   ├── Header.jsx       # Navigation header with theme toggle
│   │   ├── Header.css
│   │   ├── SearchBar.jsx    # Search with date picker
│   │   ├── SearchBar.css
│   │   ├── HotelCard.jsx    # Individual hotel display
│   │   ├── HotelCard.css
│   │   ├── BookingModal.jsx # Booking confirmation modal
│   │   ├── BookingModal.css
│   │   ├── VoiceAssistant.jsx # Voice interaction
│   │   └── VoiceAssistant.css
│   ├── pages/               # Page components
│   │   ├── Login.jsx        # Login/Signup page
│   │   ├── Login.css
│   │   ├── Home.jsx         # Main hotel listing page
│   │   └── Home.css
│   ├── redux/               # Redux state management
│   │   ├── store.js         # Redux store configuration
│   │   └── slices/          # Redux slices
│   │       ├── authSlice.js      # Authentication state
│   │       ├── hotelSlice.js     # Hotel data and favorites
│   │       ├── bookingSlice.js   # Booking management
│   │       └── themeSlice.js     # Theme preferences
│   ├── services/            # External services
│   │   ├── firebase.js      # Firebase configuration
│   │   └── hotelAPI.js      # Hotel API integration
│   └── styles/              # Global styles
│       └── global.css       # CSS variables and base styles
```

## 🎨 Design System

### Color Palette
- **Light Theme**: Warm, sophisticated neutrals with gold accents
- **Dark Theme**: Deep blacks with luxury gold highlights
- **Accent Colors**: Golden browns (#8b6f47, #d4af77)

### Typography
- **Display**: Cormorant Garamond (elegant serif)
- **Body**: Montserrat (clean sans-serif)

### Components
- Rounded corners (12-24px)
- Subtle shadows and gradients
- Smooth animations and transitions
- Responsive grid layouts

## 🔧 Configuration

### Environment Variables
Create a `.env` file in the root directory (optional):
```env
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_RAPIDAPI_KEY=your_rapidapi_key
```

### Mock Data
The app includes mock hotel data in `src/services/hotelAPI.js` for development. This allows you to test without connecting to the real API.

## 🌟 Key Features Explained

### Redux State Management
- **authSlice**: Manages user authentication state
- **hotelSlice**: Handles hotel data, favorites, and search params
- **bookingSlice**: Manages booking state and confirmation modal
- **themeSlice**: Controls dark/light theme preference

### Voice Assistant
- Uses Web Speech API for voice recognition
- Supports commands like:
  - "Hello" - Greeting
  - "Search hotels" - Initiates search
  - "Help" - Lists available commands
  - "Book a hotel" - Booking guidance

### Booking Flow
1. User browses hotels or searches by criteria
2. Click "Book Now" on any hotel card
3. Booking modal displays with all details
4. Confirmation includes dates, guests, rooms, total price
5. Confirmation email notification (UI only)

### Theme System
- Automatic theme detection based on system preference
- Manual toggle in header
- Persistent theme choice in localStorage
- CSS variables for easy customization

## 📱 Responsive Design

- **Mobile** (< 768px): Single column layout, stacked components
- **Tablet** (768px - 1024px): Two column grid, optimized spacing
- **Desktop** (> 1024px): Full multi-column layout, large imagery

## 🚢 Deployment

### Build for Production
```bash
npm run build
```

### Preview Production Build
```bash
npm run preview
```

### Deploy to Vercel
```bash
npm install -g vercel
vercel
```

### Deploy to Netlify
```bash
npm install -g netlify-cli
netlify deploy --prod
```

## 🔐 Security Notes

- Never commit Firebase credentials to version control
- Use environment variables for sensitive data
- Enable Firebase security rules for production
- Implement rate limiting on API calls
- Validate all user inputs

## 🛠️ Development Tips

### Adding New Hotels
Edit `src/services/hotelAPI.js` and add to the `mockHotels` array:
```javascript
{
  id: 'unique-id',
  name: 'Hotel Name',
  location: 'City, Country',
  image: 'image-url',
  rating: 4.8,
  reviews: 1234,
  price: 299,
  amenities: ['WiFi', 'Pool', 'Spa'],
  description: 'Hotel description...'
}
```

### Customizing Theme Colors
Update CSS variables in `src/styles/global.css`:
```css
:root {
  --accent-primary: #your-color;
  --accent-secondary: #your-color;
}
```

### Extending Voice Commands
Add new commands in `src/components/VoiceAssistant.jsx`:
```javascript
if (lowerCommand.includes('your-keyword')) {
  responseText = 'Your response';
}
```

## 📚 Technologies Used

- **React 18** - UI framework
- **Redux Toolkit** - State management
- **React Router** - Navigation
- **Firebase** - Authentication & database
- **Framer Motion** - Animations
- **React DatePicker** - Date selection
- **Lucide React** - Icons
- **React Hot Toast** - Notifications
- **Vite** - Build tool
- **Axios** - HTTP client

## 🤝 Contributing

This is a demonstration project. Feel free to:
- Fork and modify for your needs
- Report issues or bugs
- Suggest new features
- Improve documentation

## 📄 License

This project is open source and available for educational and commercial use.

## 🎯 Future Enhancements

- [ ] Payment integration (Stripe)
- [ ] User booking history
- [ ] Hotel reviews and ratings system
- [ ] Map integration for hotel locations
- [ ] Email notifications
- [ ] Multi-language support
- [ ] Advanced filters (price range, amenities)
- [ ] Hotel comparison feature
- [ ] Social sharing
- [ ] Admin dashboard

## 📞 Support

For questions or issues:
1. Check the documentation
2. Review the code comments
3. Test with demo login first
4. Verify Firebase configuration

---

Built with ❤️ using React and modern web technologies
#   H o t e l - B o o k i n g  
 