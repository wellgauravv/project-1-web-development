HEY GAURAV THIS SIDE , today i learnt the basics of web development usnig html and i created a small website for travel destinations & booking. 


# 🌍 Travel Hub - Your Next Adventure Starts Here


Welcome to **Travel Hub**, a simple yet informative HTML-based travel website prototype. This project showcases travel destinations, packages, photos, and helpful resources for planning your next journey. Ideal for beginners learning HTML, or anyone building a travel-themed web page.

---

## ✨ Features

- 🏙️ Popular travel destinations with descriptions
- 🧳 Travel packages displayed in a clean HTML table
- 📸 Image gallery showcasing travel spots
- 🔗 Useful external travel resources (e.g., Lonely Planet, TripAdvisor)
- 📞 Contact information section
- 🌐 Modern semantic HTML structure with comments and emojis

---

## 🚀 Getting Started

### Prerequisites

To view or edit this project, you just need a modern web browser and a text editor (e.g., VS Code, Sublime, Notepad++).

### Running the Project

1. Clone or download the repository.
2. Open the `index.html` file in any web browser.
3. Explore the sections and enjoy the content!

---

## 📁 File Structure

```plaintext
travel-hub/
│
├── index.html      # Main HTML file
├── README.md       # Project documentation (this file)
└── assets/         # (Optional) Place for images or CSS if you expand the project



<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Explore the World with Us | Travel hub </title><!-- website title -->
</head>
<body>

    <!-- Website Header -->
    <h1>🌎 Travel Hub - Your Next Adventure Starts Here</h1>
    <p><em>Feeling lonely ?</em>  We're here to turn your travel dreams into reality.</p><!-- em stands for italiac font-->
    <hr><br>

    <!-- Travel Destinations   -->
    <h2>✈️ Popular Destinations</h2><!-- emoji used by mac -->
    <p>Take a look at some of the most loved spots by our travelers:</p>
    
    <ul><!-- unorderd list-->
        <li><strong>Paris, France</strong> - The City of Lights & Love</li><!-- list items--><!-- strong is preffered in modern html lang for bold text-->
        <li><strong>Tokyo, Japan</strong> - A perfect blend of tradition and technology</li>
        <li><strong>Bali, Indonesia</strong> - Serenity, beaches, and lush green escapes</li>
        <li><strong>New York, USA</strong> - The city that never sleeps</li>
        <li><strong>Rome, Italy</strong> - History, culture, and amazing cuisine</li>
    </ul>
    <hr><br>

    <!-- Travel Packages Table: 3*4 format  -->
    <h2> 🎒 Travel Packages Just for You </h2>
    <p>Pick a package that suits your budget and travel style:</p>

    <table border="4"><!-- forgot the modern synonym of border!-->
        <thead><!--for table heading-->
            <tr>
                <th>Destination</th>
                <th>Duration</th>
                <th>Price (USD)</th>
            </tr>
        </thead>
        <tbody><!--for table body-->
            <tr>
                <td>Paris</td>
                <td>5 Days / 4 Nights</td>
                <td>$999</td>
            </tr>
            <tr>
                <td>Tokyo</td>
                <td>7 Days / 6 Nights</td>
                <td>$1350</td>
            </tr>
            <tr>
                <td>Bali</td>
                <td>6 Days / 5 Nights</td>
                <td>$799</td>
            </tr>
        </tbody>
    </table>

    <p><strong>What's included:</strong> Flights ✈️, 3/4 star hotels 🏨, guided tours 🗺️, and local experiences!</p>
    <hr><br>

    <!-- Images Section  -->
    <h2>📸 Sneak Peek of Your Journey</h2>
    <p>Here's a glimpse of the adventures waiting for you:</p>

    <!-- Images of destinations -->
    <img src="https://imgs.search.brave.com/aUxQDl-jzNPES8fX5YMZVBTHWitQgsTHaSICTB16rfg/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly93d3cu/cGxhbmV0d2FyZS5j/b20vd3BpbWFnZXMv/MjAxOS8xMC9zd2l0/emVybGFuZC1pbi1w/aWN0dXJlcy1tb3N0/LWJlYXV0aWZ1bC1w/bGFjZXMtaW50ZXJs/YWtlbi5qcGc" alt="switzerland" width="400" height="300"><!-- image download using google-->
    <img src="https://imgs.search.brave.com/jmwcEnP3SHoVRQfDAa9T8mqO5e1qtm2Q6wLogeV6QuU/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly90cmF2/ZWxhbmRob21lLmNv/bS93cC1jb250ZW50/L3VwbG9hZHMvMjAy/NC8wNy9Lb2JsZW56/LUdlcm1hbnktaW4t/UGljdHVyZXMtdHJh/dmVsLWFuZC1ob21l/LW1vc3QtYmVhdXRp/ZnVsLXBsYWNlcy1p/bi1HZXJtYW55LXBo/b3RvZ3JhcGhlcnMt/ZHJlYW0ud2VicA" alt="germany" width="400" height="300"><!-- alt: alternate text if image is not loaded on the web-->
    <img src="https://imgs.search.brave.com/2ZYL29QDYvSJ1g6v3vgbP9_7YDj3Y7DsHTVFlkWQKtA/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9naXJs/ZWF0d29ybGQubmV0/L3dwLWNvbnRlbnQv/dXBsb2Fkcy8yMDE4/LzAxLzU2NjdhZTQ0/LTlmMjItNGQzNi1i/NTg5LTUxODI5OTIy/YzZkMC5qcGc" alt="Bali" width="400" height="300">
    
    <hr><br>

    <!-- Hyperlinks -->
    <h2>🔗 Helpful Resources</h2>
    <p>Need help planning or want to explore more? Check these out:</p>
    <ol><!--ordered lists-->
        <li><a href="https://www.lonelyplanet.com/" target="_blank">Lonely Planet -Travel Guides & Tips</a></li><!-- random websites taken from google-->
        <li><a href="https://www.tripadvisor.com/" target="_blank">TripAdvisor - Hotels, Reviews & Attractions</a></li>
    </ol>
    <hr><br>

    <!-- Contact Section -->
    <h2>📞 Get in Touch</h2>
    <p>We're just a message away! Let's plan something unforgettable together.</p>
    <p>
        <strong>Email:</strong> hello@travelhub.com<br>
        <strong>Phone:</strong> +91 689889X896<br>
        <strong>Office:</strong> 11/27,TUFAAN NAGRI, Andheri Gali (420/ PATAL LOK)
    </p>
    <hr><br>

    

</body>
</html>

