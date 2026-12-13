# Application Reconnaissance

## 1. Target Information

| Attribute | Details |
|---|---|
| Application | OWASP Juice Shop |
| Target URL | `http://localhost:3000` |
| Environment | Local Docker deployment |
| Assessment Type | Web Application Security Assessment |
| Reconnaissance Tools | OWASP ZAP, Wappalyzer |
| Status | In Progress |

## 2. Technology Stack

The following technologies were identified using Wappalyzer.

| Technology | Category |
|---|---|
| Node.js | Programming language / runtime |
| TypeScript | Programming language |
| Angular | Frontend framework |
| Zone.js | JavaScript execution context |

**Note:** Backend framework, database technology, and server configuration require further verification.

## 3. Application Attack Surface

The initial endpoint discovery identified the following application components.

### 3.1 Application Interface

- `/`
- `/main.js`
- `/styles.css`
- `/polyfills.js`

### 3.2 API Endpoints

| Endpoint | Observed Functionality |
|---|---|
| `/api/Challenges` | Challenge-related functionality |
| `/api/Products` | Product retrieval |
| `/api/Quantitys` | Quantity-related functionality |

Additional product-specific routes and query parameters were identified during scanning.

### 3.3 REST Endpoints

| Endpoint | Observed Functionality |
|---|---|
| `/rest/user` | User-related operations |
| `/rest/user/login` | Authentication |
| `/rest/user/whoami` | Current user information |
| `/rest/basket` | Basket management |
| `/rest/products` | Product operations |
| `/rest/products/search` | Product search |
| `/rest/admin/application-configuration` | Administrative configuration |
| `/rest/admin/application-version` | Application version information |
| `/rest/saveLoginIp` | Login IP-related functionality |
| `/rest/languages` | Language configuration |

HTTP methods, authentication requirements, authorization controls, and response behavior require further investigation.

### 3.4 Static Resources

The following resource locations were identified:

- `/assets/`
- `/assets/i18n/`
- `/assets/public/`
- `/assets/public/images/`
- `/media/`

These locations contain frontend resources, localization files, images, and fonts.

### 3.5 File Resources

The following directory was identified:

- `/ftp/`

Discovered resources include:

- Markdown documents.
- Backup files.
- PDF documents.
- Python bytecode.
- Database-related files.
- Quarantined files.

These resources require manual verification to determine their accessibility and whether they expose sensitive information.

### 3.6 WebSocket Communication

The following endpoint was identified:

- `/socket.io/`

Socket.IO communication was observed using HTTP polling and WebSocket transport.

Further investigation is required to identify the events, message structures, authentication requirements, and authorization controls.

### 3.7 Potential Implementation Disclosure

The endpoint inventory also contains references to:

- `/juice-shop/build/`
- `/juice-shop/node_modules/`
- Express-related source paths.
- JavaScript build artifacts.

These entries require verification to determine whether application implementation files or internal error details are accessible through HTTP responses.

## 4. Initial Areas of Interest

The following areas have been identified for further security assessment:

| Area | Investigation Focus |
|---|---|
| Authentication | Login mechanisms, session handling, authentication controls |
| Authorization | Access control over user and administrative functionality |
| API Security | Endpoint authorization, input validation, excessive data exposure |
| File Exposure | Backup files, sensitive documents, directory listing |
| Business Logic | Basket operations, product handling, quantity manipulation |
| Information Disclosure | Application configuration, version information, implementation details |
| WebSocket Security | Authentication, authorization, message validation |

These are preliminary investigation areas and do not represent confirmed vulnerabilities.

## 5. Reconnaissance Limitations

The current inventory was primarily generated through automated endpoint discovery.

The following activities remain necessary:

- Manual endpoint verification.
- HTTP method identification.
- Authentication and authorization mapping.
- Request and response analysis.
- Parameter identification.
- Frontend JavaScript inspection.
- Backend technology verification.
- Application workflow mapping.

## 6. Next Steps

1. Verify discovered endpoints and classify valid application routes.
2. Map authentication and session management.
3. Identify user-controlled input points.
4. Investigate administrative and sensitive functionality.
5. Establish application trust boundaries.
6. Begin structured vulnerability assessment.
