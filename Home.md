
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rainbow Roots Creations</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background: linear-gradient(90deg, #d69999, #d6a585, #d6d699, #99d699, #99b3d6, #a599d6);
            color: white;
            text-align: center;
        }
        header {
            background: linear-gradient(90deg, #cc3366, #cc6633, #cccc33, #33cc66, #3399cc, #6633cc);
            color: white;
            text-align: center;
            padding: 1rem;
        }
        .container {
            width: 80%;
            margin: auto;
            padding: 20px;
            background: linear-gradient(90deg, #cc3366, #cc6633, #cccc33, #33cc66, #3399cc, #6633cc);
            border-radius: 10px;
        }
        .products {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            justify-content: center;
            align-items: center;
        }
        .product {
            border: 1px solid white;
            padding: 15px;
            background: rgba(255, 255, 255, 0.3);
            border-radius: 10px;
        }
        .contact, .about {
            margin-top: 20px;
            padding: 20px;
            border: 1px solid white;
            background: linear-gradient(90deg, #cc3366, #cc6633, #cccc33, #33cc66, #3399cc, #6633cc);
            border-radius: 10px;
        }
        .cart {
            margin-top: 20px;
            padding: 20px;
            background: rgba(255, 255, 255, 0.3);
            border-radius: 10px;
            text-align: left;
            color: black;
        }
        .cart ul {
            list-style: none;
            padding: 0;
        }
        .cart li {
            padding: 5px 0;
        }
        button {
            background-color: #ffcc00;
            border: none;
            padding: 10px;
            cursor: pointer;
            border-radius: 5px;
            font-weight: bold;
        }
    </style>
    <script>
        let cart = [];
        function addToCart(item) {
            cart.push(item);
            updateCart();
        }
        function updateCart() {
            let cartList = document.getElementById("cart-items");
            cartList.innerHTML = "";
            cart.forEach((item, index) => {
                let li = document.createElement("li");
                li.textContent = item;
                cartList.appendChild(li);
            });
        }
        function checkout() {
            if (cart.length === 0) {
                alert("Your cart is empty! Add items before checking out.");
            } else {
                alert("Proceeding to checkout with: " + cart.join(", "));
            }
        }
    </script>
</head>
<body>
    <header>
        <h1>Rainbow Roots Creations</h1>
        <p>Personalized Photo Tumblers and Mugs</p>
    </header>
    
    <div class="container">
        <h2>Our Products</h2>
        <div class="products">
            <div class="product">
                <h3>RBRC-2025 Personalized Logo Tumbler - $20</h3>
                <p>[Placeholder for product image]</p>
                <p>[Placeholder for product description]</p>
                <button onclick="addToCart('RBRC-2025 Personalized Logo Tumbler - $20')">Add to Cart</button>
            </div>
            <div class="product">
                <h3>RBRC-2026 Personalized Business Tumbler - $25</h3>
                <p>[Placeholder for product image]</p>
                <p>[Placeholder for product description]</p>
                <button onclick="addToCart('RBRC-2026 Personalized Business Tumbler - $25')">Add to Cart</button>
            </div>
            <div class="product">
                <h3>RBRC-2027 Full Image Tumbler (with pictures & words) - $35</h3>
                <p>[Placeholder for product image]</p>
                <p>[Placeholder for product description]</p>
                <button onclick="addToCart('RBRC-2027 Full Image Tumbler - $35')">Add to Cart</button>
            </div>
            <div class="product">
                <h3>RBRC-2028 Personalized Tumbler with Extras - $40</h3>
                <p>[Placeholder for product image]</p>
                <p>[Placeholder for product description]</p>
                <button onclick="addToCart('RBRC-2028 Personalized Tumbler with Extras - $40')">Add to Cart</button>
            </div>
        </div>
    </div>
    
    <div class="container cart">
        <h2>Shopping Cart</h2>
        <ul id="cart-items"></ul>
        <button onclick="checkout()">Checkout</button>
    </div>
    
    <div class="container contact">
        <h2>Contact Us</h2>
        <p>[Placeholder for contact details]</p>
    </div>
    
    <div class="container about">
        <h2>About Us</h2>
        <p>[Placeholder for about us section]</p>
    </div>
</body>
</html>
