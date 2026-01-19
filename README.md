<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->
<a id="readme-top"></a>

<!-- PROJECT LOGO -->
<br />
<div align="center">

  <a href="https://github.com/marefpceo/express-api-template">
    <img src="express-api-template-logo.png" alt="Logo" width="150" height="150">
  </a>
<br />
<br />
<h1 align="center">Express API Template</h1>

  <p align="center">
    <a href="https://github.com/marefpceo/repo_name/issues/new?labels=bug&template=bug-report---.md">Report Bug</a>
    &middot;
    <a href="https://github.com/marefpceo/repo_name/issues/new?labels=enhancement&template=feature-request---.md">Request Feature</a>
  </p>
</div>

---

A template for scaffolding a new REST API project using [Degit](https://github.com/Rich-Harris/degit). This template was created to minimize time used to set up and configure a new project. 

The tech stack includes:

- ExpressJS 
- PostgreSQL
- PrismaORM


## Installation

Install *degit*

```
npm install -g degit
```

Install *Express API Template*

```
degit marefpceo/express-api-template
```

<!-- USAGE EXAMPLES -->
## Usage

Change directory

```
cd express-api-template
```
Install packages and dependencies

```
npm install
```

### Set up and connect database

CONNECT EXISTING DATABASE:

1. Configure your `DATABASE_URL` in `prisma.config.ts`

2. Run `prisma db pull` to introspect your database.

CREATE NEW DATABASE:

&emsp;&emsp;Local: `npx prisma dev` (runs Postgres locally in your terminal)

&emsp;&emsp;Cloud: `npx create-db` (creates a free Prisma Postgres database)

Then, define your models in `prisma/schema.prisma` and run `prisma migrate dev` to apply your schema.

## Testing

```
npm run test
```

<!-- ACKNOWLEDGMENTS -->
<!-- Place any references to packages from 3rd Party contributors and another other references -->
## Acknowledgments

* [degit](https://github.com/Rich-Harris/degit)
* [Jest](https://jestjs.io/)
* [ESLint](https://eslint.org/)
* [Prettier](https://prettier.io/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
