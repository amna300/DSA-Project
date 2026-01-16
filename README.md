# DSA-Project
 Prayer Tracker System
 CODE:
---------------- PRAYER TRACKER PROJECT ----------------

from datetime import datetime

Main data structure (Dictionary)

prayer_log = {}

Stack for undo operation

undo_stack = []

PRAYERS = ["Fajr", "Dhuhr", "Asr", "Maghrib", "Isha"]

---------------- FUNCTIONS ----------------

def add_or_update_prayer():
date = input("Enter date (YYYY-MM-DD): ")

if date not in prayer_log:  
    prayer_log[date] = {p: "Not Marked" for p in PRAYERS}  

print("\nChoose Prayer:")  
for i, p in enumerate(PRAYERS, 1):  
    print(f"{i}. {p}")  

choice = int(input("Enter choice: ")) - 1  
prayer = PRAYERS[choice]  

status = input("Enter status (Completed/Missed): ").capitalize()  

# Save previous state for undo  
undo_stack.append((date, prayer, prayer_log[date][prayer]))  

prayer_log[date][prayer] = status  
print("Prayer updated successfully ✅")

def view_daily_status():
date = input("Enter date (YYYY-MM-DD): ")

if date not in prayer_log:  
    print("No data found ❌")  
    return  

print(f"\nPrayer Status for {date}")  
for prayer, status in prayer_log[date].items():  
    print(f"{prayer}: {status}")

def view_history():
if not prayer_log:
print("No history available ❌")
return

print("\n--- Prayer History ---")  
for date in sorted(prayer_log.keys()):  
    completed = sum(1 for s in prayer_log[date].values() if s == "Completed")  
    print(f"{date} → {completed}/5 prayers completed")

def analyze_report():
if not prayer_log:
print("No data to analyze ❌")
return

total_prayers = 0  
completed_prayers = 0  
missed_count = {p: 0 for p in PRAYERS}  

for day in prayer_log.values():  
    for prayer, status in day.items():  
        total_prayers += 1  
        if status == "Completed":  
            completed_prayers += 1  
        elif status == "Missed":  
            missed_count[prayer] += 1  

percentage = (completed_prayers / total_prayers) * 100  
most_missed = max(missed_count, key=missed_count.get)  

print("\n--- Analysis Report ---")  
print(f"Total Completion Percentage: {percentage:.2f}%")  
print(f"Most Missed Prayer: {most_missed}")

def undo_last_action():
if not undo_stack:
print("Nothing to undo ❌")
return

date, prayer, old_status = undo_stack.pop()  
prayer_log[date][prayer] = old_status  
print("Last action undone 🔄")

---------------- MENU ----------------

def menu():
while True:
print("\n====== PRAYER TRACKER ======")
print("1. Add / Update Prayer")
print("2. View Daily Status")
print("3. View History")
print("4. Analyze Report")
print("5. Undo Last Update")
print("6. Exit")

choice = input("Enter your choice: ")  

    if choice == "1":  
        add_or_update_prayer()  
    elif choice == "2":  
        view_daily_status()  
    elif choice == "3":  
        view_history()  
    elif choice == "4":  
        analyze_report()  
    elif choice == "5":  
        undo_last_action()  
    elif choice == "6":  
        print("Thank you for using Prayer Tracker 🙏")  
        break  
    else:  
        print("Invalid choice ❌ Try again.")

---------------- RUN PROGRAM ----------------
