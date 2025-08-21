# 💳 ChaithanyaPayAPI – Complete Payment API Demo  

<p align="center">
  <img src="https://img.shields.io/badge/Project%20Type-Frontend%20Demo-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Tech-HTML%2C%20CSS%2C%20JavaScript-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Educational%20Demo-success?style=for-the-badge" />
</p>

<p align="center">
  <img src="https://media.giphy.com/media/QBd2kLB5qDmysEXre9/giphy.gif" width="400" />
</p>

---

## 🚀 About the Project
**ChaithanyaPayAPI** is a **frontend-only simulation** of a modern Payment API platform.  
It looks and behaves like Stripe/PayPal APIs – users can "process" payments, refunds, and subscriptions – but it is **100% mock/demo** (no real money).  

✅ Perfect for **learning API workflows**, **showcasing UI design**, and **portfolio projects**.  

---

## ✨ Features
- 🔒 **Secure Transactions (Demo)** – Fake encrypted payments  
- 🌍 **Global Payments** – Multi-currency options (USD, EUR, GBP, JPY)  
- 🔁 **Subscriptions** – Simulated recurring billing  
- 👨‍💻 **Developer Friendly** – Clear UI + Fake JSON responses  
- 🌙 **Dark/Light Mode Toggle** – Switch themes easily  
- 📑 **Tabbed Demo Section** – Payments / Refunds / Subscriptions  

---

## 🎥 Demo Preview
<p align="center">
  <img src="https://media.giphy.com/media/xT0xezQGU5xCDJuCPe/giphy.gif" width="700" />
</p>

🔗 **Live Demo** → [ChaithanyaPayAPI on GitHub Pages](https://THEDACV.github.io/ChaithanyaPayAPI/)  

---

## 🛠️ Tech Stack
- **Frontend:** HTML, CSS, JavaScript  
- **Icons:** [Font Awesome](https://fontawesome.com/)  
- **Animations:** CSS Transitions  

---

## ⚡ How It Works
1. Fill payment/refund/subscription form.  
2. Click **Process** → JavaScript **creates fake API JSON response**.  
3. Response is displayed as if it came from a real server.  

💡 Example **Payment Response**:
```json
{
  "id": "py_1Gsz7X2eZvKYlo2CkZ5ZbZ",
  "object": "payment",
  "amount": 1999,
  "currency": "usd",
  "status": "succeeded",
  "description": "Payment for order #12345"
}
