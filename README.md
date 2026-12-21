# CS-360-Module-8-Journal
## Project Overview

I developed a weight-tracking app that allows users to create an account, record daily weight measurements, and track a personal goal. The project required persistent SQLite database, login validation, full create/read/update/delete functionality, and optional SMS alerts. The app supports people who want to gain, lose, or maintain weight and need a simple way to review their progress.

## User-Centered Design

The app includes login, dashboard, weight history, daily weight entry, goal settings, SMS settings, and goal-reached confirmation screens. I used a simplistic teal theme with labeled fields, large controls, and descriptive buttons to make tasks easy to follow. The dashboard groups current weight, goal weight, and progress together, while the history grid lets users review and correct entries. These choices supported the main tasks without making users search through unnecessary screens.

## Coding Approach

I built the app in smaller parts, first starting with the UI design, then building the database and authentication before connecting weight entries, history, goals, and SMS alerts. I separated database operations, password handling, and date validation into helper classes. I also ran database tasks in the background so the app stayed responsive. I can apply this approach to future projects by separating responsibilities and checking each feature before adding another.

## Testing

I tested the app in Android Studio using the emulator, Logcat, Database Inspector, and date-validation unit tests. I checked account creation, incorrect passwords, duplicate usernames, saved data after reopening, goal weight tracking, and SMS notifications. I also confirmed that a goal alert arrived in Messages. Testing revealed that saving a record did not automatically update the dashboard; I had to connect each display to the database. This process helped me catch problems that were not obvious from the layout alone.

## Challenges and Solutions

One challenge was keeping the dashboard and history screen consistent after adding, editing, or deleting an entry. I addressed this by reusing the history-loading method and refreshing the displayed data after changes. Another challenge was supporting both weight-gain and weight-loss goals. I calculated progress using the starting weight, current weight, and target so the app could recognize success in either direction.

## Strongest Component

The database-backed weight history was one of my strongest components. It connects each record to the signed-in user and supports adding, viewing, editing, and deleting measurements. Both history views reflect saved changes, and validation prevents invalid dates and weights from being entered. This component demonstrates how I connected a Java interface to a persistent SQLite database and used testing to resolve issues.
