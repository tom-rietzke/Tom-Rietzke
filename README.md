<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/name-dark.svg">
    <img src="assets/name-light.svg" width="100%" alt="Tom Rietzke">
  </picture>
</h1>

<p align="center">
  <b>Computer science student and trainee at OTTO</b><br>
  I'm working towards two qualifications at once:<br>
  a B.Sc. in Computer Science at Berufliche Hochschule Hamburg (BHH)<br>
  and vocational training in software development (Fachinformatiker für Anwendungsentwicklung) at Otto GmbH & Co. KGaA<br>
  and Berufliche Schule ITECH Elbinsel Wilhelmsburg (BS14).
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/tom-rietzke/"><img src="assets/button-linkedin.svg" height="44" alt="LinkedIn"></a>
  &nbsp;
  <a href="https://github.com/Tom-Rietzke?tab=repositories"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/button-repositories-dark.svg"><img src="assets/button-repositories-light.svg" height="44" alt="Repositories"></picture></a>
</p>

<p align="center">
  I enjoy automating things and connecting IT with the specialist fields that use it.<br>
  I love how fast AI is moving right now, and I'm doing my best to keep up.
</p>

## What I've built

### Docs as Code for SAP

I built a toolchain that brings the Docs as Code approach to our SAP systems. It runs on TypeScript and GitHub Actions.

1. **Document:** AI writes the missing documentation for existing ABAP packages and stores it as SAP Knowledge Transfer Documents.
2. **Convert:** the toolchain turns these documents into Markdown files that can be read directly on GitHub.
3. **Generate:** it builds API documentation from OData services, using the [OASIS OData to OpenAPI converter](https://github.com/oasis-tcs/odata-openapi).

**Why it matters**

- **Everything in one place:** requirements, interfaces and how things fit together sit next to the code, so nobody has to dig through Confluence to understand them.
- **Better AI results:** AI tools have the context right there and can look things up themselves.
- **Changes you can follow:** documentation is versioned and reviewed like code.

### Automation for a local bakery

For a bakery business in my hometown, I automated the daily card payment settlement with Excel VBA. Doing it by hand used to take **at least 30 minutes every day**.

- **Collects** all card terminal settlements from the bank's CSV files.
- **Separates** debit card (girocard) and credit card payments for accounting.
- **Leaves out** failed card payments.

## Currently building

**A guitar app in Rust** with a beautiful interface and only the features you really need.

Next up is an AI skill for building plugins: describe an effect, let AI build it, and import it straight into the app.
