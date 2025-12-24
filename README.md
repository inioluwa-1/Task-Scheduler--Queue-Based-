# 📋 Task Scheduler (Queue-Based)

A simple yet powerful task scheduler web application that implements a queue data structure to manage tasks in FIFO (First In, First Out) order. Perfect for managing emails, file uploads, messages, and other tasks efficiently.


## ✨ Features

### Core Features
- ➕ **Add Tasks**: Add new tasks to the queue with custom names and types
- 👁️ **View Queue**: See all tasks in FIFO order
- ⚙️ **Process Tasks**: Process and remove tasks one by one from the front of the queue

### Additional Features
- 📊 **Real-time Statistics**: View total tasks, next task, and last task at a glance
- 🎨 **Task Categories**: Organize tasks by type (Email, File Upload, Message, Other)
- 🎯 **Color-coded UI**: Each task type has its own color and icon for easy identification
- ✅ **Processing Log**: Track the last 20 processed tasks with timestamps
- 🗑️ **Clear Queue**: Remove all tasks at once with confirmation
- ⌨️ **Keyboard Support**: Press Enter to quickly add tasks
- 🔔 **Toast Notifications**: Get instant feedback on all actions
- 📱 **Responsive Design**: Works seamlessly on desktop and mobile devices

## 🚀 Demo

Simply open `index.html` in your web browser to start using the task scheduler.

## 🛠️ Technologies Used

- **HTML5**: Structure and markup
- **CSS3**: Styling with custom animations
- **JavaScript (ES6+)**: Core functionality and queue implementation
- **Bootstrap 5.3**: UI components and responsive layout

## 📂 Project Structure

```
Task Scheduler (Queue-Based)/
│
├── index.html          # Main HTML file with UI structure
├── script.js           # JavaScript logic and Queue class implementation

```

## 🎯 How It Works

### Queue Implementation
The application uses an **optimized object-based queue** data structure that provides:
- **O(1)** time complexity for enqueue and dequeue operations
- Efficient memory management
- FIFO (First In, First Out) ordering

### Queue Class Methods
```javascript
- enqueue(element)    // Add task to the rear of the queue
- dequeue()           // Remove and return task from the front
- front()             // Peek at the first task
- end()               // Peek at the last task
- size()              // Get total number of tasks
- isEmpty()           // Check if queue is empty
- getAllElements()    // Get all tasks as an array
- clear()             // Remove all tasks
```

## 💻 Usage

### Adding a Task
1. Enter the task name in the input field
2. Select the task type from the dropdown (Email, File Upload, Message, or Other)
3. Click the **➕ Add** button or press **Enter**

### Processing Tasks
- Click **⚙️ Process Next Task** to complete the first task in the queue
- The task will be moved to the Processing Log with a timestamp

### Viewing the Queue
- Click **👁️ View Queue** to see a popup list of all queued tasks
- Or view the queue directly in the "Queue Status" section

### Clearing All Tasks
- Click **🗑️ Clear All** to remove all tasks from the queue
- Confirm the action in the popup dialog

## 🎨 Task Types

| Type | Icon | Color | Use Case |
|------|------|-------|----------|
| Email | 📧 | Blue | Email notifications, newsletters |
| File Upload | 📤 | Green | Document uploads, image processing |
| Message | 💬 | Cyan | Chat messages, notifications |
| Other | 📌 | Gray | General tasks |

## 📊 Statistics Dashboard

The dashboard displays:
- **Total Tasks**: Current number of tasks in the queue
- **Next Task**: The task that will be processed next
- **Last Task**: The most recently added task

## 🔧 Customization

### Adding New Task Types
Edit the `script.js` file and update these objects:

```javascript
const taskIcons = {
    email: '📧',
    upload: '📤',
    message: '💬',
    other: '📌',
    yourNewType: '🆕'  // Add your icon
};

const taskColors = {
    email: 'primary',
    upload: 'success',
    message: 'info',
    other: 'secondary',
    yourNewType: 'warning'  // Add Bootstrap color
};
```

Then add the option in `index.html`:
```html
<select id="taskType" class="form-select">
    <option value="yourNewType">🆕 Your New Type</option>
</select>
```

## 🌟 Key Highlights

- **Pure Vanilla JavaScript**: No heavy frameworks required
- **Efficient Algorithm**: Optimized queue implementation with O(1) operations
- **Modern UI**: Clean, intuitive interface with Bootstrap 5
- **Educational**: Great for learning data structures and DOM manipulation

## 📝 Learning Outcomes

This project demonstrates:
- Queue data structure implementation
- DOM manipulation and event handling
- Responsive web design principles
- User experience best practices
- State management in JavaScript

## 🤝 Contributing

Contributions are welcome! Feel free to:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)

## 🙏 Acknowledgments

- Bootstrap team for the amazing UI framework
- Icon designers for emoji support
- The open-source community

---

⭐ Star this repository if you find it helpful!
