# Dokumentasi API dan contoh

### 0.  List Sekolah

#### HTTP Request
```json
GET http://172.18.133.137:81/WS-Edu/api/get-school
```
#### Result

| Parameters    |  Description  |
| ------------- |:--------------|
|response_code| Kode response|
|description| descripsi dari kode response |
|data| isi dari seluruh sekolah yang terdaftar |

#### Example

**Response**
```json
{
    "response_code": "00",
    "description": "Sukses",
    "data": [
        {
            "school_id": "0001",
            "school_name": "school0001"
        },
        {
            "school_id": "0002",
            "school_name": "school0002"
        },
        {
            "school_id": "9999",
            "school_name": "schoolgateway"
        }
    ]
}
```

***


### 1.  Login

#### HTTP Request
```json
POST http://172.18.133.137:81/WS-Edu/api/login
```
#### Parameters

| Parameters    |               | Description  |
| ------------- |:-------------:| -------------|
| school_id   | required	||
| username         | required      ||
| password         | required      ||

#### Result

| Parameters    |  Description  |
| ------------- |:--------------|
|response_code| Kode response|
|description| descripsi dari kode response |
|data| value yang akan disimpan ketika ingin melakukan action sebagai middleware masing-masing user|

#### Example
**Request**

* body
```json
{
    "school_id":"0001",
    "username":"student01",
    "password":"P@ssw0rd"
}
```

**Response**
```json
{
    "response_code": "00",
    "description": "Login sukses",
    "data": {
        "username": "student01",
        "password": "50644845050433f077a3c8c620fc0f78797d032e2e1e3c9b7ec9a5431fa1dce6aa8f565df9c44d4001f2d697918cabf40bbe8ea1e75d3d0183068fa1d953f5aa",
        "user_type_id": 3,
        "school_id": "0001"
    }
}
```

***

### 2.  Profile

| `user_type_id`|Prefix         |
| ------------- |:-------------:|
| 3             | `/student`	|
| 4             | `/parent`       |

```json
GET http://172.18.133.137:81/WS-Edu/api/<prefix>/profile
```
#### Parameters
* headers

| Parameters    |               | Description  |
| ------------- |:-------------:| -------------|
| school_id   | required	||
| username         | required      ||
| password         | required      |password ini adalah hasil enkripsi dari nilai pengembalian login|
| user_type_id         | required      ||

#### Result

| Parameters    |  Description  |
| ------------- |:--------------|
|response_code| Kode response|
|description| deskripsi dari kode response |
|data| |

#### Example
**Request**

* headers
```json
username:student01
password:50644845050433f077a3c8c620fc0f78797d032e2e1e3c9b7ec9a5431fa1dce6aa8f565df9c44d4001f2d697918cabf40bbe8ea1e75d3d0183068fa1d953f5aa
user_type_id:3
school_id:0001
```

**Response**
```json
{
    "response_code": "00",
    "description": "sukses",
    "data": {
        "studentID": 1,
        "name": "student01",
        "dob": null,
        "sex": "Male",
        "religion": "",
        "email": "",
        "phone": "",
        "address": "",
        "classesID": 1,
        "sectionID": 1,
        "roll": 10001,
        "bloodgroup": "0",
        "country": "0",
        "registerNO": "10001",
        "state": "",
        "library": 0,
        "hostel": 0,
        "transport": 0,
        "photo": "default.png",
        "parentID": 2,
        "createschoolyearID": 1,
        "schoolyearID": 1,
        "username": "student01",
        "password": "50644845050433f077a3c8c620fc0f78797d032e2e1e3c9b7ec9a5431fa1dce6aa8f565df9c44d4001f2d697918cabf40bbe8ea1e75d3d0183068fa1d953f5aa",
        "usertypeID": 3,
        "create_date": "2018-08-21 11:26:39",
        "modify_date": "2018-08-23 09:47:45",
        "create_userID": 1,
        "create_username": "administrator",
        "create_usertype": "Admin",
        "active": 1
    }
}
```
