# Mood Tracker Project

---

## Assigned Scenario (Summarized from Module 8 Feedback Received)

Emma wakes up feeling unusually tired and irritable recently. She wonders if it’s because she stayed up late watching a movie or skipped her workout. Throughout the day, she begins to question whether her habits, such as sleep, food, and even weather, are affecting her recent moods she's experiencing. She realizes that she struggles to remember these details consistently and wants a solution to track her daily mood and activities to identify patterns over time.

---

## Business Requirement

The system must help the end users track their daily mood and related lifestyle attributing factors so they can identify patterns that may affect their emotional well-being and make better decisions.

---

## Use Cases

### UC-1: Record Daily Mood Entry
The user records their mood for that particular day.

### UC-2: Record Daily Activities and Wellness Factors
The user records factors such as sleep, activities, and other daily mood influencers.

### UC-3: View Past Mood and Activity Entries
The user has the ability to view previously recorded entries.

### UC-4: Identify Mood Patterns
The user analyzes trends between mood and recorded factors.

### UC-5: Update or Delete an Entry
The user edits or removes an existing entry/ies.

---

## Functional Requirements

### UC-1: Record Daily Mood Entry
- [FR-1: Create new daily entry](https://github.com/harrisonryan/CS690-Project-MoodTracker/issues/1)
- [FR-2: Record mood rating](https://github.com/harrisonryan/CS690-Project-MoodTracker/issues/3)

### UC-2: Record Daily Activities and Wellness Factors
- [FR-3: Record sleep](https://github.com/harrisonryan/CS690-Project-MoodTracker/issues/4)
- [FR-4: Record activities](https://github.com/harrisonryan/CS690-Project-MoodTracker/issues/5)

### UC-3: View Past Mood and Activity Entries
- [FR-5: View list of entries](https://github.com/harrisonryan/CS690-Project-MoodTracker/issues/7)
- [FR-6: View entry details](https://github.com/harrisonryan/CS690-Project-MoodTracker/issues/6)

### UC-4: Identify Mood Patterns
- [FR-7: Summarize mood trends](https://github.com/harrisonryan/CS690-Project-MoodTracker/issues/8)
- [FR-8: Show relationships between mood and factors](https://github.com/harrisonryan/CS690-Project-MoodTracker/issues/9)

### UC-5: Update or Delete an Entry
- [FR-9: Edit entry](https://github.com/harrisonryan/CS690-Project-MoodTracker/issues/10)
- [FR-10: Delete entry](https://github.com/harrisonryan/CS690-Project-MoodTracker/issues/13)

---

## Non-Functional Requirements

- [NFR-1: Usability](https://github.com/harrisonryan/CS690-Project-MoodTracker/issues/2)  
- [NFR-2: Performance](https://github.com/harrisonryan/CS690-Project-MoodTracker/issues/11)  
- [NFR-3: Reliability](https://github.com/harrisonryan/CS690-Project-MoodTracker/issues/12)  

---

## Prototype Diagram

<img width="822" height="569" alt="Screenshot 2026-03-23 at 8 47 56 PM" src="https://github.com/user-attachments/assets/e5fc0410-93a9-4592-b26c-332d77e2fc14" />

---

## User Interface (UI) Design

<img width="394" height="269" alt="Screenshot 2026-04-03 at 11 17 04 AM" src="https://github.com/user-attachments/assets/c1c59cb4-ad2e-4b65-b3c1-acd715fdee64" />

---

## Architecture Diagram

<img width="544" height="690" alt="ArchitectureDiagram" src="https://github.com/user-attachments/assets/57fc2916-8dc7-4cb3-8154-b860234e9609" />

---

## Activity Diagrams (UC-1 to UC-5)

<img width="747" height="645" alt="Screenshot 2026-03-30 at 11 05 00 AM" src="https://github.com/user-attachments/assets/d160f25e-b8b9-486e-8d71-655b35fa0a4c" />

---

## Domain Model

<img width="548" height="289" alt="Screenshot 2026-03-29 at 7 55 15 PM" src="https://github.com/user-attachments/assets/277673f8-5dde-409d-a673-0489adb829b3" />

---

## Constraints

- The user interface must be console-based  
- The system must be built using C# and .NET 10  
- The project must be maintained in a GitHub repository  
- Requirements must be tracked using GitHub Issues  
- Documentation must be stored in the GitHub Wiki  

---

## Prioritization

### High Priority Use Cases
- UC-1: Record Daily Mood Entry  
- UC-2: Record Daily Activities  
- UC-3: View Entries  

These are the core features required for the application to function at a basic level.

### Medium Priority Use Cases
- UC-4: Identify Mood Patterns  
- UC-5: Update/Delete Entries  

These add additional value but depend on having existing data.

### Functional Requirement Priorities
- FR-1: Create Ability for EU to Add Daily Self-Reflection Entries
- FR-2: Record Mood: Rating System
- FR-3: Sleep Recording
- FR-4: Record Activities
- FR-5: View List of Entries
- FR-6: View Entry Details
- FR-7: Summarize Mood Trends
- FR-8: Show Relationships Between Moods & Factors
- FR-9: Edit Entry
- FR-10: Delete Entry

Core tracking and viewing features are prioritized first before analysis and editing.

### Non-Functional Requirement Priorities
- High: Usability  
- Medium: Performance  
- Medium: Reliability  

### Core Focus: The system must be easy to use first, then ensure it performs efficiently and reliably.