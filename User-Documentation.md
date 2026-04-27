# User Documentation

## Purpose
The Mood Tracker application allows users to record and track their daily mood, sleep, activities, and related notes.

## Features
- Add a new mood entry
- Record mood rating (1–10)
- Record hours of sleep
- Record activities
- Add notes
- View all entries
- View entry details
- Edit Entries
- Delete Entries
- Summarize Data from Recent Entries

## Running the Application
1. Open a terminal in the project folder
2. Run:
   `dotnet run`
3. The main menu will appear

## Main Menu Options
1. Add New Entry
2. View All Entries
3. View Entry Details
4. Edit Entry
5. Delete Entry
6. View Mood Summary
7. View Mood Insight
8. Exit

## Add New Entry (FR-1)
1. Select `Option 1`  
2. Enter date or press Enter for today  
3. Enter mood rating  
4. Enter sleep hours  
5. Enter activities  
6. Enter notes  
7. Entry is saved  

## Record Mood Rating (FR-2)
- During Add New Entry, the user enters a mood rating from 1–10.
- This data collection allows the application to track emotional trends over time.

## Record Sleep Hours (FR-3)
- During Add New Entry, the user enters the number of hours slept.
- This supports mood pattern analysis and insight generation.

## Record Activities (FR-4)
- During Add New Entry, the user records major daily activities.
- This helps provide context for analyzing mood changes.

## View All Entries (FR-5)
- Select `Option 2` 
- Displays all saved entries  

## View Entry Details (FR-6)
- Select `Option 3`
- Enter `Entry ID`  
- Displays full details

## View Mood Summary (FR-7)
1. Select `View Mood Summary` from the main menu.
2. The application displays:
   - Total entries
   - Average mood
   - Average sleep
   - Highest mood day
   - Lowest mood day

## View Mood Insight (FR-8)
1. Select `View Mood Insight` from the main menu.
2. The application compares mood ratings between:
   - Days with 7 or more hours of sleep
   - Days with less than 7 hours of sleep
3. The result helps users identify whether sleep may be related to mood.

## Edit Entry (FR-9)
1. Select `Edit Entry` from the main menu.
2. The application will display the list of saved entries.
3. Enter the ID of the entry you want to update.
4. Enter the updated date, mood rating, sleep hours, activities, and notes.
5. The application saves the updated entry.

## Delete Entry (FR-10)
1. Select `Delete Entry` from the main menu.
2. The application will display the list of saved entries.
3. Enter the ID of the entry you want to delete.
4. Confirm deletion by typing `y`.
5. The selected entry is removed.