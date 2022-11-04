### 🔍 Overview

| Directory |
| --- |
| [~\Staffify\Pages](https://github.com/zachsanford/WRM-Software-Assessment/tree/main/Staffify/Pages) |

This directory contains all of the "web pages" of the web application. These are build as Razor Components but then are navigable with the page directive at the beginning of the file.

The ones that I created utilize the CSS Isolation method in Blazor. This is a code-behind approach.

### 📄 Index

This is the landing page for the web application. Here we can see the navigation bar on the left-hand side which will exist on every page. In the main section is a table which lists all of the employees as well as their information in a table.

![main](https://github.com/zachsanford/WRM-Software-Assessment/blob/main/assets/img/main.jpg)

Each row in the table contains a button that will take you to the Employee Details page of that employee.

### 👨‍⚕️ Employee Details

On this page you can see all of the details relating to that single employee. The information is displayed within a form, which is editable. This page contains two buttons that allow you to update the record and to cancel the edit.

![employee-details](https://github.com/zachsanford/WRM-Software-Assessment/blob/main/assets/img/employee-details.jpg)

If there is any information entered incorrectly, a message will display showing the input error.

![employee-details-error](https://github.com/zachsanford/WRM-Software-Assessment/blob/main/assets/img/employee-details-error.jpg)

### 👷‍♂️ About

The about page display's my information including my socials and my website.