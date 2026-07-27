# Todo List Application

A simple, clean, and functional todo list web application built with vanilla HTML, CSS, and JavaScript.

## Features

- ✅ **Add Tasks** - Quickly add new tasks to your todo list
- ✅ **Delete Tasks** - Remove tasks you no longer need
- ✅ **Mark Complete** - Check off completed tasks with a single click
- ✅ **Filter Tasks** - View all, active, or completed tasks
- ✅ **Persistent Storage** - Your tasks are automatically saved to your browser's local storage
- ✅ **Task Statistics** - View total, active, and completed task counts
- ✅ **Responsive Design** - Works seamlessly on desktop and mobile devices
- ✅ **Beautiful UI** - Modern gradient background with smooth animations
- ✅ **Security** - Built-in XSS protection

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge, etc.)
- No server or dependencies required!

### Installation

1. Clone or download this repository
2. Open `index.html` in your web browser
3. Start adding tasks!

## Usage

### Adding a Task
1. Type your task in the input field
2. Click the "Add" button or press Enter
3. Your task will appear in the list

### Completing a Task
- Click the checkbox next to any task to mark it as complete
- Completed tasks will appear with a strikethrough

### Deleting a Task
- Click the "Delete" button on any task to remove it

### Filtering Tasks
- Click "All" to see all tasks
- Click "Active" to see only incomplete tasks
- Click "Completed" to see only finished tasks

## File Structure

```
todo-list/
├── index.html      # Main HTML structure
├── style.css       # Styling and layout
├── script.js       # JavaScript functionality
└── README.md       # This file
```

## Technical Details

### HTML (`index.html`)
- Semantic HTML structure
- Input field for adding new tasks
- Filter buttons for task categorization
- Unordered list for displaying tasks
- Statistics section

### CSS (`style.css`)
- Flexbox for responsive layouts
- Gradient background (purple theme)
- Smooth transitions and animations
- Hover effects for better UX
- Mobile-friendly design

### JavaScript (`script.js`)
- Task management (add, delete, toggle)
- localStorage integration for persistence
- Filter functionality
- Statistics calculation
- XSS prevention through HTML escaping

## How Data is Stored

All tasks are saved to your browser's **localStorage**, which means:
- ✅ Your tasks persist even after closing the browser
- ✅ No server or database required
- ✅ Data is stored locally on your computer
- ✅ Storage is limited to ~5-10MB per browser

## Browser Support

Works on all modern browsers:
- Chrome 50+
- Firefox 45+
- Safari 10+
- Edge 15+

## Future Enhancements

Possible improvements for future versions:
- Edit existing tasks
- Add due dates and reminders
- Task categories and tags
- Dark mode toggle
- Export/import tasks
- Cloud synchronization

## License

This project is open source and available for personal and commercial use.

## Author

Created as a simple todo list application for productivity management.

---

**Tips:**
- Use Enter key to quickly add tasks
- Click filter buttons to organize your workflow
- Your tasks are automatically saved!
