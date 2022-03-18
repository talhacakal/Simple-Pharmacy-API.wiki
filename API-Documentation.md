# API Documentation

Category Operations
---------------

### **Fetch all categories**

 Returns all categories as json data

#### `GET` /category/getAll

**Success Response :**

* **Code:** 200

```json
[ { "categoryId": 1, "categoryName": "Tablet" } ]
```

**Error Response :**

* **Code:** 404 NOT FOUND

```json
{
    "httpStatus": "NOT_FOUND",
    "statusCode": 404,
    "message": "Record not found.",
    "zonedDateTime": "2022-03-18T16:01:14.8228139+03:00"
}
```

<br />

### **Add**

#### `POST` /category/save

* **URL Params:** <br />
  categoryName=[String]

**Success Response :**

* **Code:** 201

```json
{ "categoryId": 37, "categoryName": "Spray" }
```

**Error Response :** <br />
When the category to be add is already exist:

```json
{
    "httpStatus": "CONFLICT",
    "statusCode": 409,
    "message": "Spray already exist",
    "zonedDateTime": "2022-03-18T17:43:47.7887142+03:00"
}
```

When categoryName is blank.

```json
{
    "httpStatus": "BAD_REQUEST",
    "statusCode": 400,
    "message": "save.categoryName: Name is mandatory",
    "zonedDateTime": "2022-03-18T17:48:56.4807137+03:00"
}
```

<br />

Medicine Operations
---------------

### **Fetch all medicines**

 Returns all medicines as json data

#### `GET` /medicine/getAll

**Success Response :**

* **Code:** 200

```json
[
    {
        "medicineId": 1,
        "barcodeNum": "8690570010008",
        "categoryId": 1,
        "name": "NUROFEN COLD FLU31",
        "purpose": "Ateş düşürücü etkiye sahip bir ağrı kesici ilaç",
        "sideEffect": "Baş ağrısı, baş dönmesi",
        "price": 20
    }
]
```

**Error Response :**

```json
{
    "httpStatus": "NOT_FOUND",
    "statusCode": 404,
    "message": "There is no medicine.",
    "zonedDateTime": "2022-03-18T18:09:18.393177+03:00"
}
```

<br />

### **Fetch medicines by store and category**

#### `GET` /medicine/getMedicineByStoreAndCategory

* **URL Params:** <br />
  storeId=[Integer] <br />
  categoryId=[Integer]

**Success Response :**

* **Code:** 200

```json
[
    {
        "medicineId": 1,
        "barcodeNum": "8690570010008",
        "categoryId": 1,
        "name": "NUROFEN COLD FLU31",
        "purpose": "Ateş düşürücü etkiye sahip bir ağrı kesici ilaç",
        "sideEffect": "Baş ağrısı, baş dönmesi",
        "price": 20
    },
    {
        "medicineId": 7,
        "barcodeNum": "8699717010093",
        "categoryId": 1,
        "name": "PAROL 500 MG31",
        "purpose": "Ağrı kesici",
        "sideEffect": "Bulantı, kusma, ishal",
        "price": 10
    }
]
```
**Error Response :**
```json
{
    "httpStatus": "NOT_FOUND",
    "statusCode": 404,
    "message": "Not data found",
    "zonedDateTime": "2022-03-18T18:17:12.1458945+03:00"
}
```
when one of parameters is contain something other than number. E.g: storeId=1a
```json
{
    "httpStatus": "BAD_REQUEST",
    "statusCode": 400,
    "message": "For input string: \"1a\"",
    "zonedDateTime": "2022-03-18T18:18:19.2956956+03:00"
}
```
Parameters cannot be less than 0.
```json
{
    "httpStatus": "BAD_REQUEST",
    "statusCode": 400,
    "message": "getMedicineByStoreAndCategory.storeId: StoreId must be greater than 0.",
    "zonedDateTime": "2022-03-18T18:21:36.7327489+03:00"
}
```

<br />

### **Fetch medicine by barcode number or name**

#### `GET` /medicine/getMedicineByBarcodeNumOrName

* **URL Params:** <br />
  barcodeNumOrName=[String]

**Success Response :**

* **Code:** 200
```json
{
    "medicineId": 61,
    "barcodeNum": "3699536510019",
    "categoryId": 5,
    "name": "MAJEZIK",
    "purpose": "Kas ve kemiklerde oluşan ağrıların giderilmesi",
    "sideEffect": "Mide veya bağırsak kanaması",
    "price": 15
}
```
**Error Response :**
```json
{
    "httpStatus": "NOT_FOUND",
    "statusCode": 404,
    "message": "7699536510019 does not exist",
    "zonedDateTime": "2022-03-18T18:27:32.1323571+03:00"
}
```
when parameter is blank
```json
{
    "httpStatus": "BAD_REQUEST",
    "statusCode": 400,
    "message": "getMedicineByBarcodeNumOrName.barcodeNumOrName: Must not be blank",
    "zonedDateTime": "2022-03-18T18:28:33.7641537+03:00"
}
```

<br />

### **Add new medicine**

#### `POST` /medicine/add
When the medicine is added, it is added to stock with 0 quantity as well.
* **Post Body:** 
```json
{
    "barcodeNum": "1234567891011",
    "categoryId": 5,
    "name": "Example",
    "purpose": "Example",
    "sideEffect": "Example",
    "price": 99
}
```

**Success Response :**

* **Code:** 201
```json
{
    "medicineId": 62,
    "barcodeNum": "1234567891011",
    "categoryId": 5,
    "name": "Example",
    "purpose": "Example",
    "sideEffect": "Example",
    "price": 99
}
```
**Error Response :**
```json
{
    "httpStatus": "CONFLICT",
    "statusCode": 409,
    "message": "1234567891011 already exits.",
    "zonedDateTime": "2022-03-18T18:35:34.1126033+03:00"
}
```
There are too many "BAD_REQUEST" errors about Medicines. For example: barcodeNum must not contain letters, length must be between 12 and 13 and must not be blank. There are many rules for other values as well.
```json
{
    "httpStatus": "BAD_REQUEST",
    "statusCode": 400,
    "message": "Barcode number can only consist of numbers.",
    "zonedDateTime": "2022-03-18T18:36:19.8425657+03:00"
}
```

<br />

### **Update medicine**

#### `PUT` /medicine/update

* **Post Body:** 
```json
{
    "barcodeNum": "1234567891011",
    "categoryId": 5,
    "name": "Update Example",
    "purpose": "Example",
    "sideEffect": "Example",
    "price": 99
}
```

**Success Response :**

* **Code:** 200
```json
{
    "medicineId": 62,
    "barcodeNum": "1234567891011",
    "categoryId": 5,
    "name": "Update Example",
    "purpose": "Example",
    "sideEffect": "Example",
    "price": 99
}
```
**Error Response :**
```json
{
    "httpStatus": "NOT_FOUND",
    "statusCode": 404,
    "message": "Invalid inputs. There is no such medicine",
    "zonedDateTime": "2022-03-18T18:49:04.1763711+03:00"
}
```
There are too many "BAD_REQUEST" errors about Medicines. For example: barcodeNum must not contain letters, length must be between 12 and 13 and must not be blank. There are many rules for other values as well.
```json
{
    "httpStatus": "BAD_REQUEST",
    "statusCode": 400,
    "message": "Barcode number can only consist of numbers.",
    "zonedDateTime": "2022-03-18T18:36:19.8425657+03:00"
}
```

<br />

Prescription Operations
---------------
<br />

### **Fetch person information from prescription

#### `GET` /prescription/getByPrescriptionNum

* **URL Params:** <br />
  prescriptionNum=[String]

**Success Response :**

* **Code:** 200

```json
{
    "tc": "1234556789",
    "fullName": "Talha",
    "birth": "2000-10-14",
    "prescriptionNum": "1HWH0W5",
    "prescriptionDate": "2016-08-08",
    "status": "Not Sold"
}
```

**Error Response :**
```json
{
    "httpStatus": "NOT_FOUND",
    "statusCode": 404,
    "message": "Not data found",
    "zonedDateTime": "2022-03-18T19:04:19.0981312+03:00"
}
```

```json
{
    "httpStatus": "BAD_REQUEST",
    "statusCode": 400,
    "message": "getPrescriptionByPrescriptionNum.prescriptionNum: Prescription length must be between 7 and 8",
    "zonedDateTime": "2022-03-18T19:05:41.5469989+03:00"
}
```

```json
{
    "httpStatus": "BAD_REQUEST",
    "statusCode": 400,
    "message": "getPrescriptionByPrescriptionNum.prescriptionNum: Prescription can not be blank",
    "zonedDateTime": "2022-03-18T19:07:00.3442161+03:00"
}
```

<br />

### **Sale**

#### `PUT` /prescription/sale
Sets the prescription as "Sold" and decrease stock quantity prescription medicines.
* **URL Params:** <br />
  prescriptionNum=[String] <br />
  storeId=[Integer]

**Success Response :**

* **Code:** 200

**Error Response :**
```json
{
    "httpStatus": "BAD_REQUEST",
    "statusCode": 400,
    "message": "1GIQ9PK already sold",
    "zonedDateTime": "2022-03-18T19:34:35.6471516+03:00"
}
```

```json
{
    "httpStatus": "BAD_REQUEST",
    "statusCode": 400,
    "message": "Not enough stock.",
    "zonedDateTime": "2022-03-18T19:34:04.5244902+03:00"
}
```

```json
{
    "httpStatus": "BAD_REQUEST",
    "statusCode": 400,
    "message": "sale.prescriptionNum: Prescription length must be between 7 and 8",
    "zonedDateTime": "2022-03-18T19:35:54.6597081+03:00"
}
```

<br />

**Prescription Operations**
---------------


<br />

### **Fetch prescription medicines**

#### `GET` /stock/getTreatmentMedicines

* **URL Params:** <br />
  prescriptionNum=[String]
  storeId=[Integer]

**Success Response :**

* **Code:** 200

```json
[
    {
        "barcode_num": "8699561650032",
        "name": "VERRUTOL",
        "quantity": 1,
        "usage": "Günde 3 defa aç",
        "side_effect": "Mide bulantıs",
        "stock_quantity": 793,
        "price": 5
    },
    {
        "barcode_num": "8699717010093",
        "name": "PAROL 500 MG",
        "quantity": 1,
        "usage": "Günde 3 defa tok",
        "side_effect": "Bulantı, kusma, ishal",
        "stock_quantity": 897,
        "price": 10
    }
]
```

**Error Response :**
```json
{
    "httpStatus": "NOT_FOUND",
    "statusCode": 404,
    "message": "Medicines could not found.",
    "zonedDateTime": "2022-03-18T19:40:41.4573407+03:00"
}
```

<br />

### **Stock info by barcode number**

#### `GET` /stock/getStockByBarcode

* **URL Params:** <br />
  barcodeNum=[String]

**Success Response :**

* **Code:** 200

```json
[
    {
        "barcode_number": "1234567891011",
        "name": "Update Example",
        "pharmacyName": "Çakal Eczanesi",
        "quantity": 0
    },
    {
        "barcode_number": "1234567891011",
        "name": "Update Example",
        "pharmacyName": "Asude Eczanesi",
        "quantity": 0
    }
]
```

**Error Response :**
```json
{
    "httpStatus": "NOT_FOUND",
    "statusCode": 404,
    "message": "Stock info could not found.",
    "zonedDateTime": "2022-03-18T19:43:02.6650832+03:00"
}
```

<br />

### **Stock info by medicine name**

#### `GET` /stock/getStockByname

* **URL Params:** <br />
  medicineName=[String]

**Success Response :**

* **Code:** 200

```json
[
    {
        "barcode_number": "1234567891011",
        "name": "Update Example",
        "pharmacyName": "Çakal Eczanesi",
        "quantity": 0
    },
    {
        "barcode_number": "1234567891011",
        "name": "Update Example",
        "pharmacyName": "Asude Eczanesi",
        "quantity": 0
    }
]
```

**Error Response :**
```json
{
    "httpStatus": "NOT_FOUND",
    "statusCode": 404,
    "message": "Stock info could not found.",
    "zonedDateTime": "2022-03-18T19:43:02.6650832+03:00"
}
```

<br />

### **Medicine info for stock update**

#### `GET` /stock/getStockUpdateInfoByBarcode

* **URL Params:** <br />
  barcodeNum=[String]
  storeId=[Integer]

**Success Response :**

* **Code:** 200

```json
{
    "barcodenum": "1234567891011",
    "name": "Update Example",
    "category_name": "Krem",
    "quantity": 0
}
```

**Error Response :**
```json
{
    "httpStatus": "NOT_FOUND",
    "statusCode": 404,
    "message": "2234567891011 medicine could not found.",
    "zonedDateTime": "2022-03-18T19:47:49.3012172+03:00"
}
```
<br />

### **Medicine info for stock update**

#### `GET` /stock/getStockUpdateInfoByName

* **URL Params:** <br />
  name=[String]
  storeId=[Integer]

**Success Response :**

* **Code:** 200

```json
{
    "barcodenum": "1234567891011",
    "name": "Update Example",
    "category_name": "Krem",
    "quantity": 0
}
```

**Error Response :**
```json
{
    "httpStatus": "NOT_FOUND",
    "statusCode": 404,
    "message": "2234567891011 medicine could not found.",
    "zonedDateTime": "2022-03-18T19:47:49.3012172+03:00"
}
```

<br />

### **Stock Quantity Update**

#### `PUT` /stock/updateStockQuantity

* **URL Params:** <br />
  barcodeNum=[String]
  storeId=[Integer]
  stockQuantity=[Integer]

**Success Response :**

* **Code:** 200

**Error Response :**
```json
{
    "httpStatus": "BAD_REQUEST",
    "statusCode": 400,
    "message": "updateStockQuantity.stockQuantity: Quantity must be greater than zero.",
    "zonedDateTime": "2022-03-18T19:52:09.9983885+03:00"
}
```