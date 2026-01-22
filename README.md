# 1. Requirement Analysis
This system records student fee payments and displays payment records.
# Functional Requirements
* Record student name and amount paid
* View all payment records
# Non-Functional Requirements
* Easy to use
* Console-based
* Accurate record keeping
# 2. System Design
# Data Structure
payments = []
# Function Design
*add_payment) -
Records payment
* view_payments) - Displays payments
* main () - Controls program
# 3. Testing
Multiple payments were added and displayed correctly.
# 4. Deployment
The project was deployed by pushing it to GitHub.
# 5. Maintenance
Payment receipts and balance tracking can be added.
timetable = []
def add_schedule() :
course = input ("Enter course name: ")
day = input ("Enter day: ")
time = input("Enter time: ")
timetable.append ({"course": course,
"day": day, "time": time})
print ("Schedule added")
def view_timetable):
if not timetable:
print ("No timetable available")
else:
for item in timetable:
print (item[ "course"], "-",
item["day"], "-", item["time"])
def main ():
while True:
print("1. Add Schedule")
print ("2. View Timetable")
print("3. Exit")
choice = input ("Choose option: ")
if choice == "1": add_schedule()
elif choice == "2": view_timetable()
elif choice == "3":
break
else:
print ("Invalid option" )
main()
