Mandatory Instructions
Prerequisites
Compiler: A C++ compiler supporting C++11 or later (e.g., g++ on Linux/Mac or Visual Studio on Windows).
Operating System: Primarily designed for Windows (uses system("cls") and Windows console colors). For cross-platform compatibility, modify color functions.
Dependencies: None beyond standard C++ libraries (iostream, fstream, string, stack, queue, vector, ctime, cstdlib).

Usage Guidelines
Input Handling: Enter answers as numbers (1-4) for multiple-choice options. Invalid inputs are skipped.
Navigation: The quiz progresses automatically after each answer. No undo during the quiz, but review is available post-completion.
Timing: No strict time limit, but time per question is recorded.
Results File: Quiz results are saved to "quiz_results.txt" in the same directory.
Customization:
Modify questionBank array in initializeQuestions() to add/edit questions.
Adjust color schemes by changing setColor() calls (Windows-specific).
For non-Windows systems, replace system("cls") with system("clear") and remove color functions.

======================================================================================
Project Overview
This C++ project implements a console-based quiz application titled "Climate Action Quiz - Philippines." The application educates users on Philippine climate action through a series of 20 multiple-choice questions. It leverages fundamental data structures such as stacks, queues, and arrays to manage quiz flow, user answers, and navigation history. The quiz covers topics like renewable energy targets, climate change impacts, government policies, and disaster risks specific to the Philippines.

Key Features
Quiz Structure: 20 questions stored in an array, processed via a queue for sequential display.
Data Structures Used:
Stack: For undo functionality and answer history.
Queue: For question ordering and processing.
Array: For storing questions, user answers, and tracking statistics.
Sorting (Bubble Sort), Sorting user answer by time
User Interaction: Console-based input/output with colored text for better readability (using Windows console colors).
Results and Review: Displays final scores, saves results to a file, and allows answer review.
Timing: Tracks time spent per question using system time functions.
Persistence: Saves quiz results to "quiz_results.txt" for later reference.
