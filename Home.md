<html><body>
<!--StartFragment--><html><head></head><body><h1>Welcome to the Zodiac Data System Wiki</h1>
<p><img src="https://via.placeholder.com/200?text=Zodiac+Data+System" alt="Zodiac Data System Logo"></p>
<h2>🌟 System Overview</h2>
<p>The <strong>Zodiac Data System</strong> is our comprehensive data management solution designed to streamline volunteer coordination and session management. This wiki serves as the central knowledge base for all system-related documentation.</p>
<h2>🏗️ Architecture</h2>
<p>Zodiac uses a hybrid architecture that combines the power of Microsoft's business solutions with custom mobile development:</p>
<h3>Back-End</h3>
<ul>
<li><strong>Microsoft Power Apps</strong> - Core data system and business logic</li>
<li><strong>Dataverse</strong> - Underlying database structure</li>
<li><strong>Power Automate</strong> - Workflow automation</li>
</ul>
<h3>Front-End</h3>
<ul>
<li><strong>Power Pages</strong> - Primary web portal for administrators and volunteers</li>
<li><strong>Flutter Application</strong> - Cross-platform mobile experience for on-the-go access</li>
</ul>
<h2>📊 Data Model</h2>
<p>The system is built around four primary tables with the following relationships:</p>
<pre><code>┌──────────┐       ┌─────────┐       ┌─────────┐
│  Contact │◄──────┤ Session │◄──────┤  Funds  │
└────┬─────┘       └─────────┘       └─────────┘
     │
     │               ┌────────┐
     └───────────────┤  User  │
                     └────────┘
</code></pre>
<h3>Tables</h3>
<ul>
<li>
<p><strong>Contact</strong></p>
<ul>
<li>Contains all stakeholder information</li>
<li>Differentiates between volunteer contacts and parent contacts</li>
<li>One volunteer can manage multiple sessions</li>
<li>Parent contacts may be associated with volunteer contacts</li>
</ul>
</li>
<li>
<p><strong>Session</strong></p>
<ul>
<li>Tracks individual program sessions</li>
<li>Contains session metadata (time, location, status)</li>
<li>Connected to specific volunteers (Contact)</li>
<li>Links to associated funding</li>
</ul>
</li>
<li>
<p><strong>Funds</strong></p>
<ul>
<li>Manages financial data associated with sessions</li>
<li>Tracks donations, expenses, and allocations</li>
</ul>
</li>
<li>
<p><strong>User</strong></p>
<ul>
<li>System authentication and authorization</li>
<li>User preferences and system settings</li>
<li>Role-based permissions</li>
</ul>
</li>
</ul>
<h2>🔄 Key Relationships</h2>
<ul>
<li><strong>Contact to Session</strong> - One-to-many relationship where a single volunteer (Contact) can be associated with multiple Sessions</li>
<li><strong>Parent to Volunteer</strong> - Parent Contacts can be associated with Volunteer Contacts</li>
<li><strong>Session to Funds</strong> - Sessions can be linked to specific funding records</li>
</ul>
<h2>📱 Access Points</h2>
<ul>
<li><strong>Admin Portal</strong> - <a href="https://admin.zodicdatasystem.org">admin.zodicdatasystem.org</a> (Power Pages)</li>
<li><strong>Volunteer Portal</strong> - <a href="https://volunteers.zodiacdatasystem.org">volunteers.zodiacdatasystem.org</a> (Power Pages)</li>
<li><strong>Mobile App</strong> - Available for iOS and Android (Flutter)</li>
</ul>
<h2>📚 Wiki Navigation</h2>
<ul>
<li><a>System Architecture</a> - Detailed technical implementation</li>
<li><a>Data Dictionary</a> - Complete field-level documentation</li>
<li><a>User Guides</a> - Role-based instruction manuals</li>
<li><a>Development Guidelines</a> - For technical contributors</li>
<li><a>API Documentation</a> - Integration endpoints and protocols</li>
<li><a>Troubleshooting</a> - Common issues and solutions</li>
</ul>
<h2>🔧 Getting Started</h2>
<ul>
<li><strong>New Administrators</strong>: Begin with the <a>Admin Onboarding Guide</a></li>
<li><strong>New Volunteers</strong>: Check the <a>Volunteer Quick Start</a></li>
<li><strong>Developers</strong>: See the <a>Development Environment Setup</a></li>
</ul>
<h2>📅 System Updates</h2>

Date | Version | Description
-- | -- | --
2025-04-15 | 2.3.0 | Added parent-volunteer relationship tracking
2025-03-01 | 2.2.0 | Flutter app push notifications
2025-02-10 | 2.1.5 | Power Automate workflow enhancements


<hr>
<p><em>Last updated: May 3, 2025</em></p>
<p><strong>Need help?</strong> Contact the system administrators at zodiac-support@example.com</p></body></html><!--EndFragment-->
</body>
</html># Welcome to the Zodiac Data System Wiki

![Zodiac Data System Logo](https://via.placeholder.com/200?text=Zodiac+Data+System)

## 🌟 System Overview

The **Zodiac Data System** is our comprehensive data management solution designed to streamline volunteer coordination and session management. This wiki serves as the central knowledge base for all system-related documentation.

## 🏗️ Architecture

Zodiac uses a hybrid architecture that combines the power of Microsoft's business solutions with custom mobile development:

### Back-End

- **Microsoft Power Apps** - Core data system and business logic
- **Dataverse** - Underlying database structure
- **Power Automate** - Workflow automation

### Front-End

- **Power Pages** - Primary web portal for administrators and volunteers
- **Flutter Application** - Cross-platform mobile experience for on-the-go access

## 📊 Data Model

The system is built around four primary tables with the following relationships:

```
┌──────────┐       ┌─────────┐       ┌─────────┐
│  Contact │◄──────┤ Session │◄──────┤  Funds  │
└────┬─────┘       └─────────┘       └─────────┘
     │
     │               ┌────────┐
     └───────────────┤  User  │
                     └────────┘
```

### Tables

- **Contact**
  - Contains all stakeholder information
  - Differentiates between volunteer contacts and parent contacts
  - One volunteer can manage multiple sessions
  - Parent contacts may be associated with volunteer contacts

- **Session**
  - Tracks individual program sessions
  - Contains session metadata (time, location, status)
  - Connected to specific volunteers (Contact)
  - Links to associated funding

- **Funds**
  - Manages financial data associated with sessions
  - Tracks donations, expenses, and allocations

- **User**
  - System authentication and authorization
  - User preferences and system settings
  - Role-based permissions

## 🔄 Key Relationships

- **Contact to Session** - One-to-many relationship where a single volunteer (Contact) can be associated with multiple Sessions
- **Parent to Volunteer** - Parent Contacts can be associated with Volunteer Contacts
- **Session to Funds** - Sessions can be linked to specific funding records

## 📱 Access Points

- **Admin Portal** - [[admin.zodicdatasystem.org](https://admin.zodicdatasystem.org/)](https://admin.zodicdatasystem.org) (Power Pages)
- **Volunteer Portal** - [[volunteers.zodiacdatasystem.org](https://volunteers.zodiacdatasystem.org/)](https://volunteers.zodiacdatasystem.org) (Power Pages)
- **Mobile App** - Available for iOS and Android (Flutter)

## 📚 Wiki Navigation

- [System Architecture](./system-architecture.md) - Detailed technical implementation
- [Data Dictionary](./data-dictionary.md) - Complete field-level documentation
- [User Guides](./user-guides/index.md) - Role-based instruction manuals
- [Development Guidelines](./development/index.md) - For technical contributors
- [API Documentation](./api/index.md) - Integration endpoints and protocols
- [Troubleshooting](./troubleshooting/index.md) - Common issues and solutions

## 🔧 Getting Started

- **New Administrators**: Begin with the [Admin Onboarding Guide](./user-guides/admin-onboarding.md)
- **New Volunteers**: Check the [Volunteer Quick Start](./user-guides/volunteer-quickstart.md)
- **Developers**: See the [Development Environment Setup](./development/setup.md)

## 📅 System Updates

| Date | Version | Description |
|------|---------|-------------|
| 2025-04-15 | 2.3.0 | Added parent-volunteer relationship tracking |
| 2025-03-01 | 2.2.0 | Flutter app push notifications |
| 2025-02-10 | 2.1.5 | Power Automate workflow enhancements |

---

*Last updated: May 3, 2025*

**Need help?** Contact the system administrators at zodiac-support@example.com