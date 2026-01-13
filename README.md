<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LuxStay Hotels | Luxury Accommodations</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* Reset and Base Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary: #2c3e50;
            --secondary: #3498db;
            --accent: #e74c3c;
            --light: #ecf0f1;
            --dark: #2c3e50;
            --success: #2ecc71;
            --gold: #f1c40f;
            --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            
            /* Dark mode variables - initially same as light */
            --bg-primary: #f9f9f9;
            --bg-secondary: #ffffff;
            --text-primary: #333;
            --text-secondary: #777;
            --card-bg: #ffffff;
            --border-color: #eee;
            --overlay: rgba(0, 0, 0, 0.7);
        }

        .dark-mode {
            --bg-primary: #0a0a0f;
            --bg-secondary: #121218;
            --text-primary: #f0f0f0;
            --text-secondary: #b0b0c0;
            --card-bg: #1a1a24;
            --border-color: #2a2a3a;
            --overlay: rgba(0, 0, 0, 0.85);
            --primary: #3a506b;
            --dark: #1a1a24;
            --shadow: 0 4px 6px rgba(0, 0, 0, 0.3);
        }

        body {
            background-color: var(--bg-primary);
            color: var(--text-primary);
            line-height: 1.6;
            transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }

        /* Header Styles */
        header {
            background-color: var(--bg-secondary);
            box-shadow: var(--shadow);
            position: sticky;
            top: 0;
            z-index: 100;
            transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
        }

        .logo {
            font-size: 24px;
            font-weight: 700;
            color: var(--primary);
            text-decoration: none;
        }

        .logo span {
            color: var(--secondary);
        }

        /* Dark Mode Toggle - Enhanced */
        .dark-mode-toggle {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-right: 20px;
        }

        .toggle-container {
            position: relative;
            width: 60px;
            height: 30px;
        }

        .toggle-checkbox {
            opacity: 0;
            width: 0;
            height: 0;
        }

        .toggle-slider {
            position: absolute;
            cursor: pointer;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            transition: .4s;
            border-radius: 34px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
        }

        .toggle-slider:before {
            position: absolute;
            content: "";
            height: 22px;
            width: 22px;
            left: 4px;
            bottom: 4px;
            background: linear-gradient(135deg, #fdfcfb 0%, #e2d1c3 100%);
            transition: .4s;
            border-radius: 50%;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2);
        }

        .toggle-checkbox:checked + .toggle-slider {
            background: linear-gradient(135deg, #141e30 0%, #243b55 100%);
        }

        .toggle-checkbox:checked + .toggle-slider:before {
            transform: translateX(30px);
            background: linear-gradient(135deg, #f9d423 0%, #ff4e50 100%);
        }

        .toggle-icons {
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            width: 100%;
            display: flex;
            justify-content: space-between;
            padding: 0 8px;
            pointer-events: none;
        }

        .toggle-icons i {
            font-size: 12px;
            color: white;
        }

        .nav-links {
            display: flex;
            list-style: none;
        }

        .nav-links li {
            margin-left: 25px;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text-primary);
            font-weight: 500;
            transition: color 0.3s, transform 0.3s;
            position: relative;
            padding: 5px 0;
        }

        .nav-links a:after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 0;
            height: 2px;
            background: linear-gradient(to right, var(--secondary), var(--gold));
            transition: width 0.3s;
        }

        .nav-links a:hover:after {
            width: 100%;
        }

        .nav-links a:hover {
            color: var(--secondary);
            transform: translateY(-2px);
        }

        .nav-links a.active {
            color: var(--secondary);
            font-weight: 600;
        }

        .nav-links a.active:after {
            width: 100%;
        }

        .auth-buttons {
            display: flex;
            gap: 10px;
        }

        .btn {
            padding: 8px 20px;
            border-radius: 4px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            border: none;
            position: relative;
            overflow: hidden;
        }

        .btn:before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 0;
            height: 0;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.1);
            transform: translate(-50%, -50%);
            transition: width 0.6s, height 0.6s;
        }

        .btn:hover:before {
            width: 300px;
            height: 300px;
        }

        .btn-outline {
            background: transparent;
            border: 2px solid var(--secondary);
            color: var(--secondary);
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--secondary), #2980b9);
            color: white;
            box-shadow: 0 4px 15px rgba(52, 152, 219, 0.3);
        }

        .btn-outline:hover {
            background: var(--secondary);
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(52, 152, 219, 0.4);
        }

        .btn-primary:hover {
            background: linear-gradient(135deg, #2980b9, #21618c);
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(52, 152, 219, 0.4);
        }

        .mobile-menu {
            display: none;
            font-size: 24px;
            cursor: pointer;
            background: linear-gradient(135deg, var(--secondary), #2980b9);
            color: white;
            width: 45px;
            height: 45px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Hero Section - Enhanced with Dark Mode */
        .hero {
            background: linear-gradient(var(--overlay), var(--overlay)), 
                        url('https://images.unsplash.com/photo-1566073771259-6a8506099945?ixlib=rb-1.2.1&auto=format&fit=crop&w=1950&q=80');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            color: white;
            padding: 120px 0;
            text-align: center;
            min-height: 100vh;
            display: flex;
            align-items: center;
            position: relative;
            overflow: hidden;
        }

        .hero:before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: radial-gradient(circle at 20% 50%, rgba(52, 152, 219, 0.1) 0%, transparent 50%),
                        radial-gradient(circle at 80% 20%, rgba(241, 196, 15, 0.1) 0%, transparent 50%);
        }

        .hero-content {
            max-width: 800px;
            margin: 0 auto;
            animation: fadeIn 1.5s ease-in-out;
            position: relative;
            z-index: 2;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        .hero h1 {
            font-size: 56px;
            margin-bottom: 20px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
            font-weight: 300;
            letter-spacing: 2px;
            animation: float 6s ease-in-out infinite;
        }

        .hero h1 span {
            font-weight: 700;
            color: var(--gold);
            background: linear-gradient(45deg, var(--gold), #ffd700);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero p {
            font-size: 22px;
            max-width: 700px;
            margin: 0 auto 40px;
            line-height: 1.8;
            font-weight: 300;
            text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.5);
        }

        .search-box {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 30px;
            max-width: 900px;
            margin: 40px auto 0;
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.3);
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 20px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            animation: slideUp 1s ease-out;
        }

        @keyframes slideUp {
            from { opacity: 0; transform: translateY(50px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .search-input {
            padding: 15px;
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.3);
            border-radius: 10px;
            font-size: 16px;
            transition: all 0.3s;
            color: white;
            backdrop-filter: blur(5px);
        }

        .search-input::placeholder {
            color: rgba(255, 255, 255, 0.7);
        }

        .search-input:focus {
            outline: none;
            border-color: var(--gold);
            box-shadow: 0 0 0 3px rgba(241, 196, 15, 0.2);
            background: rgba(255, 255, 255, 0.15);
        }

        .search-btn {
            background: linear-gradient(135deg, var(--gold), #ffd700);
            color: #2c3e50;
            border: none;
            border-radius: 10px;
            padding: 15px 30px;
            font-size: 18px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            letter-spacing: 1px;
            text-transform: uppercase;
        }

        .search-btn:hover {
            background: linear-gradient(135deg, #ffd700, #ffcc00);
            transform: translateY(-2px);
            box-shadow: 0 7px 15px rgba(0, 0, 0, 0.3);
        }

        /* Luxury Badge */
        .luxury-badge {
            display: inline-block;
            background: linear-gradient(135deg, var(--gold), #d4af37);
            color: var(--dark);
            padding: 8px 20px;
            border-radius: 30px;
            font-size: 14px;
            font-weight: 600;
            margin-bottom: 20px;
            letter-spacing: 2px;
            text-transform: uppercase;
            animation: pulse 2s infinite, glow 2s ease-in-out infinite alternate;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        @keyframes glow {
            from { box-shadow: 0 0 10px rgba(241, 196, 15, 0.5); }
            to { box-shadow: 0 0 20px rgba(241, 196, 15, 0.8); }
        }

        /* Section Styles */
        section {
            padding: 100px 0;
            transition: background-color 0.5s ease;
        }

        .section-title {
            text-align: center;
            margin-bottom: 70px;
        }

        .section-title h2 {
            font-size: 42px;
            color: var(--text-primary);
            margin-bottom: 20px;
            position: relative;
            display: inline-block;
        }

        .section-title h2::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 3px;
            background: linear-gradient(to right, var(--secondary), var(--gold));
        }

        .section-title p {
            color: var(--text-secondary);
            max-width: 700px;
            margin: 30px auto 0;
            font-size: 18px;
            line-height: 1.8;
        }

        /* Room Cards - Enhanced with Dark Mode */
        .rooms-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 40px;
        }

        .room-card {
            background: var(--card-bg);
            border-radius: 20px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            border: 1px solid var(--border-color);
        }

        .room-card:hover {
            transform: translateY(-15px) scale(1.02);
            box-shadow: 0 30px 60px rgba(0, 0, 0, 0.2);
            border-color: var(--secondary);
        }

        .room-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 5px;
            background: linear-gradient(to right, var(--secondary), var(--gold));
            z-index: 2;
        }

        .room-img {
            height: 250px;
            width: 100%;
            object-fit: cover;
            transition: transform 0.8s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .room-card:hover .room-img {
            transform: scale(1.1);
        }

        .room-info {
            padding: 25px;
        }

        .room-title {
            font-size: 22px;
            margin-bottom: 15px;
            color: var(--text-primary);
            font-weight: 600;
        }

        .room-features {
            display: flex;
            flex-wrap: wrap;
            margin-bottom: 20px;
            color: var(--text-secondary);
            gap: 15px;
        }

        .room-features span {
            display: flex;
            align-items: center;
            font-size: 14px;
        }

        .room-features i {
            margin-right: 8px;
            color: var(--secondary);
        }

        .room-price {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding-top: 20px;
            border-top: 1px solid var(--border-color);
        }

        .price {
            font-size: 28px;
            font-weight: 700;
            color: var(--secondary);
            text-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
        }

        .price span {
            font-size: 14px;
            color: var(--text-secondary);
            font-weight: normal;
        }

        /* Food Menu */
        .food-categories {
            display: flex;
            justify-content: center;
            margin-bottom: 40px;
            flex-wrap: wrap;
            gap: 15px;
        }

        .category-btn {
            padding: 12px 25px;
            background: var(--card-bg);
            border: 2px solid var(--border-color);
            border-radius: 30px;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            font-weight: 600;
            letter-spacing: 0.5px;
            color: var(--text-primary);
        }

        .category-btn:hover {
            border-color: var(--secondary);
            color: var(--secondary);
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(52, 152, 219, 0.2);
        }

        .category-btn.active {
            background: linear-gradient(135deg, var(--secondary), #2980b9);
            color: white;
            border-color: var(--secondary);
            box-shadow: 0 5px 20px rgba(52, 152, 219, 0.4);
            transform: translateY(-2px);
        }

        .food-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
            gap: 40px;
        }

        .food-card {
            background: var(--card-bg);
            border-radius: 20px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            border: 1px solid var(--border-color);
        }

        .food-card:hover {
            transform: translateY(-10px);
            border-color: var(--secondary);
        }

        .food-img {
            height: 220px;
            width: 100%;
            object-fit: cover;
            transition: transform 0.8s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .food-card:hover .food-img {
            transform: scale(1.1);
        }

        .food-info {
            padding: 25px;
        }

        .food-title {
            font-size: 20px;
            margin-bottom: 10px;
            color: var(--text-primary);
            font-weight: 600;
        }

        .food-desc {
            color: var(--text-secondary);
            margin-bottom: 20px;
            font-size: 15px;
            line-height: 1.6;
        }

        .food-price {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .food-price .price {
            font-size: 24px;
        }

        /* Testimonials */
        .testimonials {
            background: linear-gradient(135deg, var(--bg-secondary) 0%, var(--bg-primary) 100%);
            position: relative;
        }

        .testimonial-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 40px;
        }

        .testimonial-card {
            background: var(--card-bg);
            border-radius: 20px;
            padding: 35px;
            box-shadow: var(--shadow);
            position: relative;
            border: 1px solid var(--border-color);
            transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .testimonial-card:hover {
            transform: translateY(-5px);
            border-color: var(--secondary);
        }

        .testimonial-card::before {
            content: '"';
            position: absolute;
            top: 20px;
            left: 20px;
            font-size: 60px;
            color: var(--secondary);
            opacity: 0.2;
            font-family: serif;
        }

        .testimonial-text {
            font-style: italic;
            margin-bottom: 25px;
            color: var(--text-primary);
            font-size: 16px;
            line-height: 1.8;
        }

        .testimonial-author {
            display: flex;
            align-items: center;
        }

        .author-img {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            object-fit: cover;
            margin-right: 20px;
            border: 3px solid var(--secondary);
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
        }

        .author-info h4 {
            margin-bottom: 5px;
            color: var(--text-primary);
            font-weight: 600;
        }

        .author-info p {
            color: var(--text-secondary);
            font-size: 14px;
        }

        .rating {
            color: var(--gold);
            margin-top: 5px;
            font-size: 14px;
        }

        /* Amenities */
        .amenities-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 40px;
        }

        .amenity-card {
            text-align: center;
            padding: 40px 25px;
            background: var(--card-bg);
            border-radius: 20px;
            box-shadow: var(--shadow);
            transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
            border: 1px solid var(--border-color);
            position: relative;
            overflow: hidden;
        }

        .amenity-card:hover {
            transform: translateY(-10px) scale(1.02);
            border-color: var(--secondary);
        }

        .amenity-card:before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.05), transparent);
            transition: left 0.5s;
        }

        .amenity-card:hover:before {
            left: 100%;
        }

        .amenity-icon {
            font-size: 50px;
            color: var(--secondary);
            margin-bottom: 25px;
            transition: transform 0.3s;
        }

        .amenity-card:hover .amenity-icon {
            transform: scale(1.1);
        }

        .amenity-card h3 {
            margin-bottom: 15px;
            color: var(--text-primary);
            font-size: 20px;
        }

        .amenity-card p {
            color: var(--text-secondary);
            line-height: 1.6;
        }

        /* Contact */
        .contact-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
        }

        .contact-info {
            display: flex;
            flex-direction: column;
            gap: 30px;
        }

        .contact-item {
            display: flex;
            align-items: flex-start;
            gap: 20px;
            transition: transform 0.3s;
        }

        .contact-item:hover {
            transform: translateX(10px);
        }

        .contact-icon {
            font-size: 28px;
            color: var(--secondary);
            background: rgba(52, 152, 219, 0.1);
            width: 60px;
            height: 60px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
            transition: all 0.3s;
        }

        .contact-item:hover .contact-icon {
            background: var(--secondary);
            color: white;
            transform: rotate(15deg);
        }

        .contact-details h3 {
            margin-bottom: 10px;
            color: var(--text-primary);
            font-weight: 600;
        }

        .contact-form {
            background: var(--card-bg);
            border-radius: 20px;
            padding: 40px;
            box-shadow: var(--shadow);
            border: 1px solid var(--border-color);
        }

        .form-group {
            margin-bottom: 25px;
        }

        .form-group label {
            display: block;
            margin-bottom: 10px;
            font-weight: 600;
            color: var(--text-primary);
        }

        .form-control {
            width: 100%;
            padding: 15px;
            background: var(--bg-primary);
            border: 2px solid var(--border-color);
            border-radius: 10px;
            font-size: 16px;
            transition: all 0.3s;
            color: var(--text-primary);
        }

        .form-control:focus {
            outline: none;
            border-color: var(--secondary);
            box-shadow: 0 0 0 3px rgba(52, 152, 219, 0.2);
        }

        textarea.form-control {
            min-height: 150px;
            resize: vertical;
        }

        /* Footer */
        footer {
            background: linear-gradient(135deg, var(--primary) 0%, #1a252f 100%);
            color: white;
            padding: 80px 0 30px;
        }

        .dark-mode footer {
            background: linear-gradient(135deg, #0a0a0f 0%, #1a1a24 100%);
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 60px;
        }

        .footer-column h3 {
            font-size: 20px;
            margin-bottom: 25px;
            position: relative;
            padding-bottom: 15px;
            font-weight: 600;
        }

        .footer-column h3::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: 0;
            width: 50px;
            height: 3px;
            background: var(--secondary);
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 15px;
        }

        .footer-links a {
            color: #bbb;
            text-decoration: none;
            transition: all 0.3s;
            display: inline-block;
        }

        .footer-links a:hover {
            color: white;
            transform: translateX(10px);
        }

        .social-links {
            display: flex;
            gap: 15px;
            margin-top: 25px;
        }

        .social-links a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            color: white;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
        }

        .social-links a:before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
            transition: left 0.5s;
        }

        .social-links a:hover:before {
            left: 100%;
        }

        .social-links a:hover {
            background: var(--secondary);
            transform: translateY(-5px) rotate(5deg);
            box-shadow: 0 5px 15px rgba(52, 152, 219, 0.4);
        }

        .copyright {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: #bbb;
            font-size: 15px;
        }

        /* Page Styles */
        .page {
            display: none;
        }

        .page.active {
            display: block;
        }

        /* Booking Form */
        .booking-form {
            background: var(--card-bg);
            border-radius: 20px;
            padding: 40px;
            box-shadow: var(--shadow);
            max-width: 900px;
            margin: 0 auto;
            border: 1px solid var(--border-color);
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        /* Room Details */
        .room-details {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            margin-bottom: 50px;
        }

        .room-gallery {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }

        .gallery-main {
            grid-column: 1 / -1;
        }

        .gallery-main img {
            width: 100%;
            height: 400px;
            object-fit: cover;
            border-radius: 20px;
            box-shadow: var(--shadow);
            transition: transform 0.3s;
        }

        .gallery-main img:hover {
            transform: scale(1.02);
        }

        .gallery-thumb img {
            width: 100%;
            height: 150px;
            object-fit: cover;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            border: 3px solid transparent;
        }

        .gallery-thumb img:hover {
            border-color: var(--secondary);
            transform: scale(1.05);
        }

        .room-info-details h1 {
            font-size: 40px;
            margin-bottom: 20px;
            color: var(--text-primary);
            font-weight: 600;
        }

        .room-info-details .price {
            font-size: 36px;
            margin-bottom: 30px;
        }

        .room-features-list {
            list-style: none;
            margin: 30px 0;
        }

        .room-features-list li {
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            font-size: 16px;
            color: var(--text-primary);
        }

        .room-features-list li::before {
            content: '✓';
            color: var(--success);
            margin-right: 15px;
            font-weight: bold;
            font-size: 20px;
        }

        /* Floating Particles Background (Dark Mode Only) */
        .particles {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
            opacity: 0;
            transition: opacity 0.5s;
        }

        .dark-mode .particles {
            opacity: 1;
        }

        .particle {
            position: absolute;
            background: linear-gradient(45deg, var(--secondary), var(--gold));
            border-radius: 50%;
            animation: floatParticle 15s infinite linear;
        }

        @keyframes floatParticle {
            0% {
                transform: translateY(100vh) rotate(0deg);
                opacity: 0;
            }
            10% {
                opacity: 0.5;
            }
            90% {
                opacity: 0.5;
            }
            100% {
                transform: translateY(-100px) rotate(360deg);
                opacity: 0;
            }
        }

        /* Responsive Design */
        @media (max-width: 992px) {
            .hero h1 {
                font-size: 46px;
            }
            
            .hero p {
                font-size: 20px;
            }
            
            .search-box {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 768px) {
            .navbar {
                flex-direction: column;
                padding: 20px 0;
            }

            .nav-links {
                margin: 25px 0;
                flex-direction: column;
                align-items: center;
                display: none;
                width: 100%;
            }

            .nav-links.active {
                display: flex;
            }

            .nav-links li {
                margin: 12px 0;
                width: 100%;
                text-align: center;
            }

            .nav-links a {
                display: block;
                padding: 12px;
                border-radius: 6px;
            }

            .nav-links a:hover {
                background: rgba(52, 152, 219, 0.1);
            }

            .mobile-menu {
                display: block;
                position: absolute;
                top: 25px;
                right: 25px;
            }

            .auth-buttons {
                margin-top: 20px;
                width: 100%;
                justify-content: center;
            }

            .hero {
                padding: 80px 0;
                background-attachment: scroll;
            }

            .hero h1 {
                font-size: 36px;
            }

            .hero p {
                font-size: 18px;
            }

            .room-details {
                grid-template-columns: 1fr;
            }

            .form-row {
                grid-template-columns: 1fr;
            }

            .contact-container {
                grid-template-columns: 1fr;
            }
            
            section {
                padding: 70px 0;
            }
            
            .section-title h2 {
                font-size: 32px;
            }

            .dark-mode-toggle {
                margin-right: 0;
                margin-top: 15px;
            }
        }

        @media (max-width: 576px) {
            .rooms-grid,
            .food-grid,
            .testimonial-grid,
            .amenities-grid {
                grid-template-columns: 1fr;
            }
            
            .hero h1 {
                font-size: 30px;
            }
            
            .search-box {
                padding: 20px;
            }
        }
    </style>
</head>
<body>
    <!-- Floating Particles for Dark Mode -->
    <div class="particles" id="particles"></div>

    <!-- Header -->
    <header>
        <div class="container">
            <nav class="navbar">
                <a href="#" class="logo">Lux<span>Stay</span></a>
                <div class="mobile-menu">
                    <i class="fas fa-bars"></i>
                </div>
                <ul class="nav-links">
                    <li><a href="#" class="nav-link active" data-page="home">Home</a></li>
                    <li><a href="#" class="nav-link" data-page="rooms">Rooms</a></li>
                    <li><a href="#" class="nav-link" data-page="about">About</a></li>
                    <li><a href="#" class="nav-link" data-page="food">Food</a></li>
                    <li><a href="#" class="nav-link" data-page="contact">Contact</a></li>
                </ul>
                <div class="dark-mode-toggle">
                    <div class="toggle-container">
                        <input type="checkbox" id="darkModeToggle" class="toggle-checkbox">
                        <label for="darkModeToggle" class="toggle-slider"></label>
                        <div class="toggle-icons">
                            <i class="fas fa-sun"></i>
                            <i class="fas fa-moon"></i>
                        </div>
                    </div>
                </div>
                <div class="auth-buttons">
                    <button class="btn btn-outline">Login</button>
                    <button class="btn btn-primary">Sign Up</button>
                </div>
            </nav>
        </div>
    </header>

    <!-- Home Page -->
    <section id="home" class="page active">
        <div class="hero">
            <div class="container">
                <div class="hero-content">
                    <div class="luxury-badge">5-Star Luxury Experience</div>
                    <h1>Welcome to <span>LuxStay</span></h1>
                    <p>Experience unparalleled luxury at our premium hotels. Where sophistication meets comfort, and every moment is crafted to perfection.</p>
                    <div class="search-box">
                        <input type="text" class="search-input" placeholder="Destination">
                        <input type="date" class="search-input">
                        <input type="date" class="search-input">
                        <select class="search-input">
                            <option>1 Guest</option>
                            <option>2 Guests</option>
                            <option>3 Guests</option>
                            <option>4+ Guests</option>
                        </select>
                        <button class="search-btn">
                            <i class="fas fa-search"></i> Find Your Stay
                        </button>
                    </div>
                </div>
            </div>
        </div>

        <div class="container">
            <div class="section-title">
                <h2>Featured Suites</h2>
                <p>Indulge in our most exclusive accommodations, designed for the discerning traveler</p>
            </div>
            <div class="rooms-grid" id="featured-rooms">
                <!-- Featured room cards will be populated by JavaScript -->
            </div>
        </div>

        <div class="testimonials">
            <div class="container">
                <div class="section-title">
                    <h2>Guest Experiences</h2>
                    <p>Discover why discerning travelers choose LuxStay for their most memorable stays</p>
                </div>
                <div class="testimonial-grid">
                    <div class="testimonial-card">
                        <div class="testimonial-text">
                            "From the moment we arrived, the service was impeccable. Our suite was breathtaking, with panoramic views that made our anniversary unforgettable."
                        </div>
                        <div class="testimonial-author">
                            <img src="https://randomuser.me/api/portraits/women/44.jpg" alt="Sarah Johnson" class="author-img">
                            <div class="author-info">
                                <h4>Sarah Johnson</h4>
                                <p>Anniversary Celebration</p>
                                <div class="rating">
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="testimonial-card">
                        <div class="testimonial-text">
                            "As a frequent business traveler, I've stayed at countless hotels. LuxStay stands out with their attention to detail and exceptional service."
                        </div>
                        <div class="testimonial-author">
                            <img src="https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Michael Brown" class="author-img">
                            <div class="author-info">
                                <h4>Michael Brown</h4>
                                <p>Global Executive</p>
                                <div class="rating">
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star-half-alt"></i>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="testimonial-card">
                        <div class="testimonial-text">
                            "The spa treatments were heavenly, and our ocean-view suite exceeded all expectations. This was luxury redefined."
                        </div>
                        <div class="testimonial-author">
                            <img src="https://images.unsplash.com/photo-1487412720507-e7ab37603c6f?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Jennifer Lee" class="author-img">
                            <div class="author-info">
                                <h4>Jennifer Lee</h4>
                                <p>Wellness Retreat</p>
                                <div class="rating">
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Rooms Page -->
    <section id="rooms" class="page">
        <div class="container">
            <div class="section-title">
                <h2>Luxury Suites</h2>
                <p>Each accommodation is thoughtfully designed to provide the ultimate in comfort and style</p>
            </div>
            <div class="rooms-grid" id="all-rooms">
                <!-- All room cards will be populated by JavaScript -->
            </div>
        </div>
    </section>

    <!-- Room Details Page -->
    <section id="room-details" class="page">
        <div class="container">
            <div class="room-details">
                <div class="room-gallery">
                    <div class="gallery-main">
                        <img id="main-image" src="https://images.unsplash.com/photo-1590490360182-c33d57733427?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Luxury Suite">
                    </div>
                    <div class="gallery-thumb">
                        <img src="https://images.unsplash.com/photo-1590490360182-c33d57733427?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Suite Thumbnail">
                    </div>
                    <div class="gallery-thumb">
                        <img src="https://images.unsplash.com/photo-1586105251261-72a756497a11?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Bathroom Thumbnail">
                    </div>
                    <div class="gallery-thumb">
                        <img src="https://images.unsplash.com/photo-1566665797739-1674de7a421a?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="View Thumbnail">
                    </div>
                </div>
                <div class="room-info-details">
                    <h1 id="detail-title">Presidential Suite</h1>
                    <div class="price" id="detail-price">$899 <span>per night</span></div>
                    <p id="detail-description">Experience the pinnacle of luxury in our Presidential Suite, featuring a private terrace with panoramic city views, a grand living area, and exclusive butler service.</p>
                    <ul class="room-features-list" id="detail-features">
                        <!-- Features will be populated by JavaScript -->
                    </ul>
                    <button class="btn btn-primary" id="book-now-btn" style="padding: 15px 40px; font-size: 18px;">
                        <i class="fas fa-calendar-check"></i> Reserve This Suite
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- About Page -->
    <section id="about" class="page">
        <div class="container">
            <div class="section-title">
                <h2>About LuxStay</h2>
                <p>Redefining luxury hospitality since 2010</p>
            </div>
            <div style="max-width: 900px; margin: 0 auto 70px; background: var(--card-bg); padding: 50px; border-radius: 20px; box-shadow: var(--shadow); border: 1px solid var(--border-color);">
                <p style="margin-bottom: 25px; font-size: 18px; line-height: 1.8; color: var(--text-primary);">Welcome to LuxStay, where every detail is crafted to create unforgettable experiences. For over a decade, we have set the standard for luxury accommodations, blending timeless elegance with contemporary comforts.</p>
                <p style="margin-bottom: 25px; font-size: 18px; line-height: 1.8; color: var(--text-primary);">Our philosophy centers around personalized service, ensuring that every guest feels valued and cared for from arrival to departure. We believe true luxury lies in the seamless harmony of exquisite design, exceptional service, and attention to detail.</p>
                <p style="margin-bottom: 25px; font-size: 18px; line-height: 1.8; color: var(--text-primary);">With properties in the world's most desirable destinations, we invite you to discover a new standard of hospitality—one where your comfort is our greatest priority and every stay is a masterpiece.</p>
            </div>

            <div class="section-title">
                <h2>Exclusive Amenities</h2>
                <p>Discover the exceptional services that define the LuxStay experience</p>
            </div>
            <div class="amenities-grid">
                <div class="amenity-card">
                    <div class="amenity-icon">
                        <i class="fas fa-concierge-bell"></i>
                    </div>
                    <h3>24/7 Personal Concierge</h3>
                    <p>Dedicated staff available to cater to your every need, ensuring a flawless stay</p>
                </div>
                <div class="amenity-card">
                    <div class="amenity-icon">
                        <i class="fas fa-spa"></i>
                    </div>
                    <h3>Luxury Spa</h3>
                    <p>World-class treatments using premium products for ultimate relaxation</p>
                </div>
                <div class="amenity-card">
                    <div class="amenity-icon">
                        <i class="fas fa-utensils"></i>
                    </div>
                    <h3>Michelin-Star Dining</h3>
                    <p>Exquisite culinary experiences crafted by award-winning chefs</p>
                </div>
                <div class="amenity-card">
                    <div class="amenity-icon">
                        <i class="fas fa-swimming-pool"></i>
                    </div>
                    <h3>Infinity Pool</h3>
                    <p>Breathtaking views from our temperature-controlled infinity edge pool</p>
                </div>
                <div class="amenity-card">
                    <div class="amenity-icon">
                        <i class="fas fa-dumbbell"></i>
                    </div>
                    <h3>Private Fitness</h3>
                    <p>State-of-the-art wellness facilities with personal training available</p>
                </div>
                <div class="amenity-card">
                    <div class="amenity-icon">
                        <i class="fas fa-car"></i>
                    </div>
                    <h3>Luxury Transfers</h3>
                    <p>Complimentary chauffeur service in premium vehicles</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Food Page -->
    <section id="food" class="page">
        <div class="container">
            <div class="section-title">
                <h2>Gourmet Experiences</h2>
                <p>Indulge in culinary masterpieces created by our world-renowned chefs</p>
            </div>
            
            <div class="food-categories">
                <button class="category-btn active" data-category="all">All Experiences</button>
                <button class="category-btn" data-category="breakfast">Breakfast</button>
                <button class="category-btn" data-category="lunch">Lunch</button>
                <button class="category-btn" data-category="dinner">Fine Dining</button>
                <button class="category-btn" data-category="dessert">Desserts</button>
                <button class="category-btn" data-category="beverages">Signature Cocktails</button>
            </div>
            
            <div class="food-grid" id="food-menu">
                <!-- Food items will be populated by JavaScript -->
            </div>
        </div>
    </section>

    <!-- Contact Page -->
    <section id="contact" class="page">
        <div class="container">
            <div class="section-title">
                <h2>Contact Our Concierge</h2>
                <p>Our team is dedicated to making your experience exceptional</p>
            </div>
            <div class="contact-container">
                <div class="contact-info">
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-map-marker-alt"></i>
                        </div>
                        <div class="contact-details">
                            <h3>Global Headquarters</h3>
                            <p>One LuxStay Plaza, Fifth Avenue<br>New York, NY 10001, USA</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-phone"></i>
                        </div>
                        <div class="contact-details">
                            <h3>24/7 Reservations</h3>
                            <p>+1 (888) LUX-STAY<br>reservations@luxstay.com</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-envelope"></i>
                        </div>
                        <div class="contact-details">
                            <h3>Concierge Services</h3>
                            <p>concierge@luxstay.com<br>Response within 1 hour</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-clock"></i>
                        </div>
                        <div class="contact-details">
                            <h3>Service Hours</h3>
                            <p>Concierge: 24/7<br>Reservations: 6AM - 12AM EST<br>Spa & Dining: 7AM - 11PM</p>
                        </div>
                    </div>
                </div>
                <div class="contact-form">
                    <form id="contactForm">
                        <div class="form-group">
                            <label for="name">Your Name</label>
                            <input type="text" id="name" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label for="email">Your Email</label>
                            <input type="email" id="email" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label for="subject">Service Required</label>
                            <select id="subject" class="form-control" required>
                                <option value="">Select a service</option>
                                <option value="reservation">Room Reservation</option>
                                <option value="concierge">Concierge Service</option>
                                <option value="event">Event Planning</option>
                                <option value="spa">Spa Booking</option>
                                <option value="dining">Restaurant Reservation</option>
                                <option value="other">Other Inquiry</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="message">Your Request</label>
                            <textarea id="message" class="form-control" required placeholder="Please provide details about your request..."></textarea>
                        </div>
                        <button type="submit" class="btn btn-primary" style="width: 100%; padding: 15px; font-size: 18px;">
                            <i class="fas fa-paper-plane"></i> Send to Concierge
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Booking Page -->
    <section id="booking" class="page">
        <div class="container">
            <div class="section-title">
                <h2>Reserve Your Luxury Stay</h2>
                <p>Complete your reservation for an unforgettable experience</p>
            </div>
            <form class="booking-form" id="bookingForm">
                <div class="form-group">
                    <h3>Suite Details</h3>
                    <div id="booking-room-details">
                        <!-- Room details will be populated by JavaScript -->
                    </div>
                </div>
                
                <div class="form-group">
                    <h3>Personal Information</h3>
                    <div class="form-row">
                        <div class="form-group">
                            <label for="first-name">First Name</label>
                            <input type="text" id="first-name" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label for="last-name">Last Name</label>
                            <input type="text" id="last-name" class="form-control" required>
                        </div>
                    </div>
                    <div class="form-row">
                        <div class="form-group">
                            <label for="email">Email</label>
                            <input type="email" id="email" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label for="phone">Phone</label>
                            <input type="tel" id="phone" class="form-control" required>
                        </div>
                    </div>
                </div>
                
                <div class="form-group">
                    <h3>Stay Details</h3>
                    <div class="form-row">
                        <div class="form-group">
                            <label for="check-in">Check-in Date</label>
                            <input type="date" id="check-in" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label for="check-out">Check-out Date</label>
                            <input type="date" id="check-out" class="form-control" required>
                        </div>
                    </div>
                    <div class="form-row">
                        <div class="form-group">
                            <label for="guests">Number of Guests</label>
                            <select id="guests" class="form-control" required>
                                <option value="1">1 Guest</option>
                                <option value="2">2 Guests</option>
                                <option value="3">3 Guests</option>
                                <option value="4">4 Guests</option>
                                <option value="5">5+ Guests</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="special-requests">Special Requests</label>
                            <textarea id="special-requests" class="form-control" rows="3" placeholder="Please let us know about any special requirements or preferences..."></textarea>
                        </div>
                    </div>
                </div>
                
                <div class="form-group">
                    <h3>Payment Information</h3>
                    <div class="form-group">
                        <label for="card-name">Name on Card</label>
                            <input type="text" id="card-name" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label for="card-number">Card Number</label>
                            <input type="text" id="card-number" class="form-control" required>
                        </div>
                        <div class="form-row">
                            <div class="form-group">
                                <label for="expiry">Expiry Date</label>
                                <input type="month" id="expiry" class="form-control" required>
                            </div>
                            <div class="form-group">
                                <label for="cvv">CVV</label>
                                <input type="text" id="cvv" class="form-control" required>
                            </div>
                        </div>
                    </div>
                    
                    <button type="submit" class="btn btn-primary" style="width: 100%; padding: 20px; font-size: 20px; background: linear-gradient(135deg, var(--gold), #d4af37); border: none;">
                        <i class="fas fa-lock"></i> Confirm Luxury Reservation
                    </button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>LuxStay</h3>
                    <p>Experience the epitome of luxury hospitality. Where exceptional service meets unparalleled comfort.</p>
                    <div class="social-links">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-linkedin-in"></i></a>
                    </div>
                </div>
                <div class="footer-column">
                    <h3>Luxury Collection</h3>
                    <ul class="footer-links">
                        <li><a href="#" data-page="rooms">Presidential Suites</a></li>
                        <li><a href="#" data-page="rooms">Ocean View Villas</a></li>
                        <li><a href="#" data-page="rooms">Executive Apartments</a></li>
                        <li><a href="#" data-page="rooms">Wellness Retreats</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Global Destinations</h3>
                    <ul class="footer-links">
                        <li>New York • USA</li>
                        <li>Paris • France</li>
                        <li>Dubai • UAE</li>
                        <li>Tokyo • Japan</li>
                        <li>Sydney • Australia</li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Exclusive Offers</h3>
                    <p>Subscribe to receive VIP offers and personalized luxury experiences.</p>
                    <div style="display: flex; margin-top: 20px;">
                        <input type="email" placeholder="Your email address" style="flex: 1; padding: 12px; border: none; border-radius: 6px 0 0 6px; font-size: 14px; background: rgba(255, 255, 255, 0.1); color: white;">
                        <button class="btn btn-primary" style="border-radius: 0 6px 6px 0; background: var(--gold);">
                            <i class="fas fa-arrow-right"></i>
                        </button>
                    </div>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2025 LuxStay Luxury Hotels & Resorts. All rights reserved. | Privacy Policy | Terms of Service</p>
            </div>
        </div>
    </footer>

    <script>
        // Enhanced room data with luxury descriptions
        const rooms = [
            {
                id: 1,
                title: "Presidential Suite",
                price: 899,
                image: "https://images.unsplash.com/photo-1590490360182-c33d57733427?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80",
                description: "Experience the pinnacle of luxury in our Presidential Suite, featuring a private terrace with panoramic city views, a grand living area, and exclusive butler service.",
                features: ["Private terrace with city views", "24/7 Butler service", "King-size Savoir bed", "Marble bathroom with spa", "Personalized minibar", "Chauffeured transfers"]
            },
            {
                id: 2,
                title: "Ocean View Penthouse",
                price: 1299,
                image: "https://images.unsplash.com/photo-1566073771259-6a8506099945?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80",
                description: "Breathtaking ocean views await in our penthouse suite, complete with private infinity pool and dedicated concierge team.",
                features: ["Private infinity pool", "Oceanfront balcony", "Separate living/dining", "Premium sound system", "Wine cellar", "Private chef available"]
            },
            {
                id: 3,
                title: "Executive Sky Villa",
                price: 749,
                image: "https://images.unsplash.com/photo-1586105251261-72a756497a11?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80",
                description: "Modern luxury meets panoramic skyline views in this sophisticated villa designed for the discerning business traveler.",
                features: ["Skyline views", "Private office space", "Smart room technology", "Express check-in/out", "Boardroom access", "24/7 Business center"]
            },
            {
                id: 4,
                title: "Wellness Sanctuary",
                price: 699,
                image: "https://images.unsplash.com/photo-1566665797739-1674de7a421a?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80",
                description: "A holistic retreat featuring private spa facilities, meditation space, and organic amenities for complete rejuvenation.",
                features: ["Private spa room", "Meditation space", "Organic toiletries", "Air purification system", "Yoga equipment", "Wellness concierge"]
            },
            {
                id: 5,
                title: "Garden Terrace Suite",
                price: 599,
                image: "https://images.unsplash.com/photo-1551882547-ff40c63fe5fa?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80",
                description: "Escape to your private garden oasis, complete with outdoor lounge area and direct access to botanical gardens.",
                features: ["Private garden terrace", "Outdoor lounge", "Botanical garden access", "Fireplace", "Italian linens", "Gourmet kitchenette"]
            },
            {
                id: 6,
                title: "Signature Collection Room",
                price: 449,
                image: "https://images.unsplash.com/photo-1631049307264-da0ec9d70304?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80",
                description: "Our signature accommodation blending contemporary design with timeless luxury and exceptional service.",
                features: ["Designer furnishings", "Luxury bedding", "Rainfall shower", "Smart controls", "Complimentary champagne", "Turndown service"]
            }
        ];

        // Enhanced food data
        const foodItems = [
            {
                id: 1,
                title: "Imperial Breakfast",
                price: 45,
                image: "https://images.unsplash.com/photo-1551782450-17144efb9c50?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80",
                description: "An exquisite selection of caviar, smoked salmon, artisanal cheeses, fresh pastries, and Dom Pérignon champagne.",
                category: "breakfast"
            },
            {
                id: 2,
                title: "Truffle Egg Royale",
                price: 38,
                image: "https://images.unsplash.com/photo-1541519227354-08fa5d50c44d?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80",
                description: "Poached organic eggs on brioche with black truffle, smoked salmon, and hollandaise sauce.",
                category: "breakfast"
            },
            {
                id: 3,
                title: "Lobster Thermidor",
                price: 85,
                image: "https://images.unsplash.com/photo-1546833999-b9f581a1996d?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80",
                description: "Whole Maine lobster prepared with cream, brandy, and Gruyère cheese in the classic French style.",
                category: "lunch"
            },
            {
                id: 4,
                title: "Wagyu Tasting Menu",
                price: 195,
                image: "https://images.unsplash.com/photo-1546833999-b9f581a1996d?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80",
                description: "A9 Japanese Wagyu with seasonal accompaniments, paired with premium wines.",
                category: "dinner"
            },
            {
                id: 5,
                title: "Gold Leaf Chocolate Soufflé",
                price: 32,
                image: "https://images.unsplash.com/photo-1563729784474-d77dbb933a9e?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80",
                description: "Air-light chocolate soufflé with 24-karat gold leaf and vanilla bean ice cream.",
                category: "dessert"
            },
            {
                id: 6,
                title: "LuxStay Signature Cocktail",
                price: 28,
                image: "https://images.unsplash.com/photo-1536935338788-846bb9981813?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80",
                description: "Exclusive blend of rare cognac, Grand Marnier, and hand-selected spices, finished with edible gold.",
                category: "beverages"
            }
        ];

        // DOM Elements
        const pages = document.querySelectorAll('.page');
        const navLinks = document.querySelectorAll('.nav-link');
        const featuredRoomsGrid = document.getElementById('featured-rooms');
        const allRoomsGrid = document.getElementById('all-rooms');
        const roomDetailsPage = document.getElementById('room-details');
        const bookingPage = document.getElementById('booking');
        const bookNowBtn = document.getElementById('book-now-btn');
        const bookingRoomDetails = document.getElementById('booking-room-details');
        const foodMenuGrid = document.getElementById('food-menu');
        const categoryButtons = document.querySelectorAll('.category-btn');
        const mobileMenu = document.querySelector('.mobile-menu');
        const navLinksContainer = document.querySelector('.nav-links');
        const darkModeToggle = document.getElementById('darkModeToggle');
        const particlesContainer = document.getElementById('particles');

        // Initialize the app
        document.addEventListener('DOMContentLoaded', function() {
            // Set current date for date inputs
            const today = new Date().toISOString().split('T')[0];
            const tomorrow = new Date(Date.now() + 86400000).toISOString().split('T')[0];
            document.querySelectorAll('input[type="date"]').forEach(input => {
                if (input.id !== 'check-in' && input.id !== 'check-out') {
                    input.value = today;
                }
            });

            // Render room cards
            renderRoomCards();
            
            // Render food items
            renderFoodItems();
            
            // Set up navigation
            setupNavigation();
            
            // Set up room detail viewing
            setupRoomDetails();
            
            // Set up booking form
            setupBookingForm();
            
            // Set up food category filtering
            setupFoodFiltering();
            
            // Set up mobile menu
            setupMobileMenu();
            
            // Set up gallery thumbnail clicks
            setupGallery();
            
            // Set up dark mode
            setupDarkMode();
            
            // Create floating particles
            createParticles();
        });

        // Render room cards in all grids
        function renderRoomCards() {
            // Featured rooms (first 3)
            featuredRoomsGrid.innerHTML = '';
            rooms.slice(0, 3).forEach(room => {
                featuredRoomsGrid.appendChild(createRoomCard(room));
            });
            
            // All rooms
            allRoomsGrid.innerHTML = '';
            rooms.forEach(room => {
                allRoomsGrid.appendChild(createRoomCard(room));
            });
        }

        // Create a room card element
        function createRoomCard(room) {
            const roomCard = document.createElement('div');
            roomCard.className = 'room-card';
            roomCard.innerHTML = `
                <img src="${room.image}" alt="${room.title}" class="room-img">
                <div class="room-info">
                    <h3 class="room-title">${room.title}</h3>
                    <div class="room-features">
                        <span><i class="fas fa-bed"></i> ${room.features[0]}</span>
                        <span><i class="fas fa-wifi"></i> Premium WiFi</span>
                    </div>
                    <div class="room-price">
                        <div class="price">$${room.price} <span>per night</span></div>
                        <button class="btn btn-primary view-details" data-id="${room.id}">
                            <i class="fas fa-eye"></i> View Suite
                        </button>
                    </div>
                </div>
            `;
            return roomCard;
        }

        // Render food items
        function renderFoodItems(category = 'all') {
            foodMenuGrid.innerHTML = '';
            
            const filteredItems = category === 'all' 
                ? foodItems 
                : foodItems.filter(item => item.category === category);
            
            filteredItems.forEach(item => {
                const foodCard = document.createElement('div');
                foodCard.className = 'food-card';
                foodCard.innerHTML = `
                    <img src="${item.image}" alt="${item.title}" class="food-img">
                    <div class="food-info">
                        <h3 class="food-title">${item.title}</h3>
                        <p class="food-desc">${item.description}</p>
                        <div class="food-price">
                            <div class="price">$${item.price}</div>
                            <button class="btn btn-outline">
                                <i class="fas fa-plus"></i> Reserve Table
                            </button>
                        </div>
                    </div>
                `;
                foodMenuGrid.appendChild(foodCard);
            });
        }

        // Set up navigation between pages
        function setupNavigation() {
            navLinks.forEach(link => {
                link.addEventListener('click', function(e) {
                    e.preventDefault();
                    const targetPage = this.getAttribute('data-page');
                    
                    // Update active nav link
                    navLinks.forEach(nav => nav.classList.remove('active'));
                    this.classList.add('active');
                    
                    // Show target page
                    pages.forEach(page => page.classList.remove('active'));
                    document.getElementById(targetPage).classList.add('active');
                    
                    // Close mobile menu if open
                    if (navLinksContainer.classList.contains('active')) {
                        navLinksContainer.classList.remove('active');
                    }
                    
                    // Scroll to top
                    window.scrollTo({ top: 0, behavior: 'smooth' });
                });
            });

            // Footer links navigation
            document.querySelectorAll('.footer-links a[data-page]').forEach(link => {
                link.addEventListener('click', function(e) {
                    e.preventDefault();
                    const targetPage = this.getAttribute('data-page');
                    
                    // Update active nav link
                    navLinks.forEach(nav => {
                        nav.classList.remove('active');
                        if (nav.getAttribute('data-page') === targetPage) {
                            nav.classList.add('active');
                        }
                    });
                    
                    // Show target page
                    pages.forEach(page => page.classList.remove('active'));
                    document.getElementById(targetPage).classList.add('active');
                    
                    // Scroll to top
                    window.scrollTo({ top: 0, behavior: 'smooth' });
                });
            });
        }

        // Set up room detail viewing
        function setupRoomDetails() {
            document.addEventListener('click', function(e) {
                if (e.target.classList.contains('view-details') || e.target.closest('.view-details')) {
                    const btn = e.target.closest('.view-details');
                    const roomId = parseInt(btn.getAttribute('data-id'));
                    const room = rooms.find(r => r.id === roomId);
                    
                    if (room) {
                        // Update room details page
                        document.getElementById('detail-title').textContent = room.title;
                        document.getElementById('detail-price').innerHTML = `$${room.price} <span>per night</span>`;
                        document.getElementById('detail-description').textContent = room.description;
                        
                        const featuresList = document.getElementById('detail-features');
                        featuresList.innerHTML = '';
                        room.features.forEach(feature => {
                            const li = document.createElement('li');
                            li.textContent = feature;
                            featuresList.appendChild(li);
                        });
                        
                        // Update main image
                        document.getElementById('main-image').src = room.image;
                        
                        // Update gallery thumbnails (simplified for demo)
                        document.querySelectorAll('.gallery-thumb img').forEach((img, index) => {
                            img.src = room.image;
                        });
                        
                        // Show room details page
                        pages.forEach(page => page.classList.remove('active'));
                        roomDetailsPage.classList.add('active');
                        
                        // Update active nav link
                        navLinks.forEach(nav => nav.classList.remove('active'));
                        
                        // Scroll to top
                        window.scrollTo({ top: 0, behavior: 'smooth' });
                    }
                }
            });
        }

        // Set up booking form
        function setupBookingForm() {
            // Book Now button click
            bookNowBtn.addEventListener('click', function() {
                const roomTitle = document.getElementById('detail-title').textContent;
                const roomPrice = document.getElementById('detail-price').textContent.split(' ')[0];
                const roomImage = document.getElementById('main-image').src;
                
                // Update booking page with room details
                bookingRoomDetails.innerHTML = `
                    <div style="display: flex; align-items: center; gap: 20px; background: var(--bg-primary); padding: 20px; border-radius: 10px; border: 1px solid var(--border-color);">
                        <img src="${roomImage}" alt="${roomTitle}" style="width: 120px; height: 100px; object-fit: cover; border-radius: 8px;">
                        <div>
                            <h4 style="margin: 0 0 10px 0; color: var(--text-primary);">${roomTitle}</h4>
                            <p style="margin: 0; color: var(--secondary); font-size: 24px; font-weight: bold;">${roomPrice} per night</p>
                            <p style="margin: 5px 0 0 0; color: var(--text-secondary); font-size: 14px;">Luxury accommodation with premium amenities</p>
                        </div>
                    </div>
                `;
                
                // Set check-in to tomorrow, check-out to 2 days later
                const tomorrow = new Date(Date.now() + 86400000);
                const dayAfterTomorrow = new Date(tomorrow.getTime() + 86400000);
                
                document.getElementById('check-in').value = tomorrow.toISOString().split('T')[0];
                document.getElementById('check-out').value = dayAfterTomorrow.toISOString().split('T')[0];
                
                // Show booking page
                pages.forEach(page => page.classList.remove('active'));
                bookingPage.classList.add('active');
                
                // Update active nav link
                navLinks.forEach(nav => nav.classList.remove('active'));
                
                // Scroll to top
                window.scrollTo({ top: 0, behavior: 'smooth' });
            });
            
            // Booking form submission
            document.getElementById('bookingForm').addEventListener('submit', function(e) {
                e.preventDefault();
                
                // Show success message
                const submitBtn = this.querySelector('button[type="submit"]');
                const originalText = submitBtn.innerHTML;
                submitBtn.innerHTML = '<i class="fas fa-check"></i> Reservation Confirmed!';
                submitBtn.style.background = 'linear-gradient(135deg, #2ecc71, #27ae60)';
                submitBtn.disabled = true;
                
                setTimeout(() => {
                    alert('Thank you for your reservation! A confirmation has been sent to your email. Our concierge team will contact you shortly to personalize your luxury experience.');
                    
                    // Reset form and go back to home
                    this.reset();
                    submitBtn.innerHTML = originalText;
                    submitBtn.style.background = 'linear-gradient(135deg, var(--gold), #d4af37)';
                    submitBtn.disabled = false;
                    
                    pages.forEach(page => page.classList.remove('active'));
                    document.getElementById('home').classList.add('active');
                    navLinks.forEach(nav => {
                        nav.classList.remove('active');
                        if (nav.getAttribute('data-page') === 'home') {
                            nav.classList.add('active');
                        }
                    });
                }, 2000);
            });
            
            // Contact form submission
            document.getElementById('contactForm').addEventListener('submit', function(e) {
                e.preventDefault();
                const submitBtn = this.querySelector('button[type="submit"]');
                const originalText = submitBtn.innerHTML;
                submitBtn.innerHTML = '<i class="fas fa-check"></i> Message Sent!';
                submitBtn.disabled = true;
                
                setTimeout(() => {
                    alert('Thank you for your message. Our concierge team will respond within the hour.');
                    this.reset();
                    submitBtn.innerHTML = originalText;
                    submitBtn.disabled = false;
                }, 1500);
            });
        }

        // Set up food category filtering
        function setupFoodFiltering() {
            categoryButtons.forEach(button => {
                button.addEventListener('click', function() {
                    // Update active category button
                    categoryButtons.forEach(btn => btn.classList.remove('active'));
                    this.classList.add('active');
                    
                    // Filter and render food items
                    const category = this.getAttribute('data-category');
                    renderFoodItems(category);
                });
            });
        }

        // Set up mobile menu
        function setupMobileMenu() {
            mobileMenu.addEventListener('click', function() {
                navLinksContainer.classList.toggle('active');
                this.innerHTML = navLinksContainer.classList.contains('active') 
                    ? '<i class="fas fa-times"></i>' 
                    : '<i class="fas fa-bars"></i>';
            });
            
            // Close mobile menu when clicking outside
            document.addEventListener('click', function(e) {
                if (!e.target.closest('.navbar') && navLinksContainer.classList.contains('active')) {
                    navLinksContainer.classList.remove('active');
                    mobileMenu.innerHTML = '<i class="fas fa-bars"></i>';
                }
            });
        }

        // Set up gallery thumbnail clicks
        function setupGallery() {
            document.addEventListener('click', function(e) {
                if (e.target.closest('.gallery-thumb img')) {
                    const thumbImg = e.target.closest('.gallery-thumb img');
                    const mainImg = document.getElementById('main-image');
                    const tempSrc = mainImg.src;
                    mainImg.src = thumbImg.src;
                    thumbImg.src = tempSrc;
                }
            });
        }

        // Set up dark mode
        function setupDarkMode() {
            // Check for saved theme preference or prefer-color-scheme
            const prefersDarkScheme = window.matchMedia('(prefers-color-scheme: dark)');
            const savedTheme = localStorage.getItem('luxstay-theme');
            
            if (savedTheme === 'dark' || (!savedTheme && prefersDarkScheme.matches)) {
                document.body.classList.add('dark-mode');
                darkModeToggle.checked = true;
            }
            
            // Toggle dark mode
            darkModeToggle.addEventListener('change', function() {
                document.body.classList.toggle('dark-mode', this.checked);
                localStorage.setItem('luxstay-theme', this.checked ? 'dark' : 'light');
                
                // Add ripple effect
                const toggle = this.nextElementSibling;
                toggle.style.transform = 'scale(1.1)';
                setTimeout(() => {
                    toggle.style.transform = 'scale(1)';
                }, 300);
            });
        }

        // Create floating particles for dark mode
        function createParticles() {
            for (let i = 0; i < 20; i++) {
                const particle = document.createElement('div');
                particle.className = 'particle';
                
                // Random size between 1-5px
                const size = Math.random() * 4 + 1;
                particle.style.width = `${size}px`;
                particle.style.height = `${size}px`;
                
                // Random position
                particle.style.left = `${Math.random() * 100}vw`;
                
                // Random animation duration
                const duration = Math.random() * 10 + 15;
                particle.style.animationDuration = `${duration}s`;
                
                // Random animation delay
                const delay = Math.random() * 5;
                particle.style.animationDelay = `${delay}s`;
                
                particlesContainer.appendChild(particle);
            }
        }

        // Add smooth scrolling for all anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                if (this.getAttribute('href') === '#') {
                    e.preventDefault();
                }
            });
        });

        // Add scroll effect to header
        window.addEventListener('scroll', function() {
            const header = document.querySelector('header');
            if (window.scrollY > 100) {
                header.style.boxShadow = '0 5px 20px rgba(0, 0, 0, 0.2)';
                if (document.body.classList.contains('dark-mode')) {
                    header.style.background = 'rgba(18, 18, 24, 0.98)';
                } else {
                    header.style.background = 'rgba(255, 255, 255, 0.98)';
                }
                header.style.backdropFilter = 'blur(10px)';
            } else {
                header.style.boxShadow = 'var(--shadow)';
                header.style.background = 'var(--bg-secondary)';
                header.style.backdropFilter = 'none';
            }
        });
    </script>
</body>
</html>
