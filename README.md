<html>
<head>
    <meta charset="UTF-8">
    <title>Product Page | Stronger With You</title>

    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f9f9f9;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }

        .card {
            background: #fff;
            border: 1px solid #ddd;
            display: flex;
            width: 750px;
            padding: 20px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        .product-image img {
            width: 320px;
            height: auto;
        }

        .content {
            padding-left: 40px;
            color: #333;
        }

        h1 { margin-bottom: 5px; color: #1a1a1a; }
        h3 { color: #888; font-weight: normal; margin-top: 0; }

        .price {
            font-size: 28px;
            font-weight: bold;
            color: #222;
            margin: 20px 0;
        }

        ul {
            padding-left: 20px;
            font-size: 14px;
            line-height: 1.6;
        }

        .btn {
            background-color: #000;
            color: white;
            padding: 15px 30px;
            border: none;
            cursor: pointer;
            width: 100%;
            font-size: 16px;
            margin-top: 15px;
        }

        .btn:hover {
            background-color: #333;
        }
    </style>
</head>

<body>

    <div class="card">
        <div class="product-image">
            <img src="perfume.jpeg" alt="Armani Perfume">
        </div>

        <div class="content">
            <h3>EMPORIO ARMANI</h3>
            <h1>Stronger With You</h1>
            <p><i>Intensely – Eau De Parfum</i></p>

            <div class="price">₹7,500</div>

            <p><b>Product Highlights:</b></p>
            <ul>
                <li>Fragrance Family: Oriental Woody</li>
                <li>Top Notes: Pink Pepper, Juniper</li>
                <li>Heart Notes: Lavender, Sage, Cinnamon</li>
                <li>Size: 100ml / 3.4 FL. OZ.</li>
            </ul>

            <button class="btn" onclick="addToCart()">ADD TO SHOPPING BAG</button>
        </div>
    </div>

    <script>
        function addToCart() {
            alert("Success! Stronger With You has been added to your cart.");
        }
    </script>

</body>
</html>
