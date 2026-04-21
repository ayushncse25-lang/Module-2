# Module-2
<html>
<head>
    
    <title>Contact Us - FLY BUSINESS</title>
<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}


body {
    background-color: #f4f6f9;
    color: #333;
    line-height: 1.6;
}


nav {
    background-color: #0a2540;
    padding: 15px;
    color: white;
}

nav h2 {
    text-align: center;
    margin-bottom: 10px;
}

nav ul {
    list-style: none;
    text-align: center;
}

nav ul li {
    display: inline-block;
    margin: 0 15px;
}

nav a {
    color: white;
    text-decoration: none;
    font-weight: bold;
}

nav a:hover {
    color: #00b4d8;
}


header {
    text-align: center;
    padding: 25px;
}

header h1 {
    color: #0a2540;
    margin-bottom: 10px;
}


section {
    background: white;
    margin: 20px auto;
    padding: 20px;
    max-width: 750px;
    border-radius: 10px;
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
}


section h2 {
    color: #1d3557;
    margin-bottom: 10px;
}


section div {
    background-color: #e0e0e0;
    height: 200px;
    display: flex;
    justify-content: center;
    align-items: center;
    border-radius: 8px;
    color: #555;
    font-weight: bold;
}

form {
    margin-top: 10px;
}

fieldset {
    border: 1px solid #ccc;
    padding: 15px;
    border-radius: 8px;
}

legend {
    font-weight: bold;
    color: #0a2540;
}


input, select, textarea {
    width: 100%;
    padding: 8px;
    margin-top: 5px;
    border-radius: 5px;
    border: 1px solid #ccc;
}

input:focus, select:focus, textarea:focus {
    border-color: #0a2540;
    outline: none;
}


button {
    background-color: #0a2540;
    color: white;
    padding: 10px 15px;
    border: none;
    margin-top: 10px;
    margin-right: 10px;
    border-radius: 5px;
    cursor: pointer;
}

button:hover {
    background-color: #1d3557;
}

details {
    background: #f1f3f5;
    padding: 10px;
    margin-top: 10px;
    border-radius: 8px;
}

summary {
    font-weight: bold;
    cursor: pointer;
    color: #0a2540;
}

details p {
    margin-top: 5px;
}

hr {
    border: none;
    height: 1px;
    background: #ccc;
    margin: 20px 0;
}

@media (max-width: 600px) {
    nav ul li {
        display: block;
        margin: 10px 0;
    }

    section {
        margin: 10px;
    }
}
</style>
</head>
<body>

    
    <nav>
        <h2 align="center">FLY BUSINESS</h2>
        <ul>
            <li><a href="#">Home</a></li>
            <li><a href=#">Services</a></li>
            <li><a href="#">Careers</a></li>
            <li><a href="#">Contact Us</a></li>
        </ul>
    </nav>

    <hr>

    <header>
        <h1>Contact FLY BUSINESS</h1>
        <p>Get in touch with our experts to transform your business. We provides strategy, consulting, technology, interactive, and operations services.we helps you in organizations improve performance,undergoes digital transformation.</p>
    </header>

    <hr>

    
    <section>
        <h2>Get in Touch</h2>
        <p><strong>Phone:</strong>  986650000</p>
        <p><strong>Email:</strong> contact@flybusiness.com</p>
        <p><strong>Office Address:</strong> Mumbai, Maharashtra, India</p>
        <p><strong>Working Hours:</strong> Monday - Friday, 9:00 AM to 6:00 PM</p>
    </section>

    <hr>

<section>
    <h2>Our Location</h2>
    <div>
        <iframe 
            src="https://www.google.com/maps?q=Mumbai&output=embed"
            width="100%" 
            height="300" 
            style="border:0;"
            allowfullscreen=""
            loading="lazy">
        </iframe>
    </div>
</section>
    
    <section>
        <h2>Send an Inquiry</h2>
        <form>

            <fieldset>
                <legend>Personal Information</legend>

                <label for="name">Full Name:</label><br>
                <input type="text" id="name" name="name" required><br><br>

                <label for="email">Email Address:</label><br>
                <input type="email" id="email" name="email" required><br><br>

                <label for="phone">Phone Number:</label><br>
                <input type="tel" id="phone" name="phone"><br><br>
            </fieldset>

            <br>

            <fieldset>
                <legend>Service Details</legend>

                <label for="service">Service of Interest:</label><br>
                <select id="service" name="service" required>
                    <option value="">-- Select Service --</option>
                    <option>Digital Transformation</option>
                    <option>Cloud Services</option>
                    <option>Cybersecurity</option>
                    <option>Consulting & Strategy</option>
                </select><br><br>

                <label for="message">Your Message:</label><br>
                <textarea id="message" name="message" rows="5" required></textarea><br><br>
            </fieldset>

            <button type="submit">Submit Inquiry</button>
            <button type="reset">Reset</button>

        </form>
    </section>

    <hr>

    
    <section>
        <h2>Frequently Asked Questions</h2>

        <details>
            <summary>What services does FLY BUSINESS provide?</summary>
            <p>Accenture provides services in digital, cloud, security, consulting, and operations.</p>
        </details>

        <details>
            <summary>How can I contact FLY BUSINESS?</summary>
            <p>You can reach us via phone, email, or by submitting the inquiry form above.</p>
        </details>

        <details>
            <summary>Where is FLY BUSINESS located in India?</summary>
            <p>Accenture has offices across India including Mumbai, Pune, Bangalore, and Hyderabad.</p>
        </details>

        <details>
            <summary>Does FLY BUSINESS offer career opportunities?</summary>
            <p>Yes, FLY BUSINESS offers a wide range of career opportunities for freshers and experienced professionals.</p>
        </details>

    </section>

    <hr>

   

</body>
</html>
