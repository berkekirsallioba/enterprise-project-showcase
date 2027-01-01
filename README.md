# Enterprise Software Projects

### Real Business Problems. Practical Software Solutions.

A selection of enterprise applications and ERP-integrated software projects I've worked on as a **Full-Stack .NET Developer**.

My work focuses on connecting business processes with modern software solutions, particularly in order management, operational automation, enterprise reporting, and data integration.

**Core Technologies:** C# · .NET · ASP.NET Core · React · TypeScript · SQL · Firebird · SQL Server

> **Portfolio Showcase:** This repository contains project descriptions and non-sensitive documentation only. Proprietary application source code and customer data are not publicly available.

---

## Featured Projects

### 1. [OrderFlow — Order Preparation & Warehouse Operations](https://github.com/berkekirsallioba/orderflow-showcase)

**Domain:** Order Fulfillment · Barcode Workflows · ERP Integration

OrderFlow is an ERP-connected application designed to support order preparation and operational workflows.

**Business Problem**

Warehouse and operations teams need to identify orders, process scanned products, track preparation progress, and reduce the risk of inconsistent operations.

**Engineering Work**

- Barcode-driven order preparation workflows
- Integration with AKINSOFT Wolvox order data
- Order detection and synchronization through a bridge component
- Product-level preparation progress and operational feedback
- Transaction consistency and recovery-oriented workflow design
- Performance analysis and iterative interface improvements

**Project Stage:** Application and installer built and tested; the latest Preparation UI update awaits installation and final visual acceptance.

---

### 2. [WolvoxOrderSplit — Enterprise Order Splitting](https://github.com/berkekirsallioba/wolvoxordersplit-showcase)

**Domain:** Order Management · Business Rules · Operational Workflows

WolvoxOrderSplit is a business application designed to support splitting and managing ERP orders while preserving operational consistency.

**Business Problem**

Businesses sometimes need to divide existing orders into separate operational groups without losing track of the original order, related records, or workflow state.

**Engineering Work**

- Order splitting and order-detail workflows
- Business-rule validation and duplicate-operation safeguards
- ERP-connected order processing
- Optional order photo management
- Read-only after-sales service and appointment workspaces with mobile field details
- Browser-based access, including controlled external-device workflows
- Order presentation, printing, and release-candidate validation

**Project Stage:** Iterative development and release validation. No public production availability is claimed.

---

### 3. Patron360 — ERP Analytics & Management Platform

**Domain:** Business Intelligence · Enterprise Reporting · Data Integration

Patron360 is a web-based analytics and management platform designed for businesses using AKINSOFT Wolvox.

**Business Problem**

Operational ERP data can be difficult to interpret quickly. Decision-makers need clear, reliable information without directly working with the underlying database.

**Engineering Work**

- ASP.NET Core and React-based application architecture
- Read-oriented Firebird data integration
- SQL Server staging and analytics processing
- Scheduled synchronization with Hangfire
- Data verification and reporting reliability workflows
- Responsive executive dashboard development

**Technology Highlights:** .NET · React · TypeScript · Firebird · SQL Server · Hangfire

**Project Stage:** Active development. An initial verified sales-reporting capability has been implemented; broader analytics capabilities remain under development.

---

### 4. [Tekmert ERP — Web-first Enterprise Workbench](https://github.com/berkekirsallioba/tekmert-erp-showcase)

**Domain:** ERP Systems · Business Reporting · Context-Aware Workflows

Tekmert ERP is an independently developed web application for selected ERP reporting, scoped entity lookups, and structured transaction drafts.

**Business Problem**

Enterprise users need readable operational information and consistent company, branch, and accounting-period context, without confusing an application draft with a committed financial transaction.

**Engineering Work**

- C# / .NET 10 and ASP.NET Core modular backend with a React / TypeScript workbench
- Selected Firebird-backed ERP reads, with separate application-owned SQL Server / EF Core persistence
- Account, stock, service, and package lookups; quotation, order, invoice, and account-report surfaces
- Collection and disbursement draft workbenches with explicitly disabled native commit
- Context isolation, keyboard/responsive interaction, and evidence-driven validation

**Project Stage:** Active development. Selected reads and bounded drafts are implemented; broad validation has open failures. Native ERP writes remain blocked, and production readiness is not claimed.

[View the documentation-only showcase and synthetic application screenshots](https://github.com/berkekirsallioba/tekmert-erp-showcase)

---

## Additional Work

My broader enterprise software experience also includes:

- **Wolvox Excel-to-ERP Migration:** Data mapping, transformation, and ERP data migration workflows
- **WolvoxFxCariHareketReport:** Financial and foreign-currency account reporting
- **[Görev Takip](https://github.com/berkekirsallioba/gorev-takip-showcase):** ERP-integrated task coordination with subtasks, board and calendar views, recurring work and reminders. Version 1.4.0 is installed on SQL Server and Firebird. Documentation-only showcase with synthetic UI data.
- **Financial Cockpit:** Financial information and reporting interfaces
- **ERP Customizations:** Business-specific application and integration solutions
- **BoardOS & DeveloperOS:** Structured AI-assisted development and software delivery workflows

## Engineering Approach

Across these projects, I focus on understanding the business problem before selecting the technical solution.

My main areas of interest include enterprise application development, API design, relational databases, data integrity, operational workflows, and maintainable software architecture.

My cybersecurity background also helps inform how I approach system access, reliability, and application security.

## Related Showcase

**Ürün360 — ERP-Integrated Product Information Platform**

[View the public Ürün360 showcase](https://github.com/berkekirsallioba/urun360-showcase)

## Source Code & Confidentiality

These projects include proprietary or client-related implementations.

This public repository does **not** contain:

- Application source code
- Customer or business records
- Database schemas or private SQL queries
- Credentials or configuration secrets
- Internal infrastructure details
- Private deployment packages

Project descriptions summarize engineering work and product scope. They do not guarantee production deployment or availability of every feature.

## Contact

**Berke Kırşallıoba**  
Full-Stack .NET Developer  
İzmir, Türkiye

[GitHub](https://github.com/berkekirsallioba) · [LinkedIn](https://www.linkedin.com/in/berkekirsallioba)

---

*Documentation-only portfolio. Source code remains private.*
