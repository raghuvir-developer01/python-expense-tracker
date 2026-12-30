import json
expense = {}
def input_amount(message):
    while True:
        try:
            amount = float(input(message))
            if amount > 0:
                return amount
            else:
                print("Number must be positive")
        except ValueError:
            print("invalid input")
def input_text(message):
    while True:
        category = input(message).strip()
        if category == "":
            print("Input cannot be empty")
        else:
            return category
def calculate_total():
    total = 0
    for category in expense:
        for amount,description in expense[category]:
            total += amount
    return total
def highest_expense():
    
    amounts = []
    for category in expense:
        for amount,description in expense[category]:
            amounts.append(amount)
    if not amounts:
        return None
    high = max(amounts)
    return high 
def average_expense():
    total = calculate_total()
    count = 0
    for category in expense:
        for amount,description in expense[category]:
            count += 1
    if count == 0:
        return None
    return total/count
def load_data():
    global expense
    try:
        with open("expense_tracker.txt","r")as f:
            expense = json.load(f)
    except FileNotFoundError:
        expense = {}
load_data()
print(expense)
def delete_expense():
    for category in expense:
        print(category)
    category = input("Enter which category have to delete : ")
    if category not in expense:
        print("no data found")  
        return
    for index,(amount,description)in enumerate(expense[category]):
        print(index,amount,description)
    try:
        index = int(input("Enter expense number to delete: "))
    except ValueError:
        print("Invalid input. Please enter an integer.")
        return
    if 0 <= index < len(expense[category]):
        deleted = expense[category].pop(index)
        print("Deleted successfully", deleted)

        with open("expense_tracker.txt", "w") as f:
            json.dump(expense, f)

    else:
        print("Invalid index")
def search_expense():
    search = input_text("Enter description to search : ")
    found = False
    for category in expense:
        for amount,description in expense[category]:
            if search.lower() in description.lower():
                print("Category:", category)
                print("Amount:", amount)
                print("Description:", description)
                found = True
    if not found:
                print("no data found")
def category_total():
    
    category = input_text("enter category to search : ")
    if category not in expense:
        print("no data found")
        return
    total = 0
    for amount,description in expense[category]:
        total += amount
    print("category : ", category)
    print("Category Total:", total)
while True:
    print("1. Add expense")
    print("2. view expenses")
    print("3. calculate TOTAL expenses")
    print("4. find highest expense")
    print("5. average expense")
    print("6. save data")
    print("7. load data")
    print("8. delete_expense")
    print("9. search expense")
    print("10. category wise total")
    choice = input("Enter choice : ")
    if choice == "1":
        Amount = input_amount("Enter expense : ")
        category = input_text("Enter category : ")
        description = input_text("Enter description : ")
        entry = [Amount,description]
        expense.setdefault(category,[]).append(entry)
    elif choice == "2":
       if not expense:
                  print("no data has found")
       else:
           for category in expense:
               print(f"\nCategory: {category}")
               for Amount, description in expense[category]:   
                  print(f"  - {Amount}: {description}")
    elif choice == '3':
        total = calculate_total()
        print("Total expenses : ",total)
    elif choice == "4":
            high = highest_expense()
            if high is None:
                print("no amounts has been yet saved")
            else:
                print("Highest expense : ",high)
    elif choice == '5':
        average = average_expense()
        if average is None:
            print("No data has found")
        else:
            print("average expense : ",average)
    elif choice == "6":
         with open("expense_tracker.txt","w")as f:
             json.dump(expense,f)
             print("saved successfully")
    elif choice == "7":
        load_data()
        print(expense)
    elif choice == "8":
        delete_expense()
    elif choice == "9":
        find = search_expense()
    elif choice == "10":
        category = category_total()
    else:
        print("Invalid choice") 
     