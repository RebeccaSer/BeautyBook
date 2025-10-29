# BeautyBook - Salon Booking System 💄

A secure full-stack web application designed specifically for beauty salons, enabling online appointment booking with deposit payments. Built with modern security practices using React.js, Node.js, and PostgreSQL.

![React](https://img.shields.io/badge/React-18.2-blue)
![Node.js](https://img.shields.io/badge/Node.js-Express-green)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Robust-blue)
![Security](https://img.shields.io/badge/Security-First-red)

## ✨ Features

### For Salon Clients
- **Secure Booking**: Encrypted service selection and appointment scheduling
- **Real-time Pricing**: Protected cost calculations with deposit amounts
- **Service Customization**: Add multiple services with quantity selection
- **Secure Payments**: Integrated payment gateways with PCI compliance
- **Booking Management**: Protected rescheduling with policy enforcement
- **Mobile-Friendly**: Responsive design with security headers

### For Salon Owners
- **Multi-Business Support**: Isolated tenant architecture
- **Service Management**: Secure CRUD operations for services
- **Appointment Dashboard**: Protected booking management
- **Payment Tracking**: Secure transaction monitoring
- **Business Analytics**: Protected insights and reporting
- **Policy Enforcement**: Automated secure rule processing

## 🛠 Tech Stack

**Frontend:**
- React.js 18 with secure context patterns
- TailwindCSS for styling
- React Router with protected routes
- Axios with interceptors for secure API calls
- React Hook Form with validation

**Backend:**
- Node.js with Express.js and security middleware
- PostgreSQL with parameterized queries
- JWT with secure token management
- Payment gateway integration with webhook verification
- Secure email handling

**Security Features:**
- Helmet.js for security headers
- CORS configuration
- Rate limiting
- Input validation and sanitization
- SQL injection prevention
- XSS protection

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ 
- PostgreSQL 12+
- Payment gateway account

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/your-username/BeautyBook.git
cd BeautyBook
```

2. **Environment Setup**
```bash
# Backend configuration
cd backend
cp .env.example .env
# Configure environment variables following security guidelines
```

3. **Install Dependencies**
```bash
# Backend
cd backend && npm install

# Frontend  
cd frontend && npm install
```

4. **Database Setup**
```bash
cd backend
npm run db:migrate
npm run db:seed
```

5. **Run Development Servers**
```bash
# Start backend (port 5000)
cd backend && npm run dev

# Start frontend (port 3000)
cd frontend && npm start
```

Visit `http://localhost:3000` to access the application.

## 🔒 Security Configuration

### Required Environment Variables
Create `.env` files in both frontend and backend directories using the provided `.env.example` templates. Ensure all sensitive values are properly set for your environment.

### Security Best Practices Implemented
- Environment variable protection
- API key encryption
- Secure session management
- HTTPS enforcement in production
- Regular dependency updates
- Security headers implementation

## 💳 Payment Integration

### Secure Payment Flow
- Tokenized payment processing
- Webhook verification
- Secure redirect flows
- PCI compliance adherence

## 📋 Secure Booking Flow

1. **Service Selection** → Protected service catalog
2. **Time Selection** → Secure availability checks
3. **Customer Details** → Encrypted form submission
4. **Policy Agreement** → Secure terms acceptance
5. **Payment** → Protected payment processing
6. **Confirmation** → Secure notification system

## 🗃 Database Security

- Parameterized queries
- Connection encryption
- Regular security updates
- Backup encryption
- Access control implementation

## 🚀 Deployment

### Security Checklist
- [ ] Environment variables configured
- [ ] SSL certificates installed
- [ ] Security headers enabled
- [ ] Rate limiting configured
- [ ] Regular security updates
- [ ] Monitoring and logging enabled

### Production Readiness
- Security audit completed
- Penetration testing performed
- Dependency vulnerability scan
- Secure configuration review

## 🤝 Contributing

We welcome security-focused contributions! Please see our [Security Guidelines](SECURITY.md) and [Contributing Guidelines](CONTRIBUTING.md) for details.

### Security Reporting
Please report any security vulnerabilities via our private security email listed in the security policy.

## 📞 Support

For security concerns and support:
- 🔒 [Security Policy](SECURITY.md)
- 📧 Private security email (see security policy)
- 🐛 [Issue Tracker](https://github.com/your-username/BeautyBook/issues) (for non-security issues)

## 🔐 Security Acknowledgments

- OWASP security practices
- Security research community
- Regular security dependency audits

---

**Built with security as a primary focus**

*Secure, reliable booking solutions for beauty professionals*
