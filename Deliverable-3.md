
# 1. Architecture & Data
## 1.1. Deployment Diagram

![image](https://github.com/Jonathanbees/Integrate-Project/assets/78938901/08fdce62-8b97-4a94-8f10-8b839fdb0f28)
![image](https://github.com/Jonathanbees/Integrate-Project/assets/78938901/c1c0da4f-fa94-4bd1-9965-a18f7add8077)


## 1.2. Component Diagram

![image](https://github.com/Jonathanbees/Integrate-Project/assets/78938901/7d0b58bd-85f6-47d5-a144-9d1ca834a29b)

## 1.3.1 Data Model

![image](https://github.com/Jonathanbees/Integrate-Project/assets/78938901/827d279f-832f-49e8-a7bc-5356ca16a344)
![image](https://github.com/Jonathanbees/Integrate-Project/assets/78938901/5555f57e-df0d-45eb-98e3-0e641493f13c)

## 1.3.2 Data diccionary

Product
•	idproduct: Número de identificación único para el producto
•	name: Nombre del producto
•	description: Descripción del producto
•	purchase_price: Precio al cual el dueño de la tienda compra el producto
•	sale_price: Precio al cual el dueño de la tienda vende el producto
•	available_quantity: Cantidad disponible para la venta en la tienda
•	quantity_sold: Unidades vendidas en la tienda
•	image: Imagen del producto
•	tags: Etiquetas para facilitar la búsqueda del producto en la página web
•	expiration_date: Fecha de vencimiento del producto
•	category_idcategory: Número de identificación de la categoría a la que pertenece el producto

Category
•	idcategory: Número de identificación único de la categoría
•	name: Nombre de la categoría

Product_order
•	idproduct_order: Número de identificación único de la orden del producto
•	product_idproduct: Número de identificación del producto asociado a la orden
•	order_idproduct: Número de identificación de la orden de compra a la que pertenece el producto
•	quantity: Cantidad de unidades del producto incluidas en la orden

Order
•	idorder: Número de identificación de la orden
•	buyer_idbuyer: Número de identificación del comprador
•	status: Estado de la orden de compra
•	subtotal: El costo total de los productos antes de agregar impuestos
•	products_amount: Cantidad total de productos en la orden
•	method: Método de pago
•	purchases_idpurchases: Número de identificación de la compra relacionada
•	transaction_date: Fecha en la que se realizó la transacción de compra
Purchases
•	idpurchases: Número de identificación de la compra relacionada
•	date: Día en que se realizó la compra
•	total: total del valor de la compra

Card
•	idcreditcaerd: número de identificación de la tarjeta de crédito
•	card_number: número de la tarjeta de crédito
•	name: nombre del propietario de la tarjeta de crédito
•	expiration_date: fecha de vencimiento de la tarjeta de crédito
•	cvv: código de seguridad de la tarjeta de crédito
•	card_type: 
•	order_idorder: Número de identificación de la orden

PayPal
•	idpaypal: Número de identificación de la cuenta de PayPal
•	date: día que se está haciendo la transaccion
•	email: dirección de correo electrónico que tiene la cuenta de PayPal
•	details: detalles de la transacción 
•	order_idorder: Número de identificación de la orden

Bank_transfer
•	idbank_transfer: Número de identificación de la transferencia de banco
•	origin_bank: nombre del banco del q saldrá la transferencia
•	destination_banck: nombre del banco al que llega la transferencia
•	origin_account_number: número de cuenta de origen
•	destination_account_number: número de cuenta de destino
•	amount: cantidad a transferir
•	order_idorder: Número de identificación de la orden

Cart
•	iddetails: Número de identificación de los detalles del carrito
•	product_idproduct: Número de identificación único para el producto
•	buyer_idbuyer: Número de identificación del comprador
•	product_units: cantidad de unidades de cada producto
•	subtotal: El costo total de los productos antes de agregar impuestos

Buyer
•	idbuyer: Número de identificación del comprador
•	name: nombre del comprador
•	usuarname: nombre de usuario del comprador para ingresar a la página de TendeUs
•	password: contraseña del comprador para ingresar a la página de TendeUs
•	preerences: preferencias de algunos productos que tenga el comprador
•	email: dirección de correo electrónico del comprador 

Wishlist
•	idwishlist: Número de identificación de la lista de deseos
•	product_idproduct: Número de identificación del producto
•	buyer_idbuyer: Número de identificación del comprador

Review
•	idreview: Número de identificación de la reseña del producto
•	stars: número de estrellas que le dan al producto
•	product_idproduct: Número de identificación del producto asociado a la orden
•	buyer_idbuyer: Número de identificación del comprador

Company
•	idcompany: Número de identificación de la compañía
•	rut: registro único tributario
•	name: nombre de la compañía
•	phone_number: número telefónico de la compañía
•	address: dirección de la compañía
•	message: mensaje para la compañía

# 2. Corporate Image

# 3. Repository

# 4. Video

# 4.1. Backlog

# 4.2. Weekly Meetings


# 4.3. Retrospective
