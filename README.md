# Manual Testing API Reqres

Repository ini berisi koleksi API testing menggunakan **Reqres API**. Testing dilakukan dengan **Postman** dan hasil report dijalankan menggunakan **Newman**.

---

## 📌 Daftar Endpoint yang Diuji
Berikut adalah endpoint yang terdapat pada collection **Rifqi - Batch10**:

1. **GET User**  
   - `GET https://reqres.in/api/users/2`  
   - Expected: Status 200  

2. **GET User Negative**  
   - `GET https://reqres.in/api/users/26`  
   - Expected: Status 404  

3. **GET List Users**  
   - `GET https://reqres.in/api/users?page=2`  
   - Expected: Status 200  

4. **POST Create User**  
   - `POST https://reqres.in/api/users`  
   - Body:  
     ```json
     {
       "name": "rifqi abdillah",
       "job": "leader"
     }
     ```
   - Expected: Status 201  

5. **PATCH Update User**  
   - `PATCH https://reqres.in/api/users/2`  
   - Body:  
     ```json
     {
       "name": "martin",
       "job": "zion resident"
     }
     ```
   - Expected: Status 200  

6. **DELETE User**  
   - `DELETE https://reqres.in/api/users/2`  
   - Expected: Status 204  

7. **Register User**  
   - `POST https://reqres.in/api/register`  
   - Body:  
     ```json
     {
       "email": "eve.holt@reqres.in",
       "password": "pistol"
     }
     ```
   - Expected: Status 200  

8. **Register User Negative**  
   - `POST https://reqres.in/api/register`  
   - Body tanpa password  
   - Expected: Status 400  

9. **Login User**  
   - `POST https://reqres.in/api/login`  
   - Body:  
     ```json
     {
       "email": "eve.holt@reqres.in",
       "password": "cityslicka"
     }
     ```
   - Expected: Status 200  

10. **Login User Negative**  
    - `POST https://reqres.in/api/register` (salah endpoint)  
    - Body salah password  
    - Expected: Status 400  

---

## 🚀 Menjalankan Testing

### 1. Import Collection ke Postman
- Buka Postman → **Import** → pilih file: `Rifqi - Batch10.postman_collection.json`
- Jalankan request satu per satu untuk **manual testing**

### 2. Menjalankan dengan Newman
Pastikan sudah install **Newman**:
```bash
npm install -g newman
```

Jalankan collection:
```bash
newman run "Rifqi - Batch10.postman_collection.json"
```

### 3. Menyimpan Report
- **CLI Report (default):**
  ```bash
  newman run "Rifqi - Batch10.postman_collection.json"
  ```

- **HTML Report:**
  Install reporter:
  ```bash
  npm install -g newman-reporter-htmlextra
  ```
  Jalankan dengan:
  ```bash
  newman run "Rifqi - Batch10.postman_collection.json" -r htmlextra
  ```

Report akan tersimpan dalam folder `newman/`.

---
✍️ Dibuat oleh **Rifqi** 
