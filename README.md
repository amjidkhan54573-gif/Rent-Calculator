# Rent-Calculator

rent = int(input("enter your hostel/flat rent = "))
Food = int(input("enter the amount of food ordered = "))
electricity_spend = int(input("enter the total of electricity spend = "))
charge_par_unit = int(input("enter the charge par unit = "))
person = int(input("enter the number of person living in room/flat = "))

total_bill = electricity_spend * charge_par_unit

output = (rent + Food + total_bill) // person

print("each person will pay = ", output)
