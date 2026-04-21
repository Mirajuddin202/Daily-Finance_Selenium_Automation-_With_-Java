# 🔗 Daily Finance Selenium Automation with Java

## 📝 Project Overview

This project is an end-to-end **UI automation framework** built using **Selenium WebDriver and TestNG** for the *Daily Finance* web application.

It automates real-world user and admin workflows including registration, authentication, item management, and administrative operations. The framework is designed using the **Page Object Model (POM)** to ensure scalability, reusability and maintainability.

---

## 🎯 Objectives

- Automate user registration and email verification  
- Validate password reset (positive & negative scenarios)  
- Automate item creation and validation  
- Verify user profile update and login behavior  
- Test admin functionalities (user search, CSV upload, export users)  
- Generate detailed test reports using Allure  

---

## 🚀 Key Features

- End-to-end automation (User + Admin flow)  
- Data-driven testing using CSV files  
- Secure admin login via terminal input  
- POM-based framework design  
- Allure reporting integration  
- Covers both positive & negative test cases  

---

## 🧪 Test Scenarios

### 👤 User Registration
- Register new user using dynamic email  
- Verify congratulation email received  

---

### 🔐 Password Reset
- Invalid email scenario  
- Blank email scenario  
- Valid password reset  
- Verify login with new password  

---

### 📦 Item Management
- Add item with all fields  
- Add item with only mandatory fields  
- Verify items appear in list  

---

### 👤 User Profile Update
- Update user email  
- Login successful with updated email  
- Login fails with previous email  

---

### 🛠️ Admin Actions
- Login using secure credentials (terminal input)  
- Search user by updated email  
- Register users using CSV file  
- Export users to text file  

---

## 🔧 Technologies & Tools

- **Java**  
- **Selenium WebDriver**  
- **TestNG**  
- **Gradle**  
- **Allure Reports**  
- **OpenCSV**  
- **FileWriter (Java IO)**  

---

## Report
<img width="1158" height="642" alt="Screenshot 2026-04-21 213319" src="https://github.com/user-attachments/assets/1d08448f-2a1e-4514-8f5c-a01cfa658b88" />


## Test Case Document
[TestCase Report for Automation.xlsx](https://github.com/user-attachments/files/26938801/TestCase.Report.for.Automation.xlsx)

