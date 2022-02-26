# API Documentation

## Fetches user and prescription information
#### GET /prescription/getByPrescriptionNum/{prescriptionNum}
Response : 
```json
{
    "prescriptionNum": "1GIQ9PK",
    "date": "2021-04-30",
    "person": {
        "tc": "25887799654",
        "name": "Alaaddin",
        "surname": "Tanın",
        "birth": "1996-09-30"
    }
}
```

## Fetches the medicines in prescription
#### GET /treatment/prescriptionNum/{prescriptionNum}
Response : 
```json
[
    {
        "treatmentId": 6,
        "prescriptionNum": "1KZ1P7M",
        "usage": "Günlük 3 kere tok.",
        "amount": 3,
        "status": "Not Sold",
        "medicine": {
            "medicineId": 5,
            "barcodeNum": "8699561380014",
            "name": "M-FURO",
            "purpose": "Egzama tedavisi",
            "sideEffect": "Kızarıklık",
            "price": 14,
            "category": {
                "categoryId": 6,
                "categoryName": "Merhem"
            }
        }
    }
]
```

## Stock info with selected pharmacy
#### POST /stock/getStockInfo
POST Data:
```json
[
    {
        "medicineId":1,
        "barcodeNum":"8690570010008",
        "storeId":1
    },
{
        "medicineId":2,
        "barcodeNum":"8699512120027",
        "storeId":1
    }
]
```

Response : 
```json
[
    {
        "medicineId": 1,
        "barcodeNumber": "8690570010008",
        "name": "NUROFEN COLD FLU",
        "purpose": "Ateş düşürücü etkiye sahip bir ağrı kesici ilaç",
        "storeId": 1,
        "quantity": 999
    },
    {
        "medicineId": 2,
        "barcodeNumber": "8699512120027",
        "name": "K-MEXADER",
        "purpose": "Egzama, sedef hastalığı, alerji ve döküntü",
        "storeId": 1,
        "quantity": 998
    }
]
```
## Set as "Sold" medicines that have been sold
#### GET /treatment/setSold/{prescriptionNumber}
Response: ``` Success ```

## Decrease stock quantity
#### Post /stock/decreaseStock
POST Data:
```json
[
    {
        "medicineId":6,
        "storeId":1,
        "amount":1
    },
    {
        "medicineId":7,
        "storeId":1,
        "amount":1
    }
]
```
Response: ``` Success ```

## Query medicine from barcode number
#### GET /medicine/getByBarcode/{barcodeNum}
Response: 
```json
{
    "medicineId": 7,
    "barcodeNum": "8699717010093",
    "name": "PAROL 500 MG",
    "purpose": "Ağrı kesici",
    "sideEffect": "Bulantı, kusma, ishal",
    "price": 10,
    "category": {
        "categoryId": 1,
        "categoryName": "Tablet"
    }
}
```

## Adding new medicine or update
#### POST /medicine/save
POST Data:
```json
{
    "medicineId": 7,
    "barcodeNum": "8699717010093",
    "name": "PAROL 500 MG Updated",
    "purpose": "Ağrı kesici",
    "sideEffect": "Bulantı, kusma, ishal",
    "price": 10,
    "category": {
        "categoryId": 1,
        "categoryName": "Tablet"
    }
}
```
Response: ``` Success ```
* If medicine is not exist in database then adds new one 

## Query the medicine stock in the all pharmacy from barcode number
#### GET /stock/getMedicinesStock/{barcodeNum}
Response
```json
[
    {
        "medicineId": 4,
        "barcodeNumber": "8699536510019",
        "name": "MAJEZIK",
        "purpose": "Kas ve kemiklerde oluşan ağrıların giderilmesi",
        "storeId": 1,
        "quantity": 1000
    },
    {
        "medicineId": 4,
        "barcodeNumber": "8699536510019",
        "name": "MAJEZIK",
        "purpose": "Kas ve kemiklerde oluşan ağrıların giderilmesi",
        "storeId": 2,
        "quantity": 750
    }
]
```

## Adding new medicine stock or update medicine stock
#### POST /stock/addStock
POST Data : 
```json
{
    "storeId":1,
    "quantity":750,
    "medicine":{
        "medicineId":8
    }
}
```
* If medicine is not exist in database then can not add or update stock. 


