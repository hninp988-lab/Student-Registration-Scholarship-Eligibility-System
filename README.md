print("Student Registration & Scholarship Eligibility System")
# STUDENT INFORMATION (INPUT)

age = int(input("Enter your age: "))
major = input("Enter your major: ").strip().lower()
gpa = float(input("Enter your GPA: "))
ielts_score = float(input("Enter your IELTS score: "))

# COURSE REGISTRATION
advanced_course = input("Do you want advanced course? (yes/no): ").strip().lower() == "yes"
lab_course = input("Do you want lab course? (yes/no): ").strip().lower() == "yes"

# SCHOLARSHIP FACTORS
volunteer_hours = int(input("Enter volunteer hours: "))
entrance_exam_score = int(input("Enter entrance exam score: "))
# DEFAULT VALUES 
scholarship = "not eligible"
tution_fees = None  # prevents silent wrong calculation

# ELIGIBILITY CHECKS
if age < 18:
    print("User is not eligible to apply. Must be at least 18.")
else:
    print("User is eligible to apply.")

if major in ["engineering", "business", "computing"]:
    print(f"{major.title()} program is available.")
else:
    print(f"{major} is currently unavailable")

if major in ["engineering", "computing"] and gpa >= 3.5:
    print("GPA requirement met for program.")

if ielts_score >= 6.0:
    print("Eligible for English-taught program.")
else:
    print("Not eligible for English-taught program.")

if advanced_course:
    if gpa >= 3.5:
        print("Eligible for advanced course.")
    else:
        print("Not eligible for advanced course.")

if lab_course:
    print("Lab course selected.")

# SCHOLARSHIP LOGIC
if volunteer_hours >= 40 and entrance_exam_score >= 60:
    print("Eligible for scholarship reduction.")
    scholarship = "eligible"
elif volunteer_hours < 40:
    print("Improve volunteer hours.")
elif entrance_exam_score < 60:
    print("Retake entrance exam.")

# TUITION CALCULATION
if major == "engineering":
    tution_fees = 5000
elif major == "computing":
    tution_fees = 4800
elif major == "business":
    tution_fees = 4000
else:
    tution_fees = 0
    print("Warning: Invalid major, tuition set to 0.")

if tution_fees > 0:
    if advanced_course:
        tution_fees += 500

    if lab_course:
        tution_fees += 300

    if scholarship == "eligible":
        tution_fees *= 0.8
# FINAL SUMMARY
print("\n==============================")
print("Registration Summary")
print("==============================")
print(f"Major: {major.title()}")
print(f"GPA: {gpa}")
print(f"IELTS Score: {ielts_score}")
print(f"Scholarship Status: {scholarship}")
print(f"Advanced Course: {advanced_course}")
print(f"Lab Course: {lab_course}")
print(f"Final Tuition Fees: {tution_fees}")# Student-Registration-Scholarship-Eligibility-System
