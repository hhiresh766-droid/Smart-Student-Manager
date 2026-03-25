# Simple Student Manager

file_name = "students.txt"

while True:
    print("\n1. Add Student")
    print("2. View Students")
    print("3. Exit")

    choice = input("Enter choice: ")

    if choice == "1":
        name = input("Enter name: ")
        roll = input("Enter roll no: ")

        with open(file_name, "a") as f:
            f.write(roll + "," + name + "\n")

        print("Student added!")

    elif choice == "2":
        try:
            with open(file_name, "r") as f:
                print("\nStudent List:")
                for line in f:
                    roll, name = line.strip().split(",")
                    print(f"{roll} - {name}")
        except:
            print("No data found!")

    elif choice == "3":
        break

    else:
        print("Invalid choice!")
