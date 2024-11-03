## Employee Management App

### Overview
This Employee Management App is a single-page application I built with Angular to handle basic employee information. It lets users view, add, edit, and delete employees easily. The project highlights several key frontend skills, such as component-based structure, data persistence, form validation, and a straightforward user interface.

### Features
- **Employee List Page**  
  The main page displays a list of employees, showing details like name, position, department, and performance rating. Users can filter the list by name or department and also sort employees by name or department for easier browsing.

- **Employee Details Popup**  
  Clicking on an employee brings up a popup with additional details, including a mock performance history. This allows users to quickly view more in-depth information without navigating away from the main list.

- **Employee Form**  
  The app includes a form for adding new employees or editing existing ones. The form has:
  - Required fields (name and position) with real-time validation.
  - Validation for email format.
  - Optional performance rating input.

- **Local Storage for Data Persistence**  
  All employee data is saved in Local Storage, so it’s retained even if the page is reloaded. There’s also a “Reset Data” option that reloads the default mock data to easily restore the initial state.

### Technical Details
- **Angular-Based Architecture**  
  I organized the app into Angular components and services to keep the code modular and maintainable.

- **Data Storage with Local Storage**  
  Local Storage is used to save and retrieve data, giving the app some persistent functionality without needing a backend.

- **Responsive Design**  
  The app includes CSS for a clean, user-friendly layout that’s responsive across different devices.

### How to Run the App
To get the app running locally:

1. Clone the repository:
   ```bash
   git clone https://github.com/MohammadZeid/Employee-Management.git
   cd employee-management-app
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the app:
   ```bash
   ng serve
   ```
4. Open your browser and go to `http://localhost:4200`.

### Future Plans
Some additional features I might add in the future include animations, a draggable popup for better UX, and further UI enhancements.

---