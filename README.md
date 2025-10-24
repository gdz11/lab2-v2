# Lab 2

1. Create an empty project.  
2. Define a data type (**TypeScript interface**) for a **student record** with the following fields:  
   - `firstName`  
   - `lastName`  
   - `personalNumber`  
   - `GPA` *(optional)*  
   - `status` *(can be "active", "suspended", "terminated", or "archived")*  
3. Define a data type (**TypeScript interface**) for a **lecturer record** with the following fields:  
   - `firstName`  
   - `lastName`  
   - `personalNumber`  
   - `position` *(can be "professor", "associate professor", or "invited lecturer")*  
4. Refactor existing interfaces to reduce code duplication (use **inheritance**).  
5. Generate an empty **student list component** using the Angular CLI.  
6. Add a property to the component class that will hold the list of students, and initialize it in the component constructor with some hardcoded data.  
7. Add code to the component template to display the student list as a table (use either `<div>` or `<table>` tags).  
8. Display the student list in the **app component** template using the student list component.  
9. Add styling to the student list component:  
   - Values in the **GPA** column should be:  
     - **Red** when `GPA < 1`  
     - **Orange** when `1 ≤ GPA < 2`  
     - **Yellow** when `2 ≤ GPA < 3`  
     - **Green** when `GPA ≥ 3`  
   - A student’s **first name** and **last name** should be displayed in **red** and **bold** if their status is **terminated**.  
   - Rows for students with **active** status should have a **green background**.  
10. Add a **Delete** button to each student item. The button should be visible only for students whose status is **archived**.  
11. Implement the **student delete functionality**.  
12. If all students are removed from the list, display the message:  
    “There are no students.”  


