-- Cevap 1-)
SELECT title , description FROM film;


-- Cevap 2-)
SELECT * FROM film WHERE length > 60 AND length < 75;


-- Cevap 3-)
SELECT * FROM film WHERE rental_rate = 0.99 AND (replacement_cost = 12.99 OR replacement_cost = 28.99);


-- Cevap 4-)
SELECT last_name FROM customer WHERE first_name = 'Mary';


-- Cevap 5-)
SELECT * FROM film WHERE NOT ( length > 50 OR ( rental_rate IN ( 2.99 , 4.99 )   )  );