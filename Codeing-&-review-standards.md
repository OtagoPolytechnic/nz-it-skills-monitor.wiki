## User Stories 
* use mile stones as user stories 
![image](https://github.com/user-attachments/assets/4367065b-195d-40c0-9df4-c8e69c55a272)

***

### Folder Structure:
Arrange your project in a clear and organized folder structure, separating components, styles, and assets.

### Component Naming:

Use PascalCase for component names (e.g., MyComponent.svelte).
Group related components into appropriate subfolders within the components directory.

### Code Formatting:
Follow a consistent code formatting style. You can use tools like Prettier to enforce code style.

### Component Organization:
Keep components focused and small. Each component should ideally have a single responsibility.
Use props and events for communication between components.

### Documentation:
Include comments and documentation for your code, especially for complex or critical components.

### Code Reviews:
Implement a code review process within your team to ensure code quality and consistency.

### Version Control:
Use a version control system like Git to manage your codebase. Follow Git best practices. Also use team communication channels to keep the memeber's updated.

***

## Naming:
* make sure we use dashes ( - ) not underscore for names with more than one word for HTML.
* Descriptive (e.g. "studentID") NOT "number2"
* camelCase for naming
* Don't use digits if possible in names
* Don't reuse similar names for other variables if possible

## **Readability**: 
* Make sure to right click + format document
* Comments!
* Descriptive naming conventions


## **Error handling:** 
return an error status/message for all functions that may encounter issues.

* Success: "Successfully fetched/logged in/registered" etc 201 (create success), 200 (completed task successfully)
* Failed fetch: "Failed to fetch correct username/json data/contracts" etc 
* Bad request: "Invalid data/Missing data" 400, 403 (forbidden i.e. don't admin access or smth), 404
* Else: "Internal Server Error" 500

## **Code**: 
* Don't implement unnecessarily complicated code for the sake of it
* Don't use concepts we HAVEN'T come across in class/project work unless agreed on with the team
* Start with the simple version of the code and implement other stuff (e.g. error handling, security, etc) in the next iteration
* Curly braces: '{' on the start line and '}' on a blank line after the end code

## **Commenting**: PLEASE COMMENT
* Write descriptive comments for every code block/function
* Write in-line comments for any lines of code that need a little explaining
* Inline comments above code
* Either inline comments or JSDOC comments above functions
* Comment for every block of HTML code i.e. // Left box  //Right box    // Title


***


## **Reviews**:

**When ready to merge:**

- Compliment code
- Verify that any changes previously requested (if any) were implemented to a good standard
- Ensure the code works and write about that
- Add any notes (if any) where improvements could be made for next time
- Address any questions/concerns
- State that you're open to feedback from the coder and you're willing to make adjustments to your feedback
- Merge
- Verify that the merged code is functioning as intended in the staging branch

**When code needs improvements:**
- Note what looks good
- Verify code functionality
- Describe scope of issue and what from the issue is missing/needs improvement
- Checkbox for each improvement/fix needs to be implemented
- Write a description for each improvement that describes the improvement, how this will help our program, and suggestions/instructions