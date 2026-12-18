# Library-Management-System-
import streamlit as st
import sqlite3

st.set_page_config(
    page_title="Library Management System",
    page_icon="📚"
)

# Database connection
conn = sqlite3.connect("library.db")
cursor = conn.cursor()

# Create books table
cursor.execute("""
CREATE TABLE IF NOT EXISTS books (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT,
    author TEXT,
    status TEXT DEFAULT 'Available'
)
""")

# Create issue records table
cursor.execute("""
CREATE TABLE IF NOT EXISTS issued_books (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    book_id INTEGER,
    student_name TEXT
)
""")

conn.commit()

st.title("📚 Library Management System")

menu = st.sidebar.selectbox(
    "Select Option",
    [
        "Add Book",
        "View Books",
        "Search Book",
        "Issue Book",
        "Return Book"
    ]
)

# Add Book
if menu == "Add Book":

    st.subheader("Add New Book")

    title = st.text_input("Book Title")
    author = st.text_input("Author Name")

    if st.button("Add Book"):

        if title and author:

            cursor.execute(
                "INSERT INTO books (title, author) VALUES (?, ?)",
                (title, author)
            )

            conn.commit()

            st.success("Book added successfully!")

        else:
            st.warning("Please enter all details.")

# View Books
elif menu == "View Books":

    st.subheader("All Library Books")

    cursor.execute("SELECT * FROM books")

    books = cursor.fetchall()

    for book in books:

        st.write(
            f"ID: {book[0]} | "
            f"Title: {book[1]} | "
            f"Author: {book[2]} | "
            f"Status: {book[3]}"
        )

# Search Book
elif menu == "Search Book":

    st.subheader("Search Books")

    search = st.text_input("Enter Book Title")

    if st.button("Search"):

        cursor.execute(
            "SELECT * FROM books WHERE title LIKE ?",
            ('%' + search + '%',)
        )

        results = cursor.fetchall()

        if results:

            for book in results:
                st.write(book)

        else:
            st.warning("Book not found.")

# Issue Book
elif menu == "Issue Book":

    st.subheader("Issue a Book")

    student = st.text_input("Student Name")

    cursor.execute(
        "SELECT id, title FROM books WHERE status='Available'"
    )

    available_books = cursor.fetchall()

    if available_books:

        book_dict = {
            f"{book[1]} (ID: {book[0]})": book[0]
            for book in available_books
        }

        selected_book = st.selectbox(
            "Select Book",
            list(book_dict.keys())
        )

        if st.button("Issue Book"):

            if student.strip():

                book_id = book_dict[selected_book]

                cursor.execute(
                    "UPDATE books SET status='Issued' WHERE id=?",
                    (book_id,)
                )

                cursor.execute(
                    "INSERT INTO issued_books "
                    "(book_id, student_name) VALUES (?, ?)",
                    (book_id, student)
                )

                conn.commit()

                st.success("Book issued successfully!")

            else:
                st.warning("Enter student name.")

    else:
        st.info("No books are currently available.")

# Return Book
elif menu == "Return Book":

    st.subheader("Return a Book")

    cursor.execute("""
        SELECT issued_books.id,
               books.title,
               issued_books.student_name
        FROM issued_books
        JOIN books
        ON issued_books.book_id = books.id
    """)

    issued = cursor.fetchall()

    if issued:

        records = {
            f"{row[1]} - {row[2]} (Record: {row[0]})": row[0]
            for row in issued
        }

        selected = st.selectbox(
            "Select Issued Book",
            list(records.keys())
        )

        if st.button("Return Book"):

            record_id = records[selected]

            cursor.execute(
                "SELECT book_id FROM issued_books WHERE id=?",
                (record_id,)
            )

            book_id = cursor.fetchone()[0]

            cursor.execute(
                "UPDATE books SET status='Available' WHERE id=?",
                (book_id,)
            )

            cursor.execute(
                "DELETE FROM issued_books WHERE id=?",
                (record_id,)
            )

            conn.commit()

            st.success("Book returned successfully!")

    else:
        st.info("No issued books found.")

conn.close()
