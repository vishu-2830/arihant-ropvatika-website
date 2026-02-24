# Arihant Ropvatika - Premium Sugarcane Nursery Website

A professional website for Arihant Ropvatika, a leading sugarcane plant nursery located in Vasagade, Kolhapur, Maharashtra.

## About

Arihant Ropvatika is a trusted name in sugarcane cultivation, providing high-quality, disease-free sugarcane plants to farmers across Maharashtra. Located in Vasagde, Tal-Karvir, District Kolhapur, we specialize in various sugarcane varieties suitable for different soil and climate conditions.

## Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Professional UI**: Modern, agricultural-themed design with green color scheme
- **Product Showcase**: Detailed information about different sugarcane varieties
- **Contact Form**: Easy way for customers to reach out
- **Social Media Integration**: Links to Instagram and other social platforms
- **SEO Optimized**: Clean, semantic HTML structure

## Technology Stack

- **Backend**: Python Flask
- **Frontend**: HTML5, CSS3, Bootstrap 5
- **Icons**: Font Awesome 6
- **Styling**: Custom CSS with animations and transitions

## Installation

### Prerequisites

- Python 3.7 or higher
- pip (Python package installer)

### Setup Instructions

1. **Clone or download the project files**
   ```bash
   # If using git
   git clone <repository-url>
   cd Arihant_Ropvatika_website
   ```

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On Mac/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**
   ```bash
   python app.py
   ```

5. **Access the website**
   Open your web browser and go to: `http://localhost:5000`

## Project Structure

```
Arihant_Ropvatika_website/
├── app.py                 # Main Flask application
├── requirements.txt        # Python dependencies
├── README.md             # Project documentation
├── templates/            # HTML templates
│   ├── index.html        # Home page
│   ├── about.html        # About us page
│   ├── products.html     # Products page
│   └── contact.html      # Contact page
└── static/               # Static files
    ├── css/
    │   └── style.css     # Custom CSS styles
    ├── js/               # JavaScript files (if needed)
    └── images/           # Image files (if needed)
```

## Pages

### 1. Home Page (`/`)
- Hero section with company introduction
- Key features and services
- Brief about section
- Contact information preview

### 2. About Us (`/about`)
- Company story and mission
- Why choose us section
- Statistics and achievements
- Location information

### 3. Products (`/products`)
- Sugarcane varieties showcase
- Detailed product information
- Quality assurance section
- Order process guide

### 4. Contact (`/contact`)
- Contact form
- Complete contact information
- Business hours
- FAQ section
- Social media links

## Customization

### Adding Your Contact Information

Edit the contact details in `templates/contact.html`:

```html
<!-- Update these sections with your actual information -->
<p>Mobile: +91 YOUR_PHONE_NUMBER</p>
<p>Email: your@email.com</p>
```

### Updating Product Information

Modify the product cards in `templates/products.html` to match your actual sugarcane varieties and prices.

### Adding Images

Place your images in the `static/images/` folder and reference them in HTML templates:

```html
<img src="{{ url_for('static', filename='images/your-image.jpg') }}" alt="Description">
```

## Deployment

### For Production

1. **Set environment variables**:
   ```bash
   export FLASK_ENV=production
   export SECRET_KEY=your-secret-key
   ```

2. **Use a production WSGI server**:
   ```bash
   pip install gunicorn
   gunicorn -w 4 -b 0.0.0.0:5000 app:app
   ```

### Cloud Deployment Options

- **Heroku**: Easy deployment with free tier
- **PythonAnywhere**: Simple Python hosting
- **AWS/Google Cloud**: Scalable cloud hosting
- **DigitalOcean**: Affordable cloud servers

## Security Considerations

- Change the default secret key in `app.py`
- Implement proper form validation
- Add CSRF protection for forms
- Use HTTPS in production
- Implement rate limiting for contact forms

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Support

For any questions or support regarding the website, please contact:

- **Email**: arihantropvatika@email.com
- **Phone**: +91 XXXXXXXXXX
- **Location**: Vasagade, Tal-Karvir, District Kolhapur, Maharashtra

## License

This project is proprietary to Arihant Ropvatika. All rights reserved.

---

**Arihant Ropvatika** - Premium Sugarcane Plants Nursery  
*Quality Assured, Growth Guaranteed*
