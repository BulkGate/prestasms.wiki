## Setup obchodu

### Povolení platebních metod pro státy
Payment > preferences > country restrictions 
![image](https://github.com/user-attachments/assets/c1e076fe-8f99-4068-9b59-3bf3a35a6ef9)


### Povoleni multistoru
Shop parameters > general > Enable multistore 
![image](https://github.com/user-attachments/assets/2253c27d-0a86-45ec-a75b-a3e91967b432)

### Nastaveni defaultni meny a jazyka
International > Localization
![localization](https://github.com/user-attachments/assets/0626b94b-932c-4d38-a669-034d9a391153)


## Variables (BulkGate\Plugin\Event\DataLoader interface)
### BulkGate\PrestaShop\Event\Loader\Shop

#### shop_email, shop_phone
Shop parameters > contact > stores
![contacts_multistore](https://github.com/user-attachments/assets/dc37805d-d27d-4b8d-b85b-484b5258bebb)


#### shop_name
Advanced parameters > multistore
![multistore_shop_name](https://github.com/user-attachments/assets/8730f2d5-03cf-42ba-94c1-f6b220988004)


#### shop_domain
Advanced parameters > multistore
![multistore_domain](https://github.com/user-attachments/assets/c6666d53-8c60-43e0-87fb-a4d2ccdf4e91)


### BulkGate\PrestaShop\Event\Loader\Product

#### product_name, product_description
Catalog > products
![product_name](https://github.com/user-attachments/assets/c1a5fded-1637-4dba-8271-f9fcd16252fa)


#### product_ref, product_ean13, product_upc, product_isbn
Catalog > products > details
![product_ref](https://github.com/user-attachments/assets/035b28c5-a523-46d8-8834-37251ce5de92)


#### product_supplier
Catalog > Brands & Suppliers > Suppliers
![product_supplier](https://github.com/user-attachments/assets/98862eaf-8232-4ba3-9770-4e51db8b8d07)


### BulkGate\PrestaShop\Event\Loader\Customer
Customers > {ITEM} > addresses
![customer_detail](https://github.com/user-attachments/assets/de7117b9-4c26-4f87-93b8-781b704dc4de)


#### customer_address, customer_city, customer_company, customer_country, customer_country_id, customer_email, customer_firstname, customer_id, customer_lastname, customer_mobile, customer_phone, customer_postcode, customer_vat_number 
Addresses > {ITEM}
![customer_address](https://github.com/user-attachments/assets/13f8f755-aa3d-4d7d-9e34-a217588d7659)


#### customer_invoice_address, customer_invoice_city, customer_invoice_company, customer_invoice_country, customer_invoice_country_id, customer_invoice_firstname, customer_invoice_lastname, customer_invoice_mobile, customer_invoice_phone, customer_invoice_postcode, customer_invoice_vat_number
Tyto proměnné jsou generovány pouze v případě, že je předané **id_address_invoice**

### BulkGate\PrestaShop\Event\Loader\Order
Customer service > Merchandise returns
![product_return_settings](https://github.com/user-attachments/assets/16d7c022-c531-4c0d-99be-58f90d03585a)

Orders > {ITEM} > return products
![product_return](https://github.com/user-attachments/assets/5023b51d-365d-4f5d-b3ae-135c70986bf4)

[product return](https://help-center.prestashop.com/en/articles/115000586771-make-a-product-return-in-the-back-office)