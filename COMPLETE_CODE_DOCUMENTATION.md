# 📚 RELOOP APP - COMPLETE CODE DOCUMENTATION

## Every Line Explained - Full Technical Reference

---

## 📋 TABLE OF CONTENTS

### Part 1: Core Architecture (Already Covered)

1. main.dart - App Entry Point
2. auth_service.dart - Firebase Authentication
3. firestore_service.dart - Database Operations (CRUD)
4. cloudinary_service.dart - Image Upload
5. user_model.dart - User Data Structure
6. item_model.dart - Item Data Structure
7. theme_provider.dart - Theme Management
8. app_theme.dart - Theme Definitions
9. app_config.dart - App Constants

### Part 2: Authentication Screens (Already Covered)

10. splash_screen.dart - Launch Screen
11. login_screen.dart - User Login
12. register_screen.dart - User Registration

### Part 3: Main App Screens (THIS DOCUMENT)

13. home_screen.dart - Main Item Grid
14. add_item_screen.dart - Post New Items
15. item_details_screen.dart - Item Details View
16. profile_screen.dart - User Profile
17. favorites_screen.dart - Saved Items
18. settings_screen.dart - App Settings
19. edit_profile_screen.dart - Update Profile
20. change_password_screen.dart - Password Change

---

## 📂 FILE 13: home_screen.dart

**Location**: `lib/views/home_screen.dart`  
**Purpose**: Main screen showing grid of all items with search and filter functionality

### Complete Code with Line-by-Line Explanation:

```dart
import 'package:flutter/material.dart';
// Flutter Material Design widgets

import 'package:provider/provider.dart';
// State management for accessing services

import 'dart:convert';
// For Base64 decoding (images)

import '../services/auth_service.dart';
// To get current user

import '../services/firestore_service.dart';
// To fetch items from database

import '../models/item_model.dart';
// Item data structure

import '../utils/app_theme.dart';
// App colors

import 'add_item_screen.dart';
// Navigate to add item

import 'item_details_screen.dart';
// Navigate to item details

import 'profile_screen.dart';
// Navigate to profile

import 'favorites_screen.dart';
// Navigate to favorites

import 'settings_screen.dart';
// Navigate to settings

import '../utils/app_config.dart';
// For categories, cities, etc.

class HomeScreen extends StatefulWidget {
  // Stateful because search and filters change

  const HomeScreen({super.key});

  @override
  State<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {

  String _searchQuery = '';
  // User's search text
  // Empty string = no search

  String? _selectedCategory;
  // Currently selected category filter
  // null = no category filter
  // String? = can be null

  String? _selectedCity;
  // Currently selected city filter
  // null = show all cities

  String? _selectedType;
  // Currently selected type filter
  // null = show all types (Trade and Donate)

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('ReLoop'),
        // App name in app bar

        centerTitle: true,
        // Center the title

        elevation: 0,
        // No shadow under app bar

        automaticallyImplyLeading: false,
        // Don't show back arrow
        // This is the root screen (no previous screen)

        actions: [
          // Buttons on right side of app bar

          IconButton(
            icon: const Icon(Icons.filter_list),
            // Filter icon

            onPressed: () {
              _showFilterDialog();
            },
            // Show filter dialog when pressed
          ),
        ],
      ),

      body: Column(
        // Vertical layout

        children: [
          // Search bar
          Container(
            color: Theme.of(context).colorScheme.surface,
            // Background color from theme
            // Adapts to light/dark mode

            padding: const EdgeInsets.all(16),
            // 16 pixels padding on all sides

            child: TextField(
              // Text input without form validation

              decoration: InputDecoration(
                hintText: 'Search items...',
                // Placeholder text

                prefixIcon: const Icon(Icons.search),
                // Search icon on left

                filled: true,
                // Fill background

                fillColor: Theme.of(
                  context,
                ).colorScheme.surface.withOpacity(0.5),
                // Semi-transparent background
                // withOpacity(0.5) = 50% transparent

                border: OutlineInputBorder(
                  borderRadius: BorderRadius.circular(12),
                  borderSide: BorderSide.none,
                  // No visible border line
                ),
              ),

              onChanged: (value) {
                // Called every time user types

                setState(() {
                  _searchQuery = value.toLowerCase();
                });
                // Update search query
                // toLowerCase() = convert to lowercase for case-insensitive search
                // setState() = rebuild UI with new search results
              },
            ),
          ),

          // Item grid
          Expanded(
            // Takes all remaining vertical space

            child: StreamBuilder<List<ItemModel>>(
              // Listens to real-time database stream
              // Automatically rebuilds when data changes

              stream: _getFilteredStream(),
              // Get appropriate stream based on filters

              builder: (context, snapshot) {
                // Called every time stream emits new data
                // snapshot = current state of stream

                if (snapshot.connectionState == ConnectionState.waiting) {
                  // Still loading initial data

                  return const Center(child: CircularProgressIndicator());
                  // Show loading spinner
                }

                if (snapshot.hasError) {
                  // Error occurred

                  return Center(child: Text('Error: ${snapshot.error}'));
                  // Show error message
                }

                final items = snapshot.data ?? [];
                // Get list of items from snapshot
                // '?? []' = use empty list if data is null

                // Apply search filter
                final filteredItems = items.where((item) {
                  // where() = filter list based on condition
                  // Returns items where condition is true

                  final matchesSearch =
                      _searchQuery.isEmpty ||
                      item.title.toLowerCase().contains(_searchQuery) ||
                      item.description.toLowerCase().contains(_searchQuery);
                  // Search in title and description
                  // If searchQuery is empty, match all items
                  // contains() checks if string contains substring

                  return matchesSearch;
                  // Keep items that match search
                }).toList();
                // Convert filtered Iterable to List

                if (filteredItems.isEmpty) {
                  // No items found

                  return Center(
                    child: Column(
                      mainAxisAlignment: MainAxisAlignment.center,
                      children: [
                        Icon(
                          Icons.inventory_2_outlined,
                          // Empty box icon

                          size: 80,
                          color: Theme.of(
                            context,
                          ).colorScheme.onSurface.withOpacity(0.4),
                          // Gray icon (40% opacity)
                        ),

                        const SizedBox(height: 16),

                        Text(
                          'No items found',
                          style: TextStyle(
                            fontSize: 18,
                            color: Theme.of(
                              context,
                            ).colorScheme.onSurface.withOpacity(0.6),
                          ),
                        ),

                        const SizedBox(height: 8),

                        Text(
                          _searchQuery.isNotEmpty
                              ? 'Try a different search'
                              : 'Be the first to post an item!',
                          // Different message based on search state

                          style: TextStyle(
                            color: Theme.of(
                              context,
                            ).colorScheme.onSurface.withOpacity(0.6),
                          ),
                        ),
                      ],
                    ),
                  );
                }

                return GridView.builder(
                  // Grid layout (like Instagram)

                  padding: const EdgeInsets.all(16),

                  gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
                    // Defines grid structure

                    crossAxisCount: 2,
                    // 2 items per row

                    childAspectRatio: 0.75,
                    // Width:height ratio of each item
                    // 0.75 = items are taller than wide

                    crossAxisSpacing: 16,
                    // Horizontal space between items

                    mainAxisSpacing: 16,
                    // Vertical space between items
                  ),

                  itemCount: filteredItems.length,
                  // Number of items to display

                  itemBuilder: (context, index) {
                    // Called for each item in grid
                    // index = position in list (0, 1, 2, ...)

                    final item = filteredItems[index];
                    // Get item at this position

                    return _ItemCard(item: item);
                    // Display item card widget
                  },
                );
              },
            ),
          ),
        ],
      ),

      floatingActionButton: FloatingActionButton(
        // Round button floating over content

        onPressed: () {
          Navigator.of(
            context,
          ).push(MaterialPageRoute(builder: (_) => const AddItemScreen()));
        },
        // Navigate to add item screen

        backgroundColor: AppTheme.primaryGreen,
        // Green background

        child: const Icon(Icons.add, color: Colors.white),
        // White plus icon
      ),

      bottomNavigationBar: BottomNavigationBar(
        // Bottom tab bar

        currentIndex: 0,
        // Home tab is selected (index 0)

        onTap: (index) {
          // Called when user taps a tab

          if (index == 0) {
            // Already on Home - do nothing
          } else if (index == 1) {
            // Navigate to Favorites screen
            Navigator.of(
              context,
            ).push(MaterialPageRoute(builder: (_) => const FavoritesScreen()));
          } else if (index == 2) {
            // Navigate to Profile screen
            Navigator.of(
              context,
            ).push(MaterialPageRoute(builder: (_) => const ProfileScreen()));
          } else if (index == 3) {
            // Navigate to Settings screen
            Navigator.of(
              context,
            ).push(MaterialPageRoute(builder: (_) => const SettingsScreen()));
          }
        },

        type: BottomNavigationBarType.fixed,
        // All labels always visible

        selectedItemColor: AppTheme.primaryGreen,
        // Green for selected tab

        unselectedItemColor: Theme.of(
          context,
        ).colorScheme.onSurface.withOpacity(0.6),
        // Gray for unselected tabs

        items: const [
          BottomNavigationBarItem(
            icon: Icon(Icons.home),
            label: 'Home',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.favorite_outline),
            label: 'Favorites',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.person_outline),
            label: 'Profile',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.settings_outlined),
            label: 'Settings',
          ),
        ],
      ),
    );
  }

  // Get filtered stream based on selected filters
  Stream<List<ItemModel>> _getFilteredStream() {
    final firestoreService = Provider.of<FirestoreService>(
      context,
      listen: false,
    );

    if (_selectedCategory != null) {
      // Category filter active
      return firestoreService.getItemsByCategory(_selectedCategory!);
      // '!' = we're sure it's not null
    } else if (_selectedCity != null) {
      // City filter active
      return firestoreService.getItemsByCity(_selectedCity!);
    } else if (_selectedType != null) {
      // Type filter active
      return firestoreService.getItemsByType(_selectedType!);
    } else {
      // No filters - show all items
      return firestoreService.getAllItems();
    }
  }

  // Show filter dialog
  void _showFilterDialog() {
    showDialog(
      // Shows popup dialog

      context: context,

      builder: (context) => AlertDialog(
        // Popup dialog box

        title: const Text('Filter Items'),

        content: Column(
          // Vertical layout for filter options

          mainAxisSize: MainAxisSize.min,
          // Take minimum height needed

          crossAxisAlignment: CrossAxisAlignment.start,
          // Align left

          children: [
            // Category filter
            const Text(
              'Category',
              style: TextStyle(fontWeight: FontWeight.bold),
            ),

            DropdownButton<String?>(
              // Dropdown with nullable String

              value: _selectedCategory,
              // Currently selected value

              isExpanded: true,
              // Take full width

              items: [
                const DropdownMenuItem<String?>(
                  value: null,
                  child: Text('All Categories'),
                ),
                // First option = clear filter

                ...AppConfig.itemCategories.map((category) {
                  // Spread operator (...) adds all items to list

                  return DropdownMenuItem<String?>(
                    value: category,
                    child: Text(category),
                  );
                }),
              ],

              onChanged: (value) {
                setState(() {
                  _selectedCategory = value;
                  // Clear other filters when one is selected
                  _selectedCity = null;
                  _selectedType = null;
                });
                Navigator.of(context).pop();
                // Close dialog
              },
            ),

            const SizedBox(height: 16),

            // City filter
            const Text(
              'City',
              style: TextStyle(fontWeight: FontWeight.bold),
            ),

            DropdownButton<String?>(
              value: _selectedCity,
              isExpanded: true,
              items: [
                const DropdownMenuItem<String?>(
                  value: null,
                  child: Text('All Cities'),
                ),
                ...AppConfig.tunisianCities.map((city) {
                  return DropdownMenuItem<String?>(
                    value: city,
                    child: Text(city),
                  );
                }),
              ],
              onChanged: (value) {
                setState(() {
                  _selectedCity = value;
                  _selectedCategory = null;
                  _selectedType = null;
                });
                Navigator.of(context).pop();
              },
            ),

            const SizedBox(height: 16),

            // Type filter
            const Text(
              'Type',
              style: TextStyle(fontWeight: FontWeight.bold),
            ),

            DropdownButton<String?>(
              value: _selectedType,
              isExpanded: true,
              items: const [
                DropdownMenuItem<String?>(
                  value: null,
                  child: Text('All Types'),
                ),
                DropdownMenuItem<String?>(
                  value: 'Trade',
                  child: Text('Trade'),
                ),
                DropdownMenuItem<String?>(
                  value: 'Donate',
                  child: Text('Donate'),
                ),
              ],
              onChanged: (value) {
                setState(() {
                  _selectedType = value;
                  _selectedCategory = null;
                  _selectedCity = null;
                });
                Navigator.of(context).pop();
              },
            ),
          ],
        ),

        actions: [
          // Dialog buttons

          TextButton(
            onPressed: () {
              setState(() {
                // Clear all filters
                _selectedCategory = null;
                _selectedCity = null;
                _selectedType = null;
              });
              Navigator.of(context).pop();
            },
            child: const Text('Clear Filters'),
          ),

          TextButton(
            onPressed: () => Navigator.of(context).pop(),
            child: const Text('Close'),
          ),
        ],
      ),
    );
  }
}

// Item Card Widget
class _ItemCard extends StatelessWidget {
  // Private widget (used only in this file)
  // Stateless = doesn't change

  final ItemModel item;
  // Item data to display

  const _ItemCard({required this.item});

  // Helper method to build image from Base64 or URL
  Widget _buildImage(String imageUrl) {
    print(
      '🖼️ HomeScreen - Building image: ${imageUrl.substring(0, imageUrl.length > 50 ? 50 : imageUrl.length)}...',
    );
    // Print first 50 characters for debugging
    // substring(start, end) = get portion of string

    try {
      // Try to decode Base64

      if (imageUrl.startsWith('data:image')) {
        // Check if it's Base64 data URI

        print('   ✅ Detected Base64 image');

        final base64String = imageUrl.split(',')[1];
        // Split by comma, get part after 'data:image/jpeg;base64,'
        // split(',') = ['data:image/jpeg;base64', 'actual_base64_data']
        // [1] = get second element

        final bytes = base64Decode(base64String);
        // Decode Base64 string to bytes

        return Image.memory(
          // Display image from memory bytes

          bytes,
          fit: BoxFit.cover,
          // Cover entire area (crop if needed)

          errorBuilder: (context, error, stackTrace) {
            // If image fails to load

            print('   ❌ Error decoding Base64: $error');
            return Container(
              color: Colors.grey[300],
              child: const Icon(Icons.broken_image, size: 50),
            );
            // Show broken image icon
          },
        );
      } else {
        // Network URL

        print('   🌐 Loading from network URL');
        return Image.network(
          imageUrl,
          fit: BoxFit.cover,
          errorBuilder: (context, error, stackTrace) {
            return Container(
              color: Colors.grey[300],
              child: const Icon(Icons.broken_image, size: 50),
            );
          },
        );
      }
    } catch (e) {
      print('   ⚠️ Exception while building image: $e');
      return Container(
        color: Colors.grey[300],
        child: const Icon(Icons.broken_image, size: 50),
      );
    }
  }

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      // Detects taps

      onTap: () {
        Navigator.of(context).push(
          MaterialPageRoute(
            builder: (_) => ItemDetailsScreen(item: item),
          ),
        );
      },
      // Navigate to item details

      child: Card(
        // Material card with elevation

        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(12),
        ),
        // Rounded corners

        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,

          children: [
            // Image
            Expanded(
              // Take available vertical space

              child: ClipRRect(
                // Clips child with rounded corners

                borderRadius: const BorderRadius.vertical(
                  top: Radius.circular(12),
                ),
                // Round only top corners

                child: item.images.isNotEmpty
                    ? _buildImage(item.images[0])
                    // Show first image
                    : Container(
                        color: Colors.grey[300],
                        child: const Icon(Icons.image, size: 50),
                      ),
                // Show placeholder if no image
              ),
            ),

            // Item info
            Padding(
              padding: const EdgeInsets.all(12),

              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,

                children: [
                  // Title
                  Text(
                    item.title,
                    maxLines: 1,
                    // Show only 1 line

                    overflow: TextOverflow.ellipsis,
                    // Add "..." if text too long

                    style: const TextStyle(
                      fontSize: 16,
                      fontWeight: FontWeight.w600,
                    ),
                  ),

                  const SizedBox(height: 4),

                  // Category and condition
                  Row(
                    children: [
                      Icon(
                        Icons.category_outlined,
                        size: 14,
                        color: Theme.of(
                          context,
                        ).colorScheme.onSurface.withOpacity(0.6),
                      ),
                      const SizedBox(width: 4),
                      Text(
                        item.category,
                        style: TextStyle(
                          fontSize: 12,
                          color: Theme.of(
                            context,
                          ).colorScheme.onSurface.withOpacity(0.6),
                        ),
                      ),
                    ],
                  ),

                  const SizedBox(height: 4),

                  // Type badge
                  Container(
                    padding: const EdgeInsets.symmetric(
                      horizontal: 8,
                      vertical: 4,
                    ),
                    decoration: BoxDecoration(
                      color: item.isForTrade
                          ? AppTheme.primaryBlue.withOpacity(0.1)
                          : AppTheme.primaryGreen.withOpacity(0.1),
                      // Blue for Trade, Green for Donate

                      borderRadius: BorderRadius.circular(4),
                    ),

                    child: Text(
                      item.type,
                      style: TextStyle(
                        fontSize: 12,
                        fontWeight: FontWeight.w600,
                        color: item.isForTrade
                            ? AppTheme.primaryBlue
                            : AppTheme.primaryGreen,
                      ),
                    ),
                  ),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

### Key Concepts in home_screen.dart:

1. **StreamBuilder**: Real-time database updates
2. **GridView.builder**: Efficient scrolling grid
3. **where()**: Filter lists
4. **showDialog()**: Show popup dialogs
5. **Spread operator (...)**: Expand lists
6. **Base64 decoding**: Convert string to image
7. **ClipRRect**: Rounded corners for images
8. **maxLines & overflow**: Text truncation

---

_Continue with remaining screens in next section..._
