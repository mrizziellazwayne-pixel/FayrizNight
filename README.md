<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fayriz Night - Digital Parisian Café Experience</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;500;600;700&family=Source+Sans+Pro:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        /* Base Styles */
        :root {
            --beige: #f5f1e8;
            --blush: #f8e2e7;
            --cream: #faf9f5;
            --brown: #8b7355;
            --dark-brown: #5d4c3a;
            --light-brown: #a99276;
            --text: #333333;
            --gold: #d4af37;
            --cafe-noir: #3e2723;
            --transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            background-color: var(--cream);
            color: var(--text);
            line-height: 1.7;
            font-family: 'Source Sans Pro', sans-serif;
            overflow-x: hidden;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Typography */
        h1, h2, h3, h4 {
            font-family: 'Playfair Display', serif;
            margin-bottom: 1rem;
            color: var(--dark-brown);
        }
        
        h1 {
            font-size: 3.5rem;
            letter-spacing: 2px;
            line-height: 1.2;
        }
        
        h2 {
            font-size: 2.5rem;
            margin-bottom: 2rem;
            position: relative;
            display: inline-block;
        }
        
        h2:after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 0;
            width: 80px;
            height: 3px;
            background: linear-gradient(to right, var(--gold), var(--brown));
            border-radius: 3px;
        }
        
        p {
            margin-bottom: 1.5rem;
            font-size: 1.1rem;
        }
        
        /* Header & Navigation */
        header {
            background-color: rgba(245, 241, 232, 0.95);
            padding: 1.2rem 0;
            position: fixed;
            top: 0;
            width: 100%;
            z-index: 1000;
            box-shadow: 0 2px 20px rgba(0,0,0,0.08);
            backdrop-filter: blur(10px);
            transition: var(--transition);
        }
        
        header.scrolled {
            padding: 0.8rem 0;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--dark-brown);
            letter-spacing: 3px;
            display: flex;
            align-items: center;
        }
        
        .logo span {
            color: var(--gold);
        }
        
        .logo i {
            margin-right: 10px;
            font-size: 1.5rem;
            transition: var(--transition);
        }
        
        .logo:hover i {
            transform: rotate(15deg);
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 2rem;
        }
        
        nav ul li a {
            text-decoration: none;
            color: var(--dark-brown);
            font-weight: 500;
            letter-spacing: 1px;
            transition: var(--transition);
            position: relative;
            padding: 5px 0;
        }
        
        nav ul li a:after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 0;
            height: 2px;
            background: linear-gradient(to right, var(--gold), var(--brown));
            transition: var(--transition);
        }
        
        nav ul li a:hover {
            color: var(--brown);
        }
        
        nav ul li a:hover:after {
            width: 100%;
        }
        
        /* Hero Section */
        .hero {
            height: 100vh;
            background: linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.4)), url('https://images.unsplash.com/photo-1501339847302-ac426a4a7cbb?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1778&q=80') no-repeat center center/cover;
            display: flex;
            align-items: center;
            text-align: center;
            color: white;
            position: relative;
            overflow: hidden;
        }
        
        .hero-content {
            max-width: 900px;
            margin: 0 auto;
            position: relative;
            z-index: 2;
            animation: fadeInUp 1s ease-out;
        }
        
        .hero h1 {
            font-size: 4.5rem;
            margin-bottom: 1.5rem;
            color: white;
            letter-spacing: 3px;
            text-shadow: 2px 2px 8px rgba(0,0,0,0.3);
            animation: fadeInUp 1s ease-out 0.2s both;
        }
        
        .hero p {
            font-size: 1.4rem;
            margin-bottom: 2.5rem;
            font-weight: 300;
            text-shadow: 1px 1px 4px rgba(0,0,0,0.3);
            animation: fadeInUp 1s ease-out 0.4s both;
        }
        
        .btn {
            display: inline-block;
            padding: 15px 35px;
            background: linear-gradient(135deg, var(--brown), var(--dark-brown));
            color: white;
            text-decoration: none;
            border: none;
            border-radius: 50px;
            font-size: 1.1rem;
            font-weight: 500;
            letter-spacing: 1px;
            transition: var(--transition);
            cursor: pointer;
            font-family: 'Source Sans Pro', sans-serif;
            box-shadow: 0 5px 15px rgba(139, 115, 85, 0.3);
            position: relative;
            overflow: hidden;
        }
        
        .btn:before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transition: 0.5s;
        }
        
        .btn:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(139, 115, 85, 0.4);
        }
        
        .btn:hover:before {
            left: 100%;
        }
        
        /* Parisian Elements */
        .parisian-decoration {
            position: absolute;
            font-size: 1.8rem;
            color: var(--gold);
            opacity: 0.8;
            text-shadow: 0 0 10px rgba(212, 175, 55, 0.5);
        }
        
        .decoration-1 {
            top: 20%;
            left: 10%;
            animation: float 6s ease-in-out infinite;
        }
        
        .decoration-2 {
            top: 60%;
            right: 15%;
            animation: float 8s ease-in-out infinite 1s;
        }
        
        .decoration-3 {
            bottom: 30%;
            left: 15%;
            animation: float 7s ease-in-out infinite 0.5s;
        }
        
        @keyframes float {
            0% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(5deg); }
            100% { transform: translateY(0px) rotate(0deg); }
        }
        
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        /* Sections */
        section {
            padding: 120px 0;
            position: relative;
        }
        
        .section-light {
            background-color: var(--cream);
        }
        
        .section-beige {
            background-color: var(--beige);
        }
        
        .section-blush {
            background-color: var(--blush);
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 4rem;
        }
        
        .section-title h2 {
            font-size: 2.8rem;
        }
        
        /* About Section */
        .about-content {
            display: flex;
            align-items: center;
            gap: 60px;
        }
        
        .about-text {
            flex: 1;
        }
        
        .about-image {
            flex: 1;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
            position: relative;
            min-height: 450px;
            transition: var(--transition);
            background-size: cover;
            background-position: center;
        }
        
        .about-image:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.15);
        }
        
        .about-image:before {
            content: '';
            position: absolute;
            top: -15px;
            left: -15px;
            right: -15px;
            bottom: -15px;
            border: 2px solid var(--gold);
            border-radius: 20px;
            z-index: -1;
            opacity: 0.5;
            transition: var(--transition);
        }
        
        .about-image:hover:before {
            transform: scale(1.05);
        }
        
        /* Menu Section */
        .menu-section {
            text-align: center;
        }
        
        .menu-intro {
            max-width: 800px;
            margin: 0 auto 50px;
            font-size: 1.2rem;
        }
        
        .menu-items {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }
        
        .menu-item {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 25px rgba(0,0,0,0.08);
            transition: var(--transition);
            position: relative;
            display: flex;
            flex-direction: column;
            padding: 30px 25px;
            text-align: center;
        }
        
        .menu-item:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.12);
        }
        
        .menu-item-icon {
            width: 80px;
            height: 80px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--gold), var(--brown));
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            color: white;
            font-size: 2.2rem;
            box-shadow: 0 10px 20px rgba(139, 115, 85, 0.2);
            transition: var(--transition);
        }
        
        .menu-item:hover .menu-item-icon {
            transform: scale(1.1);
            box-shadow: 0 15px 25px rgba(139, 115, 85, 0.3);
        }
        
        .menu-item-content {
            text-align: center;
        }
        
        .menu-item-name {
            font-size: 1.4rem;
            margin-bottom: 10px;
            color: var(--dark-brown);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .menu-item-price {
            color: var(--brown);
            font-weight: 600;
            font-size: 1.3rem;
        }
        
        .menu-item-description {
            color: var(--text);
            font-size: 1rem;
            line-height: 1.6;
            margin-bottom: 20px;
        }
        
        .menu-item-tag {
            display: inline-block;
            padding: 5px 15px;
            background-color: var(--blush);
            color: var(--dark-brown);
            border-radius: 20px;
            font-size: 0.9rem;
            font-weight: 500;
        }
        
        /* Order Section */
        .order-section {
            padding: 80px 0;
            background-color: var(--beige);
        }
        
        .order-container {
            max-width: 800px;
            margin: 0 auto;
            background: white;
            border-radius: 15px;
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
            padding: 50px;
        }
        
        .order-form {
            display: grid;
            gap: 25px;
        }
        
        .form-group {
            display: flex;
            flex-direction: column;
        }
        
        .form-group label {
            margin-bottom: 8px;
            font-weight: 600;
            color: var(--dark-brown);
        }
        
        .form-group input, .form-group select, .form-group textarea {
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 1rem;
            transition: var(--transition);
            font-family: 'Source Sans Pro', sans-serif;
        }
        
        .form-group input:focus, .form-group select:focus, .form-group textarea:focus {
            outline: none;
            border-color: var(--brown);
            box-shadow: 0 0 0 3px rgba(139, 115, 85, 0.1);
        }
        
        .order-items {
            display: grid;
            gap: 15px;
            margin-bottom: 20px;
        }
        
        .order-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px;
            background-color: var(--cream);
            border-radius: 8px;
            border: 1px solid #eee;
        }
        
        .item-info {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .item-quantity {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .quantity-btn {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            background: var(--brown);
            color: white;
            border: none;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: var(--transition);
        }
        
        .quantity-btn:hover {
            background: var(--dark-brown);
        }
        
        .quantity-input {
            width: 50px;
            text-align: center;
            border: 1px solid #ddd;
            border-radius: 5px;
            padding: 5px;
        }
        
        .item-total {
            font-weight: 600;
            color: var(--brown);
        }
        
        .order-summary {
            background-color: var(--cream);
            padding: 20px;
            border-radius: 8px;
            margin-top: 20px;
        }
        
        .summary-row {
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
        }
        
        .summary-total {
            font-weight: 700;
            font-size: 1.2rem;
            color: var(--dark-brown);
            border-top: 1px solid #ddd;
            padding-top: 10px;
            margin-top: 10px;
        }
        
        .btn-order {
            width: 100%;
            margin-top: 20px;
            padding: 15px;
            font-size: 1.1rem;
        }
        
        /* Order Confirmation Modal */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.7);
            z-index: 2000;
            align-items: center;
            justify-content: center;
        }
        
        .modal-content {
            background: white;
            border-radius: 15px;
            padding: 40px;
            max-width: 500px;
            width: 90%;
            text-align: center;
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
            animation: fadeInUp 0.5s ease-out;
        }
        
        .modal-icon {
            font-size: 4rem;
            color: var(--gold);
            margin-bottom: 20px;
        }
        
        .modal h3 {
            font-size: 1.8rem;
            margin-bottom: 15px;
            color: var(--dark-brown);
        }
        
        .order-details {
            text-align: left;
            background-color: var(--cream);
            padding: 20px;
            border-radius: 8px;
            margin: 20px 0;
        }
        
        .order-details p {
            margin-bottom: 8px;
        }
        
        .btn-close {
            margin-top: 20px;
            background: var(--brown);
        }
        
        /* Creative Team Section */
        .creative-team {
            text-align: center;
        }
        
        .team-image {
            max-width: 700px;
            margin: 0 auto 50px;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
            background: linear-gradient(135deg, var(--light-brown), var(--brown));
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            min-height: 350px;
            transition: var(--transition);
        }
        
        .team-image:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.15);
        }
        
        .team-members {
            display: flex;
            justify-content: center;
            gap: 50px;
            margin-top: 50px;
            flex-wrap: wrap;
        }
        
        .team-member {
            text-align: center;
            max-width: 220px;
            transition: var(--transition);
        }
        
        .team-member:hover {
            transform: translateY(-10px);
        }
        
        .member-icon {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--gold), var(--brown));
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            color: white;
            font-size: 2.5rem;
            box-shadow: 0 10px 20px rgba(139, 115, 85, 0.2);
            transition: var(--transition);
        }
        
        .team-member:hover .member-icon {
            transform: scale(1.1);
            box-shadow: 0 15px 25px rgba(139, 115, 85, 0.3);
        }
        
        .member-name {
            font-weight: 600;
            margin-bottom: 8px;
            color: var(--dark-brown);
            font-size: 1.2rem;
        }
        
        .member-role {
            font-style: italic;
            color: var(--brown);
            font-size: 1rem;
        }
        
        /* Services Section */
        .services {
            display: flex;
            gap: 30px;
        }
        
        .service {
            flex: 1;
            background-color: white;
            padding: 50px 30px;
            border-radius: 15px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.05);
            text-align: center;
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }
        
        .service:before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 6px;
            background: linear-gradient(to right, var(--gold), var(--brown));
        }
        
        .service:hover {
            transform: translateY(-15px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
        }
        
        .service-icon {
            font-size: 3rem;
            color: var(--brown);
            margin-bottom: 25px;
            transition: var(--transition);
        }
        
        .service:hover .service-icon {
            transform: scale(1.2);
            color: var(--gold);
        }
        
        .service h3 {
            font-size: 1.5rem;
            margin-bottom: 15px;
        }
        
        /* Business Model */
        .revenue-streams {
            display: flex;
            flex-wrap: wrap;
            gap: 25px;
            justify-content: center;
        }
        
        .stream {
            background-color: white;
            padding: 30px 25px;
            border-radius: 15px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.05);
            width: calc(50% - 25px);
            display: flex;
            align-items: center;
            gap: 20px;
            transition: var(--transition);
        }
        
        .stream:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
        }
        
        .stream-icon {
            font-size: 2.5rem;
            color: var(--brown);
            flex-shrink: 0;
            transition: var(--transition);
        }
        
        .stream:hover .stream-icon {
            transform: scale(1.2);
            color: var(--gold);
        }
        
        /* Financial Projections */
        .financial-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
            margin-top: 50px;
        }
        
        .financial-card {
            background: linear-gradient(135deg, white, var(--beige));
            padding: 40px 30px;
            border-radius: 15px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.05);
            text-align: center;
            transition: var(--transition);
            border: 1px solid rgba(139, 115, 85, 0.1);
            position: relative;
            overflow: hidden;
        }
        
        .financial-card:before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 5px;
            height: 100%;
            background: linear-gradient(to bottom, var(--gold), var(--brown));
        }
        
        .financial-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
        }
        
        .financial-card h3 {
            color: var(--brown);
            margin-bottom: 20px;
            font-size: 1.3rem;
        }
        
        .amount {
            font-size: 2.5rem;
            font-weight: 700;
            color: var(--dark-brown);
            margin-bottom: 15px;
            background: linear-gradient(135deg, var(--dark-brown), var(--brown));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .amount-description {
            color: var(--text);
            font-size: 1rem;
        }
        
        /* CTA Section */
        .cta {
            text-align: center;
            padding: 100px 0;
            background: linear-gradient(rgba(0,0,0,0.8), rgba(0,0,0,0.8)), url('https://images.unsplash.com/photo-1554118811-1e0d58224f24?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1740&q=80') no-repeat center center/cover;
            color: white;
            position: relative;
            overflow: hidden;
        }
        
        .cta:before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(45deg, rgba(212, 175, 55, 0.1), rgba(139, 115, 85, 0.1));
        }
        
        .cta h2 {
            color: white;
            margin-bottom: 1.5rem;
        }
        
        .cta h2:after {
            background-color: white;
            left: 50%;
            transform: translateX(-50%);
        }
        
        .cta .btn {
            background: linear-gradient(135deg, var(--gold), var(--brown));
            box-shadow: 0 5px 15px rgba(212, 175, 55, 0.3);
        }
        
        .cta .btn:hover {
            box-shadow: 0 10px 25px rgba(212, 175, 55, 0.4);
        }
        
        /* Footer */
        footer {
            background: linear-gradient(135deg, var(--dark-brown), var(--cafe-noir));
            color: white;
            padding: 80px 0 30px;
        }
        
        .footer-content {
            display: flex;
            justify-content: space-between;
            margin-bottom: 50px;
        }
        
        .footer-section {
            flex: 1;
        }
        
        .footer-section h3 {
            color: white;
            margin-bottom: 25px;
            font-size: 1.4rem;
            position: relative;
            display: inline-block;
        }
        
        .footer-section h3:after {
            content: '';
            position: absolute;
            bottom: -8px;
            left: 0;
            width: 40px;
            height: 2px;
            background-color: var(--gold);
        }
        
        .footer-section p, .footer-section a {
            color: rgba(255,255,255,0.7);
            margin-bottom: 12px;
            display: block;
            text-decoration: none;
            transition: var(--transition);
        }
        
        .footer-section a:hover {
            color: var(--gold);
            transform: translateX(5px);
        }
        
        .social-icons {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }
        
        .social-icons a {
            font-size: 1.3rem;
            transition: var(--transition);
            width: 45px;
            height: 45px;
            border-radius: 50%;
            background-color: rgba(255,255,255,0.1);
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .social-icons a:hover {
            transform: translateY(-5px);
            background-color: var(--gold);
            color: var(--dark-brown);
        }
        
        .copyright {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid rgba(255,255,255,0.1);
            color: rgba(255,255,255,0.5);
            font-size: 0.9rem;
        }
        
        /* Parisian Cafe Elements */
        .cafe-elements {
            position: absolute;
            pointer-events: none;
            z-index: 1;
        }
        
        .croissant {
            position: absolute;
            width: 50px;
            height: 25px;
            background-color: var(--gold);
            border-radius: 50%;
            transform: rotate(45deg);
            opacity: 0.7;
            box-shadow: 0 0 10px rgba(212, 175, 55, 0.5);
        }
        
        .coffee-steam {
            position: absolute;
            width: 25px;
            height: 50px;
            background: linear-gradient(to bottom, transparent, rgba(255,255,255,0.7));
            border-radius: 50%;
            animation: steam 4s ease-in-out infinite;
            filter: blur(2px);
        }
        
        @keyframes steam {
            0% { transform: translateY(0) scale(1); opacity: 0; }
            50% { transform: translateY(-25px) scale(1.3); opacity: 0.6; }
            100% { transform: translateY(-50px) scale(1.6); opacity: 0; }
        }
        
        /* Scroll to top button */
        .scroll-to-top {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 50px;
            height: 50px;
            background: linear-gradient(135deg, var(--gold), var(--brown));
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
            cursor: pointer;
            transition: var(--transition);
            opacity: 0;
            visibility: hidden;
            box-shadow: 0 5px 15px rgba(139, 115, 85, 0.3);
            z-index: 999;
        }
        
        .scroll-to-top.active {
            opacity: 1;
            visibility: visible;
        }
        
        .scroll-to-top:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(139, 115, 85, 0.4);
        }
        
        /* Responsive Design */
        @media (max-width: 1200px) {
            .container {
                max-width: 1000px;
            }
        }
        
        @media (max-width: 992px) {
            .about-content {
                flex-direction: column;
            }
            
            .services {
                flex-direction: column;
            }
            
            .stream {
                width: 100%;
            }
            
            .footer-content {
                flex-direction: column;
                gap: 40px;
            }
            
            .parisian-decoration {
                display: none;
            }
            
            .financial-grid {
                grid-template-columns: 1fr;
            }
            
            .team-members {
                flex-direction: column;
                align-items: center;
                gap: 40px;
            }
            
            .menu-items {
                grid-template-columns: 1fr;
            }
            
            h1 {
                font-size: 3rem;
            }
            
            h2 {
                font-size: 2.2rem;
            }
        }
        
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2.8rem;
            }
            
            nav ul {
                display: none;
            }
            
            .mobile-menu-btn {
                display: block;
            }
            
            section {
                padding: 80px 0;
            }
            
            .order-container {
                padding: 30px 20px;
            }
            
            .order-item {
                flex-direction: column;
                gap: 15px;
                text-align: center;
            }
            
            .item-info {
                flex-direction: column;
            }
        }
        
        @media (max-width: 576px) {
            .hero h1 {
                font-size: 2.2rem;
            }
            
            .hero p {
                font-size: 1.1rem;
            }
            
            .btn {
                padding: 12px 25px;
                font-size: 1rem;
            }
            
            .section-title h2 {
                font-size: 1.8rem;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header id="header">
        <div class="container header-content">
            <div class="logo"><i class="fas fa-crown"></i>FAYRIZ <span>NIGHT</span></div>
            <nav>
                <ul>
                    <li><a href="#home">Home</a></li>
                    <li><a href="#about">About</a></li>
                    <li><a href="#menu">Our Menu</a></li>
                    <li><a href="#order">Order Now</a></li>
                    <li><a href="#team">Creative Team</a></li>
                    <li><a href="#services">Services</a></li>
                    <li><a href="#business">Business Model</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="parisian-decoration decoration-1"><i class="fas fa-crown"></i></div>
        <div class="parisian-decoration decoration-2"><i class="fas fa-mug-hot"></i></div>
        <div class="parisian-decoration decoration-3"><i class="fas fa-croissant"></i></div>
        
        <div class="cafe-elements" style="top: 20%; right: 10%;">
            <div class="coffee-steam"></div>
        </div>
        
        <div class="cafe-elements" style="top: 70%; left: 5%;">
            <div class="croissant"></div>
        </div>
        
        <div class="container hero-content">
            <h1>Fayriz Night</h1>
            <p>Experience the Charm of Parisian Cafés in the Digital World</p>
            <a href="#order" class="btn">Order Now</a>
        </div>
    </section>

    <!-- About Section -->
    <section class="section-light" id="about">
        <div class="container">
            <div class="section-title">
                <h2>Our Story</h2>
            </div>
            <div class="about-content">
                <div class="about-text">
                    <p>Fayriz Night is a pioneering virtual café concept that merges authentic Parisian café culture with the digital age. We offer an online café and lifestyle community featuring French and international pastries, immersive livestreams, and café-themed products.</p>
                    <p>Our unique blend of Parisian charm and digital accessibility creates a warm, inviting space where people can connect, relax, and enjoy the comforts of a French café from anywhere in the world.</p>
                    <p>Founded by passionate entrepreneurs, Fayriz Night transforms the traditional café experience into a digital-first community that celebrates connection, creativity, and the simple pleasures of life.</p>
                </div>
                <div class="about-image" style="background-image: url('https://images.unsplash.com/photo-1559925393-8be0ec4767c8?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1770&q=80')">
                    <!-- Image will be displayed via CSS background-image -->
                </div>
            </div>
        </div>
    </section>

    <!-- Menu Section -->
    <section class="section-beige" id="menu">
        <div class="container">
            <div class="section-title">
                <h2>Our Signature Pastries</h2>
            </div>
            <div class="menu-intro">
                <p>Indulge in our exquisite selection of handcrafted pastries, each made with the finest ingredients and inspired by Parisian patisserie traditions. From delicate crinkles to decadent cheesecakes, every bite transports you to a Parisian café.</p>
            </div>
            <div class="menu-items">
                <div class="menu-item">
                    <div class="menu-item-icon">
                        <i class="fas fa-cookie"></i>
                    </div>
                    <div class="menu-item-content">
                        <div class="menu-item-name">
                            <span>Crinkles</span>
                            <span class="menu-item-price">₱15</span>
                        </div>
                        <p class="menu-item-description">Soft, chewy cookies with a delicate powdered sugar coating. Our crinkles melt in your mouth with every bite, offering the perfect balance of sweetness and texture.</p>
                        <span class="menu-item-tag">Bestseller</span>
                    </div>
                </div>
                
                <div class="menu-item">
                    <div class="menu-item-icon">
                        <i class="fas fa-birthday-cake"></i>
                    </div>
                    <div class="menu-item-content">
                        <div class="menu-item-name">
                            <span>Éclair</span>
                            <span class="menu-item-price">₱50</span>
                        </div>
                        <p class="menu-item-description">Classic French pastry with a light choux dough shell filled with rich vanilla cream and topped with a glossy chocolate glaze. An authentic taste of Paris in every bite.</p>
                        <span class="menu-item-tag">French Classic</span>
                    </div>
                </div>
                
                <div class="menu-item">
                    <div class="menu-item-icon">
                        <i class="fas fa-cheese"></i>
                    </div>
                    <div class="menu-item-content">
                        <div class="menu-item-name">
                            <span>Oreo Cheesecake</span>
                            <span class="menu-item-price">₱95</span>
                        </div>
                        <p class="menu-item-description">Creamy, rich cheesecake with a chocolate cookie crust, loaded with Oreo pieces throughout and topped with more cookie crumbles. A decadent treat for true dessert lovers.</p>
                        <span class="menu-item-tag">Customer Favorite</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Order Section -->
    <section class="order-section" id="order">
        <div class="container">
            <div class="section-title">
                <h2>Place Your Order</h2>
            </div>
            <div class="order-container">
                <form id="orderForm" class="order-form">
                    <div class="form-group">
                        <label for="customerName">Full Name</label>
                        <input type="text" id="customerName" name="customerName" required>
                    </div>
                    
                    <div class="form-group">
                        <label for="customerEmail">Email Address</label>
                        <input type="email" id="customerEmail" name="customerEmail" required>
                    </div>
                    
                    <div class="form-group">
                        <label for="customerPhone">Phone Number</label>
                        <input type="tel" id="customerPhone" name="customerPhone" required>
                    </div>
                    
                    <div class="form-group">
                        <label for="deliveryAddress">Delivery Address</label>
                        <textarea id="deliveryAddress" name="deliveryAddress" rows="3" required></textarea>
                    </div>
                    
                    <div class="form-group">
                        <label for="deliveryDate">Preferred Delivery Date</label>
                        <input type="date" id="deliveryDate" name="deliveryDate" required>
                    </div>
                    
                    <div class="form-group">
                        <label>Select Your Items</label>
                        <div class="order-items">
                            <div class="order-item">
                                <div class="item-info">
                                    <span>Crinkles</span>
                                    <span class="menu-item-price">₱15 each</span>
                                </div>
                                <div class="item-quantity">
                                    <button type="button" class="quantity-btn" data-item="crinkles" data-action="decrease">-</button>
                                    <input type="number" class="quantity-input" id="crinklesQuantity" value="0" min="0" data-price="15" readonly>
                                    <button type="button" class="quantity-btn" data-item="crinkles" data-action="increase">+</button>
                                </div>
                                <div class="item-total" id="crinklesTotal">₱0</div>
                            </div>
                            
                            <div class="order-item">
                                <div class="item-info">
                                    <span>Éclair</span>
                                    <span class="menu-item-price">₱50 each</span>
                                </div>
                                <div class="item-quantity">
                                    <button type="button" class="quantity-btn" data-item="eclair" data-action="decrease">-</button>
                                    <input type="number" class="quantity-input" id="eclairQuantity" value="0" min="0" data-price="50" readonly>
                                    <button type="button" class="quantity-btn" data-item="eclair" data-action="increase">+</button>
                                </div>
                                <div class="item-total" id="eclairTotal">₱0</div>
                            </div>
                            
                            <div class="order-item">
                                <div class="item-info">
                                    <span>Oreo Cheesecake</span>
                                    <span class="menu-item-price">₱95 each</span>
                                </div>
                                <div class="item-quantity">
                                    <button type="button" class="quantity-btn" data-item="cheesecake" data-action="decrease">-</button>
                                    <input type="number" class="quantity-input" id="cheesecakeQuantity" value="0" min="0" data-price="95" readonly>
                                    <button type="button" class="quantity-btn" data-item="cheesecake" data-action="increase">+</button>
                                </div>
                                <div class="item-total" id="cheesecakeTotal">₱0</div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="order-summary">
                        <div class="summary-row">
                            <span>Subtotal:</span>
                            <span id="subtotal">₱0</span>
                        </div>
                        <div class="summary-row">
                            <span>Delivery Fee:</span>
                            <span id="deliveryFee">₱50</span>
                        </div>
                        <div class="summary-row summary-total">
                            <span>Total:</span>
                            <span id="totalAmount">₱50</span>
                        </div>
                    </div>
                    
                    <button type="submit" class="btn btn-order">Place Order</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Order Confirmation Modal -->
    <div class="modal" id="orderModal">
        <div class="modal-content">
            <div class="modal-icon">
                <i class="fas fa-check-circle"></i>
            </div>
            <h3>Order Confirmed!</h3>
            <p>Thank you for your order. We'll contact you shortly to confirm the details.</p>
            
            <div class="order-details" id="orderDetails">
                <!-- Order details will be inserted here by JavaScript -->
            </div>
            
            <button class="btn btn-close" id="closeModal">Close</button>
        </div>
    </div>

    <!-- Creative Team Section -->
    <section class="section-light" id="team">
        <div class="container">
            <div class="section-title">
                <h2>Our Creative Team</h2>
            </div>
            <div class="creative-team">
                <div class="team-image" style="background-image: url('https://images.unsplash.com/photo-1559925393-8be0ec4767c8?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1770&q=80')">
                    <!-- Image will be displayed via CSS background-image -->
                </div>
                <p>Our creative vision is brought to life by a passionate team of entrepreneurs and artists who share a love for Parisian culture and digital innovation. Together, we're redefining what a café experience can be in the modern world.</p>
                
                <div class="team-members">
                    <div class="team-member">
                        <div class="member-icon">
                            <i class="fas fa-palette"></i>
                        </div>
                        <div class="member-name">Rizziella Morales</div>
                        <div class="member-role">Creative Director</div>
                    </div>
                    <div class="team-member">
                        <div class="member-icon">
                            <i class="fas fa-cogs"></i>
                        </div>
                        <div class="member-name">Fatima Zohra Ali</div>
                        <div class="member-role">Operations Lead</div>
                    </div>
                    <div class="team-member">
                        <div class="member-icon">
                            <i class="fas fa-bullhorn"></i>
                        </div>
                        <div class="member-name">Faye Villaluz</div>
                        <div class="member-role">Marketing Director</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Mission & Vision -->
    <section class="section-blush">
        <div class="container">
            <div class="about-content">
                <div class="about-image" style="background-image: url('https://images.unsplash.com/photo-1445116572660-236099ec97a0?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1742&q=80')">
                    <!-- Image will be displayed via CSS background-image -->
                </div>
                <div class="about-text">
                    <h2>Mission & Vision</h2>
                    <p>Our mission is to spread the warmth and connection of Parisian café culture globally through technology. We believe that everyone deserves a cozy corner where they can unwind, connect with others, and enjoy quality food and beverages.</p>
                    <p>Our vision is to become the leading digital café community, recognized for our authentic Parisian aesthetic, relaxing ambiance, and commitment to fostering meaningful connections in an increasingly digital world.</p>
                    <p>By blending traditional café elements with modern technology, we're creating a space that feels both familiar and innovative—a place where the past and future of café culture meet.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="section-light" id="services">
        <div class="container">
            <div class="section-title">
                <h2>Our Services</h2>
            </div>
            <div class="services">
                <div class="service">
                    <div class="service-icon">
                        <i class="fas fa-mug-hot"></i>
                    </div>
                    <h3>Virtual Café</h3>
                    <p>Immerse yourself in our digital café environment with live streams, virtual events, and interactive experiences that recreate the ambiance of a Parisian café.</p>
                </div>
                <div class="service">
                    <div class="service-icon">
                        <i class="fas fa-shopping-bag"></i>
                    </div>
                    <h3>Online Shop</h3>
                    <p>Browse our curated selection of French and international pastries, coffee blends, and café-themed merchandise delivered directly to your doorstep.</p>
                </div>
                <div class="service">
                    <div class="service-icon">
                        <i class="fas fa-users"></i>
                    </div>
                    <h3>Community Hub</h3>
                    <p>Join our growing community of café enthusiasts, participate in virtual workshops, and connect with like-minded individuals from around the world.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Business Model -->
    <section class="section-beige" id="business">
        <div class="container">
            <div class="section-title">
                <h2>Business Model</h2>
            </div>
            <div class="about-text">
                <p>Fayriz Night employs a multi-stream revenue model designed for scalability and sustainability. Our diverse income sources ensure stability while allowing us to focus on community building and customer experience.</p>
            </div>
            
            <div class="revenue-streams">
                <div class="stream">
                    <div class="stream-icon">
                        <i class="fas fa-store"></i>
                    </div>
                    <div>
                        <h3>Online Shop Sales</h3>
                        <p>Revenue from pastry boxes, coffee subscriptions, and café merchandise sold through our e-commerce platform.</p>
                    </div>
                </div>
                <div class="stream">
                    <div class="stream-icon">
                        <i class="fas fa-crown"></i>
                    </div>
                    <div>
                        <h3>Premium Subscriptions</h3>
                        <p>Monthly memberships offering exclusive content, early access to new products, and special discounts.</p>
                    </div>
                </div>
                <div class="stream">
                    <div class="stream-icon">
                        <i class="fas fa-handshake"></i>
                    </div>
                    <div>
                        <h3>Sponsorships & Partnerships</h3>
                        <p>Collaborations with brands that align with our values and aesthetic, featuring their products in our content.</p>
                    </div>
                </div>
                <div class="stream">
                    <div class="stream-icon">
                        <i class="fas fa-film"></i>
                    </div>
                    <div>
                        <h3>Content Monetization</h3>
                        <p>Revenue from platform partnerships, advertising, and branded content creation across social media.</p>
                    </div>
                </div>
            </div>
            
            <div class="about-text" style="margin-top: 50px;">
                <h3>Financial Projections</h3>
                <p>With an estimated initial investment of ₱2,500,000, we project reaching profitability within 6-8 months. Our conservative estimates show a potential ROI of 150% within the first year, scaling to 300% by the end of year two as we expand our product offerings and community reach.</p>
            </div>
            
            <div class="financial-grid">
                <div class="financial-card">
                    <h3>Initial Investment</h3>
                    <div class="amount">₱2,500,000</div>
                    <div class="amount-description">For platform development, inventory, and marketing</div>
                </div>
                <div class="financial-card">
                    <h3>Monthly Revenue (Year 1)</h3>
                    <div class="amount">₱350,000</div>
                    <div class="amount-description">Average monthly revenue in first year</div>
                </div>
                <div class="financial-card">
                    <h3>Monthly Revenue (Year 2)</h3>
                    <div class="amount">₱650,000</div>
                    <div class="amount-description">Projected monthly revenue in second year</div>
                </div>
                <div class="financial-card">
                    <h3>Payback Period</h3>
                    <div class="amount">7 Months</div>
                    <div class="amount-description">Estimated time to recoup initial investment</div>
                </div>
            </div>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="cta">
        <div class="container">
            <h2>Join the Fayriz Night Experience</h2>
            <p>Be part of our growing community and experience the future of café culture.</p>
            <a href="#order" class="btn">Order Now</a>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>Fayriz Night</h3>
                    <p>A Digital Parisian Café Experience</p>
                    <div class="social-icons">
                        <a href="https://www.tiktok.com/@fayriz.night?_r=1&_t=ZS-915bfRqf9Iw" target="_blank" title="Follow us on TikTok">
                            <i class="fab fa-tiktok"></i>
                        </a>
                        <a href="https://www.facebook.com/profile.php?id=61582576805263" target="_blank" title="Follow us on Facebook">
                            <i class="fab fa-facebook"></i>
                        </a>
                        <a href="https://www.instagram.com/fayriznight?igsh=dTNwcTBkMDB4eDJ3" target="_blank" title="Follow us on Instagram">
                            <i class="fab fa-instagram"></i>
                        </a>
                    </div>
                </div>
                <div class="footer-section">
                    <h3>Contact Us</h3>
                    <p><i class="fas fa-envelope"></i> fayriznight@gmail.com</p>
                    <p><i class="fas fa-phone"></i> 09949572382</p>
                    <p><i class="fas fa-map-marker-alt"></i> Cavite, Philippines</p>
                </div>
                <div class="footer-section">
                    <h3>Quick Links</h3>
                    <a href="#home">Home</a>
                    <a href="#about">About</a>
                    <a href="#menu">Our Menu</a>
                    <a href="#order">Order Now</a>
                    <a href="#team">Creative Team</a>
                    <a href="#services">Services</a>
                    <a href="#business">Business Model</a>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2025 Fayriz Night. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <!-- Scroll to top button -->
    <div class="scroll-to-top" id="scrollToTop">
        <i class="fas fa-chevron-up"></i>
    </div>

    <script>
        // Order System JavaScript
        document.addEventListener('DOMContentLoaded', function() {
            // Quantity buttons functionality
            const quantityButtons = document.querySelectorAll('.quantity-btn');
            const subtotalElement = document.getElementById('subtotal');
            const totalElement = document.getElementById('totalAmount');
            const deliveryFee = 50;
            
            // Update item total and overall total
            function updateTotals() {
                let subtotal = 0;
                
                // Calculate subtotal for each item
                document.querySelectorAll('.quantity-input').forEach(input => {
                    const quantity = parseInt(input.value);
                    const price = parseInt(input.dataset.price);
                    const itemTotal = quantity * price;
                    
                    // Update item total display
                    const itemId = input.id.replace('Quantity', 'Total');
                    document.getElementById(itemId).textContent = `₱${itemTotal}`;
                    
                    subtotal += itemTotal;
                });
                
                // Update subtotal and total
                subtotalElement.textContent = `₱${subtotal}`;
                totalElement.textContent = `₱${subtotal + deliveryFee}`;
            }
            
            // Add event listeners to quantity buttons
            quantityButtons.forEach(button => {
                button.addEventListener('click', function() {
                    const item = this.dataset.item;
                    const action = this.dataset.action;
                    const input = document.getElementById(`${item}Quantity`);
                    let value = parseInt(input.value);
                    
                    if (action === 'increase') {
                        value++;
                    } else if (action === 'decrease' && value > 0) {
                        value--;
                    }
                    
                    input.value = value;
                    updateTotals();
                });
            });
            
            // Form submission
            const orderForm = document.getElementById('orderForm');
            const orderModal = document.getElementById('orderModal');
            const orderDetails = document.getElementById('orderDetails');
            const closeModal = document.getElementById('closeModal');
            
            orderForm.addEventListener('submit', function(e) {
                e.preventDefault();
                
                // Check if at least one item is selected
                const crinklesQty = parseInt(document.getElementById('crinklesQuantity').value);
                const eclairQty = parseInt(document.getElementById('eclairQuantity').value);
                const cheesecakeQty = parseInt(document.getElementById('cheesecakeQuantity').value);
                
                if (crinklesQty === 0 && eclairQty === 0 && cheesecakeQty === 0) {
                    alert('Please select at least one item to order.');
                    return;
                }
                
                // Gather order details
                const orderData = {
                    name: document.getElementById('customerName').value,
                    email: document.getElementById('customerEmail').value,
                    phone: document.getElementById('customerPhone').value,
                    address: document.getElementById('deliveryAddress').value,
                    date: document.getElementById('deliveryDate').value,
                    items: {
                        crinkles: crinklesQty,
                        eclair: eclairQty,
                        cheesecake: cheesecakeQty
                    },
                    subtotal: parseInt(subtotalElement.textContent.replace('₱', '')),
                    delivery: deliveryFee,
                    total: parseInt(totalElement.textContent.replace('₱', ''))
                };
                
                // Display order details in modal
                let itemsHtml = '';
                if (orderData.items.crinkles > 0) {
                    itemsHtml += `<p>Crinkles: ${orderData.items.crinkles} x ₱15 = ₱${orderData.items.crinkles * 15}</p>`;
                }
                if (orderData.items.eclair > 0) {
                    itemsHtml += `<p>Éclair: ${orderData.items.eclair} x ₱50 = ₱${orderData.items.eclair * 50}</p>`;
                }
                if (orderData.items.cheesecake > 0) {
                    itemsHtml += `<p>Oreo Cheesecake: ${orderData.items.cheesecake} x ₱95 = ₱${orderData.items.cheesecake * 95}</p>`;
                }
                
                orderDetails.innerHTML = `
                    <p><strong>Order for:</strong> ${orderData.name}</p>
                    <p><strong>Contact:</strong> ${orderData.phone} | ${orderData.email}</p>
                    <p><strong>Delivery to:</strong> ${orderData.address}</p>
                    <p><strong>Delivery Date:</strong> ${orderData.date}</p>
                    <div style="margin-top: 15px; border-top: 1px solid #ddd; padding-top: 10px;">
                        ${itemsHtml}
                        <p><strong>Subtotal:</strong> ₱${orderData.subtotal}</p>
                        <p><strong>Delivery Fee:</strong> ₱${orderData.delivery}</p>
                        <p><strong>Total:</strong> ₱${orderData.total}</p>
                    </div>
                `;
                
                // Show modal
                orderModal.style.display = 'flex';
                
                // In a real application, you would send this data to a server here
                console.log('Order submitted:', orderData);
            });
            
            // Close modal
            closeModal.addEventListener('click', function() {
                orderModal.style.display = 'none';
                // Reset form
                orderForm.reset();
                // Reset quantities
                document.querySelectorAll('.quantity-input').forEach(input => {
                    input.value = 0;
                });
                updateTotals();
            });
            
            // Close modal when clicking outside
            window.addEventListener('click', function(e) {
                if (e.target === orderModal) {
                    orderModal.style.display = 'none';
                    // Reset form
                    orderForm.reset();
                    // Reset quantities
                    document.querySelectorAll('.quantity-input').forEach(input => {
                        input.value = 0;
                    });
                    updateTotals();
                }
            });
            
            // Set minimum date for delivery to today
            const today = new Date().toISOString().split('T')[0];
            document.getElementById('deliveryDate').min = today;
            
            // Simple smooth scrolling for navigation links
            document.querySelectorAll('a[href^="#"]').forEach(anchor => {
                anchor.addEventListener('click', function (e) {
                    e.preventDefault();
                    document.querySelector(this.getAttribute('href')).scrollIntoView({
                        behavior: 'smooth'
                    });
                });
            });
            
            // Add floating cafe elements
            const sections = document.querySelectorAll('section');
            
            sections.forEach(section => {
                // Add some random cafe elements
                if (section.id !== 'home') {
                    for (let i = 0; i < 3; i++) {
                        const cafeElement = document.createElement('div');
                        cafeElement.className = 'cafe-elements';
                        cafeElement.style.top = `${Math.random() * 80 + 10}%`;
                        cafeElement.style.left = `${Math.random() * 80 + 10}%`;
                        
                        const elementType = Math.random() > 0.5 ? 'coffee-steam' : 'croissant';
                        const element = document.createElement('div');
                        element.className = elementType;
                        
                        cafeElement.appendChild(element);
                        section.appendChild(cafeElement);
                    }
                }
            });
            
            // Header scroll effect
            const header = document.getElementById('header');
            const scrollToTopBtn = document.getElementById('scrollToTop');
            
            window.addEventListener('scroll', function() {
                if (window.scrollY > 100) {
                    header.classList.add('scrolled');
                    scrollToTopBtn.classList.add('active');
                } else {
                    header.classList.remove('scrolled');
                    scrollToTopBtn.classList.remove('active');
                }
            });
            
            // Scroll to top functionality
            scrollToTopBtn.addEventListener('click', function() {
                window.scrollTo({
                    top: 0,
                    behavior: 'smooth'
                });
            });
            
            // Add fade-in animation to elements when they come into view
            const observerOptions = {
                threshold: 0.1,
                rootMargin: '0px 0px -50px 0px'
            };
            
            const observer = new IntersectionObserver(function(entries) {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.style.opacity = 1;
                        entry.target.style.transform = 'translateY(0)';
                    }
                });
            }, observerOptions);
            
            // Observe elements for animation
            document.querySelectorAll('.about-content, .service, .stream, .financial-card, .team-member, .menu-item').forEach(el => {
                el.style.opacity = 0;
                el.style.transform = 'translateY(20px)';
                el.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
                observer.observe(el);
            });
        });
    </script>
</body>
</html>
