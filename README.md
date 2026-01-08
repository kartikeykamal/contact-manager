# Contact Manager

A modern, responsive contact management application built with React and Tailwind CSS. Manage your contacts efficiently with features like search, sort, add, edit, and delete functionality. All data is persisted locally using browser localStorage.

## Features

- ✅ **Add Contacts** - Create new contacts with name, email, and phone number
- ✅ **Edit Contacts** - Update existing contact information
- ✅ **Delete Contacts** - Remove contacts with confirmation dialog
- ✅ **Search** - Search contacts by name or email
- ✅ **Sort** - Sort contacts by name or email
- ✅ **Form Validation** - Real-time validation for email format and phone number
- ✅ **Local Storage** - All contacts are saved automatically in browser localStorage
- ✅ **Responsive Design** - Works seamlessly on desktop and mobile devices
- ✅ **Modern UI** - Beautiful gradient design with smooth animations

## Technologies Used

- **React 18** - UI library
- **Vite** - Build tool and development server
- **Tailwind CSS** - Utility-first CSS framework
- **Lucide React** - Icon library
- **LocalStorage API** - Data persistence

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (version 16 or higher)
- **npm** (version 7 or higher) or **yarn**

You can check your versions by running:
```bash
node --version
npm --version
```

## Installation

1. **Clone or download this repository**

2. **Navigate to the project directory**
   ```bash
   cd "New folder (2)"
   ```

3. **Install dependencies**
   ```bash
   npm install
   ```
   or if you're using yarn:
   ```bash
   yarn install
   ```

## Running the Application

### Development Mode

Start the development server:
```bash
npm run dev
```
or
```bash
yarn dev
```

The application will be available at `http://localhost:5173` (or another port if 5173 is busy). The Vite dev server will automatically reload when you make changes to the code.

### Production Build

To create a production build:
```bash
npm run build
```
or
```bash
yarn build
```

The optimized build will be in the `dist` folder.

### Preview Production Build

To preview the production build locally:
```bash
npm run preview
```
or
```bash
yarn preview
```

## Project Structure

```
contact-manager/
├── public/                 # Static assets (if any)
├── src/
│   ├── components/
│   │   └── ContactManager.jsx  # Main contact manager component
│   ├── App.jsx            # Root App component
│   ├── App.css            # App-specific styles
│   ├── main.jsx           # Application entry point
│   └── index.css          # Global styles and Tailwind imports
├── index.html             # HTML template
├── package.json           # Project dependencies and scripts
├── vite.config.js         # Vite configuration
├── tailwind.config.js     # Tailwind CSS configuration
├── postcss.config.js      # PostCSS configuration
├── .gitignore            # Git ignore rules
└── README.md             # This file
```

## Usage

### Adding a Contact

1. Click the **"Add Contact"** button
2. Fill in the form fields:
   - **Name**: Required, any text
   - **Email**: Required, must be a valid email format
   - **Phone**: Required, must be exactly 10 digits
3. Click **"Create"** to save the contact

### Editing a Contact

1. Click the **Edit** icon (pencil) next to the contact you want to edit
2. Modify the information in the form
3. Click **"Update"** to save changes

### Deleting a Contact

1. Click the **Delete** icon (trash) next to the contact you want to delete
2. Confirm the deletion in the dialog box

### Searching Contacts

- Type in the search box to filter contacts by name or email
- The list updates in real-time as you type

### Sorting Contacts

- Use the dropdown menu to sort contacts by:
  - **Name** (alphabetical)
  - **Email** (alphabetical)

## Form Validation

The application includes client-side validation:

- **Name**: Cannot be empty
- **Email**: Must be a valid email format (e.g., user@example.com)
- **Phone**: Must be exactly 10 digits (spaces and dashes are automatically removed)

Validation errors are displayed in red below each field.

## Data Persistence

All contacts are automatically saved to browser localStorage. This means:
- Your contacts persist between browser sessions
- Data is stored locally on your device
- No server or database required

**Note**: Data is stored per browser and domain. If you clear your browser's localStorage, all contacts will be lost.

## Browser Support

This application works on all modern browsers:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Customization

### Changing Colors

The application uses Tailwind CSS. You can customize colors by editing `tailwind.config.js`:

```js
theme: {
  extend: {
    colors: {
      // Add your custom colors here
    }
  }
}
```

### Modifying Validation Rules

Edit the `validateForm` function in `src/components/ContactManager.jsx` to change validation rules.

## Troubleshooting

### Port Already in Use

If port 5173 is already in use, Vite will automatically use the next available port. Check the terminal output for the actual port number.

### Dependencies Not Installing

Try deleting `node_modules` and `package-lock.json`, then run `npm install` again:
```bash
rm -rf node_modules package-lock.json
npm install
```

### Styles Not Loading

Make sure Tailwind CSS is properly configured:
1. Check that `tailwind.config.js` includes the correct content paths
2. Verify that `postcss.config.js` includes the Tailwind plugin
3. Ensure `src/index.css` includes the Tailwind directives

## Contributing

Feel free to fork this project and submit pull requests for any improvements!

## License

This project is open source and available under the MIT License.

## Author

Created as a modern contact management solution using React and Tailwind CSS.

---

**Enjoy managing your contacts!** 🎉
