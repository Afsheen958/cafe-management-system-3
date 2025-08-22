#Define the menu of restaurant
menu= {
    'pizza':40,
    'pasta':50,
    'Burger':60,
    'Salad':70,
    'coffee':80,
}

#Greet
print("welcome to python restaurant")
print("pizza: Rs40 \n pasta:Rs50 \n Burger:Rs60 \n Salad:Rs70 \n coffee:Rs80")

order_total=0
#80+70=150
item_1=input("Enter the name of items you want to order")
if item_1 in menu:
    order_total+=menu[item_1] #0+50
    print(f"your item{item_1} has been added to your order")
else:
    print(f"ordered item {item_1} is not available yet")
another_order=input("Do you want to add another item?(yes/No)")
if another_order=="yes":
 item_2=input("Enter the name of second item=")
 if item_2 in menu:
    order_total+=menu[item_2]
    print(f"item{item_2} has been added to order")
else:
    print(f"Ordered item {item_1} is not available!")

print(f"The total amount of items to pay is {order_total}")
