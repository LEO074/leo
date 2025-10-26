books = [
    {"id": 1, "title": "Python Programming", "price": 500},
    {"id": 2, "title": "Data Structures", "price": 450},
    {"id": 3, "title": "Operating Systems", "price": 400},
]

cart = []

def show_books():
    print("\nAvailable Books:")
    for book in books:
        print(f"{book['id']}. {book['title']} - ₹{book['price']}")

def add_to_cart(book_id):
    for book in books:
        if book["id"] == book_id:
            cart.append(book)
            print(f"Added '{book['title']}' to cart.")
            return
    print("Book not found!")

def view_cart():
    print("\nYour Cart:")
    if not cart:
        print("Cart is empty.")
    else:
        total = sum(item['price'] for item in cart)
        for item in cart:
            print(f"- {item['title']} ₹{item['price']}")
        print(f"Total Amount: ₹{total}")

def checkout():
    if not cart:
        print("Cart is empty. Add books before checkout.")
        return
    total = sum(item['price'] for item in cart)
    print(f"\nCheckout successful! Total paid: ₹{total}")
    cart.clear()


while True:
    print("\n=== Online Bookstore Menu ===")
    print("1. Show Books")
    print("2. Add Book to Cart")
    print("3. View Cart")
    print("4. Checkout")
    print("5. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        show_books()
    elif choice == "2":
        try:
            book_id = int(input("Enter Book ID to add: "))
            add_to_cart(book_id)
        except ValueError:
            print("Invalid input!")
    elif choice == "3":
        view_cart()
    elif choice == "4":
        checkout()
    elif choice == "5":
        print("Thank you for visiting!")
        break
    else:
        print("Invalid choice. Try again.")
