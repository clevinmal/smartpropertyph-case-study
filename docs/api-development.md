# API Development

[← Back to README](../README.md)

This page summarises the API work on SmartPropertyPH at a portfolio level. It describes **features and skills only**. It doesn't include endpoint addresses, request formats, security mechanisms, credentials or source code, which stay private with the platform's owner.

## Application APIs

The website's interactive features use JSON APIs built into the PHP application, including:

- **Search assistance:** suggestions while a visitor types in the property search.
- **Saved listings:** adding and removing properties from a visitor's saved list.
- **Lead capture:** site-visit requests and unit reservations.
- **Messaging:** the conversations in the website's chat feature.

**Skills involved:**
- Designing JSON request and response formats with consistent success and error handling.
- Connecting server-rendered pages with interactive front-end components (Alpine.js).
- Validating input and handling errors gracefully, so features keep working when something goes wrong.
- Keeping responses fast, so the interface stays responsive.

## Third-party API integrations

The platform uses external REST APIs for:

- **AI-assisted chat:** conversational help for website visitors.
- **Real-time messaging:** instant delivery of chat messages.
- **Sign-in:** signing in with an existing account provider.
- **Search and analytics:** search-performance and traffic reporting, and notifying search engines about updated pages.

**Skills involved:**
- Consuming REST APIs from PHP: authentication, request building and response handling.
- Handling failures and timeouts without breaking the page for the visitor.
- Keeping API credentials out of the codebase.
- Working within provider usage limits and costs.
