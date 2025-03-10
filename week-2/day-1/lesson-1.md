
# Project: Flower Delivery Website [Milestone 4] (Frontend - Main Website)

## Sneak Peek: Build a Flower Delivery Website

<div style="text-align:center;">
    <img src="/assets/ecommerce.png" alt="Recipe Website" style="width:60%;">
</div>

## Learning Objective

- Learn how to create an Express App using Node.
- Learn how to create API end points.
- Learn how to use POSTMAN to test API end points.
- Implement JWT for user authentication.
- Implement Google OAuth **(Optional project requirement)**
- Create a Pull Request following best practices.
- Learn how to create a `FRONTEND` app in a seperate folder side-by-side with a `BACKEND` folder

## Description

This project provides an opportunity to build a full-stack flower ordering website with a responsive design, integrating a backend API and a React-based frontend.  

Students will create the backend API using Node.js, Express, Stripe, Multer, JWT, and Passport.js to handle user authentication, image uploads, and secure API endpoints. The API will power the flower ordering functionality, including user registration, login, product management, and order processing.  

The frontend will be developed in React, with a focus on creating a visually appealing and user-friendly interface that adapts seamlessly to desktop, tablet, and mobile devices. A Figma design template with layouts for all three views will be provided to guide the development of the responsive web design.  

By completing this project, students will demonstrate their ability to:
- Build a secure and scalable backend API.
- Integrate a backend API with a React frontend.
- Use JWT and Passport.js for user authentication.
- Handle image uploads with Multer.
- Integrate an online payment platform
- Implement responsive web design across different screen sizes.

This project equips students with practical full-stack development skills and showcases their ability to build professional-grade web applications.  

## Figma Design Template

We have provided a Figma design template for your Flower Delivery website. Please follow this design precisely to ensure consistency and accuracy. 

- **[Flower Delivery Website - Mobile, Tablet & Desktop Version (Responsive)](https://www.figma.com/design/paD4D5kqvB8PuaJkIIVCob/eCommerce---Flower-Delivery-website-%7C-UI-%26-UX-%7C-Ui-kit-%7C-Template-(Community)?node-id=171-526&p=f&t=uyDve9AGs9VcMUhh-0)**


## Milestone 4:

- Create a new folder named `frontend`. Note that the `frontend` and `backend` folder should be in the same repo folder.

```bash
flower-delivery-app/
  ├── admin/
  ├── backend/
  ├── frontend/
  └── README.md
```

- Create the complete responsive web design of the figma design provided above.
- You are to design the `Home Page`, `Category Page`, `Product Page`, `About Us Page` and `Checkout Page (STEP 1 ONLY)`.
- NOTE: Exclude the `Subscription Page`.
- The `Menu` should also be implemented for various screen sizes accordingly.
- Implement the Sign in or Sign up pop up.
- NOTE: Users will use `email` and `password` to Sign up and Sign in. So implement 2 fields accordingly  as opposed to a single phone number field on the Figma design.
- If you did not include OAuth, exclued the `Instantly login or sign up using Google` section.
- Exclude the `Reset Your Passowrd` implementation.
- NOTE: Users should not be able to add items to cart except they are signed in. That state can be tracked using `JWT Token` stored in local storage.
- Watch this [video]() to understand the general flow of the implementationa and app.


## SUBMIT YOUR PROJECT:

### After completing Milestone 4, do the following:

- **Create a Loom video**: Once completed, record a video of at least 4 minutes using Loom, with your face visible as you share your screen. Provide a detailed explanation of each component used in your code and how they interconnect. Note that the code will not be reviewed if the video does not meet the minimum requirements.

- **Deploy the project**: Deploy the frontend project on Render.com. NOTE: To avoid deployment errors, `.env` and the `node_modules` should not be pushed to GitHub. This can be done by including them in the `.gitignore` file.

- **Add a professional README**: Update the README file for the project, including the link to your Loom recording and the render deployment.

- **Submit your work**: Create a Pull Request with professional title and description. Submit the project using this [LINK](https://elevatehercohort.com.ng/submission/).

- **Await code review**: Once submitted, await feedback on your code and make adjustments where necessary.

- **Merge approved code**: After receiving approval, merge your changes into the development branch.

*Remember, you have a MAXIMUM of 3 code reviews per project*


## You're on your way to creating a stunning E-Commerce website! 🚀 Keep coding and exploring! 💻