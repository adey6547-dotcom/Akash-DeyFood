<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FlavorLink | Premium Recipe Store</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
    <style>
        :root {
            --primary: #e67e22;
            --dark: #2c3e50;
            --light: #ecf0f1;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            background-color: #f9f9f9;
            color: var(--dark);
        }

        header {
            background: var(--dark);
            color: white;
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .recipe-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            padding: 2rem 5%;
        }

        .card {
            background: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }

        .card:hover { transform: translateY(-5px); }

        .card img {
            width: 100%;
            height: 180px;
            object-fit: cover;
        }

        .card-content { padding: 15px; }

        .price {
            color: var(--primary);
            font-weight: bold;
            font-size: 1.2rem;
        }

        button {
            background: var(--primary);
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            cursor: pointer;
            width: 100%;
            font-weight: bold;
        }

        /* Payment Modal */
        #payment-modal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.8);
            z-index: 2000;
            justify-content: center;
            align-items: center;
        }

        .modal-content {
            background: white;
            padding: 30px;
            border-radius: 15px;
            text-align: center;
            max-width: 400px;
        }

        #qrcode { margin: 20px auto; display: flex; justify-content: center; }

        .close-btn {
            margin-top: 15px;
            background: #95a5a6;
        }
    </style>
</head>
<body>

<header>
    <h1>🍲 FlavorLink</h1>
    <div>Premium UPI Recipe Store</div>
</header>

<div class="recipe-grid" id="recipe-container">
    </div>

<div id="payment-modal">
    <div class="modal-content">
        <h3 id="modal-title">Pay for Recipe</h3>
        <p>Scan the QR Code via any UPI App (GPay, PhonePe, Paytm)</p>
        <div id="qrcode"></div>
        <p class="price" id="modal-price"></p>
        <p>Recipient: <strong>adey6547@axl</strong></p>
        <button class="close-btn" onclick="closeModal()">Cancel Payment</button>
    </div>
</div>

<script>
    const upiId = "adey6547@axl";
    const recipes = [
        { id: 1, name: "Butter Chicken", price: 149, img: "https://images.unsplash.com/photo-1603894584115-f73f2ec0b2ad?auto=format&fit=crop&w=300" },
        { id: 2, name: "Paneer Tikka", price: 120, img: "https://images.unsplash.com/photo-1567184109191-3783bcca0c12?auto=format&fit=crop&w=300" },
        { id: 3, name: "Hyderabadi Biryani", price: 199, img: "https://images.unsplash.com/photo-1563379091339-03b21bc4a4f8?auto=format&fit=crop&w=300" },
        { id: 4, name: "Masala Dosa", price: 80, img: "https://images.unsplash.com/photo-1589301760014-d929f3979dbc?auto=format&fit=crop&w=300" },
        { id: 5, name: "Dal Makhani", price: 110, img: "https://images.unsplash.com/photo-1546833998-877b37c2e5c6?auto=format&fit=crop&w=300" },
        { id: 6, name: "Chole Bhature", price: 99, img: "https://images.unsplash.com/photo-1626132646529-5003348aba11?auto=format&fit=crop&w=300" },
        { id: 7, name: "Palak Paneer", price: 130, img: "https://images.unsplash.com/photo-1601050690597-df056fb47795?auto=format&fit=crop&w=300" },
        { id: 8, name: "Rogan Josh", price: 250, img: "https://images.unsplash.com/photo-1585937421612-70a008356fbe?auto=format&fit=crop&w=300" },
        { id: 9, name: "Pav Bhaji", price: 85, img: "https://images.unsplash.com/photo-1606491956689-2ea866880c84?auto=format&fit=crop&w=300" },
        { id: 10, name: "Malai Kofta", price: 160, img: "https://images.unsplash.com/photo-1626777553730-b89950373e9e?auto=format&fit=crop&w=300" },
        { id: 11, name: "Fish Moilee", price: 220, img: "https://images.unsplash.com/photo-1615141982883-c7ad0e69fd62?auto=format&fit=crop&w=300" },
        { id: 12, name: "Aloo Gobi", price: 75, img: "https://images.unsplash.com/photo-1631452180519-c014fe946bc7?auto=format&fit=crop&w=300" },
        { id: 13, name: "Mutton Korma", price: 280, img: "https://images.unsplash.com/photo-1545247181-516773cae754?auto=format&fit=crop&w=300" },
        { id: 14, name: "Dhokla", price: 50, img: "https://images.unsplash.com/photo-1626074353765-517a681e40be?auto=format&fit=crop&w=300" },
        { id: 15, name: "Vada Pav", price: 40, img: "https://images.unsplash.com/photo-1606491956391-70868b5d0f47?auto=format&fit=crop&w=300" },
        { id: 16, name: "Chicken 65", price: 175, img: "https://images.unsplash.com/photo-1610057099443-fde8c4d50f91?auto=format&fit=crop&w=300" },
        { id: 17, name: "Baingan Bharta", price: 90, img: "https://images.unsplash.com/photo-1516714435131-44d6b64dc6a2?auto=format&fit=crop&w=300" },
        { id: 18, name: "Gajar Ka Halwa", price: 120, img: "https://images.unsplash.com/photo-1589113182023-704e6043bc56?auto=format&fit=crop&w=300" },
        { id: 19, name: "Samosa Chat", price: 65, img: "https://images.unsplash.com/photo-1601050690294-38706c4b281b?auto=format&fit=crop&w=300" },
        { id: 20, name: "Lassi", price: 45, img: "https://images.unsplash.com/photo-1571115177098-24ec42ed204d?auto=format&fit=crop&w=300" },
        { id: 21, name: "Prawn Curry", price: 300, img: "https://images.unsplash.com/photo-1559847844-5315695dadae?auto=format&fit=crop&w=300" },
        { id: 22, name: "Tandoori Chicken", price: 240, img: "https://images.unsplash.com/photo-1599487488170-d11ec9c172f0?auto=format&fit=crop&w=300" },
        { id: 23, name: "Gulab Jamun", price: 80, img: "https://images.unsplash.com/photo-1589113182023-704e6043bc56?auto=format&fit=crop&w=300" },
        { id: 24, name: "Rajma Chawal", price: 95, img: "https://images.unsplash.com/photo-1585238342024-78d387f4a707?auto=format&fit=crop&w=300" },
        { id: 25, name: "Kulfi", price: 60, img: "https://images.unsplash.com/photo-1505394033343-4312c33957e8?auto=format&fit=crop&w=300" }
    ];

    const container = document.getElementById('recipe-container');
    const modal = document.getElementById('payment-modal');
    const qrDiv = document.getElementById('qrcode');

    // Display Recipes
    recipes.forEach(recipe => {
        container.innerHTML += `
            <div class="card">
                <img src="${recipe.img}" alt="${recipe.name}">
                <div class="card-content">
                    <h3>${recipe.name}</h3>
                    <p class="price">₹${recipe.price}</p>
                    <button onclick="initiatePayment('${recipe.name}', ${recipe.price})">Buy Recipe</button>
                </div>
            </div>
        `;
    });

    function initiatePayment(name, price) {
        document.getElementById('modal-title').innerText = "Unlocking: " + name;
        document.getElementById('modal-price').innerText = "Amount: ₹" + price;
        
        // Clear previous QR
        qrDiv.innerHTML = "";
        
        // UPI Deep Link Format: upi://pay?pa=VPA&pn=NAME&am=AMOUNT&cu=CURRENCY
        const upiLink = `upi://pay?pa=${upiId}&pn=RecipeStore&am=${price}&cu=INR`;
        
        new QRCode(qrDiv, {
            text: upiLink,
            width: 200,
            height: 200
        });

        modal.style.display = "flex";
    }

    function closeModal() {
        modal.style.display = "none";
    }
</script>

</body>
</html>
