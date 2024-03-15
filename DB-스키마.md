# Order
```sql
CREATE TABLE orders (
    id BINARY(16) NOT NULL,
    ordered_at DATETIME NOT NULL,
    user_id BINARY(16) NOT NULL,
    PRIMARY KEY (id)
);

CREATE TABLE order_item (
    id BINARY(16) NOT NULL,
    book_id BINARY(16) NOT NULL,
    order_id BINARY(16) NOT NULL,
    order_state VARCHAR(20) NOT NULL,
    started_at DATETIME NOT NULL,
    end_at DATETIME NOT NULL,
    PRIMARY KEY (id)
);

CREATE TABLE order_cart (
    id BINARY(16) NOT NULL,
    user_id BINARY(16) NOT NULL,
    PRIMARY KEY (id)
);

CREATE TABLE order_cart_item (
    id BINARY(16) NOT NULL,
    book_id BINARY(16) NOT NULL,
    order_cart_id BINARY(16) NOT NULL,
    added_at DATETIME NOT NULL,
    PRIMARY KEY (id)
);
```

# Book
```sql
CREATE TABLE Category (
    id BINARY(16) NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT NOT NULL,
    PRIMARY KEY (id)
);

CREATE TABLE Book (
    id BINARY(16) NOT NULL,
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    writer VARCHAR(255) NOT NULL,
    price BIGINT NOT NULL,
    owner_id BINARY(16) NOT NULL,
    publish_date TIMESTAMP NOT NULL,
    isbn VARCHAR(255) NOT NULL,
    max_borrow_day BIGINT NOT NULL,
    category_id BINARY(16) NOT NULL,
    book_state VARCHAR(255) NOT NULL,
    PRIMARY KEY (id),
    CONSTRAINT fk_book_category FOREIGN KEY (category_id) REFERENCES Category(id)
);

CREATE TABLE Image (
    id BINARY(16) NOT NULL,
    book_id BINARY(16) NOT NULL,
    PRIMARY KEY (id),
    CONSTRAINT fk_image_book FOREIGN KEY (book_id) REFERENCES Book(id)
);
```