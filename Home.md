# About Kies.boo

Kies.boo is aiming to become a modern, feature-rich bookmark management platform designed to help you collect, organize, and rediscover your favorite web content with ease. Built with Vue 3, Vuetify and Supabase, it offers a sleek interface and powerful features for managing your digital bookmarks.

[Read the development status](https://github.com/jasperfrontend/kies.boo/wiki/#development-status)

## Core Features

### Smart Bookmark Management
- **Auto-harvesting**: Automatically extracts page titles, descriptions, and favicons
- **Manual editing**: Full control over bookmark titles, URLs, and descriptions
- **Duplicate detection**: Prevents saving the same URL multiple times
- **Rich metadata**: Stores additional information like page descriptions and social images

### Advanced Tagging System
- **Flexible tagging**: Organize bookmarks with custom tags
- **Tag management**: View, edit, and delete tags
- **Tag-based filtering**: Find bookmarks by specific tags
- **Tag cleanup**: Remove unused tags to keep your system tidy
- **Smart suggestions**: Auto-suggest tags based on page keywords

### Powerful Search & Discovery
- **Full-text search**: Search through bookmark titles and URLs
- **Tag filtering**: Browse bookmarks by specific tags
- **Saved searches**: Save frequently used search queries for quick access
- **Saved paths**: Bookmark your favorite search results and tag views

### Smart Table Features
- **Domain collapsing**: Group similar domains to reduce clutter (experimental)
- **Customizable pagination**: Choose how many items to display per page
- **Multiple selection**: Select and manage multiple bookmarks at once
- **Sorting options**: Sort by creation date, alphabetically, or by usage
- **Keyboard navigation**: Navigate tables efficiently with keyboard shortcuts

### Import & Export
- **Browser import**: Import bookmarks from Chrome, Firefox, Safari, and Edge
- **HTML parsing**: Intelligent parsing of browser bookmark exports
- **Folder preservation**: Maintains bookmark folder structure as tags
- **Bulk operations**: Import thousands of bookmarks efficiently

### Personalization
- **Custom backgrounds**: Set photos from Unsplash or solid colors/gradients
- **Theme switching**: Choose between light, dark, or system themes
- **User preferences**: Customize table behavior, items per page, and more
- **Double-click behavior**: Configure table interactions to your preference

### Productivity Features
- **Keyboard shortcuts**: Extensive hotkey system for power users
- **Bookmarklet**: Save bookmarks from any webpage with a single click
- **API integration**: Secure API for external integrations
- **Undo functionality**: Recover accidentally deleted bookmarks
- **Recent bookmarks**: Quick access to your latest additions

### Security & Privacy
- **Authentication**: Secure login via Discord or GitHub OAuth
- **User isolation**: Your bookmarks are private and secure
- **API key management**: Generate and manage API keys for external access
- **HTTPS everywhere**: All communications are encrypted

## Key Workflows

### Adding Bookmarks
1. **Manual entry**: Use the "Add Bookmark" dialog for precise control
2. **Bookmarklet**: Generate a browser bookmarklet for one-click saving
3. **Import**: Bulk import from your existing browser bookmarks

### Organizing Content
1. **Tag everything**: Assign meaningful tags to categorize your bookmarks
2. **Use saved searches**: Create shortcuts to frequently accessed bookmark sets
3. **Domain collapsing**: Let similar domains group automatically (experimental)

### Finding Information
1. **Search by keywords**: Find bookmarks by title or URL content
2. **Browse by tags**: Navigate your collection using the tag system
3. **Use saved paths**: Quick access to your most-used searches and tag views

## Technical Highlights

### Frontend
- **Vue 3** with Composition API for modern reactive components
- **Vuetify 3.8.12** for Material Design components and theming
- **Keyboard-first navigation** with comprehensive hotkey support
- **Responsive design** that works on desktop and mobile

### Backend
- **Supabase** for authentication, database, and real-time features
- **PostgreSQL** with row-level security for data isolation
- **RESTful API** for external integrations
- **Real-time updates** using Supabase subscriptions

### Features for Power Users
- **Extensive keyboard shortcuts** (Ctrl+I to add, G+B to go to bookmarks, etc.)
- **Table navigation** with Tab, Space, and arrow keys
- **Bulk operations** with multi-select and batch actions
- **API access** for custom integrations and automation

---

## User Experience

### For Casual Users
- Simple, intuitive interface
- Auto-harvesting reduces manual data entry
- Visual favicon display for easy recognition
- One-click bookmarklet for effortless saving

### For Power Users
- Comprehensive keyboard shortcuts
- Advanced search and filtering options
- Bulk import and management capabilities
- API access for custom workflows

### For Privacy-Conscious Users
- No tracking or analytics
- Secure OAuth authentication
- Private, encrypted data storage
- Full control over your data

---

## Design Philosophy

Kies.boo embraces a "keyboard-first" approach while maintaining an intuitive visual interface. The design balances powerful features with simplicity, ensuring that both casual users and power users can easily and comfortably manage their bookmark collections.

### Key Principles
- **Efficiency**: Common tasks should be fast and require minimal clicks
- **Discoverability**: Features should be easy to find and understand
- **Flexibility**: Users should be able to customize their workflow
- **Privacy**: User data should be secure and private by default

## Development Status

Kies.boo is actively developed by [@jasper](https://github.com/jasperfrontend) with regular feature additions and improvements. The project follows modern web development practices and maintains high code quality standards.

### Recent Additions
- Experimental domain collapsing feature. Saved 23 YouTube Music bookmarks in a row and now your bookmarks table feels overwhelming? Just collapse repeating results and only show the first 5. It's not the most perfectly worked out feature yet, but the core essence works and it makes the bookmarks look a lot less intrusive. 
<img width="430" height="107" alt="image" src="https://github.com/user-attachments/assets/beef0ed6-5c75-4da8-907a-da4e3bf8f017" />

_Enable the experimental feature to collapse rows automatically!_

- Enhanced keyboard navigation. Vuetify dropped an amazing [hotkey API](https://vuetifyjs.com/en/api/use-hotkey/) so I integrated that. Easy as heck, very effective. Type Ctrl+/ to view the [keyboard shortcuts](https://github.com/jasperfrontend/kies.boo/wiki/2-::-Keyboard-shortcuts) dialog.
- Improved user preferences system. I've been working hard to make more features on Kies.boo a user setting and normalise the heck out the data so that implementing future user settings is "[easier](https://github.com/jasperfrontend/kies.boo/blob/main/src/composables/useUserPreferences.js)". Future updates will include table width and transparency, custom username setting, more customization on what happens when you double-click a row, choose table, card or list view.
- Advanced background customization. I integrated the glorious [Unsplash API](https://unsplash.com/developers) (literally, it's amazing - and so fast) and now you have a wealth of free, high-res images available at just a few clicks. Go check it out, hit your profile picture on top right of any screen.
<img width="596" height="331" alt="image" src="https://github.com/user-attachments/assets/56533cbe-e885-4577-a83f-5939c568ea06" />

_Choose either an Unsplash background, a gradient or a solid color as your background._ 

- Secure API key management which paves the way for bookmarklets, browser extensions and console integration. Current implementation is a bookmarklet you can save to your favourites toolbar in your browser so you can 1-click-save websites you visit. I will work on more implementations based on this secure authentication flow. 

---

*Kies.boo - Bookmarks for keyboard-obsessed nerds.*