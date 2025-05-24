# Weak Website - Security Testing Platform

![Security Warning](https://img.shields.io/badge/⚠️-EDUCATIONAL%20USE%20ONLY-red?style=for-the-badge)
![OWASP ASVS](https://img.shields.io/badge/OWASP-ASVS%20Level%201-blue?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

## Welcome to the Weak Website Documentation

The **Weak Website** is a deliberately vulnerable web application designed for cybersecurity education and penetration testing practice. This wiki provides comprehensive documentation for understanding, deploying, and exploiting the intentional security vulnerabilities.

## 🚨 Critical Security Warning

**THIS APPLICATION CONTAINS INTENTIONAL SECURITY VULNERABILITIES**

- **DO NOT** deploy in production environments
- **DO NOT** expose to public networks
- **USE ONLY** in isolated, controlled environments
- **INTENDED FOR** educational and training purposes only

## 📚 Documentation Structure

### Getting Started
- **[[Quick Start Guide|Quick-Start-Guide]]** - Set up and run the application
- **[[Installation|Installation]]** - Detailed installation instructions
- **[[Configuration|Configuration]]** - Environment and deployment configuration

### Architecture & Development
- **[[Technical Architecture|Technical-Architecture]]** - System design and technology stack
- **[[Database Schema|Database-Schema]]** - Data models and relationships
- **[[API Reference|API-Reference]]** - RESTful endpoints and Swagger documentation
- **[[Development Guide|Development-Guide]]** - Contributing and development workflow

### User Documentation
- **[[User Guide|User-Guide]]** - Application features and functionality
- **[[User Workflows|User-Workflows]]** - Common user interaction patterns
- **[[Feature Overview|Feature-Overview]]** - Detailed feature documentation

### Security & Vulnerabilities
- **[[Vulnerability Overview|Vulnerability-Overview]]** - OWASP ASVS mapping and vulnerability categories
- **[[Security Architecture|Security-Architecture]]** - Intentional security flaws documentation
- **[[Threat Model|Threat-Model]]** - Attack vectors and security considerations

### Exploitation Guides
- **[[SQL Injection|SQL-Injection]]** - Authentication bypass and data extraction
- **[[Cross-Site Scripting|Cross-Site-Scripting]]** - XSS attack techniques
- **[[File Upload Attacks|File-Upload-Attacks]]** - File-based vulnerability exploitation
- **[[Authentication Bypass|Authentication-Bypass]]** - Session and authentication attacks
- **[[Parameter Pollution|Parameter-Pollution]]** - HTTP parameter manipulation
- **[[Path Traversal|Path-Traversal]]** - Directory traversal attacks
- **[[Command Injection|Command-Injection]]** - OS command execution

### Testing & Tools
- **[[Testing Methodology|Testing-Methodology]]** - Systematic penetration testing approach
- **[[Tools and Scripts|Tools-and-Scripts]]** - Recommended testing tools
- **[[Automated Testing|Automated-Testing]]** - Scripted vulnerability testing

## 🏗️ Application Overview

### Technology Stack
- **Frontend**: React 18 + TypeScript + ShadCN UI + TailwindCSS
- **Backend**: NestJS + TypeScript + TypeORM
- **Database**: MySQL 8.0+
- **Infrastructure**: Docker + Docker Compose

### Core Features
- **User Authentication**: Registration, login, password management
- **Social Feed**: Post creation and viewing
- **File Upload**: Document and image sharing
- **Admin Panel**: User and content management
- **Security Info**: In-app vulnerability documentation

### OWASP ASVS Coverage
This application implements vulnerabilities mapped to:
- **V2**: Authentication Verification Requirements
- **V3**: Session Management Verification Requirements
- **V4**: Access Control Verification Requirements
- **V5**: Validation, Sanitization and Encoding Requirements
- **V7**: Error Handling and Logging Requirements
- **V8**: Data Protection Requirements
- **V12**: File and Resources Requirements

## 🚀 Quick Start

### Prerequisites
- Docker and Docker Compose
- Node.js 18+ (for local development)
- Git

### Launch the Application
```bash
# Clone the repository
git clone <repository-url>
cd hermes-fullstack/weak-website

# Start with Docker Compose (recommended)
docker-compose -f docker-compose.dev.yml up --build -d

# Access the application
# Client: http://localhost:8081
# Server: http://localhost:8080
# API Docs: http://localhost:8080/api
```

### Test Account
```
Email: admin@test.com
Password: password123
```

## 🎯 Learning Objectives

### For Students
- **Recognize** common web application vulnerabilities
- **Understand** attack vectors and exploitation techniques
- **Practice** secure coding principles through negative examples
- **Develop** defensive security mindset

### For Instructors
- **Demonstrate** real-world vulnerability examples
- **Teach** penetration testing methodologies
- **Illustrate** impact of security misconfigurations
- **Provide** hands-on security training environment

### For Security Professionals
- **Practice** penetration testing skills
- **Test** security tools and methodologies
- **Understand** application security fundamentals
- **Prepare** for security certifications

## 📖 Educational Context

### OWASP Integration
This application aligns with OWASP educational initiatives:
- **OWASP ASVS**: Application Security Verification Standard compliance testing
- **OWASP Top 10**: Common vulnerability pattern demonstrations
- **OWASP Testing Guide**: Practical testing methodology examples

### Academic Use
Suitable for:
- **University Courses**: Computer security, ethical hacking, secure programming
- **Training Programs**: Corporate security awareness, developer training
- **Certification Prep**: CEH, OSCP, CISSP preparation
- **Research**: Security tool testing, vulnerability research

## 🛠️ Contributing

### Documentation
- Follow GitHub wiki markdown conventions
- Include practical examples and code snippets
- Reference specific code locations with line numbers
- Update cross-references when adding new pages

### Code Contributions
See the **[[Development Guide|Development-Guide]]** for:
- Code style guidelines
- Vulnerability implementation standards
- Testing requirements
- Pull request process

## 📞 Support

### Educational Support
- Review existing wiki documentation
- Check issue tracker for common problems
- Consult OWASP ASVS documentation for standards

### Technical Issues
- Verify Docker environment setup
- Check port availability (8080, 8081, 3306)
- Review application logs for specific errors
- Ensure proper network isolation

## ⚖️ Legal and Ethical Guidelines

### Responsible Use
- **Educational Purpose Only**: Use for learning and authorized testing
- **Isolated Environment**: Never deploy on public or production systems
- **Respect Privacy**: Do not use real personal information
- **Follow Laws**: Comply with local cybersecurity and computer crime laws

### Ethical Testing
- **Authorized Testing Only**: Test only systems you own or have permission to test
- **Responsible Disclosure**: Report real vulnerabilities through proper channels
- **No Malicious Use**: Do not use these techniques for illegal activities
- **Document Learning**: Keep records for educational portfolio

---

**Remember**: The goal is education and defense. Understanding vulnerabilities helps build more secure applications and better security professionals.

## Navigation

**Next**: Start with the **[[Quick Start Guide|Quick-Start-Guide]]** to get the application running, then explore the **[[Vulnerability Overview|Vulnerability-Overview]]** to understand the security issues implemented.

**See Also**: 
- [[Technical Architecture|Technical-Architecture]] for system design
- [[User Guide|User-Guide]] for application functionality
- [[SQL Injection|SQL-Injection]] for hands-on exploitation examples