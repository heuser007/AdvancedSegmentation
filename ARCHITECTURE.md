# Scholarly Research Analytics Platform Architecture

## Introduction
This document presents the comprehensive architectural blueprint for the Scholarly Research Analytics Platform. The platform's core mission is to provide researchers, data scientists, and academic institutions with a powerful, integrated environment for the exploration, analysis, and visualization of the scientific literature landscape. It is designed to address the complex challenges of modern bibliometrics, including data aggregation from disparate sources, author name disambiguation, and the discovery of latent thematic trends and collaborative networks within vast corpuses of research.

The architecture is founded upon three functional pillars:

1. **Unified Data Ingestion and Persistence:** A robust backend service capable of interfacing with multiple scholarly APIs (e.g., PubMed, Scopus, Web of Science), normalizing the retrieved data, and storing it in a structured, relational database.
2. **NLP-Driven Analysis Engine:** A sophisticated pipeline that applies Natural Language Processing (NLP) techniques to enrich the ingested data. This includes author disambiguation, affiliation parsing, topic modeling of abstracts, and the generation of co-authorship networks.
3. **Dual-Frontend Experience:** An innovative user interface strategy that combines a highly polished, feature-rich core application for project management and data interaction with a flexible, Python-native dashboarding environment for rapid data exploration and visualization.

To realize this vision, a carefully curated set of modern, high-performance technologies has been selected. The strategic technological choices are designed to maximize development velocity, ensure scalability, and promote long-term maintainability. The following table provides a high-level summary of the technology stack, outlining the key components and their designated roles within the platform's architecture.

### Table 1: Technology Stack Summary

| Component                   | Technology            | Version/Specification | Role in Architecture                                                                                                                                 |
|-----------------------------|-----------------------|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| Backend API                 | FastAPI               | Python 3.11+          | Provides a high-performance, asynchronous RESTful API for all data operations, featuring automatic data validation and interactive documentation.   |
| Frontend (Core App)         | React with TypeScript | Node.js 20+           | Delivers a rich, interactive, and type-safe single-page application (SPA) for core user workflows like authentication, project management, and search. |
| Frontend (Dashboards)       | Streamlit             | Python 3.11+          | Enables rapid development and deployment of interactive data analysis dashboards and visualizations using pure Python.                              |
| Database                    | PostgreSQL            | Version 15+           | Serves as the primary relational data store, offering robustness, scalability, and advanced query capabilities for structured scholarly data.       |
| ORM & Data Validation       | SQLModel & Pydantic   | Latest                | Unifies database models, API request/response validation, and serialization into a single, Pydantic-based class structure, reducing code duplication. |
| Asynchronous Tasks          | Celery & Redis        | Latest                | Manages long-running background processes such as bulk data ingestion and complex NLP analysis, ensuring a responsive user experience.              |
| Containerization            | Docker & Docker Compose | Latest              | Ensures environment consistency between development and production, simplifies dependency management, and streamlines deployment for all services.  |
| Reverse Proxy               | Traefik               | Latest                | Acts as the single entry point for all incoming traffic, providing service routing, load balancing, and automatic HTTPS certificate management.     |
| CI/CD                       | GitHub Actions        | N/A                   | Automates the linting, testing, building, and deployment pipeline, ensuring code quality and enabling continuous integration and deployment.        |
| Testing Framework           | Pytest                | Latest                | Provides a comprehensive and flexible framework for testing the backend API, with support for fixtures and database transaction rollbacks.          |

The following sections detail the foundational architectural decisions, the design of the backend and frontend systems, the specifics of the data analysis pipeline, and the strategy for deployment and continuous integration.

## 1. Foundational Architectural Decisions
The long-term success of the platform hinges on several high-level architectural decisions made at the project's inception. These choices govern the project's structure, development workflow, and the strategic integration of its core components. They are designed to foster collaboration, ensure scalability, and leverage the unique strengths of the selected technologies.

### 1.1 Repository Strategy: A Monorepo Approach for Unified Development
The organization of the codebase is a critical decision that impacts collaboration, dependency management, and the complexity of the CI/CD pipeline. After careful consideration of both monorepo and multi-repo strategies, this architecture adopts a monorepo approach. All primary services—the FastAPI backend, the React frontend, and the Streamlit analytics dashboards—will be housed within a single Git repository.

This selection establishes a development paradigm that inherently enforces architectural cohesion across the backend and dual-frontend systems. The platform's components are deeply interdependent; the React and Streamlit frontends are direct consumers of the FastAPI backend, and they all rely on a shared understanding of the core data models. In a multi-repo environment, managing this interdependence introduces significant overhead, requiring complex cross-repository coordination for dependency updates and API changes.

By centralizing the codebase, a single atomic commit can propagate changes across the entire application stack—from an API endpoint modification in FastAPI to the corresponding updates in the React and Streamlit components that consume it. This unified versioning eliminates the risk of dependency drift and integration failures, acting as a structural guarantee of application-wide consistency. Furthermore, a monorepo simplifies dependency management, as shared libraries and data models can be maintained in a single location, reducing code duplication and ensuring uniformity. The streamlined CI/CD process is another compelling advantage; a single pipeline can be configured to build, test, and deploy the entire application stack, ensuring that any committed state of the repository is holistically validated.

#### Table 2: Monorepo vs. Multi-Repo Decision Matrix

| Criterion                 | Monorepo Analysis                                                                                                                                           | Multi-Repo Analysis                                                                                                                                     | Project Impact & Decision                                                                                                                                             |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Code Reusability          | Simplified via shared libraries and utility modules within the same repository structure.                                                                   | Requires dedicated package management (e.g., private npm/PyPI) or Git submodules to share code, adding complexity.                                      | **High impact:** Shared data models and utility functions are critical. Monorepo is strongly preferred for simplicity.                                               |
| Dependency Management     | Centralized in a single location, reducing the risk of version conflicts across services.                                                                   | Dependencies are managed per-repository, increasing the risk of version skew and the effort required for system-wide updates.                           | **High impact:** Ensuring the frontends and backend use compatible library versions is crucial. Monorepo simplifies this process significantly.                      |
| CI/CD Complexity          | A unified pipeline can test and deploy the entire application, ensuring atomic and consistent deployments.                                                  | Requires complex, coordinated pipelines that manage cross-repository triggers and deployments, increasing the potential for failure.                     | **High impact:** A simple, reliable CI/CD process is a primary goal. Monorepo offers a much cleaner implementation.                                                   |
| Cross-Project Refactoring | Trivial. Changes to the API and its consumers can be made in a single commit and validated together.                                                        | Extremely difficult. Requires coordinated changes across multiple repositories, pull requests, and release cycles.                                      | **High impact:** The API will evolve. The ability to refactor atomically is a major advantage for the monorepo approach.                                              |
| Team Autonomy             | Less autonomy; teams work within a shared codebase and release cycle.                                                                                       | High autonomy; teams can manage their own workflows, tooling, and release schedules independently.                                                      | **Low impact:** The project will be developed by a single, cohesive team, making autonomy less critical than collaboration.                                           |
| Scalability & Performance | Can become unwieldy with a very large codebase and extensive history, potentially slowing down Git operations.                                              | Each repository is smaller and faster to clone/manage. Scales well for very large, disconnected organizations.                                          | **Medium impact:** The project is complex but not at hyperscale. Modern tooling mitigates most performance concerns.                                                  |
| Security & Access Control | Access control is coarse-grained; collaborators typically get access to the entire codebase.                                                                | Access can be granted on a per-repository basis, providing fine-grained control and enhanced security.                                                  | **Low impact:** For a single-team project, repository-level access control is sufficient.                                                                            |

### 1.2 Dual-Frontend Strategy: Integrating React for the Core App and Streamlit for Analytics Dashboards
A key innovation of this architecture is the adoption of a dual-frontend strategy, leveraging two distinct technologies—React and Streamlit—to serve different but complementary purposes. This approach avoids the compromises inherent in a one-size-fits-all solution by using each framework for what it does best.

The core application will be built with React and TypeScript. This part of the platform will house the stable, persistent, and highly interactive user-facing features: user authentication and profile management, project creation and organization, the primary search interface, and detailed views for publications and authors. React, scaffolded with Vite for a modern development experience, provides the robust ecosystem necessary for building a complex, stateful, and polished single-page application. The use of a component library like Chakra UI will ensure a consistent, accessible, and professional design system while accelerating development.

In parallel, Streamlit will power the "Data Scientist's Workbench," a dedicated section of the platform for dynamic data exploration and rapid prototyping of analytics dashboards. Streamlit's primary advantage is its Python-first paradigm, which allows for the creation of sophisticated, interactive web applications directly from data scripts without requiring frontend development expertise. This dramatically lowers the barrier to entry for data scientists and researchers who need to build and share complex visualizations.

This dual approach creates a symbiotic architecture. React provides the stable, scalable shell for the overall application, handling concerns like routing, authentication, and complex state management. Streamlit provides an agile and powerful environment for data-centric tasks, where the speed of iteration and the ability to work directly in Python are paramount. The two frontends will be unified under a single domain and user experience through a reverse proxy, which will route users to the appropriate service based on the URL path (e.g., `/app` for React and `/dashboard` for Streamlit). Both frontends will communicate with the same centralized FastAPI backend, ensuring data consistency and a shared source of truth across the entire platform.

### 1.3 Containerization and Orchestration with Docker Compose for Development and Production
To ensure consistency, portability, and simplified deployment, the entire platform will be containerized using Docker. Docker Compose will define and orchestrate the multi-container application, which includes the FastAPI backend, the React frontend, the Streamlit dashboards, the PostgreSQL database, and a Redis message broker.

The primary benefit of this strategy is the elimination of environment-specific issues. By encapsulating each service and its dependencies within a lightweight, isolated container, Docker guarantees that the application runs identically regardless of the underlying host operating system. A new developer can onboard by cloning the repository and running `docker compose up`, which will spin up the entire application stack locally without the need to manually install Python, Node.js, PostgreSQL, or any other dependencies.

The `docker-compose.yml` file will serve as the declarative configuration for the entire system. It will define the services, specify the Docker image to use for each, configure networking to allow services to communicate with each other, and manage environment variables and persistent data volumes. For development, the configuration will mount the local source code into the containers, enabling hot reloading for both the FastAPI and React services. For production, the same configuration (with overrides for production-specific settings) will be used to deploy the application, ensuring a seamless transition and parity between the environments.

## 2. The Python Backend: A FastAPI-Powered Core
The backend API is the central nervous system of the platform, responsible for all data processing, business logic, and communication with the database and external services. FastAPI has been selected as the framework for this critical component due to its exceptional performance, asynchronous capabilities, and developer-friendly features, such as automatic data validation and interactive API documentation powered by OpenAPI and Pydantic.

### 2.1 Structuring for Scalability: Modular Design with `APIRouter`
To ensure the backend codebase remains maintainable and scalable as the application grows, it will be structured as a modular Python package. The core mechanism for achieving this modularity in FastAPI is the `APIRouter`. Each logical domain of the API will be encapsulated in its own router module within a dedicated `app/routers/` directory. For example, user-related endpoints will reside in `app/routers/users.py`, publication-related endpoints in `app/routers/publications.py`, and so on.

The main application file, `app/main.py`, will create the primary FastAPI instance and include these modular routers. This creates a clean, hierarchical structure that is easy to navigate and extend. Additional directories will enforce a clear separation of concerns:

- `app/core/`: Application-wide configuration, such as settings management using Pydantic's `BaseSettings`.
- `app/db/`: Database session management and model definitions (`SQLModel` classes).
- `app/services/`: Core business logic, separating it from the HTTP transport layer concerns of the routers.
- `app/schemas/`: Pydantic schemas that are not direct database models, if needed.
- `app/dependencies.py`: Reusable FastAPI dependencies, such as authentication checks or database session providers.

This structured approach provides a solid foundation for building a robust and maintainable API. The contract between the backend and the frontend clients will be formally defined through an API specification, a sample of which is provided below.

#### Table 3: Sample API Endpoint Specification

| Endpoint Name                 | HTTP Method | Path                                         | Description                                                                                         | Request Body / Params          | Success Response (200)      | Error Responses (4xx)                                                                                  | Authentication |
|-------------------------------|-------------|----------------------------------------------|-----------------------------------------------------------------------------------------------------|--------------------------------|-----------------------------|--------------------------------------------------------------------------------------------------------|----------------|
| Get Publication by ID         | GET         | `/api/v1/publications/{pmid}`                | Retrieves the full details of a single publication using its PubMed ID (PMID).                     | Path param: `pmid: str`        | `PublicationRead` schema    | 404 Not Found: If no publication with the given PMID exists.                                           | Required (JWT) |
| Create Project                | POST        | `/api/v1/projects`                           | Creates a new research project for the authenticated user.                                         | `ProjectCreate` schema         | `ProjectRead` schema        | 400 Bad Request: If the request body is invalid.                                                       | Required (JWT) |
| Add Publication to Project    | POST        | `/api/v1/projects/{project_id}/publications` | Adds an existing publication to a specified project.                                                | `PublicationAdd` schema        | `ProjectRead` schema        | 404 Not Found: If the project or publication does not exist. 403 Forbidden: If the user does not own the project. | Required (JWT) |
| Start NLP Analysis Task       | POST        | `/api/v1/analysis/topic-model`               | Initiates an asynchronous task to perform topic modeling on the publications within a project.     | `AnalysisRequest` schema       | 202 Accepted with `TaskStatus` schema | 404 Not Found: If the project does not exist.                                                           | Required (JWT) |

### 2.2 Data Persistence and Modeling with PostgreSQL and SQLModel
PostgreSQL provides a powerful and reliable relational database for storing structured scholarly data. SQLModel, built on top of Pydantic and SQLAlchemy, bridges the gap between the database and the API layer. A single SQLModel class simultaneously serves as a SQLAlchemy model, a Pydantic model, and a source for API documentation. This paradigm reduces code duplication and ensures consistency across the stack.

Core SQLModel classes will be defined for key entities such as `User`, `Project`, `Publication`, `Author`, and `Affiliation`, with clear relationships established between them (e.g., many-to-many relationships between `Publication` and `Author`, and between `Project` and `Publication`).

### 2.3 Securing the API: JWT Authentication and User Management
A robust security model is paramount. The platform will implement JWT-based authentication using an OAuth2 password flow:

1. A user submits credentials to a `/token` endpoint.
2. The backend verifies credentials and generates a short-lived JWT containing the user's ID and claims.
3. The client stores the token securely (e.g., in memory or a secure cookie).
4. Protected requests include the JWT in the `Authorization: Bearer` header.

FastAPI's dependency injection system will handle token validation, decode and verify signatures, and fetch the corresponding user from the database. Passwords will be hashed using bcrypt before storage, and endpoints like `/users/me` will provide profile access for authenticated users.

### 2.4 Asynchronous Processing for Intensive Data Ingestion and Analysis
Long-running operations—such as ingesting hundreds of publications or training topic models—will be offloaded to a Celery task queue backed by Redis. The lifecycle of a long-running task is:

1. The frontend issues a request to the appropriate API endpoint.
2. FastAPI validates the request and dispatches a task to Celery without waiting for completion.
3. The API returns `202 Accepted` with a task ID.
4. Celery workers consume tasks from Redis and execute the workload.
5. The frontend polls a `/tasks/{task_id}/status` endpoint to retrieve progress updates.
6. Upon completion, results are persisted and made available for retrieval.

This asynchronous architecture keeps the user interface responsive while handling computationally intensive workflows.

### 2.5 Ensuring Robustness: A Comprehensive Testing Strategy with Pytest
Pytest will underpin the testing strategy, covering both unit and integration tests. Fixtures in `conftest.py` will provision a dedicated test database and roll back transactions after each test, ensuring isolation. Additional fixtures will provide an API client and authentication helpers. Integration tests will verify endpoint behavior, data validation, authentication, and response formatting.

## 3. The Bibliometric and NLP Service Layer
This analytical core transforms raw bibliographic data into structured, actionable insights through a multi-stage pipeline encompassing data acquisition, NLP analysis, and network generation.

### 3.1 Data Ingestion: A Unified Client for Scholarly APIs
The platform will feature a Unified Scholarly Data Client that abstracts external API complexity. The client accepts standardized requests, calls the appropriate scholarly APIs (PubMed, Scopus, Web of Science), and normalizes responses into internal `Publication` models. The design isolates the core application from changes in upstream APIs.

#### Table 4: Scholarly Data API Client Comparison

| Library        | Data Source | Key Features                                                                                                      | Ease of Use | Maintenance Status | Selected for Project | Notes                                                                                         |
|----------------|-------------|--------------------------------------------------------------------------------------------------------------------|-------------|--------------------|----------------------|-----------------------------------------------------------------------------------------------|
| `metapub`      | PubMed      | High-level `PubMedArticle` object API, citation building, DOI/PMID conversion.                                     | High        | Active             | Yes                  | Ideal for abstracting article details.                                                        |
| `pubmed_parser`| PubMed      | Focused on bulk parsing of MEDLINE XML files with detailed field extraction.                                        | Medium      | Active             | Yes                  | Complements `metapub` for large-scale ingestion tasks.                                        |
| `pybliometrics`| Scopus      | Comprehensive wrapper for Scopus and ScienceDirect APIs with object-oriented access to abstracts and affiliations. | High        | Active             | Yes                  | Feature-complete and well documented.                                                         |
| `elsapy`       | Scopus      | Elsevier-provided client with entity-based data model.                                                             | Medium      | Archived           | No                   | Superseded by `pybliometrics` for this project.                                               |
| Custom client  | Web of Science | Direct REST API integration via `requests`.                                                                     | Low         | Active             | Yes                  | Required to access full metadata, affiliations, and funding information from Web of Science. |

Requests will be routed based on identifiers (e.g., PMID, DOI). A numeric string may be validated against PubMed first; DOIs can be resolved via `metapub` or `pybliometrics`. This ingestion layer forms the foundation for downstream analytics.

### 3.2 Core Analysis Engine: Author Disambiguation and Affiliation Parsing
Author disambiguation is addressed through a multi-faceted engine:

- **Heuristic-Based Clustering:** Agglomerative clustering compares new authors against existing profiles using weighted features such as name similarity, co-authorship history, affiliation data, and subject matter consistency derived from MeSH terms or topic modeling results.
- **Unique Identifiers:** ORCID iDs and similar identifiers serve as ground truth when available, bypassing or validating heuristic clustering.
- **Affiliation Parsing:** Raw affiliation strings are parsed into structured fields (institution, department, city, country), supporting both disambiguation and downstream collaboration analysis.

The engine produces a clean graph of disambiguated authors linked to publications, enabling accurate collaboration and productivity analytics.

### 3.3 Uncovering Insights: Topic Modeling on Scientific Abstracts with Gensim LDA
Latent Dirichlet Allocation (LDA), implemented with the `gensim` library, powers thematic exploration. The Celery-driven pipeline includes:

1. **Corpus Creation:** Collect abstracts for the relevant publications.
2. **Text Preprocessing:** Tokenization, lowercasing, punctuation removal, stopword removal, lemmatization, and bigram/trigram detection using `gensim.models.Phrases`.
3. **Vectorization:** Build a dictionary and Bag-of-Words corpus, filtering extremely rare or common terms.
4. **Model Training:** Train `gensim.models.LdaModel`, tuning topic count and training parameters for coherence.
5. **Topic Association:** Persist topic definitions and per-document topic distributions, linking publications to thematic content.

This pipeline supports topic browsing, thematic trend analysis, and the exploration of topic evolution over time.

### 3.4 Mapping the Research Landscape: Co-Authorship Network Generation with NetworkX
Co-authorship networks are generated with NetworkX:

1. **Data Preparation:** Retrieve disambiguated author IDs for each publication.
2. **Graph Construction:** Create an undirected graph where nodes represent authors and weighted edges represent collaboration strength.
3. **Network Analysis:** Compute metrics such as degree, betweenness, and eigenvector centrality, along with global properties like density and clustering coefficient.
4. **Serialization:** Export nodes, edges, and metrics as JSON (e.g., node-link format) for frontend visualization.

These networks reveal key collaborators, research clusters, and structural characteristics of scholarly communities.

## 4. The Frontend Experience: User Interfaces for Research Analytics
The dual-frontend strategy delivers optimized experiences for structured workflows and exploratory analytics.

### 4.1 Primary Application: React and Chakra UI
The core SPA, built with React, TypeScript, and Vite, leverages Chakra UI for accessible, themeable components. Key features include:

- Authentication workflows (login, registration, password recovery).
- A dashboard for managing research projects.
- Project views listing publications and providing access to analysis tools.
- Interfaces for searching external databases and ingesting publications.
- Detailed publication and author pages with metadata and analytics.

State management primarily relies on React Context and hooks, while asynchronous API interactions communicate with the FastAPI backend.

### 4.2 Data Scientist's Workbench: Streamlit Dashboards
Streamlit powers a multi-page analytics environment accessible to data scientists:

- **Topic Model Explorer:** Inspect top words per topic, topic prevalence over time, and associated publications.
- **Co-Authorship Network Visualizer:** Render interactive collaboration graphs for selected datasets.
- **Institutional Collaboration Mapper:** Map and chart collaborations between institutions and countries.
- **Publication Trends Analyzer:** Plot publication volume, keyword frequency, and topic prevalence time series.

Each page fetches data via backend APIs and provides interactive controls (sliders, dropdowns, text inputs) for real-time exploration.

### 4.3 Advanced Visualizations: Plotly and Pyvis
Visualization strategies include:

- **Plotly:** Interactive charts (bar, scatter, heatmaps, time series) embedded in Streamlit via `st.plotly_chart`, supporting hover details, zooming, panning, and selection events.
- **Pyvis:** Network visualizations built from NetworkX graphs. Pyvis generates interactive HTML, embedded in Streamlit, enabling physics-based layouts and node metadata exploration.

These tools present quantitative insights and complex networks in an engaging, manipulable format.

## 5. Deployment and Continuous Integration
A robust CI/CD pipeline and production deployment strategy ensure reliability, scalability, and security.

### 5.1 CI/CD Pipeline with GitHub Actions
A GitHub Actions workflow in `.github/workflows/` automates the delivery pipeline:

1. **Setup:** Check out the repository, configure Python and Node.js environments, and install dependencies.
2. **Linting:** Run linters such as Ruff or Flake8 for Python and ESLint/Prettier for React code.
3. **Testing:** Execute backend tests with Pytest (backed by a temporary database) and frontend tests with Jest.
4. **Build and Publish:** Build production Docker images for FastAPI, React, and Streamlit services, tag them (e.g., with the commit hash), and push to a container registry.

The pipeline guarantees that every change is validated across the stack before deployment.

### 5.2 Production Deployment with Traefik Reverse Proxy
Production deployments use Docker Compose (e.g., `docker-compose.prod.yml`) on a cloud VM or container orchestration service. Traefik acts as the reverse proxy, providing:

- **HTTPS Termination:** Automatic SSL/TLS certificates via Let's Encrypt with transparent renewal.
- **Service Routing:** Path-based routing (e.g., `/api/*` to FastAPI, `/dashboard/*` to Streamlit, `/` to React), unifying the dual frontends under a single domain.
- **Load Balancing:** Optional horizontal scaling capabilities for future growth.

By centralizing inbound traffic, Traefik simplifies CORS concerns and delivers a cohesive user experience.

## Conclusion
This architectural blueprint outlines a comprehensive and robust design for the Scholarly Research Analytics Platform. It synthesizes best practices and modern technologies to provide a clear, actionable plan focused on performance, maintainability, and iterative development.

Key tenets include:

- **High-Performance Backend:** FastAPI, PostgreSQL, and SQLModel form a fast, scalable, and type-safe API foundation.
- **Dual-Frontend Strategy:** React delivers a polished application shell while Streamlit empowers rapid, Python-native data exploration.
- **Sophisticated Analysis Pipeline:** NLP and network analysis transform raw bibliographic data into high-value insights, addressing challenges like author disambiguation and thematic discovery.
- **Modern DevOps Foundation:** Docker-based containerization, GitHub Actions CI/CD, and Traefik reverse proxying ensure consistent, reliable deployment.

Together, these design choices create a reusable blueprint for building modern, data-intensive web platforms tailored to scholarly research analytics.
