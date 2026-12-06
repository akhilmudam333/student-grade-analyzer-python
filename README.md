# student-grade-analyzer-python
Python Student Grade Analyzer - Week 1 Internship

def calculate_grade(average):
    if average >= 90:
        return "A+"
    elif average >= 80:
        return "A"
    elif average >= 70:
        return "B"
    elif average >= 60:
        return "C"
    elif average >= 50:
        return "D"
    else:
        return "F"


def analyze_student():
    print("=" * 45)
    print("       STUDENT GRADE ANALYZER")
    print("=" * 45)

    name = input("Enter student name: ")
    roll_no = input("Enter roll number: ")

    subjects = {}
    number = 5

    for i in range(number):
        subject = input(f"\nEnter subject {i+1} name: ")

        while True:
            try:
                marks = float(input(f"Enter marks in {subject}: "))
                if 0 <= marks <= 100:
                    break
                else:
                    print("Enter marks between 0 and 100.")
            except ValueError:
                print("Enter a valid number.")

        subjects[subject] = marks

    total = sum(subjects.values())
    average = total / number

    if all(mark >= 35 for mark in subjects.values()):
        status = "PASS"
        grade = calculate_grade(average)
    else:
        status = "FAIL"
        grade = "F"

    print("\n" + "=" * 45)
    print("          STUDENT REPORT")
    print("=" * 45)

    print("Student Name:", name)
    print("Roll Number:", roll_no)

    print("\nSubject-wise Marks:")

    for subject, marks in subjects.items():
        print(f"{subject:<20}: {marks}")

    print("-" * 45)
    print("Total Marks:", total, "/", number * 100)
    print("Average:", round(average, 2), "%")
    print("Grade:", grade)
    print("Result:", status)

    print("Highest Marks:", max(subjects.values()))
    print("Lowest Marks:", min(subjects.values()))

    print("=" * 45)
    print("REPORT GENERATED SUCCESSFULLY")


analyze_student()
