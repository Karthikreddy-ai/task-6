numbers_list = [1, 2, 3, 4, 5, 2, 3, 6]
unique_numbers = set(numbers_list)
print("Initial set of unique numbers:", unique_numbers)
unique_numbers.add(7)
unique_numbers.add(8)
print("Set after adding elements:", unique_numbers)
unique_numbers.discard(2)  # discard avoids error if element not found
print("Set after removing element 2:", unique_numbers)
other_set = {4, 5, 6, 9}
print("Union:", unique_numbers.union(other_set))
print("Intersection:", unique_numbers.intersection(other_set))
print("Difference:", unique_numbers.difference(other_set))
library = {}
def add_book(title, author, year, genre):
    library[title] = {
        "Author": author,
        "Year": year,
        "Genre": genre
    }
    print(f"Book added: {title}")
    print("Current Library:", library)
def remove_book(title):
    if title in library:
        del library[title]
        print(f"Book removed: {title}")
    else:
        print(f"Error: Book '{title}' not found.")
    print("Current Library:", library)
def search_books(keyword):
    results = []
    for title, details in library.items():
        if (keyword.lower() in title.lower() or
            keyword.lower() in details["Author"].lower() or
            keyword.lower() in details["Genre"].lower()):
            results.append((title, details))
    if results:
        print("Search results:")
        for book in results:
            print(book)
    else:
        print(f"No books found for keyword: {keyword}")
def display_books(sort_by="title"):
    if sort_by == "title":
        sorted_books = sorted(library.items(), key=lambda x: x[0])
    elif sort_by == "author":
        sorted_books = sorted(library.items(), key=lambda x: x[1]["Author"])
    else:
        print("Invalid sort option. Use 'title' or 'author'.")
        return
    
    print(f"Books sorted by {sort_by}:")
    for title, details in sorted_books:
        print(f"{title} - {details['Author']} ({details['Year']}) [{details['Genre']}]

add_book("1984", "George Orwell", 1949, "Dystopian")
add_book("To Kill a Mockingbird", "Harper Lee", 1960, "Fiction")
add_book("The Great Gatsby", "F. Scott Fitzgerald", 1925, "Classic")

search_books("Fiction")
search_books("Orwell")

update_test = add_book("Brave New World", "Aldous Huxley", 1932, "Dystopian")

display_books("title")
display_books("author")

remove_book("1984")
remove_book("Unknown Book")
