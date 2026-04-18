# salary-tracker
This project provides a robust Python implementation of an Employee class designed to simulate a basic employee management system with strict data validation and controlled state transitions.

The class defines a structured hierarchy of employee levels (trainee, junior, mid-level, senior) with predefined base salaries. It enforces business rules such as preventing invalid level assignments, restricting demotions, and avoiding redundant updates. Promotions automatically update the employee’s salary based on the defined salary mapping.

Encapsulation is implemented using private attributes (_name, _level, _salary) along with property decorators to safely control access and modification of data. Each setter includes validation logic to maintain data integrity and raise meaningful exceptions when constraints are violated.

Additionally, the class provides clear string representations via __str__ and __repr__, making objects easy to inspect and debug.

This project demonstrates core software engineering principles, including:

Object-Oriented Programming (OOP)
Encapsulation and data hiding
Use of property decorators (getters and setters)
Input validation and exception handling
Business rule enforcement within class design

Overall, this serves as a foundational example of how real-world constraints can be modeled and enforced in Python using clean and maintainable class structures.
