# Deployment Document

## Prerequisites
- .NET 10 SDK installed in related IDE

## Download the Application

### Option 1: Clone Repository
git clone https://github.com/harrisonryan/CS690-Project-MoodTracker.git  
cd CS690-Project-MoodTracker  

### Option 2: Download ZIP
- Click "Code" → "Download ZIP"
- Extract files

### Option 3: Use GitHub Codespaces
- Launch Codespaces via GitHub Repo
- Use Build & Run Commands Below to Launch

### Option 4: Use GitHub Desktop
- Navigate to: https://github.com/harrisonryan/CS690-Project-MoodTracker
- Click "Code" then "Open with GitHub Desktop"
- Follow Prompts in GitHub Desktop

## Build and Run

dotnet restore  
dotnet build  
dotnet run  

## Expected Result
The Mood Tracker menu will appear in the terminal.

## Troubleshooting
- Ensure .NET SDK is installed
- Ensure you are in the correct folder
- If no entries appear, add one first

## Running Automated Tests

To verify the application and test modules, run the following command from the project root:

Before you run the Automated Test, the expected result should be returned via terminal as:

`Test summary: total: 7, failed: 0, succeeded: 7, skipped: 0`

```bash
dotnet test CS690-Project-MoodTracker.slnx