Technical Report – Multimedia Webpage
Project: Tourism Website – Sant Feliu de Guíxols


1. Page Structure (Wireframe Description)

The website is organized as a simple multi-page structure with a top navigation menu. The header is always visible and allows the user to navigate between the different sections of the website.

The Home page contains a large header image related to Sant Feliu de Guíxols. Below the image, there are several cards that present general information about the city and some highlighted activities.

The Activities page shows a multimedia section with a video about Sant Feliu de Guíxols. Under the video, there is more detailed information about the activities shown on the home page, such as walking routes, historical places, and beaches.

The Multimedia page contains an audio player and a small image gallery. Each image is displayed with a short explanation next to it to describe the activity or place shown.

The Contact page includes a simple contact form where users can enter their personal information and write a message. It also includes basic information related to the city.

A footer is shown at the bottom of all pages.


2. Implemented Features and Multimedia Elements

The website has been created using React and is divided into different components to make the code easier to organize.

Navigation between pages is implemented using React Router, which allows changing pages without reloading the website.

The multimedia elements included in the project are:

- Images:
Images of Sant Feliu de Guíxols are used on the home page and on the multimedia page. These images help represent the city and its main attractions.

- Video:
A YouTube video about Sant Feliu de Guíxols is embedded on the Activities page. The video shows landscapes, the coast, and important places in the city.

- Audio:
An audio player is included on the Multimedia page. It plays the anthem of the Sant Feliu de Guíxols Football School (1991). This audio represents a cultural and local element of the city.

- Contact Form:
A contact form is included on the Contact page. The form is visual only and does not send information to a server.


3. Development Process

The development started by creating the project using Create React App. After that, the main components such as Header, Footer, Home sections, Activities, Multimedia, and Contact were created.

Once the components were ready, navigation between pages was implemented using React Router. After that, multimedia content such as images, video, and audio was added.

All multimedia files were stored inside an assets folder to keep the project organized. CSS files were used to style the components and keep a consistent design.

During development, some problems appeared with file paths and imports, especially with audio and image files, but they were solved by correcting file names and folder structure.


4. Instructions to Run the Website Locally

To run the website locally, follow these steps:

1. Install Node.js on the computer.
2. Open a terminal and navigate to the project folder.
3. Run the following command to install the dependencies:
   npm install
4. Start the project with:
   npm start
5. Open a browser and go to:
   http://localhost:3000
