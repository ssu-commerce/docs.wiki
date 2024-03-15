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
    order_state VARCHAR(255) NOT NULL,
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