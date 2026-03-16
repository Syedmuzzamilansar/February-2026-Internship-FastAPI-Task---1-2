#  FastAPI Assignments — Day 1 & Day 2
### Innomatics Research Labs | Data Science Internship | February 2026

---

## 📌 Overview

This repository contains FastAPI assignment solutions for Day 1 and Day 2 as part of the Innomatics Research Labs Data Science Internship. The assignments build a complete **E-commerce Product API** with GET, POST, and PATCH endpoints.

---

## 📂 Repository Structure
```
IN226060702_FASTAPI
└── ASSIGNMENT 2
    ├── main.py
    ├── Q1_Output.png
    ├── Q1_Output2.png
    ├── Q2_Output.png
    ├── Q2_Output2.png
    ├── Q3_Output.png
    ├── Q4_Output.png
    ├── Q5_Output.png
    ├── QBonus_Output1.png
    ├── QBonus_Output2.png
    ├── QBonus_Output3.png
    └── QBonus_Output4.png
```

---

## 🧩 Endpoints Built

### ✅ Q1 — Filter Products by Min/Max Price
- Endpoint: `GET /products/filter?min_price=&max_price=`
- Filters products by price range

### ✅ Q2 — Get Product Price Only
- Endpoint: `GET /products/{product_id}/price`
- Returns only name and price
- Returns error if product not found

### ✅ Q3 — Customer Feedback
- Endpoint: `POST /feedback`
- Validates rating (1–5), name, product_id
- Comment is optional

### ✅ Q4 — Product Summary Dashboard
- Endpoint: `GET /products/summary`
- Returns total, in-stock, out-of-stock, most expensive, cheapest, categories

### ✅ Q5 — Bulk Order
- Endpoint: `POST /orders/bulk`
- Validates company, email, items
- Returns confirmed and failed items with grand total

### ⭐ Bonus — Order Status Tracker
- `POST /orders` → creates order with status: pending
- `GET /orders/{order_id}` → view order
- `PATCH /orders/{order_id}/confirm` → confirms order

---

## 🚀 How to Run

**Install dependencies:**
```
pip install fastapi uvicorn
```

**Run the server:**
```
uvicorn main:app --reload
```

**Test in Swagger UI:**
```
http://127.0.0.1:8000/docs
```

---

## 🛠️ Tools & Technologies

- **Language:** Python 3
- **Framework:** FastAPI
- **Validation:** Pydantic
- **Server:** Uvicorn
- **Testing:** Swagger UI

---

## 👨‍💻 Author

**Syed Muzammil Ansar**
- 🎓 Computer Science Student
- 💼 Data Science Intern — Innomatics Research Labs
- 🔗 [LinkedIn](https://www.linkedin.com/in/syed-muzammil-ansar-0095022a7)

---

> *This project was completed as part of the Innomatics Research Labs Data Science Internship Program — February 2026.*
