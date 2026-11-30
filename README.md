# Python-mini-projects
Browser based python
rint("--- Welcome to the Python Tip Calculator! ---")

# Get user input for the bill amount and tip percentage
bill = float(input("How much was the total bill? $"))
tip_percentage = int(input("What percentage tip would you like to give? (e.g., 10, 15, 20): "))

# Calculate the tip and total
tip_amount = bill * (tip_percentage / 100)
total_bill = bill + tip_amount

# Print out the results nicely
print(f"Tip amount: ${tip_amount:.2f}")
print(f"Total to pay: ${total_bill:.2f}")
