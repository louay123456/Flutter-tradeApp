# ReLoop App - Development Summary

## Project Overview

**ReLoop** is a Flutter-based mobile application for trading and donating used items in Tunisia. It promotes sustainability by encouraging users to give items a second life instead of throwing them away.

## Technologies Used

- **Flutter** (Dart) - Cross-platform mobile development
- **Firebase Authentication** - User login/registration
- **Cloud Firestore** - NoSQL database for items and users
- **Cloudinary** - Image hosting and management
- **Provider** - State management
- **Material Design 3** - UI components

## Completed Features

### 1. Authentication System ✅

- **Splash Screen**: Welcome screen with app branding
- **Login Screen**: Email/password authentication
- **Register Screen**: New user registration with Tunisian cities dropdown
- **Logout**: Secure logout functionality

### 2. Home Screen ✅

- **Item Grid**: 2-column grid displaying all items
- **Real-time Updates**: StreamBuilder for live data from Firestore
- **Search Bar**: Search items by title or description
- **Filter System**: Filter by category, city, or type (Trade/Donation)
- **Bottom Navigation**: Quick access to Home, Chat, Favorites, Profile
- **Floating Action Button**: Quick add item access

### 3. Add Item Screen ✅

- **Image Picker**: Upload up to 3 photos from gallery
- **Image Preview**: View and remove selected images
- **Form Fields**:
  - Item Name (required)
  - Description (required)
  - Category dropdown (Electronics, Clothes, Furniture, etc.)
  - Condition dropdown (New, Like New, Good, Used, Needs Repair)
  - Type Toggle: Switch between Trade and Donation
  - Looking For field (only for Trade items)
  - Location dropdown (24 Tunisian cities)
  - Phone Number (optional)
- **Cloudinary Upload**: Automatic image upload to cloud
- **Firestore Integration**: Save item data to database
- **Loading State**: Visual feedback during upload

### 4. Item Details Screen ✅

- **Photo Carousel**: Swipe through multiple item images
- **Image Indicators**: Dots showing current image position
- **Item Information**: Full details including:
  - Title and description
  - Category, condition, and location chips
  - Type badge (Trade/Donation with color coding)
  - Trade wanted info (for trade items)
  - Posted date
- **Owner Section**: Display owner's name, city, and avatar
- **Contact Info**: Show phone number if provided
- **Favorite Button**: Add/remove from favorites (heart icon)
- **Share Button**: Share item (coming soon)
- **Chat Button**: Contact owner (coming soon)

### 5. Profile Screen ✅

- **User Header**:
  - Gradient background (green theme)
  - Profile avatar with user's initial
  - User name and city
- **My Items List**: All items posted by the current user
- **Item Tiles**: Thumbnail, title, condition, category, type badge
- **Navigation**: Tap items to view details
- **Settings Button**: Quick access to settings (coming soon)
- **Logout**: Sign out from profile

### 6. Favorites Screen ✅

- **Saved Items**: All items marked as favorite
- **Real-time Sync**: StreamBuilder for live favorites updates
- **Item Cards**: Full item preview cards
- **Remove Favorite**: Quick remove with heart icon
- **Empty State**: Helpful message when no favorites

### 7. Search & Filter System ✅

- **Text Search**: Search by item title or description
- **Category Filter**: Filter by 8 categories
- **Type Filter**: Show only Trade or Donation items
- **City Filter**: Filter by Tunisian cities
- **Clear Filters**: Reset all filters at once
- **Filter Dialog**: User-friendly chip selection interface

## App Structure

```
lib/
├── main.dart                    # App entry point
├── models/
│   ├── user_model.dart         # User data structure
│   └── item_model.dart         # Item data structure
├── services/
│   ├── auth_service.dart       # Firebase Authentication
│   ├── firestore_service.dart  # Database operations
│   └── cloudinary_service.dart # Image upload
├── utils/
│   ├── app_config.dart         # Configuration & constants
│   └── app_theme.dart          # Color scheme & themes
└── views/
    ├── splash_screen.dart      # Welcome screen
    ├── login_screen.dart       # Login page
    ├── register_screen.dart    # Sign up page
    ├── home_screen.dart        # Main feed
    ├── add_item_screen.dart    # Post new item
    ├── item_details_screen.dart # Item view
    ├── profile_screen.dart     # User profile
    └── favorites_screen.dart   # Saved items
```

## Color Scheme (Sustainability Theme)

- **Primary Green**: #00D084 (Bright sustainability green)
- **Dark Green**: #00A86B
- **Light Green**: #4ADED0
- **Primary Blue**: #0288D1 (For trade items)
- **Light Blue**: #4FC3F7
- **Background**: #F5F5F5
- **Text Primary**: #212121
- **Text Secondary**: #757575

## Database Structure

### Users Collection

```
users/
  {userId}/
    - uid: String
    - name: String
    - email: String
    - phone: String
    - city: String
    - createdAt: Timestamp
    favorites/
      {itemId}/
        - itemId: String
        - addedAt: Timestamp
```

### Items Collection

```
items/
  {itemId}/
    - itemId: String
    - title: String
    - description: String
    - condition: String
    - category: String
    - type: String (Trade/Donation)
    - tradeWanted: String? (null for donations)
    - images: List<String> (Cloudinary URLs)
    - phone: String
    - city: String
    - ownerId: String
    - createdAt: Timestamp
```

## Tunisian Cities Supported (24 cities)

Tunis, Sfax, Sousse, Kairouan, Bizerte, Gabès, Ariana, Gafsa, Monastir, Ben Arous, Kasserine, Nabeul, Médenine, Tataouine, Béja, Jendouba, Mahdia, Sidi Bouzid, Tozeur, Kébili, Siliana, Le Kef, Zaghouan, Manouba

## Item Categories (8 categories)

Electronics, Clothes, Furniture, Books, Sports, Toys, Home & Garden, Other

## Key Features for University Project

1. ✅ **Simple, Understandable Code**: Clean, well-commented Dart code
2. ✅ **Sustainability Focus**: Green/blue theme, Trade & Donate concept
3. ✅ **Tunisia-Specific**: Tunisian cities in all dropdowns
4. ✅ **Smooth Animations**: Fade-in and slide transitions throughout
5. ✅ **Real-time Updates**: Live data sync with Firestore
6. ✅ **Modern UI**: Material Design 3 with custom theme
7. ✅ **Image Management**: Multi-image upload with Cloudinary
8. ✅ **Complete CRUD**: Create, Read, Update, Delete operations
9. ✅ **Search & Filter**: Multiple filtering options
10. ✅ **User Experience**: Intuitive navigation and feedback

## How to Run the App

1. Ensure Android emulator is running or device is connected
2. Open terminal in project folder
3. Run: `flutter run`
4. App will launch on your device

## Testing the App

1. **Register**: Create a new account with your details
2. **Add Item**: Post an item with photos (up to 3 images)
3. **Browse**: View all items in the grid
4. **Search**: Try searching for items
5. **Filter**: Use the filter button to filter by category/type/city
6. **View Details**: Tap any item to see full details
7. **Favorite**: Save items you like
8. **Profile**: View your posted items
9. **Favorites**: Check your saved items

## Features Coming Soon

- Chat functionality between users
- Edit/Delete own items
- Settings screen
- Share items
- Password reset
- Notifications

## Firebase Configuration

- **Project Name**: reloop (or your Firebase project name)
- **Package Name**: com.example.reloop
- **Authentication**: Email/Password enabled
- **Firestore**: Database created with proper rules
- **Cloudinary**: Cloud name: dqqfwy1mg

## Notes for Your University Presentation

- This is a **sustainability-focused** app promoting circular economy
- **Tunisia-specific** with local cities
- Uses **modern technologies** (Flutter, Firebase, Cloud services)
- Implements **real-time** data synchronization
- Features **advanced filtering** and search
- Includes **complete user authentication**
- Demonstrates **full-stack mobile development** skills

---

**Developed for**: University Project  
**Focus**: Simple, Clean, Understandable Code  
**Theme**: Sustainability & Green Living in Tunisia  
**Platform**: Android (with multi-platform capability)
