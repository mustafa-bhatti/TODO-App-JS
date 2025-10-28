# ToDo App

A simple yet effective ToDo list application built with JavaScript, Webpack, and `date-fns`. This application helps you organize your tasks into projects, set due dates and priorities, and easily manage your daily and upcoming activities.

![ToDo App Screenshot](./screenshot.png)
## Features

  * **Task Management**: Create, edit, and delete tasks with a name, description, due date, and priority.
  * **Project Organization**: Group your tasks into different projects for better organization.
  * **Today's Tasks**: Quickly view all tasks due today.
  * **Upcoming Tasks**: See all tasks scheduled for future dates.
  * **Mark as Complete**: Mark tasks as done to keep track of your progress.
  * **Persistence**: All your projects and tasks are saved in local storage, so your data persists even if you close the browser.

## Technologies Used

  * **JavaScript**: The core logic of the application.
  * **`date-fns`**: A modern JavaScript date utility library for handling dates (formatting, comparisons).
  * **HTML**: Structure of the web application.
  * **CSS**: Styling of the application, including a clean and responsive layout.

## Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

Make sure you have [Node.js](https://nodejs.org/) and npm installed on your machine.

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/mustafa-bhatti/TODO-App-JS.git
    ```
2.  Navigate to the project directory:
    ```bash
    cd TODO-App-Js
    ```
3.  Install the dependencies:
    ```bash
    npm install
    ```

### Running the Application

To run the application in development mode with live reloading:

```bash
npm run dev
```




## Usage

  * **Add New Task**: Click on "New Task", fill in the details in the dialog, and click "Add".
  * **Add New Project**: Click on "New Project", enter the project name and description, and click "Add".
  * **View Tasks by Project**: Click on a project name in the sidebar to view its tasks.
  * **View Today's Tasks**: Click "Today" in the sidebar to see all tasks due today.
  * **View Upcoming Tasks**: Click "Upcoming" in the sidebar to see all future tasks.
  * **Edit Task**: Click the "edit" icon next to a task to modify its details.
  * **Delete Task**: Click the "trash" icon next to a task to remove it.
  * **Delete Project**: Click the "Delete" button in the project header when viewing a project (not "Today" or "Upcoming" views).
  * **Mark Task as Complete**: Click on the task heading to toggle its completion status (strike-through).

## Contributing

Contributions are welcome\! If you have suggestions for improvements or find any bugs, please open an issue or submit a pull request.

## License

This project is for educational and personal purposes use.

-----
