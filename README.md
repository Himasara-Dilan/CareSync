# CareSync

### Eldercare Management Application

\<p align="center">   \<img src="[https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge\&logo=flutter\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge\&logo=dart\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge\&logo=supabase\&logoColor=white)" /> \</p>

\<p align="center">   An application designed to support resident management and daily care record tracking in an eldercare environment. \</p>

---

## 📌 Overview

CareSync is a Flutter-based eldercare management application developed for an eldercare organisation.

The project aims to support the organisation's care management processes by providing a centralised application for managing resident information, recording daily care activities and maintaining accessible care records.

The application includes separate interfaces for administrators and nursing staff, allowing users to access features according to their assigned roles.

## ✨ Key Features

### 1. Staff Authentication

- Secure staff login using Supabase Authentication.
- Role-based access for administrators and nurses.
- Separate dashboards for each staff role.
- Staff logout functionality.

### 2. Resident Management

- Register new residents.
- View registered residents.
- Access individual resident profiles.
- Edit resident information.
- Maintain admission details, emergency contacts and medical information.

### 3. Care Record Management

- Create and save individual resident care records.
- Categorise care activities.
- Record notes relating to daily care activities.
- Associate records with the relevant resident and logged-in staff member.

Supported care categories include:

- Meals and Food Intake
- Medication Administration
- General Health Observation
- Daily Activities and Mobility
- Incidents or Concerns
- Personal Hygiene and Bathing

### 4. Shared Care Timeline

- View care records across residents.
- Display resident names alongside their care records.
- View care categories, notes and timestamps.
- Refresh the timeline to retrieve updated records.

### 5. Role-Based Dashboards

- Dedicated administrator dashboard.
- Dedicated nurse dashboard.
- Quick access to resident management and care activities.

## 🛠️ Technologies Used

| Technology         | Purpose                             |
| ------------------ | ----------------------------------- |
| Flutter            | Application development and UI      |
| Dart               | Primary programming language        |
| Supabase           | Backend services and authentication |
| Supabase Database  | Cloud data storage                  |
| Visual Studio Code | Development environment             |

## 🏗️ Application Structure

The application is organised into separate Dart files to manage its different screens and functionality.

| File                    | Responsibility                                      |
| ----------------------- | --------------------------------------------------- |
| `main.dart`             | Application entry point and Supabase initialisation |
| `login_screen.dart`     | Staff authentication                                |
| `admin_dashboard.dart`  | Administrator dashboard                             |
| `nurse_home.dart`       | Nurse dashboard                                     |
| `resident_list.dart`    | Resident listing and management                     |
| `resident_profile.dart` | Individual resident profiles                        |
| `resident_form.dart`    | Resident registration and editing                   |
| `add_care_record.dart`  | Care record creation                                |
| `timeline_screen.dart`  | Shared care timeline                                |
| `database_helper.dart`  | Database operations                                 |

## 🖥️ Screenshots

Screenshots of the application will be added here to demonstrate its interface and functionality.

\<!-- Add screenshots of the login screen, dashboards, resident profiles and care timeline here. -->

## 🚀 Getting Started

### Prerequisites

- Flutter SDK
- Dart SDK
- Visual Studio Code or Android Studio
- A configured Supabase project

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/CareSync.git
   ```

2. Navigate to the project directory:

   ```bash
   cd CareSync
   ```

3. Install dependencies:

   ```bash
   flutter pub get
   ```

4. Configure the Supabase project credentials.

5. Run the application:

   ```bash
   flutter run
   ```

*Note: The project configuration, dependency manifest and Supabase database setup must be included before these instructions can be used as a complete installation guide.*

## 🎯 Project Purpose

CareSync was developed in the context of an eldercare organisation to explore the application of software development in supporting everyday care management processes.

The project provided practical experience in:

- Mobile application development.
- User interface design.
- Authentication and role-based access.
- Database integration and data management.
- Building functionality around organisational requirements.

## 👨‍💻 Developer

**Himasara Dilan**

IT Diploma Student | Aspiring Software Developer

[GitHub Profile](https://github.com/himasara-dilan)

---

\<p align="center">
&#x20; \<i>Care management through connected technology.\</i>
\</p>
