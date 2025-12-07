1. Команди для створення схеми та таблиць

CREATE SCHEMA LibraryManagement; 
use LibraryManagement; 

CREATE TABLE authors ( 
    author_id INT AUTO_INCREMENT PRIMARY KEY, 
    author_name VARCHAR(50) NOT NULL 
); 
CREATE TABLE genres ( 
    genre_id INT AUTO_INCREMENT PRIMARY KEY, 
    genre_name VARCHAR(100) NOT NULL 
); 
CREATE TABLE books ( 
    book_id INT AUTO_INCREMENT PRIMARY KEY, 
    title VARCHAR (100) NOT NULL, 
    publication_year YEAR, 
    author_id INT, 
    genre_id INT, 
    FOREIGN KEY (author_id) REFERENCES authors (author_id), 
    FOREIGN KEY (genre_id) REFERENCES genres (genre_id) 
); 
CREATE TABLE users ( 
    user_id INT AUTO_INCREMENT PRIMARY KEY, 
    username VARCHAR (100) NOT NULL, 
    email VARCHAR(100) NOT NULL 
); 
CREATE TABLE borrowed_books ( 
    borrow_id INT AUTO_INCREMENT PRIMARY KEY, 
    book_id INT, 
    user_id INT, 
    borrow_date DATE NOT NULL, 
    return_date DATE NOT NULL, 
    FOREIGN KEY (book_id) REFERENCES books (book_id), 
    FOREIGN KEY (user_id) REFERENCES users (user_id) 
);

2. Команди для створення записів до кожної з таблиць
INSERT INTO authors (author_name)
VALUES ('J.K. Rowling'), ('George Orwell');

INSERT INTO genres (genre_name)
VALUES ('Fantasy'), ('Dystopian');

INSERT INTO books (title, publication_year, author_id, genre_id)
VALUES 
('Harry Potter and the Philosopher''s Stone', 1997, 1, 1),
('1984', 1949, 2, 2);

INSERT INTO users (username, email)
VALUES ('alex', 'alex@example.com'), ('maria', 'maria@example.com');

INSERT INTO borrowed_books (book_id, user_id, borrow_date, return_date)
VALUES
(1, 1, '2024-01-10', '2024-02-10'),
(2, 2, '2024-01-15', '2024-02-15');

3. Обєднуємо таблиці за допомогою JOIN
SELECT * FROM order_details 
INNER JOIN orders ON order_details.order_id = orders.id
INNER JOIN customers ON orders.customer_id = customers.id
INNER JOIN products ON order_details.product_id = products.id
INNER JOIN categories ON products.category_id = categories.id
INNER JOIN employees ON orders.employee_id = employees.employee_id
INNER JOIN shippers ON orders.shipper_id = shippers.id
INNER JOIN suppliers ON products.supplier_id = suppliers.id

4.1 Визначаємо кількість отриманих рядків через заміну * на COUNT(*)
SELECT COUNT(*) FROM order_details 
INNER JOIN orders ON order_details.order_id = orders.id
INNER JOIN customers ON orders.customer_id = customers.id
INNER JOIN products ON order_details.product_id = products.id
INNER JOIN categories ON products.category_id = categories.id
INNER JOIN employees ON orders.employee_id = employees.employee_id
INNER JOIN shippers ON orders.shipper_id = shippers.id
INNER JOIN suppliers ON products.supplier_id = suppliers.id

Вийшло 518 записів.

4.2 Змінив з inner join на left join
SELECT COUNT(*)
FROM customers
LEFT JOIN orders        ON customers.id = orders.customer_id
LEFT JOIN order_details ON orders.id = order_details.order_id
LEFT JOIN products      ON order_details.product_id = products.id
LEFT JOIN categories    ON products.category_id = categories.id
LEFT JOIN employees     ON orders.employee_id = employees.employee_id
LEFT JOIN shippers      ON orders.shipper_id = shippers.id
LEFT JOIN suppliers     ON products.supplier_id = suppliers.id;

підрахувало 535
Те що відсутньо в правій таблиці таким чином замінюється на NULL

4.3 Обрав тільки ті де employee_id більше 3 і меньше або дорівнює 10
SELECT * FROM order_details 
INNER JOIN orders ON order_details.order_id = orders.id
INNER JOIN customers ON orders.customer_id = customers.id
INNER JOIN products ON order_details.product_id = products.id
INNER JOIN categories ON products.category_id = categories.id
INNER JOIN employees ON orders.employee_id = employees.employee_id
INNER JOIN shippers ON orders.shipper_id = shippers.id
INNER JOIN suppliers ON products.supplier_id = suppliers.id
WHERE employees.employee_id BETWEEN 4 AND 10;

4.4 Згрупував за id категорії та порахував кількість товарів і середню кількість
USE mydb;
SELECT categories.name,
    COUNT(*) AS row_count,
    AVG(order_details.quantity) AS avg_quantity
FROM order_details 
INNER JOIN orders ON order_details.order_id = orders.id
INNER JOIN customers ON orders.customer_id = customers.id
INNER JOIN products ON order_details.product_id = products.id
INNER JOIN categories ON products.category_id = categories.id
INNER JOIN employees ON orders.employee_id = employees.employee_id
INNER JOIN shippers ON orders.shipper_id = shippers.id
INNER JOIN suppliers ON products.supplier_id = suppliers.id
WHERE employees.employee_id BETWEEN 4 AND 10
GROUP BY categories.name;

4.5 Вісортував і залишив лише ті де середня кількість більше 21
SELECT categories.name,
    COUNT(*) AS row_count,
    AVG(order_details.quantity) AS avg_quantity
FROM order_details 
INNER JOIN orders ON order_details.order_id = orders.id
INNER JOIN customers ON orders.customer_id = customers.id
INNER JOIN products ON order_details.product_id = products.id
INNER JOIN categories ON products.category_id = categories.id
INNER JOIN employees ON orders.employee_id = employees.employee_id
INNER JOIN shippers ON orders.shipper_id = shippers.id
INNER JOIN suppliers ON products.supplier_id = suppliers.id
WHERE employees.employee_id BETWEEN 4 AND 10
GROUP BY categories.name
HAVING avg_quantity > 21;

4.6 вісортував за спаданням
SELECT categories.name,
    COUNT(*) AS row_count,
    AVG(order_details.quantity) AS avg_quantity
FROM order_details 
INNER JOIN orders ON order_details.order_id = orders.id
INNER JOIN customers ON orders.customer_id = customers.id
INNER JOIN products ON order_details.product_id = products.id
INNER JOIN categories ON products.category_id = categories.id
INNER JOIN employees ON orders.employee_id = employees.employee_id
INNER JOIN shippers ON orders.shipper_id = shippers.id
INNER JOIN suppliers ON products.supplier_id = suppliers.id
WHERE employees.employee_id BETWEEN 4 AND 10
GROUP BY categories.name
HAVING avg_quantity > 21
ORDER BY row_count DESC;

4.7 Вивев 4 результати пропустивши перший
SELECT categories.name,
    COUNT(*) AS row_count,
    AVG(order_details.quantity) AS avg_quantity
FROM order_details 
INNER JOIN orders ON order_details.order_id = orders.id
INNER JOIN customers ON orders.customer_id = customers.id
INNER JOIN products ON order_details.product_id = products.id
INNER JOIN categories ON products.category_id = categories.id
INNER JOIN employees ON orders.employee_id = employees.employee_id
INNER JOIN shippers ON orders.shipper_id = shippers.id
INNER JOIN suppliers ON products.supplier_id = suppliers.id
WHERE employees.employee_id BETWEEN 4 AND 10
GROUP BY categories.name
HAVING avg_quantity > 21
ORDER BY row_count DESC
LIMIT 4 OFFSET 1;
