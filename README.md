# Tractix - AI-Powered Learning Platform

A modern, responsive website for Tractix, an AI-powered learning platform that helps users achieve their career goals through personalized learning paths.

## 🚀 Features

### Core Functionality
- **AI Chatbot**: Integrated Gemini AI assistant for user support
- **Multi-step Signup Flow**: Comprehensive user registration with career assessment quiz
- **Vanta.js Background**: Beautiful animated fog background effect
- **Responsive Design**: Optimized for all device sizes
- **Modern UI/UX**: Clean, professional interface with smooth animations

### Technical Features
- **Static Site**: Built with Framer and exported as static HTML
- **AI Integration**: Gemini AI API for intelligent chatbot responses
- **Form Validation**: Client-side validation for signup and quiz forms
- **Progress Tracking**: Visual progress indicators for multi-step processes
- **File Upload**: Resume upload functionality
- **Dynamic Forms**: Conditional form fields and skill management

## 📁 Project Structure

```
tractix-website/
├── page.html                 # Homepage
├── registration/
│   └── page.html            # Signup and quiz flow
├── documents/
│   ├── talkee-privacy-policy/
│   └── talkee-terms-of-service/
├── blog/
│   ├── page.html            # Blog listing page
│   ├── 7-smart-strategies-to-boost-your-ielts-speaking-score/
│   ├── how-to-sound-more-natural-in-english/
│   ├── why-live-conversation-matters-more-than-grammar/
│   ├── why-mistakes-are-the-fastest-way-to-learn/
│   ├── 5-quick-ways-to-practice-english-every-day/
│   └── how-to-stay-consistent-when-learning-a-language/
└── README.md
```

## 🛠️ Technologies Used

- **HTML5**: Semantic markup and structure
- **CSS3**: Modern styling with custom animations
- **JavaScript**: Interactive functionality and form handling
- **Vanta.js**: Animated background effects
- **Three.js**: 3D rendering for background animations
- **Gemini AI**: AI-powered chatbot functionality
- **Framer**: Design and export platform

## 🎨 Design Features

### Color Scheme
- **Primary Green**: #BBF451 (Tractix brand color)
- **Background**: Vanta.js fog animation with pastel greens
- **Text**: #181818 (dark gray)
- **Accents**: Various shades of green and white

### Typography
- **Primary Font**: Aileron (sans-serif)
- **Secondary Font**: Atma (for logo/branding)

### Animations
- Smooth hover effects
- Progress indicators
- Background fog animation
- Form transitions

## 🤖 AI Chatbot

The website features an intelligent AI chatbot powered by Gemini AI that:
- Provides context-aware responses about Tractix
- Assists users with signup and navigation
- Answers questions about the platform and services
- Maintains conversation history during sessions

## 📝 Signup Flow

### Step 1: Basic Information
- Name, age, phone number, email
- Work designation
- Resume upload (optional)
- Skills (optional)
- Referral source (optional)

### Step 2: Career Assessment Quiz
- Current role (with "Other" option)
- Target career goal (with "Other" option)
- Years of experience
- Multiple skill sets management

### Features
- Progress indicators
- Form validation
- Back/Next navigation
- Dynamic "Other" input fields
- Skill tag management

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/tractix-website.git
   cd tractix-website
   ```

2. **Open in browser**
   - Simply open `page.html` in your web browser
   - Or serve using a local server:
   ```bash
   python -m http.server 8000
   # Then visit http://localhost:8000
   ```

3. **AI Chatbot Setup**
   - The chatbot is pre-configured with a Gemini AI API key
   - For production, replace the API key with your own

## 📱 Responsive Design

The website is fully responsive and optimized for:
- Desktop (1440px+)
- Tablet (810px - 1439px)
- Mobile (up to 809px)

## 🔧 Customization

### Changing Colors
Update the CSS custom properties in the HTML files:
```css
--token-63b0739b-1a80-4482-abce-eb307b7c9d34: rgb(255, 255, 255);
--token-71403775-bd61-4b8b-ac79-c4ede590a13a: rgb(24, 24, 24);
```

### Modifying Vanta.js Background
Update the VANTA.FOG configuration in the script tags:
```javascript
VANTA.FOG({
    el: "body",
    highlightColor: 0xbeffd9,
    midtoneColor: 0xcbeacb,
    lowlightColor: 0xaaffd4,
    baseColor: 0xffffff
})
```

## 📄 License

This project is proprietary to Tractix. All rights reserved.

## 🤝 Contributing

This is a private project. For questions or support, please contact the Tractix team.

## 📞 Support

For technical support or questions about the platform, use the AI chatbot integrated into the website or contact the development team.

---

**Built with ❤️ for Tractix**
