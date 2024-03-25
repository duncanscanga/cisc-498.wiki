# Developer Overview

Welcome to the Developer Overview for the Auto-Grader project. This application was initially developed for a first-year Introduction to Programming course, and 'C' was the language chosen. However, the system is built to allow other languages to be added in the future. For example, by changing the required file type for student uploads and creating a new method to run the student's code, new languages such as Python could be added in the future.


## Getting Started

Please refer to the [Installation Guide](https://github.com/duncanscanga/cisc-498/wiki/Installation-Guide) section of our Wiki for detailed instructions on running the application locally.

## Application Structure

This Flask application follows a modular structure to keep the codebase clean and maintainable. Here's an overview of the main components:

- **`templates/`**: This directory houses all HTML files. When creating new pages or modifying existing ones, place your HTML templates here.

- **`static/`**: Static files like CSS, JavaScript, and images should be placed in this directory.

- **`__init__.py`**: The entry point to the Flask application. This script initializes the app and includes configurations.

- **`models.py`**: Defines the database schema and ORM models. Refer to this file when making changes to the database structure.

- **`*controllers.py`** and **`*controller.py`**: These files contain the route definitions and associated view functions. To add new routes or modify existing ones, you'll typically work within these files. The `*controller.py` pattern indicates specific controllers like `assignmentController.py` or `courseController.py`, organized by functionality.

## Making Changes

### Adding New Pages

1. Create a new HTML template in the `templates/` directory.
2. Define a new route in `controllers.py` or the appropriate `*controller.py` file.
3. Implement the view function associated with your route, rendering the new template.

### Modifying the Database

- To add new models or change existing ones, modify the `models.py` file. Remember to migrate your changes to update the database schema accordingly.

### Updating Backend Logic

- Backend functionalities are mainly handled within the `*Server.py` files, where `*` corresponds to specific features like `assignmentServer.py` or `userServer.py`. To add new functionalities or modify the backend processes, make your changes in the relevant server file.

## Contributing

We welcome contributions from the developer community. Whether it's adding new features, fixing bugs, or improving documentation, your input is valuable. Here's how you can contribute:

1. Fork the repository.
2. Create a new branch for your feature or fix.
3. Implement your changes.
4. Submit a pull request against the main branch.

## Need Help?

If you have questions or need further assistance, don't hesitate to reach out to the project maintainers or file an issue on GitHub.

Thank you for contributing to the Auto-Grader project!
