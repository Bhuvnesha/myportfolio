# Myportfolio

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 18.2.21.

## Development server

Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The application will automatically reload if you change any of the source files.

## Code scaffolding

Run `ng generate component component-name` to generate a new component. You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`.

## Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory.

## Running unit tests

Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

## Running end-to-end tests

Run `ng e2e` to execute the end-to-end tests via a platform of your choice. To use this command, you need to first add a package that implements end-to-end testing capabilities.

## Further help

To get more help on the Angular CLI use `ng help` or go check out the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.

# Personal Portfolio - Angular Application

This project is a personal portfolio website for **Bhuvanesh A**, built using **Angular**.  
It showcases professional experience, skills, work projects, personal projects, and provides contact details.

The application is structured using Angular best practices – feature-based modules, reusable shared components, and routing for navigation between pages.

---

## 🌐 Live Demo (optional)
If deployed, add link here:


---

## 🛠️ Built With
| Technology | Purpose |
|-----------|---------|
| **Angular** | SPA framework |
| **SCSS** | Global and component-level styling |
| **TypeScript** | Logic and type safety |
| **HTML5** | UI structure |
| **Bootstrap / Custom CSS** | Layout & styling (optional) |

---

## 📁 Project Structure

src/app/
│
├── core/ # Singleton services
│ └── contact.service.ts
│
├── shared/ # Reusable components
│ ├── header/
│ ├── footer/
│ ├── hero/
│ └── project-card/
│
├── pages/ # Each page = one Angular component
│ ├── home/
│ ├── about/
│ ├── projects/
│ ├── personal-projects/
│ └── contact/
│
├── app-routing.module.ts # SPA route configuration
└── app.component.* # Root shell layout

