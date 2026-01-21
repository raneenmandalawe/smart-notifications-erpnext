# Smart Notifications Engine for ERPNext

## Overview

**Smart Notifications Engine** is an intelligent external service that connects to ERPNext via REST API and adds an advanced notification layer that doesn't exist in ERPNext's basic system.

This project demonstrates how to extend an existing ERP system using an external skill that adds smart business logic, while maintaining automation, testing, and CI at an industry-standard level.

---

## The Business Problem

ERPNext includes only a basic notification mechanism with the following limitations:

- ✗ Based on **static rules** only
- ✗ Sends mainly **Email** without flexibility in communication channels
- ✗ **No event prioritization** - all events are treated equally
- ✗ **No smart channel selection** - no adaptation of the channel to event urgency
- ✗ **No spam prevention or escalation mechanism** - no smart management of recurring notifications

### Business Impact

In the current state, organizations experience:
- **Missing critical events** such as overdue invoices
- **Damage to the collection process** and cash flow
- **Notification overload** causing important messages to be ignored

---

## The Solution - Smart Notifications Engine

The Skill provides a smart and advanced notification mechanism that listens to business events in ERPNext and applies context-based logic.

### System Capabilities

#### 🧠 Smart Decision Engine
- **Event Detection** - Identifies critical business events (e.g., overdue invoices)
- **Context Analysis** - Analyzes event severity, duration, and amounts
- **Automatic Decision** on:
  - Whether to send a notification
  - When to send
  - Which channel (Email / SMS via Twilio)
  - Who to send to

#### 📱 Multiple Notification Channels
- **Email** - For regular events
- **SMS** (via Twilio) - For urgent and critical events
- **Escalation** - Switching between channels based on urgency and response

#### 📊 Documentation & Audit
- Every action is logged back to ERPNext
- Full tracking of sent notifications
- Analysis reports for continuous improvement

---

## Example Workflow

```
┌─────────────────────────────────────────────────────────┐
│  Invoice overdue by 5 days                              │
│  → Email to Accounts Manager                            │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  Invoice overdue by 14 days + High amount               │
│  → SMS to Account Holder + Email to Finance Manager     │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  Invoice with extended overdue + No response            │
│  → Escalation to CEO + SMS to Account Holder            │
└─────────────────────────────────────────────────────────┘
```

---

## Business Value

### 💰 Improved Collection Process
- Early detection of overdue invoices
- Fast and efficient handling of payment issues
- Improved cash flow

### ✅ Reduced Human Error and Oversight
- Full automation of the notification process
- Prevention of missing critical events
- Consistency in handling all cases

### 🎯 Focus on Truly Important Events
- Event filtering by importance
- Automatic prioritization
- Reduced noise and unnecessary notifications

### 📈 Full Transparency and Documentation
- Tracking of every notification sent
- Performance analysis and continuous improvement
- Complete audit trail for regulatory needs

---

## Skill Uniqueness

| ERPNext Built-in Notifications | Smart Notifications Engine |
|--------------------------------|----------------------------|
| Static rules only | **Smart decision engine** based on context |
| Email only | **Multiple notification channels** (Email, SMS, more) |
| No prioritization | **Automatic prioritization and escalation** |
| Integrated in system | **External service** with dedicated API & UI |
| Limited settings | **Full flexibility** and customization |

---

## Technical Aspect

### 🔌 Full Integration with ERPNext
- Connection via ERPNext **REST API**
- Automatic queries for event detection
- Notification updates back to ERPNext for documentation

### 🏗️ Architecture
- **Independent API** for notification management
- **Dedicated UI** for system management and monitoring
- **External service** independent of ERPNext

### 🧪 Automated Testing

#### Skill-Only Tests
- Unit Tests
- ERPNext mocking for isolated tests
- Full coverage of business logic

#### Integration Tests
- API tests with real ERPNext
- Complete UI tests
- End-to-End process tests

### 🚀 CI/CD
- **GitHub Actions** for full automation
- Automatic test execution on every commit
- Detailed test reports
- Code quality checks

---

## Technologies

- **Backend**: [Technology - e.g., Python/Flask, Node.js/Express]
- **Frontend**: [Technology - e.g., React, Vue.js]
- **Integration**: ERPNext REST API
- **SMS Provider**: Twilio API
- **Testing**: [Framework - e.g., Jest, Pytest, Mocha]
- **CI/CD**: GitHub Actions

---

## Installation and Setup

```bash
# Clone the project
git clone [repository-url]

# Install dependencies
npm install  # or pip install -r requirements.txt

# Configure environment variables
cp .env.example .env
# Edit the .env file with your details

# Run the system
npm start  # or python app.py
```

---

## Configuration

Set the following variables in the `.env` file:

```env
# ERPNext Configuration
ERPNEXT_URL=https://your-erpnext-instance.com
ERPNEXT_API_KEY=your-api-key
ERPNEXT_API_SECRET=your-api-secret

# Twilio Configuration
TWILIO_ACCOUNT_SID=your-account-sid
TWILIO_AUTH_TOKEN=your-auth-token
TWILIO_PHONE_NUMBER=your-twilio-number

# Notification Rules
EMAIL_THRESHOLD_DAYS=5
SMS_THRESHOLD_DAYS=14
ESCALATION_THRESHOLD_DAYS=30
HIGH_AMOUNT_THRESHOLD=10000
```

---

## Usage

### Running Manual Scan
```bash
npm run scan  # or python scan.py
```

### Accessing the UI
```
http://localhost:3000
```

### API Endpoints
- `GET /api/notifications` - Get list of notifications
- `POST /api/notifications/send` - Send manual notification
- `GET /api/stats` - Statistics and notifications

---

## Running Tests

```bash
# Unit tests
npm test

# Integration tests
npm run test:integration

# Coverage report
npm run test:coverage
```

---

## Contributing

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## License

[Add appropriate license]

---

## Author

**Raneen Mandalawi**

---

## Additional Notes

This project was developed as part of software engineering studies and demonstrates:
- ✅ Integration with external systems
- ✅ Microservices development
- ✅ Automated testing at industry-standard level
- ✅ CI/CD pipelines
- ✅ Solving real business problems

---

**"This project demonstrates how to extend an existing ERP system using an external skill that adds smart business logic, while maintaining automation, testing, and CI at an industry-standard level."**
