INTERN ID- CITS3116

// Task 3: Library Catalog Tool
// An inventory tracker for checking books in and out, and searching a dynamic catalog list.

import java.util.HashMap;
import java.util.Map;
import java.util.Scanner;

class Book {
    private final String title;
    private final String author;
    private final String isbn;
    private boolean isAvailable;

    public Book(String title, String author, String isbn) {
        this.title = title;
        this.author = author;
        this.isbn = isbn;
        this.isAvailable = true;
    }

    public String getTitle() { return title; }
    public String getAuthor() { return author; }
    public boolean isAvailable() { return isAvailable; }
    public void setAvailable(boolean available) { isAvailable = available; }

    @Override
    public String toString() {
        String status = isAvailable ? "Available" : "Checked Out";
        return "'" + title + "' by " + author + " (ISBN: " + isbn + ") - [" + status + "]";
    }
}

public class LibraryCatalogTool {
    public static void main(String[] args) {
        Map<String, Book> catalog = new HashMap<>();
        Scanner scanner = new Scanner(System.in);

        // Prepopulating system with sample data
        catalog.put("1111", new Book("The Great Gatsby", "F. Scott Fitzgerald", "1111"));
        catalog.put("2222", new Book("To Kill a Mockingbird", "Harper Lee", "2222"));

        System.out.println("--- Library Catalog Tool ---");

        while (true) {
            System.out.println("\n1. Add New Book\n2. View Entire Catalog\n3. Search for a Book\n4. Check Out a Book\n5. Return a Book\n6. Exit");
            System.out.print("Select an option (1-6): ");
            String choice = scanner.nextLine();

            if (choice.equals("6")) {
                System.out.println("\nClosing Library Catalog Tool. Goodbye!");
                break;
            }

            switch (choice) {
                case "1":
                    System.out.print("Enter book title: ");
                    String title = scanner.nextLine();
                    System.out.print("Enter book author: ");
                    String author = scanner.nextLine();
                    System.out.print("Enter book ISBN: ");
                    String isbn = scanner.nextLine();

                    if (catalog.containsKey(isbn)) {
                        System.out.println("A book with this ISBN already exists.");
                    } else {
                        catalog.put(isbn, new Book(title, author, isbn));
                        System.out.println("Added: '" + title + "' to the catalog.");
                    }
                    break;

                case "2":
                    if (catalog.isEmpty()) {
                        System.out.println("\nThe catalog is currently empty.");
                    } else {
                        System.out.println("\n--- Complete Library Catalog ---");
                        for (Book book : catalog.values()) {
                            System.out.println(book);
                        }
                    }
                    break;

                case "3":
                    System.out.print("Enter title or author keyword to search: ");
                    String query = scanner.nextLine().toLowerCase();
                    boolean found = false;
                    System.out.println("\nSearch results:");
                    for (Book book : catalog.values()) {
                        if (book.getTitle().toLowerCase().contains(query) || book.getAuthor().toLowerCase().contains(query)) {
                            System.out.println(book);
                            found = true;
                        }
                    }
                    if (!found) System.out.println("No matching books found.");
                    break;

                case "4":
                    System.out.print("Enter the ISBN of the book to check out: ");
                    String checkoutIsbn = scanner.nextLine();
                    Book checkoutBook = catalog.get(checkoutIsbn);
                    if (checkoutBook != null) {
                        if (checkoutBook.isAvailable()) {
                            checkoutBook.setAvailable(false);
                            System.out.println("You have successfully checked out '" + checkoutBook.getTitle() + "'.");
                        } else {
                            System.out.println("Sorry, this book is currently checked out.");
                        }
                    } else {
                        System.out.println("Book not found in catalog.");
                    }
                    break;

                case "5":
                    System.out.print("Enter the ISBN of the book to return: ");
                    String returnIsbn = scanner.nextLine();
                    Book returnBook = catalog.get(returnIsbn);
                    if (returnBook != null) {
                        if (!returnBook.isAvailable()) {
                            returnBook.setAvailable(true);
                            System.out.println("Thank you for returning '" + returnBook.getTitle() + "'.");
                        } else {
                            System.out.println("This book was already available in the system.");
                        }
                    } else {
                        System.out.println("Book not found in catalog.");
                    }
                    break;

                default:
                    System.out.println("Invalid input. Please choose a valid option.");
            }
        }
        scanner.close();
    }
}

OUTPUT-

--- Library Catalog Tool ---

1. Add New Book
2. View Entire Catalog
3. Search for a Book
4. Check Out a Book
5. Return a Book
6. Exit
Select an option (1-6): 1
Enter book title: bad habits
Enter book author: Ankit
Enter book ISBN: 321
Added: 'bad habits' to the catalog.

1. Add New Book
2. View Entire Catalog
3. Search for a Book
4. Check Out a Book
5. Return a Book
6. Exit
Select an option (1-6): 2

--- Complete Library Catalog ---
'bad habits' by Ankit (ISBN: 321) - [Available]
'The Great Gatsby' by F. Scott Fitzgerald (ISBN: 1111) - [Available]
'To Kill a Mockingbird' by Harper Lee (ISBN: 2222) - [Available]

1. Add New Book
2. View Entire Catalog
3. Search for a Book
4. Check Out a Book
5. Return a Book
6. Exit
Select an option (1-6): 3
Enter title or author keyword to search: Ankit

Search results:
'bad habits' by Ankit (ISBN: 321) - [Available]

1. Add New Book
2. View Entire Catalog
3. Search for a Book
4. Check Out a Book
5. Return a Book
6. Exit
Select an option (1-6): 4
Enter the ISBN of the book to check out: 321
You have successfully checked out 'bad habits'.

1. Add New Book
2. View Entire Catalog
3. Search for a Book
4. Check Out a Book
5. Return a Book
6. Exit
Select an option (1-6): 5
Enter the ISBN of the book to return: 321
Thank you for returning 'bad habits'.

1. Add New Book
2. View Entire Catalog
3. Search for a Book
4. Check Out a Book
5. Return a Book
6. Exit
Select an option (1-6): 6

Closing Library Catalog Tool. Goodbye!

Process finished with exit code 0
