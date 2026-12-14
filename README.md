
import csv
import os


EQUIPMENT_FILE = "equipment_records.csv"
MAINTENANCE_FILE = "maintenance_records.csv"


equipment_records = []
maintenance_records = []
print("CSV files location:", os.getcwd())

def create_csv_files():

    if not os.path.exists(EQUIPMENT_FILE) or os.path.getsize(EQUIPMENT_FILE) == 0:
        with open(EQUIPMENT_FILE, "w", newline="") as file:
            writer = csv.writer(file)
            writer.writerow([
                "Equipment ID",
                "Equipment Name",
                "Department",
                "Purchase Date"
            ])

    if not os.path.exists(MAINTENANCE_FILE) or os.path.getsize(MAINTENANCE_FILE) == 0:
        with open(MAINTENANCE_FILE, "w", newline="") as file:
            writer = csv.writer(file)
            writer.writerow([
                "Equipment ID",
                "Date",
                "Maintenance Type",
                "Remarks"
            ])


def load_equipment_from_csv():
    global equipment_records

    with open(EQUIPMENT_FILE, "r", newline="") as file:
        reader = csv.DictReader(file)
        equipment_records = list(reader)


def load_maintenance_from_csv():
    global maintenance_records

    with open(MAINTENANCE_FILE, "r", newline="") as file:
        reader = csv.DictReader(file)
        maintenance_records = list(reader)


def save_equipment_to_csv(equipment):

    with open(EQUIPMENT_FILE, "a", newline="") as file:
        writer = csv.DictWriter(
            file,
            fieldnames=[
                "Equipment ID",
                "Equipment Name",
                "Department",
                "Purchase Date"
            ]
        )
        writer.writerow(equipment)

def save_maintenance_to_csv(record):

    with open(MAINTENANCE_FILE, "a", newline="") as file:
        writer = csv.DictWriter(
            file,
            fieldnames=[
                "Equipment ID",
                "Date",
                "Maintenance Type",
                "Remarks"
            ]
        )
        writer.writerow(record)


def add_equipment():

    equipment_id = input("Enter Equipment ID: ")

    if any(e["Equipment ID"] == equipment_id for e in equipment_records):
        print("Equipment ID already exists!")
        return

    equipment = {
        "Equipment ID": equipment_id,
        "Equipment Name": input("Enter Equipment Name: "),
        "Department": input("Enter Department: "),
        "Purchase Date": input("Enter Purchase Date: ")
    }

    equipment_records.append(equipment)
    save_equipment_to_csv(equipment)

    print("Equipment added successfully!")


def view_equipment():

    if not equipment_records:
        print("No equipment records found.")
        return

    print("\n--- EQUIPMENT RECORDS ---")

    for equipment in equipment_records:
        print("\nEquipment ID:", equipment["Equipment ID"])
        print("Equipment Name:", equipment["Equipment Name"])
        print("Department:", equipment["Department"])
        print("Purchase Date:", equipment["Purchase Date"])


def add_maintenance_record():

    equipment_id = input("Enter Equipment ID: ")

    if not any(e["Equipment ID"] == equipment_id for e in equipment_records):
        print("Equipment ID not found! Add the equipment first.")
        return

    record = {
        "Equipment ID": equipment_id,
        "Date": input("Enter Maintenance Date: "),
        "Maintenance Type": input("Enter Maintenance Type: "),
        "Remarks": input("Enter Remarks: ")
    }

    maintenance_records.append(record)
    save_maintenance_to_csv(record)

    print("Maintenance record added successfully!")


def view_maintenance_records():

    if not maintenance_records:
        print("No maintenance records found.")
        return

    print("\n--- MAINTENANCE RECORDS ---")

    for record in maintenance_records:
        print("\nEquipment ID:", record["Equipment ID"])
        print("Date:", record["Date"])
        print("Maintenance Type:", record["Maintenance Type"])
        print("Remarks:", record["Remarks"])


def main():

    create_csv_files()

    load_equipment_from_csv()
    load_maintenance_from_csv()

    print("\nSaved records loaded successfully!")

    while True:

        print("\n===== MEDICAL EQUIPMENT TRACKER =====")
        print("1. Add Equipment")
        print("2. View All Equipment")
        print("3. Add Maintenance Record")
        print("4. View Maintenance Records")
        print("5. Exit")

        choice = input("\nEnter your choice: ")

        if choice == "1":
            add_equipment()

        elif choice == "2":
            view_equipment()

        elif choice == "3":
            add_maintenance_record()

        elif choice == "4":
            view_maintenance_records()

        elif choice == "5":
            print("Thank you for using Medical Equipment Tracker!")
            break

        else:
            print("Invalid choice! Please try again.")


if __name__ == "__main__":
    main()

