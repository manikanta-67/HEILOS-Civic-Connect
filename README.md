# HEILOS Civic Connect

HEILOS Civic Connect is a civic issue-reporting platform based on the open-source
FixMyStreet platform. It helps residents identify local problems on a map, report
them to the appropriate authority, track updates, and subscribe to alerts.

This repository contains the integrated HEILOS.TECH distribution. The upstream
project was created by [mySociety](https://github.com/mysociety/fixmystreet);
HEILOS.TECH is a branded distribution, and the original copyright, license, and
third-party attribution notices are retained.

## Main Features

- Report local civic issues with location, category, description, and photos
- Display reports publicly with status and update information
- Send reports to authorities through email or Open311-compatible services
- Search and browse nearby reports
- Alert users through email or RSS subscriptions
- Provide administrative workflows for moderating and resolving reports
- Support cobranded and location-specific configurations
- Include database migrations, fixtures, automated tests, and browser tests

## Technologies Used

- Perl and Catalyst
- DBIx::Class, PostgreSQL, and SQLite
- Template Toolkit
- JavaScript and CSS
- Docker and Docker Compose
- Vagrant
- Cypress and Perl test tooling

## Installation

### Docker

1. Install Docker and Docker Compose.
2. Clone the repository:

   ```sh
   git clone https://github.com/manikanta-67/HEILOS-Civic-Connect.git
   cd HEILOS-Civic-Connect
   ```

3. Start the application:

   ```sh
   docker compose up
   ```

4. Open `http://localhost:8000`.

The Docker Compose configuration contains example development credentials.
Replace them with environment-specific secrets before production use.

### Manual development

1. Install Perl and the system packages required by the application.
2. Install dependencies from the repository root:

   ```sh
   cpanm --installdeps .
   ```

3. Copy and configure `conf/general.yml-example` for your environment.
4. Initialize the database and application:

   ```sh
   script/bootstrap
   script/update
   ```

## Running the Project

For local development, run:

```sh
script/server
```

The default development server listens on `http://localhost:3000`.

Run the test suite with:

```sh
script/test
```

For Docker-based development, see `docker-compose.yml` and
`docker/docker-compose-dev.yml`.

## Configuration and Secrets

Database settings, API keys, mail settings, and other service integrations may
be configured in the files under `conf/` and environment variables. Do not
commit real credentials. Review `conf/general.yml-example` and
`docker-compose.override.yml.example` when it is present, and use local
environment files or secret management for deployment.

## Real-World Applications

HEILOS Civic Connect can be adapted for:

- Municipal pothole, streetlight, drainage, and road repair reporting
- Community cleanliness and waste-management reporting
- Property and public-facility maintenance tracking
- Neighborhood safety and infrastructure observations
- Coordination between residents and local civic authorities

## Contributors

- [manikanta-67](https://github.com/manikanta-67) - repository owner and
  maintainer of the HEILOS branded distribution

The underlying FixMyStreet platform and its maintainers are acknowledged in
`CHANGELOG.md` and `LICENSE.txt`.
